O fluxo de **Troca de Senha Autenticada** do **Buddy API** permite que usuários já autenticados no sistema alterem suas credenciais com segurança. O endpoint seguro `PATCH /v1/accounts/password` exige o fornecimento da senha atual para confirmação de identidade antes de persistir a nova senha.

---

## 🛡️ Princípios de Segurança

- **Confirmação Obrigatória da Senha Atual:** Validação criptográfica com BCrypt da senha vigente antes de aplicar qualquer alteração.
- **Revogação Global de Sessões (Zero-Trust):** Imediatamente após a alteração no banco, todas as sessões ativas do usuário são invalidadas no Redis, forçando novo login em todos os dispositivos.
- **Sincronização Transacional Pós-Commit:** A revogação no Redis é executada via `@TransactionalEventListener(phase = AFTER_COMMIT)`, evitando invalidação de cache caso a transação no PostgreSQL seja revertida.
- **Isolamento Estrito de Domínio:** O controlador e os serviços de troca de senha operam exclusivamente através das portas de domínio `FindAccount` e `UpdateAccount`, sem acoplamento direto a repositórios JPA.
- **Trilha de Auditoria:** Registro de evento de segurança em tabela dedicada (`SecurityAuditEventEntity`).

---

## 🔄 Fluxo Sequencial

```mermaid
sequenceDiagram
    autonumber
    participant C as 💻 Cliente Web (Logado)
    participant AC as ChangePasswordController
    participant CPS as ChangePasswordService
    participant FA as FindAccount (Service)
    participant UA as UpdateAccount (Service)
    participant SAR as SecurityAuditEventRepository
    participant EP as ApplicationEventPublisher
    participant TEL as TransactionalEventListener (AFTER_COMMIT)
    participant TBS as TokenBlocklistService
    participant ES as EmailSender (@Async)

    C->>AC: PATCH /v1/accounts/password { currentPassword, newPassword } + JWT
    AC->>CPS: changePassword(userEmail, request)
    CPS->>FA: findByEmail(userEmail)
    FA-->>CPS: AccountEntity
    
    CPS->>CPS: Valida currentPassword com PasswordEncoder
    alt Senha Atual Incorreta
        CPS-->>AC: InvalidCurrentPasswordException (HTTP 400)
        AC-->>C: 400 Bad Request
    else Senha Correta
        CPS->>UA: updatePassword(account, newEncodedPassword)
        UA-->>CPS: AccountEntity atualizado no PostgreSQL
        
        CPS->>SAR: save(SecurityAuditEvent(PASSWORD_CHANGED, accountId))
        CPS->>EP: publishEvent(PasswordChangedEvent(userEmail))
        CPS-)ES: sendPasswordChangedNotificationAsync(userEmail)
        
        CPS-->>AC: void
        AC-->>C: 204 No Content

        Note over TEL, TBS: Execução Pós-Commit no PostgreSQL
        EP->>TEL: handlePasswordChangedEvent(event)
        TEL->>TBS: revokeAllUserTokens(userEmail)
    end
```

---

## 🧩 Componentes do Domínio

### 1. `ChangePasswordController`
Ponto de entrada protegido pelo Spring Security (`@AuthenticationPrincipal`). Extrai o e-mail do usuário autenticado a partir do token JWT e delega a requisição validada ao serviço.

### 2. `ChangePasswordServiceImpl`
Orquestra a regra de negócio de verificação da senha antiga, hash da nova senha com BCrypt, emissão de eventos transacionais e registro de auditoria.

### 3. `SecurityAuditEventEntity`
Entidade de auditoria responsável por rastrear a data, tipo de evento de segurança (`PASSWORD_CHANGED`), IP de origem e identificador da conta para conformidade e segurança.
