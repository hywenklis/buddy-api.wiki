O fluxo de **Recuperação de Senha** do **Buddy API** permite que usuários redefinam senhas esquecidas de forma segura. O processo é dividido em duas etapas: solicitação (envio de e-mail com token) e redefinição (cadastro da nova senha).

O design prioriza **segurança** e **mitigação de abusos**, utilizando tokens de uso único (single-use), limitação de taxa (rate limiting) e envio de e-mails assíncrono.

---

## Princípios do Sistema

- **Segurança**: Tokens temporários e de uso único (single-use) armazenados no Redis.
- **Proteção contra Abuso**: Limitação de requisições por e-mail via `RateLimitChecker` e respostas constantes na solicitação para não vazar a existência do usuário na base de dados.
- **Resiliência**: Falhas de comunicação com serviços terceiros (envio de e-mail) não afetam a disponibilidade da API para o cliente.
- **Isolamento**: Tokens armazenados no Redis têm Time-To-Live (TTL) de 15 minutos e são destruídos imediatamente após o uso.

---

## Fluxo de Recuperação de Senha

O diagrama de sequência abaixo detalha as duas fases do processo: a requisição do link e a redefinição de fato.

```mermaid
sequenceDiagram
    participant C as Cliente (Web/Mobile)
    participant FPC as ForgotPasswordController
    participant FPS as ForgotPasswordService
    participant RLC as RateLimitChecker
    participant TM as ForgotPasswordTokenManager
    participant ES as EmailSender (Async)
    
    participant RPC as ResetPasswordController
    participant RPS as ResetPasswordService
    participant CUD as AccountRepository

    %% Fase 1: Solicitação
    rect rgb(240, 248, 255)
    Note over C, ES: Fase 1: Solicitação de Recuperação (Esqueci a Senha)
    C->>FPC: POST /v1/accounts/forgot-password (email)
    FPC->>FPS: requestPasswordRecovery(email)
    FPS->>RLC: checkRateLimit(email)
    FPS->>CUD: findByEmail(email)
    
    alt Conta existe
        FPS->>TM: generateAndStoreToken(email)
        TM-->>FPS: UUID (token)
        FPS-)ES: send(template, token)
    end
    
    FPS-->>FPC: void
    FPC-->>C: 202 Accepted (mesmo se conta não existir)
    end

    %% Fase 2: Redefinição
    rect rgb(245, 255, 240)
    Note over C, CUD: Fase 2: Redefinição de Senha
    C->>RPC: POST /v1/accounts/reset-password (token, nova_senha)
    RPC->>RPS: resetPassword(token, nova_senha)
    RPS->>TM: validateAndGetEmail(token)
    
    alt Token Inválido ou Expirado
        TM-->>RPS: NotFoundException
        RPS-->>RPC: Erro 404
        RPC-->>C: 404 Not Found
    else Token Válido
        TM-->>RPS: email
        RPS->>CUD: findByEmail(email)
        CUD-->>RPS: AccountEntity
        RPS->>RPS: encodePassword(nova_senha)
        RPS->>CUD: save(account)
        RPS->>TM: deleteToken(token)
        RPS-->>RPC: void
        RPC-->>C: 200 OK
    end
    end
```

### Explicação do Fluxo

**Fase 1: Solicitação (`/forgot-password`)**
1. O cliente solicita a recuperação enviando o `email`.
2. O `RateLimitChecker` verifica se houve muitas requisições recentes.
3. O `ForgotPasswordService` busca o usuário. Para proteger contra varredura de e-mails, o sistema retorna `202 Accepted` de forma silenciosa mesmo se o e-mail não existir.
4. Se o usuário existir, o `ForgotPasswordTokenManager` gera um `UUID` aleatório, o vincula ao e-mail no Redis com expiração, e a API dispara um e-mail assíncrono.

**Fase 2: Redefinição (`/reset-password`)**
5. O usuário acessa o link do e-mail e submete a nova senha com o token.
6. O `ResetPasswordService` verifica o token usando o `ForgotPasswordTokenManager`.
7. A senha atualizada é criptografada pelo sistema.
8. A conta é persistida e o token é **deletado imediatamente** do Redis (single-use), evitando reutilização (Replay Attacks).

---

## Componentes Chave

### 1. `ForgotPasswordController` & `ResetPasswordController`
- **Responsabilidade**: Receber requisições HTTP e validar *payloads*.
- **Funcionamento**: Processam as solicitações do usuário e garantem as respostas adequadas de status (ex: 202 para solicitação, 200 para reset de sucesso).

### 2. `ForgotPasswordTokenManager`
- **Responsabilidade**: Gerir o ciclo de vida dos tokens de redefinição no Redis.
- **Funcionamento**:
  - Gera UUIDs atrelados a e-mails.
  - Salva a relação token -> email no Redis (`@Cacheable` ou via `RedisTemplate`).
  - Consulta tokens para encontrar e-mails em requisições de redefinição e exclui os tokens logo após o uso.

### 3. `RateLimitChecker`
- **Responsabilidade**: Impor barreiras contra ataques de força bruta no endpoint público de solicitação.
- **Funcionamento**: Conta as requisições baseando-se no e-mail fornecido e retorna erro `429 Too Many Requests` se o limite for ultrapassado.

### 4. `EmailSender`
- **Responsabilidade**: Enviar a mensagem para a Manager API assincronamente.
- **Funcionamento**: Posta um JSON para o endpoint de notificação externo com o assunto `Recuperar Senha - Buddy`.

---

## Configuração no `application.yml`

As propriedades de limite de taxa e TTL do Redis normalmente são configuradas no arquivo de propriedades da aplicação:

```yaml
cache:
  ttl:
    forgot-password-token: 15m
```

---

## Benefícios do Sistema

- **Proteção de Privacidade**: Não expõe quais usuários existem ou não na base de dados (resposta unificada `202 Accepted`).
- **Resistente a Abusos**: Proteção `Rate Limit` na entrada pública, atenuando possíveis spams e disparos arbitrários.
- **Performance Assíncrona**: O usuário não fica esperando a Manager API disparar o e-mail, pois ocorre em *fire-and-forget* (com logs adequados).

---

## Limitações

- **Dependência do Redis**: O fluxo de reset não funciona sem a infraestrutura de Cache no ar (indisponibilidade no Redis falha a geração e validação do token).
- **Sem Revogação Manual**: Como os tokens são gerenciados diretamente no Redis com um TTL de 15 minutos, não há interface administrativa para "revogar" um pedido de recuperação antecipadamente a não ser aguardando sua expiração natural.

---

## Referências

- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [Spring Cache & Redis](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#io.caching.provider.redis)
