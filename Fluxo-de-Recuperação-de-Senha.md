O fluxo de **Recuperação de Senha** do **Buddy API** permite que usuários redefinam senhas esquecidas de forma segura. O processo é dividido em duas etapas: solicitação (envio de e-mail com token de uso único) e redefinição (cadastro da nova senha).

O design prioriza **segurança contra enumeração de contas**, **controle distribuído de taxa (Rate Limiting com Bucket4j)**, **tokens efêmeros de uso único no Redis** e **sincronização transacional pós-commit**.

---

## 🛡️ Princípios do Sistema

- **Anti-Enumeração de Contas:** A solicitação retorna `HTTP 202 Accepted` de forma silenciosa, independente do e-mail existir ou não na base de dados, prevenindo ataques de enumeração de contas.
- **Proteção contra Abuso (Rate Limiting Distribuído):** Controle de taxa por IP via anotação `@RateLimited(useIp = true)` e Bucket4j + Redis, retornando `HTTP 429 Too Many Requests` em caso de excesso de tentativas.
- **Tokens Efêmeros e Single-Use:** O token de recuperação é um UUID armazenado no Redis com Time-To-Live (TTL) de 15 minutos e é **imediatamente destruído** após o primeiro uso para mitigar ataques de repetição (Replay Attacks).
- **Consistência ACID Pós-Commit:** A revogação global dos tokens de sessão antigos do usuário é disparada através do evento `PasswordResetEvent` com `@TransactionalEventListener(phase = AFTER_COMMIT)`, garantindo que o Redis só seja alterado após o commit da nova senha no PostgreSQL.

---

## 🔄 Fluxo Completo de Recuperação

O diagrama de sequência abaixo detalha as duas fases do processo:

```mermaid
sequenceDiagram
    autonumber
    participant C as 💻 Cliente Web / App
    participant FPC as ForgotPasswordController
    participant RLA as RateLimitAspect (Bucket4j + Redis)
    participant FPS as ForgotPasswordService
    participant FA as FindAccount (Service)
    participant TM as ForgotPasswordTokenManager (Redis)
    participant ES as EmailSender (@Async / Feign)
    
    participant RPC as ResetPasswordController
    participant RPS as ResetPasswordService
    participant UA as UpdateAccount (Service)
    participant EP as ApplicationEventPublisher
    participant TEL as TransactionalEventListener (AFTER_COMMIT)
    participant TBS as TokenBlocklistService

    %% Fase 1: Solicitação
    rect rgb(240, 248, 255)
    Note over C, ES: Fase 1: Solicitação de Recuperação (Esqueci a Senha)
    C->>FPC: POST /v1/accounts/password/forgot { email }
    FPC->>RLA: Valida @RateLimited por IP
    RLA->>FPC: OK
    FPC->>FPS: requestPasswordRecovery(email)
    FPS->>FA: findByEmail(email)
    
    alt Conta existe e está ativa
        FPS->>TM: generateAndStoreToken(email)
        TM-->>FPS: UUID (token efêmero)
        FPS-)ES: sendPasswordRecoveryEmailAsync(email, token)
    end
    
    FPS-->>FPC: void
    FPC-->>C: 202 Accepted (Resposta padronizada constante)
    end

    %% Fase 2: Redefinição
    rect rgb(245, 255, 240)
    Note over C, TBS: Fase 2: Redefinição com Novo Hash e Revogação
    C->>RPC: POST /v1/accounts/password/reset { token, newPassword }
    RPC->>RLA: Valida @RateLimited por IP
    RLA->>RPC: OK
    RPC->>RPS: resetPassword(token, newPassword)
    RPS->>TM: validateAndGetEmail(token)
    
    alt Token Inválido ou Expirado
        TM-->>RPS: NotFoundException
        RPS-->>RPC: Erro 404
        RPC-->>C: 404 Not Found
    else Token Válido
        TM-->>RPS: email
        RPS->>FA: findByEmail(email)
        FA-->>RPS: AccountEntity
        RPS->>UA: updatePassword(account, encodedPassword)
        UA-->>RPS: Salvo no PostgreSQL (Transação Ativa)
        RPS->>TM: deleteToken(token) (Single-use)
        RPS->>EP: publishEvent(PasswordResetEvent(email))
        
        RPS-->>RPC: void
        RPC-->>C: 200 OK { message: "Password updated successfully" }

        Note over TEL, TBS: Disparo Pós-Commit no PostgreSQL
        EP->>TEL: handlePasswordResetEvent(event)
        TEL->>TBS: revokeAllUserTokens(email)
    end
    end
```

---

## 🧩 Componentes Chave

### 1. `ForgotPasswordTokenManager`
Gerencia os tokens no Redis utilizando a chave `forgot-password-token:<UUID>` com valor igual ao e-mail do solicitante e TTL de 15 minutos. Remove a chave imediatamente após o consumo com `deleteToken`.

### 2. `PasswordResetEvent` e Listener Pós-Commit
Garante o desacoplamento entre a persistência relacional da nova senha e a invalidação de cache/sessões no cluster Redis, protegendo a integridade transacional da aplicação contra inconsistências de Dual-Write.

### 3. Validação Forte de Senha (`PasswordPolicy`)
O payload de redefinição é validado pelo Bean Validation com a regex `PasswordPolicy.STRONG_PASSWORD_REGEX`, exigindo mínimo de 8 caracteres, letras maiúsculas, minúsculas, números e caracteres especiais.
