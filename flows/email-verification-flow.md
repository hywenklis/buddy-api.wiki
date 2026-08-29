# 🔄 Fluxo — Verificação de E-mail

Este documento descreve o fluxo de validação canônica de conta, emissão de tokens efêmeros no Redis e concessão da autoridade `SCOPE_VERIFIED`.

---

## 🗺️ Diagrama de Sequência — Solicitação e Confirmação

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP (Logado)
    participant EVC as EmailVerificationController
    participant EVS as EmailVerificationService
    participant FA as FindAccount (Canônico)
    participant TM as TokenManager (Redis)
    participant ES as EmailSender (@Async)
    participant MS as ManagerService (ACL)

    %% Solicitação
    C->>EVC: POST /v1/accounts/verifications/request
    EVC->>EVS: requestEmailVerification(authenticatedAccountId)
    EVS->>FA: findActiveById(accountId)
    FA-->>EVS: AccountEntity (válida e não-verificada)
    EVS->>TM: generateAndStoreToken(account.getEmail()) (TTL: 15 min)
    TM-->>EVS: UUID Token
    EVS-)ES: dispatchVerificationEmail(account.getEmail(), token)
    EVS-->>EVC: void
    EVC-->>C: 202 Accepted

    activate ES
    ES->>MS: sendVerificationEmail(email, token)
    MS->>MS: Dispara chamada Feign à Manager API
    deactivate ES

    %% Confirmação
    rect rgb(245, 255, 240)
    Note over C, FA: Confirmação do E-mail
    C->>EVC: POST /v1/accounts/verifications/confirm { token }
    EVC->>EVS: confirmEmail(token)
    EVS->>TM: validateAndGetEmail(token)
    TM-->>EVS: email
    EVS->>FA: findByEmail(email)
    FA-->>EVS: AccountEntity
    EVS->>EVS: account.setVerified(true)
    EVS->>TM: deleteToken(token) (Single-use)
    EVS-->>EVC: void
    EVC-->>C: 200 OK { message: "Account successfully verified" }
    end
```
