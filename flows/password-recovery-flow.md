# 🔄 Fluxo — Recuperação de Senha

Este documento detalha o fluxo de solicitação anti-enumeração de recuperação de senha e a redefinição com sincronização pós-commit no PostgreSQL.

---

## 🗺️ Diagrama de Sequência — Esqueci a Senha e Redefinição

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
    Note over C, ES: 1. Solicitação de Recuperação (Esqueci a Senha)
    C->>FPC: POST /v1/accounts/password/forgot { email }
    FPC->>RLA: Valida @RateLimited (IP)
    RLA->>FPC: OK
    FPC->>FPS: requestPasswordRecovery(email)
    FPS->>FA: findByEmail(email)
    
    alt Conta existe e está ativa
        FPS->>TM: generateAndStoreToken(email)
        TM-->>FPS: UUID Token (TTL: 15 min)
        FPS-)ES: sendPasswordRecoveryEmailAsync(email, token)
    end
    
    FPS-->>FPC: void
    FPC-->>C: 202 Accepted (Resposta constante)
    end

    %% Redefinição
    rect rgb(245, 255, 240)
    Note over C, TBS: 2. Redefinição de Senha e Revogação
    C->>RPC: POST /v1/accounts/password/reset { token, newPassword }
    RPC->>RLA: Valida @RateLimited (IP)
    RLA->>RPC: OK
    RPC->>RPS: resetPassword(token, newPassword)
    RPS->>TM: validateAndGetEmail(token)
    
    alt Token Inválido / Expirado
        TM-->>RPS: NotFoundException
        RPS-->>RPC: 404 Not Found
    else Token Válido
        TM-->>RPS: email
        RPS->>FA: findByEmail(email)
        FA-->>RPS: AccountEntity
        RPS->>UA: updatePassword(account, encodedPassword)
        UA-->>RPS: Transação PostgreSQL Ativa
        RPS->>TM: deleteToken(token) (Single-use)
        RPS->>EP: publishEvent(PasswordResetEvent(email))
        RPS-->>RPC: void
        RPC-->>C: 200 OK

        Note over TEL, TBS: Disparo Pós-Commit no PostgreSQL
        EP->>TEL: handlePasswordReset(event)
        TEL->>TBS: revokeAllUserTokens(email)
    end
    end
```
