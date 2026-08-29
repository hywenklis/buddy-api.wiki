# Fluxos de Autenticação e Sessão

Sequência operacional de login, emissão de cookies protegidos, renovação de tokens e invalidação de sessão.

## 1. Fluxo de Login

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP / Browser
    participant AC as AuthController
    participant RLA as RateLimitAspect (Bucket4j)
    participant AS as AuthService
    participant SM as Spring AuthManager
    participant JWT as JwtUtil
    participant CM as CookieManager
    participant Resp as HttpServletResponse

    C->>AC: POST /v1/auth/login (email, senha)
    AC->>RLA: Valida limite de requisições por IP
    RLA->>AC: OK
    AC->>AS: authenticate(authDto)
    AS->>SM: authenticate(credentials)
    SM-->>AS: UserDetails (roles, SCOPE_VERIFIED)

    AS->>JWT: generateAccessToken(15 min)
    JWT-->>AS: accessToken
    AS->>JWT: generateRefreshToken(7 dias)
    JWT-->>AS: refreshToken

    AS-->>AC: AuthDto (tokens, profiles, accountId)
    AC->>CM: addAuthCookies(response, tokens)
    CM->>Resp: Set-Cookie: access_token (HttpOnly, Secure, SameSite=Lax)
    CM->>Resp: Set-Cookie: refresh_token (HttpOnly, Secure, SameSite=Lax)
    AC-->>C: 200 OK (body + cookies)
```

## 2. Fluxo de Logout e Revogação

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP
    participant AC as AuthController
    participant TBS as TokenBlocklistService
    participant Redis as Redis 7
    participant CCI as ClearCookiesInterceptor
    participant Resp as HttpServletResponse

    C->>AC: POST /v1/auth/logout
    AC->>TBS: blockToken(token, tempoRestante)
    TBS->>Redis: SETEX blocklist:token <ttl> "revoked"
    AC->>CCI: clearCookies(response)
    CCI->>Resp: Set-Cookie com Max-Age=0
    AC-->>C: 204 No Content
```
