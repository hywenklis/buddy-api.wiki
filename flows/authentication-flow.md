# 🔄 Fluxo — Autenticação e Sessão

Este documento detalha a sequência completa do ciclo de vida de autenticação, rotação de tokens, fixação de cookies e logout na **Buddy API**.

---

## 🗺️ Diagrama de Sequência — Login e Rotação de Tokens

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP / Browser
    participant AC as AuthController
    participant RLA as RateLimitAspect (Bucket4j)
    participant AS as AuthService
    participant SM as Spring AuthenticationManager
    participant JWT as JwtUtil
    participant CM as CookieManager
    participant Resp as HttpServletResponse

    C->>AC: POST /v1/auth/login { email, password }
    AC->>RLA: Valida @RateLimited (IP)
    RLA->>AC: OK
    AC->>AS: authenticate(authDto)
    AS->>SM: authenticate(credentials)
    SM-->>AS: UserDetails (roles, SCOPE_VERIFIED)

    AS->>JWT: generateAccessToken(userDetails) (15 min)
    JWT-->>AS: accessToken
    AS->>JWT: generateRefreshToken(userDetails) (7 dias)
    JWT-->>AS: refreshToken

    AS-->>AC: AuthDto (tokens, profiles, accountId)
    AC->>CM: addAuthCookies(response, tokens)
    CM->>Resp: Set-Cookie: access_token=...; HttpOnly; Secure; SameSite=Lax
    CM->>Resp: Set-Cookie: refresh_token=...; HttpOnly; Secure; SameSite=Lax
    AC-->>C: 200 OK { accessToken, refreshToken, profiles, accountId }
```

---

## 🗺️ Diagrama de Sequência — Logout e Revogação no Redis

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP
    participant AC as AuthController
    participant TBS as TokenBlocklistService (Resilience4j)
    participant Redis as Redis 7
    participant CCI as ClearCookiesInterceptor
    participant Resp as HttpServletResponse

    C->>AC: POST /v1/auth/logout (Cookie: access_token=...)
    AC->>TBS: blockToken(token, expiration)
    TBS->>Redis: SETEX blocklist:token <ttl> "revoked"
    AC->>CCI: clearCookies(response)
    CCI->>Resp: Set-Cookie: access_token=; Max-Age=0; Path=/
    CCI->>Resp: Set-Cookie: refresh_token=; Max-Age=0; Path=/
    AC-->>C: 204 No Content
```
