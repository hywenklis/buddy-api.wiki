O fluxo de **Verificação de E-mail** do **Buddy API** é um processo seguro e assíncrono que valida a titularidade do endereço eletrônico fornecido no cadastro da conta. A confirmação de e-mail concede à conta a autoridade **`SCOPE_VERIFIED`**, requisito mandatório para ações privilegiadas (como cadastro de abrigos e registro de animais para adoção).

---

## 🛡️ Princípios do Fluxo

- **Validação Canônica de Status:** O serviço valida o status completo da conta através do serviço canônico `FindAccount` (existência, não-deleção e não-bloqueio).
- **Assincronia Resiliente:** O disparo de e-mails é processado em segundo plano via `@Async` e Anti-Corruption Layer (ACL), retornando imediatamente `HTTP 202 Accepted` para o solicitante.
- **Proteção contra Abuso (Rate Limiting):** Controle de limite de requisições de reenvio por e-mail e IP via Redis.
- **Tokens Temporários e Efêmeros:** Tokens UUID com TTL de 15 minutos persistidos no Redis e excluídos no momento da confirmação.

---

## 🔄 Fluxo Sequencial

```mermaid
sequenceDiagram
    autonumber
    participant C as 💻 Cliente Web (Logado)
    participant EVC as EmailVerificationController
    participant EVS as EmailVerificationService
    participant FA as FindAccount (Service Canônico)
    participant TM as TokenManager (Redis)
    participant ES as EmailSender (@Async)
    participant MS as ManagerService (ACL)
    participant MC as ManagerClient (Feign)

    C->>EVC: POST /v1/accounts/verifications/request
    EVC->>EVS: requestEmailVerification(authenticatedAccountId)
    EVS->>FA: findActiveById(accountId)
    FA-->>EVS: AccountEntity (válida e não-verificada)

    EVS->>TM: generateAndStoreToken(account.getEmail())
    TM-->>EVS: UUID (Token de Verificação)

    EVS-)ES: dispatchVerificationEmail(account.getEmail(), token)
    EVS-->>EVC: void
    EVC-->>C: 202 Accepted

    activate ES
    ES->>MS: sendVerificationEmail(email, token)
    MS->>MC: POST /gateway (Disparo de E-mail)
    deactivate ES

    %% Confirmação
    rect rgb(245, 255, 240)
    Note over C, FA: Confirmação do E-mail pelo Link
    C->>EVC: POST /v1/accounts/verifications/confirm { token }
    EVC->>EVS: confirmEmail(token)
    EVS->>TM: validateAndGetEmail(token)
    TM-->>EVS: email
    EVS->>FA: findByEmail(email)
    FA-->>EVS: AccountEntity
    EVS->>EVS: account.setVerified(true)
    EVS->>TM: deleteToken(token)
    EVS-->>EVC: void
    EVC-->>C: 200 OK { message: "Account successfully verified" }
    end
```

---

## 🧩 Autoridade `SCOPE_VERIFIED` e RBAC

Após a confirmação:
1. O atributo `is_verified` da tabela `account` é alterado para `true`.
2. Nas próximas autenticações (`/v1/auth/login`) ou renovações de token (`/v1/auth/refresh`), o `JwtUtil` adiciona a authority **`SCOPE_VERIFIED`** às claims do JWT.
3. Endpoints protegidos com `@PreAuthorize("hasAuthority('SCOPE_VERIFIED')")` (como `POST /v1/shelters/register` e `POST /v2/pets`) passam a autorizar as requisições do usuário.