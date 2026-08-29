# Fluxos de Recuperação de Senha

Fluxo de solicitação com proteção anti-enumeração de usuários e redefinição com sincronização transacional pós-commit.

## Diagrama de Sequência

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP
    participant FPC as ForgotPasswordController
    participant RLA as RateLimitAspect (Bucket4j)
    participant FPS as ForgotPasswordService
    participant FA as FindAccount (Service)
    participant TM as ForgotPasswordTokenManager (Redis)
    participant ES as EmailSender (@Async)
    
    participant RPC as ResetPasswordController
    participant RPS as ResetPasswordService
    participant UA as UpdateAccount (Service)
    participant EP as ApplicationEventPublisher
    participant TEL as TransactionalEventListener (AFTER_COMMIT)
    participant TBS as TokenBlocklistService

    %% Solicitação
    rect rgb(240, 248, 255)
    Note over C, ES: 1. Solicitação de Recuperação
    C->>FPC: POST /v1/accounts/password/forgot (email)
    FPC->>RLA: Valida limite de requisições por IP
    RLA->>FPC: OK
    FPC->>FPS: requestPasswordRecovery(email)
    FPS->>FA: findByEmail(email)
    
    alt Conta existe e está ativa
        FPS->>TM: generateAndStoreToken(email) (TTL: 15 min)
        TM-->>FPS: UUID Token
        FPS-)ES: sendPasswordRecoveryEmailAsync(email, token)
    end
    
    FPS-->>FPC: void
    FPC-->>C: 202 Accepted (Resposta padronizada constante)
    end

    %% Redefinição
    rect rgb(245, 255, 240)
    Note over C, TBS: 2. Redefinição de Senha
    C->>RPC: POST /v1/accounts/password/reset (token, novaSenha)
    RPC->>RLA: Valida limite por IP
    RLA->>RPC: OK
    RPC->>RPS: resetPassword(token, novaSenha)
    RPS->>TM: validateAndGetEmail(token)
    
    alt Token Inválido ou Expirado
        TM-->>RPS: NotFoundException
        RPS-->>RPC: 404 Not Found
    else Token Válido
        TM-->>RPS: email
        RPS->>FA: findByEmail(email)
        FA-->>RPS: AccountEntity
        RPS->>UA: updatePassword(account, novaSenhaCriptografada)
        UA-->>RPS: Salvo no PostgreSQL (Transação ativa)
        RPS->>TM: deleteToken(token) (Single-use)
        RPS->>EP: publishEvent(PasswordResetEvent(email))
        RPS-->>RPC: void
        RPC-->>C: 200 OK

        Note over TEL, TBS: Executa apenas após o COMMIT do PostgreSQL
        EP->>TEL: handlePasswordReset(event)
        TEL->>TBS: revokeAllUserTokens(email)
    end
    end
```
