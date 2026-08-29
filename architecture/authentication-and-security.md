# 🛡️ Arquitetura de Autenticação e Segurança

A segurança da **Buddy API** é estruturada no **Spring Security 6+**, utilizando autenticação stateless baseada em **JWT (JSON Web Tokens)**, entrega de credenciais via **Cookies HttpOnly**, **CORS Nativo do Spring** e **Controle de Acesso Baseado em Papéis e Escopos (RBAC)**.

---

## 🔒 Princípios de Segurança

### 1. Dual Token com Cookies HttpOnly Universais
- **Access Token:** JWT de 15 minutos com claims de identificação (`sub` = `accountId`), papéis (`roles` = `ROLE_USER`, `ROLE_SHELTER`, `ROLE_ADMIN`) e autoridades de escopo (`scopes` = `SCOPE_VERIFIED`).
- **Refresh Token:** JWT de 7 dias assinado criptograficamente.
- **Cookies Seguros:** O `CookieManager` entrega os tokens com flags `HttpOnly`, `Secure` e `SameSite=Lax`, blindando a aplicação contra ataques XSS.
- **Clientes Não-Browser:** Clientes que não operam com cookies podem utilizar o token do corpo JSON via cabeçalho `Authorization: Bearer <token>`.

### 2. CORS Nativo Type-Safe
- As origens autorizadas são controladas nativamente pelo Spring via `@ConfigurationProperties(prefix = "buddy.security")` no record `BuddySecurityProperties`.
- Eliminação definitiva de UUIDs de origem manuais (`auth.allowed-origins`, `ClientTypeDetector`).

### 3. Rate Limiting Distribuído (Bucket4j + Redis)
- Interceptação via AOP da anotação `@RateLimited(useIp = true)` em endpoints públicos e de mutação.
- Bloqueia ataques de força bruta, DoS e tentativas de adivinhação de senhas com retorno `HTTP 429 Too Many Requests`.

### 4. Matriz de Autorização RBAC & Escopos

| Recurso / Rota | Método | Permissão Mínima Exigida |
|---|---|---|
| `/v1/auth/login`, `/v1/auth/refresh` | `POST` | Pública (Rate Limited por IP) |
| `/v1/auth/logout` | `POST` | Autenticada (qualquer usuário) |
| `/v1/accounts/verifications/request` | `POST` | Autenticada |
| `/v1/accounts/password` | `PATCH` | Autenticada |
| `/v1/profiles` | `POST` | `@PreAuthorize("hasAuthority('SCOPE_VERIFIED')")` |
| `/v1/shelters` | `POST` | `@PreAuthorize("hasAuthority('SCOPE_VERIFIED')")` |
| `/v2/pets` | `GET` | Pública |
| `/v2/pets/{id}` | `GET` | Pública |
| `/v2/pets` | `POST` | `@PreAuthorize("hasRole('SHELTER') and hasAuthority('SCOPE_VERIFIED')")` |
| `/v2/pets/{id}` | `PUT` | Guardião Dono ou `@PreAuthorize("hasRole('ADMIN')")` |
| `/v1/terms` | `POST`, `PATCH` | `@PreAuthorize("hasRole('ADMIN')")` |
