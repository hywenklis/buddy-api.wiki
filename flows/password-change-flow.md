# 🔄 Fluxo — Troca de Senha Autenticada

Este documento detalha o fluxo de alteração de senha autenticada com confirmação de senha anterior, auditoria e revogação global de tokens no Redis.

---

## 🗺️ Diagrama de Sequência — Alteração e Auditoria

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP (Logado)
    participant AC as ChangePasswordController
    participant CPS as ChangePasswordService
    participant FA as FindAccount (Service)
    participant UA as UpdateAccount (Service)
    participant SAR as SecurityAuditEventRepository
    participant EP as ApplicationEventPublisher
    participant TEL as TransactionalEventListener (AFTER_COMMIT)
    participant TBS as TokenBlocklistService

    C->>AC: PATCH /v1/accounts/password { currentPassword, newPassword }
    AC->>CPS: changePassword(userEmail, request)
    CPS->>FA: findByEmail(userEmail)
    FA-->>CPS: AccountEntity
    
    CPS->>CPS: Valida currentPassword com PasswordEncoder
    alt Senha Atual Incorreta
        CPS-->>AC: InvalidCurrentPasswordException (HTTP 400)
        AC-->>C: 400 Bad Request
    else Senha Correta
        CPS->>UA: updatePassword(account, newEncodedPassword)
        UA-->>CPS: Atualizado no PostgreSQL
        
        CPS->>SAR: save(SecurityAuditEvent(PASSWORD_CHANGED, accountId))
        CPS->>EP: publishEvent(PasswordChangedEvent(userEmail))
        CPS-->>AC: void
        AC-->>C: 204 No Content

        Note over TEL, TBS: Disparo Pós-Commit no PostgreSQL
        EP->>TEL: handlePasswordChanged(event)
        TEL->>TBS: revokeAllUserTokens(userEmail)
    end
```
