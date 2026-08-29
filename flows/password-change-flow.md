# Fluxos de Troca de Senha Autenticada

Alteração de senha para usuários conectados, com validação de senha antiga, registro de auditoria e revogação de tokens no Redis.

## Diagrama de Sequência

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

    C->>AC: PATCH /v1/accounts/password (senhaAtual, novaSenha)
    AC->>CPS: changePassword(userEmail, request)
    CPS->>FA: findByEmail(userEmail)
    FA-->>CPS: AccountEntity
    
    CPS->>CPS: Valida senhaAtual contra hash BCrypt
    alt Senha Incorreta
        CPS-->>AC: InvalidCurrentPasswordException (400 Bad Request)
        AC-->>C: 400 Bad Request
    else Senha Correta
        CPS->>UA: updatePassword(account, novaSenhaCodificada)
        UA-->>CPS: Salvo no PostgreSQL
        
        CPS->>SAR: Registra SecurityAuditEvent (PASSWORD_CHANGED)
        CPS->>EP: publishEvent(PasswordChangedEvent(userEmail))
        CPS-->>AC: void
        AC-->>C: 204 No Content

        Note over TEL, TBS: Invalida sessões ativas após o COMMIT
        EP->>TEL: handlePasswordChanged(event)
        TEL->>TBS: revokeAllUserTokens(userEmail)
    end
```
