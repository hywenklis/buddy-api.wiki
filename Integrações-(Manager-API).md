A camada de **integrações** do **Buddy API** gerencia toda comunicação com APIs externas, seguindo o padrão **Anti-Corruption Layer (ACL)**. Esse padrão protege o domínio da aplicação da complexidade e variabilidade das APIs de terceiros. Atualmente, a integração principal é com a **Manager API**, usada, por exemplo, para envio de e-mails.

Esta documentação detalha o fluxo de integração, os componentes envolvidos, o tratamento de erros e as configurações necessárias.

---

## Princípios da Integração

- **Isolamento do Domínio**: O padrão ACL garante que a lógica de negócio não seja afetada por detalhes técnicos da API externa (ex.: HTTP, autenticação).
- **Resiliência**: Uso de cache (Redis) e tratamento robusto de erros minimizam falhas e otimizam performance.
- **Escalabilidade**: Mecanismos como *double-checked locking* evitam contenção em cenários de alta concorrência.
- **Testabilidade**: A integração é simulada em testes com **WireMock**, garantindo isolamento do ambiente externo.

---

## Fluxo de Integração

O diagrama abaixo ilustra o fluxo de chamada para o `ManagerService`, incluindo a gestão de tokens, chamadas à API externa e tratamento de erros.

```mermaid
graph TD
    subgraph Camada_Dominio
        A[Domínio ex: EmailSenderImpl]
    end
    subgraph Camada_Integracao
        B[ApiClientExecutor]
        C[ManagerService]
        D{Token em Cache Redis?}
        E[ManagerService synchronized lock]
        H[CustomErrorDecoder]
        I[ManagerApiException]
    end
    subgraph Camada_Feign
        F[ManagerClient Feign]
    end
    subgraph API_Externa
        G[Manager API]
    end

    A -->|1. Chama execute | B
    B -->|2. Executa ação| C
    C -->|3. getValidToken | D
    D -->|Não| E
    E -->|4. Chama login | F
    F -->|5. POST /auth/login| G
    G -->|6. 200 OK Token| F
    F -->|7. Retorna token| E
    E -->|8. Salva em Cache Redis | C
    D -->|Sim| C
    C -->|9. Chama sendNotification | F
    F -->|10. POST /gateway| G

    subgraph Fluxo_de_Erro
        G -->|11. Erro 401| F
        F -->|12. Propaga erro| H
        H -->|13. ClientUnauthorizedException| B
        B -->|14. Traduz erro| I
        I -->|15. Lança para o Domínio| A
    end

    style A fill:#FAD7A0,stroke:#333
    style B fill:#D5F5E3,stroke:#333
    style C fill:#D5F5E3,stroke:#333
    style D fill:#D5F5E3,stroke:#333
    style E fill:#D5F5E3,stroke:#333
    style F fill:#D6EAF8,stroke:#333
    style G fill:#EAECEE,stroke:#333
    style H fill:#F5B7B1,stroke:#333
    style I fill:#F5B7B1,stroke:#333
```

### Explicação do Fluxo
1. O domínio (ex.: `EmailSenderImpl`) chama o `ApiClientExecutor` para executar uma ação (ex.: enviar e-mail).
2. O `ApiClientExecutor` delega a ação ao `ManagerService`.
3. O `ManagerService` verifica se há um token válido no cache (Redis, chave `manager-api:token`).
4. **Se o token não existe ou está expirado**:
   - O `ManagerService` usa *double-checked locking* (`synchronized(tokenLock)`) para garantir que apenas uma thread renove o token.
   - Chama o `ManagerClient` para autenticar (`POST /auth/login`) na API externa.
   - Salva o novo token no Redis com TTL configurado.
5. **Se o token existe**, o `ManagerService` o utiliza diretamente.
6. O `ManagerService` chama o `ManagerClient` para executar a ação desejada (ex.: `POST /gateway` para enviar notificação).
7. **Em caso de erro** (ex.: HTTP 401):
   - O `CustomErrorDecoder` intercepta o erro e lança uma exceção específica (ex.: `ClientUnauthorizedException`).
   - O `ApiClientExecutor` traduz a exceção técnica para uma `ManagerApiException`, que o domínio pode tratar.

---

## Componentes Chave

### 1. `ManagerClient` (Interface Feign)
- **Responsabilidade**: Definir o contrato de comunicação com a Manager API.
- **Funcionamento**:
  - Declara endpoints como `/auth/login` (para autenticação) e `/gateway` (para envio de notificações).
  - Configurado via `application.yml` para apontar para a URL real ou WireMock (em testes).
- **Exemplo**: Uma chamada `POST /gateway` envia um payload JSON com os dados da notificação.

### 2. `ManagerService` (Gerenciamento de Token)
- **Responsabilidade**: Gerenciar tokens de autenticação e executar ações na API externa.
- **Funcionamento**:
  - **Método `getValidToken()`**:
    - Verifica o cache Redis (`manager-api:token`).
    - Se necessário, renova o token via `/auth/login` usando *double-checked locking* para evitar contenção.
    - Armazena o novo token com TTL (ex.: 1 hora).
  - Executa ações (ex.: `sendNotification()`) usando o token válido.
- **Exemplo**: Renova o token se o cache estiver vazio e envia uma notificação via `ManagerClient`.

### 3. `ApiClientExecutor` (Orquestrador de Chamadas)
- **Responsabilidade**: Encapsular chamadas ao `ManagerService` e gerenciar erros.
- **Funcionamento**:
  - Embrulha chamadas ao `ManagerService` em blocos `try-catch`.
  - Converte exceções técnicas (ex.: `ClientUnauthorizedException`) em `ManagerApiException` para o domínio.
- **Exemplo**: Captura um erro 401 e lança uma `ManagerApiException` com uma mensagem amigável.

### 4. `CustomErrorDecoder` (Tratamento de Erros Feign)
- **Responsabilidade**: Interceptar e traduzir erros HTTP do Feign.
- **Funcionamento**:
  - Lê o corpo da resposta de erro (ex.: JSON com detalhes).
  - Mapeia códigos HTTP para exceções específicas:
    - `401` → `ClientUnauthorizedException`
    - `400` → `ClientBadRequestException`
    - `500` → `ClientServerErrorException`
- **Exemplo**: Um erro `401 Unauthorized` é convertido em `ClientUnauthorizedException`.

---

## Configuração no `application.yml`

```yaml
manager-api:
  url: "https://api.manager.com"
  test-url: "http://localhost:8081" # Usado com WireMock
  token:
    cache-key: "manager-api:token"
    ttl-seconds: 3600 # 1 hora
spring:
  redis:
    host: localhost
    port: 6379
```

- **`manager-api.url`**: URL da API externa em produção.
- **`manager-api.test-url`**: URL do WireMock para testes.
- **`token.cache-key`**: Chave usada no Redis para armazenar o token.
- **`token.ttl-seconds`**: Tempo de vida do token no cache.
- **`spring.redis`**: Configuração da conexão com o Redis.

---

## Benefícios da Integração

- **Isolamento**: O padrão ACL protege o domínio de detalhes técnicos da API externa.
- **Performance**: O cache de tokens reduz chamadas desnecessárias ao endpoint de login.
- **Resiliência**: O tratamento de erros em duas etapas garante respostas consistentes ao domínio.
- **Testabilidade**: O uso do WireMock permite testes isolados sem dependência da API real.

---

## Limitações

- **Double-Checked Locking**: Embora funcional, pode ser substituído por soluções mais modernas (ex.: Resilience4j) para maior robustez.
- **Dependência de Redis**: Falhas no Redis podem impactar a obtenção de tokens.
- **Complexidade de Erros**: O mapeamento de erros HTTP exige manutenção contínua para cobrir novos cenários.

---

## Diagrama de Componentes

O diagrama abaixo mostra como os componentes de integração interagem dentro do Buddy API.

```mermaid
graph TD
    subgraph Camada_Dominio
        A[Domínio ex: EmailSenderImpl]
    end
    subgraph Camada_Servicos
        B[ApiClientExecutor]
        C[ManagerService]
    end
    subgraph Camada_Feign
        F[ManagerClient]
        H[CustomErrorDecoder]
    end
    subgraph Infraestrutura
        R[Redis Cache de Token]
    end
    subgraph Sistemas_Externos
        G[Manager API]
    end

    A -->|Chama| B
    B -->|Executa| C
    C -->|Consulta/Salva| R
    C -->|Chama| F
    F -->|Envia Requisições| G
    F -->|Trata Erros| H
    H -->|Propaga| B
    B -->|Lança| A

    style A fill:#FAD7A0,stroke:#333
    style B fill:#D5F5E3,stroke:#333
    style C fill:#D5F5E3,stroke:#333
    style F fill:#D6EAF8,stroke:#333
    style H fill:#F5B7B1,stroke:#333
    style R fill:#EAECEE,stroke:#333
    style G fill:#EAECEE,stroke:#333
```

---

## Referências

- [Anti-Corruption Layer](https://docs.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer)
- [OpenFeign Documentation](https://github.com/OpenFeign/feign)
- [Spring Data Redis](https://spring.io/projects/spring-data-redis)
- [WireMock Documentation](http://wiremock.org/docs/)
- [Buddy API Wiki](https://github.com/hywenklis/buddy-api/wiki)