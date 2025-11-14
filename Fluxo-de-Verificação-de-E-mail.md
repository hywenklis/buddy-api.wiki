O fluxo de verificação de e-mail do **Buddy API** é um processo **assíncrono** que envolve múltiplos componentes de infraestrutura, como **Redis** para cache e controle de taxa, **Feign** para integrações externas, e **Spring Async** para processamento em segundo plano. Ele é projetado para garantir **resiliência**, **segurança** e **alta performance**, especialmente em cenários de alta concorrência.

Este fluxo é acionado quando um usuário autenticado faz uma requisição `POST /v1/accounts/verifications/request` para solicitar a verificação de seu e-mail.

---

## Princípios do Fluxo

- **Assincronia**: O envio de e-mail, que é uma operação lenta, é processado em uma thread separada, permitindo uma resposta rápida ao usuário (`202 ACCEPTED`).
- **Resiliência**: Validações, controle de taxa e cache distribuído (Redis) garantem robustez contra abusos e falhas.
- **Segurança**: Tokens de verificação com TTL (Time-To-Live) curto protegem contra reutilização indevida.
- **Modularidade**: Componentes específicos (ex.: `RateLimitChecker`, `TokenManager`) têm responsabilidades bem definidas.

---

## Fluxo de Requisição

O diagrama de sequência abaixo detalha o processo de solicitação de verificação de e-mail, desde a requisição do usuário até o envio assíncrono do e-mail.

```mermaid
sequenceDiagram
    autonumber
    participant User as Usuário (com JWT)
    participant EVC as EmailVerificationController
    participant EVS as EmailVerificationService
    participant AV as AccountValidator
    participant RLC as RateLimitChecker (Redis)
    participant TM as TokenManager (Redis)
    participant ES as EmailSender (@Async)
    participant MS as ManagerService
    participant MC as ManagerClient (Feign)

    User->>EVC: POST /v1/accounts/verifications/request
    EVC->>EVS: requestEmail(accountDto)
    EVS->>AV: validateAccountNotVerified(account)
    AV-->>EVS: OK

    EVS->>RLC: checkRateLimit(email)
    RLC-->>EVS: OK (não excedeu limite)

    EVS->>TM: generateAndStoreToken(email)
    TM-->>EVS: token-uuid

    EVS->>ES: dispatchVerificationEmail(email, token)
    EVS-->>User: 202 ACCEPTED

    activate ES
    ES->>MS: sendEmailNotification(email, token)
    MS->>MC: sendNotification(gatewayRequest)
    MC-->>MS: void
    MS-->>ES: void
    deactivate ES
```

### Explicação do Fluxo
1. O usuário autenticado envia `POST /v1/accounts/verifications/request` com um JWT válido.
2. O `EmailVerificationController` extrai o usuário autenticado (`@AuthenticationPrincipal`) e chama o `EmailVerificationService`.
3. O `EmailVerificationService` orquestra o fluxo:
   - Usa o `AccountValidator` para verificar se a conta ainda não está verificada.
   - Consulta o `RateLimitChecker` (Redis) para garantir que o limite de tentativas não foi excedido.
   - Solicita ao `TokenManager` (Redis) a geração e armazenamento de um token UUID.
   - Dispara o envio assíncrono do e-mail via `EmailSender`.
4. O serviço retorna `202 ACCEPTED` imediatamente, enquanto o `EmailSender` processa o envio em uma thread separada.
5. O `EmailSender` usa o `ManagerService`, que abstrai a comunicação com a API externa via `ManagerClient` (Feign).

---

## Componentes Chave

### 1. `EmailVerificationController`
- **Responsabilidade**: Ponto de entrada da requisição HTTP.
- **Funcionamento**:
  - Recebe a requisição `POST /v1/accounts/verifications/request`.
  - Extrai o usuário autenticado com `@AuthenticationPrincipal`.
  - Chama o `EmailVerificationService` com os dados da requisição.
- **Exemplo**: Converte o payload JSON em um `AccountDto` e delega ao serviço.

### 2. `EmailVerificationService`
- **Responsabilidade**: Orquestrar o fluxo de verificação de e-mail.
- **Funcionamento**:
  - Coordena validações, controle de taxa, geração de tokens e envio de e-mails.
  - Retorna `202 ACCEPTED` assim que o envio é agendado.
- **Exemplo**: Valida a conta, gera um token e dispara o e-mail assíncrono.

### 3. `AccountValidator`
- **Responsabilidade**: Aplicar regras de negócio para validação inicial.
- **Funcionamento**:
  - Verifica se a conta já não está verificada.
  - Lança uma exceção se a validação falhar (ex.: `AccountAlreadyVerifiedException`).
- **Exemplo**: Consulta o status da conta no banco de dados.

### 4. `RateLimitChecker` (Redis)
- **Responsabilidade**: Proteger contra abuso limitando o número de requisições por e-mail.
- **Funcionamento**:
  - Usa `redisTemplate.opsForValue().increment()` para contar tentativas em uma chave (ex.: `rate-limit:count:email@ex.com`).
  - Compara o contador com `buddy.rate.limit.max-attempts` (ex.: 1) definido no `application.yml`.
  - Lança `TooManyRequestsException` (HTTP 429) se o limite for excedido.
  - A chave expira após `window-minutes` (ex.: 60 minutos).
- **Exemplo**: Impede múltiplas requisições de verificação para o mesmo e-mail em um curto período.

### 5. `TokenManager` (Redis)
- **Responsabilidade**: Gerar e armazenar tokens de verificação.
- **Funcionamento**:
  - Gera um UUID como token.
  - Armazena no Redis com a chave `emailVerificationToken:<token>` e valor igual ao e-mail.
  - Define um TTL de 15 minutos.
- **Exemplo**: Um token `123e4567-e89b` é associado ao e-mail `user@ex.com` no Redis.

### 6. `EmailSender` (@Async)
- **Responsabilidade**: Enviar e-mails de verificação em uma thread separada.
- **Funcionamento**:
  - Marcado com `@Async` para execução assíncrona.
  - Chama o `ManagerService` para enviar o e-mail.
  - Não bloqueia a resposta ao usuário.
- **Exemplo**: Envia um e-mail com um link de verificação contendo o token UUID.

### 7. `ManagerService`
- **Responsabilidade**: Abstrair a comunicação com a API externa de envio de e-mails.
- **Funcionamento**:
  - Converte os dados do e-mail em um formato compatível com a API externa.
  - Chama o `ManagerClient` para executar a requisição.
- **Exemplo**: Formata um `gatewayRequest` com o e-mail e o link de verificação.

### 8. `ManagerClient` (Feign)
- **Responsabilidade**: Executar chamadas HTTP à API externa "Manager".
- **Funcionamento**:
  - Usa o cliente Feign para disparar requisições HTTP.
  - Simulado por WireMock em testes unitários/integração.
- **Exemplo**: Envia uma requisição POST à API Manager para disparar o e-mail.

---

## Configuração no `application.yml`

```yaml
buddy:
  rate:
    limit:
      max-attempts: 1
      window-minutes: 60
  email:
    verification:
      token-ttl-minutes: 15
spring:
  redis:
    host: localhost
    port: 6379
  mail:
    enabled: true
```

- **`rate.limit`**: Define o limite de tentativas (1) e a janela de expiração (60 minutos).
- **`email.verification.token-ttl-minutes`**: Define o TTL do token de verificação (15 minutos).
- **`spring.redis`**: Configura a conexão com o Redis.
- **`spring.mail`**: Habilita o suporte a envio de e-mails (integrado com `ManagerClient`).

---

## Benefícios do Fluxo

- **Performance**: A assincronia permite respostas rápidas ao usuário, mesmo com operações lentas como envio de e-mails.
- **Segurança**: O controle de taxa e tokens com TTL curto protegem contra abusos e reutilização indevida.
- **Resiliência**: O uso de Redis e Feign garante alta disponibilidade e tolerância a falhas.
- **Testabilidade**: Componentes isolados (ex.: `AccountValidator`, `ManagerClient`) facilitam testes unitários e de integração.

---

## Limitações

- **Dependência de Infraestrutura**: Redis e a API externa (Manager) são pontos únicos de falha se não configurados corretamente.
- **Complexidade Assíncrona**: O uso de `@Async` exige cuidado com gerenciamento de threads e tratamento de erros.

---

## Diagrama de Componentes

O diagrama abaixo mostra como os componentes do fluxo de verificação de e-mail interagem dentro do Buddy API.

```mermaid
graph TD
    subgraph Camada_Web
        EVC[EmailVerificationController]
    end
    subgraph Camada_Servicos
        EVS[EmailVerificationService]
        AV[AccountValidator]
        ES[EmailSender]
        MS[ManagerService]
    end
    subgraph Camada_Infraestrutura
        RLC[RateLimitChecker]
        TM[TokenManager]
        MC[ManagerClient]
    end
    subgraph Sistemas_Externos
        Redis[Redis]
        ManagerAPI[Manager API]
    end

    EVC -->|Chama| EVS
    EVS -->|Valida| AV
    EVS -->|Consulta| RLC
    EVS -->|Gera Token| TM
    EVS -->|Dispara E-mail| ES
    ES -->|Chama| MS
    MS -->|Envia| MC
    RLC -->|Usa| Redis
    TM -->|Usa| Redis
    MC -->|Chama| ManagerAPI

    style EVC fill:#D6EAF8,stroke:#333
    style EVS fill:#F9E79F,stroke:#333
    style AV fill:#F9E79F,stroke:#333
    style ES fill:#F9E79F,stroke:#333
    style MS fill:#F9E79F,stroke:#333
    style RLC fill:#D5F5E3,stroke:#333
    style TM fill:#D5F5E3,stroke:#333
    style MC fill:#D5F5E3,stroke:#333
    style Redis fill:#EAECEE,stroke:#333
    style ManagerAPI fill:#EAECEE,stroke:#333
```

---

## Referências

- [Spring Async Documentation](https://spring.io/guides/gs/async-method/)
- [Spring Data Redis](https://spring.io/projects/spring-data-redis)
- [Feign Client](https://github.com/OpenFeign/feign)
- [WireMock Documentation](http://wiremock.org/docs/)
- [Buddy API Wiki](https://github.com/hywenklis/buddy-api/wiki)