# Fluxos de Verificação de E-mail

Validação canônica de conta, emissão de tokens efêmeros no Redis e concessão da autoridade `SCOPE_VERIFIED`.

## Diagrama de Sequência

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
    EVC->>EVS: requestEmailVerification(accountId)
    EVS->>FA: findActiveById(accountId)
    FA-->>EVS: Valida existência, não-bloqueio e não-deleção
    EVS->>TM: generateAndStoreToken(email) (TTL: 15 min)
    TM-->>EVS: UUID Token
    EVS-)ES: dispatchVerificationEmail(email, token)
    EVS-->>EVC: void
    EVC-->>C: 202 Accepted

    activate ES
    ES->>MS: sendVerificationEmail(email, token)
    MS->>MS: Comunicação com a Manager API via Feign
    deactivate ES

    %% Confirmação
    rect rgb(245, 255, 240)
    Note over C, FA: Confirmação do E-mail
    C->>EVC: POST /v1/accounts/verifications/confirm (token)
    EVC->>EVS: confirmEmail(token)
    EVS->>TM: validateAndGetEmail(token)
    TM-->>EVS: email
    EVS->>FA: findByEmail(email)
    FA-->>EVS: AccountEntity
    EVS->>EVS: account.setVerified(true)
    EVS->>TM: deleteToken(token) (Destruição imediata)
    EVS-->>EVC: void
    EVC-->>C: 200 OK (Conta ativada)
    end
```
