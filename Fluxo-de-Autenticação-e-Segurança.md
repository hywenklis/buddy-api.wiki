O sistema de autenticação e segurança do **Buddy API** é baseado em **Spring Security 6+**, **JWT (JSON Web Tokens)** stateless, **Cookies HttpOnly**, controle de taxa distribuído (**Bucket4j + Redis**) e **CORS Nativo**.

O design foi estruturado para fornecer máxima proteção contra ataques comuns da web (como XSS, CSRF, IDOR e Força Bruta), permitindo consumo transparente tanto por navegadores (Frontend Web Next.js) quanto por aplicativos mobile e ferramentas externas.

---

## 🛡️ Pilares de Segurança

1. **Tokens Stateless com Proteção XSS:**
   - **Access Token:** JWT de curta duração (ex.: 15 minutos) contendo claims essenciais (`sub` [accountId], `roles` [ROLE_USER, ROLE_SHELTER, ROLE_ADMIN], `scopes` [SCOPE_VERIFIED]).
   - **Refresh Token:** JWT de longa duração (ex.: 7 dias) assinado criptograficamente.
   - **Cookies HttpOnly & Secure:** O `CookieManager` injeta automaticamente os tokens em cookies com flags `HttpOnly`, `Secure` e `SameSite=Lax`. Isso impede que scripts maliciosos injetados no cliente (XSS) tenham acesso aos tokens.
2. **CORS Nativo Type-Safe:**
   - O controle de origens permitidas é gerenciado nativamente pelo Spring através da propriedade `buddy.security.cors.allowed-origins` mapeada no record `@ConfigurationProperties` `BuddySecurityProperties`.
   - Não há dependência de cabeçalhos manuais ou UUIDs secretos expostos no frontend (`X-Origin-Code`).
3. **Rate Limiting Distribuído (Bucket4j + Redis):**
   - Endpoints sensíveis são protegidos pela anotação `@RateLimited(useIp = true)` interceptada via AOP. Se o limite de requisições por IP for ultrapassado, a requisição é barrada imediatamente retornando `HTTP 429 Too Many Requests`.
4. **Controle de Acesso Baseado em Papéis e Escopo (RBAC):**
   - `@PreAuthorize` granular para verificar tanto papéis de negócio (`hasRole('SHELTER')`, `hasRole('ADMIN')`) quanto confirmação de conta (`hasAuthority('SCOPE_VERIFIED')`).
5. **Revogação Resiliente de Sessões:**
   - `TokenBlocklistService` gerencia a invalidação de tokens no Redis. Para tolerar oscilações de rede no Redis, o serviço conta com `@Retry(name = "tokenBlocklist")` do **Resilience4j** e logs estruturados de fallback.
6. **Sincronização Pós-Commit:**
   - Eventos de redefinição ou alteração de senha utilizam `@TransactionalEventListener(phase = AFTER_COMMIT)`, garantindo que a revogação de tokens no Redis só ocorra após a transação no PostgreSQL ser persistida com sucesso.

---

## 🔄 Fluxo de Autenticação (Login)

O diagrama abaixo detalha o ciclo completo de login, validação de credenciais, geração de tokens e fixação de cookies:

```mermaid
sequenceDiagram
    autonumber
    participant C as 💻 Cliente Web (Browser / Axios)
    participant AC as AuthController
    participant RLA as RateLimitAspect (Bucket4j + Redis)
    participant AS as AuthService
    participant SM as Spring AuthenticationManager
    participant CUD as CustomUserDetailsService
    participant JWT as JwtUtil
    participant CM as CookieManager
    participant Resp as HttpServletResponse

    C->>AC: POST /v1/auth/login { email, password }
    AC->>RLA: Intercepta @RateLimited (valida IP)
    alt Rate Limit Excedido
        RLA-->>C: 429 Too Many Requests
    else Rate Limit OK
        RLA->>AC: Prossegue execução
    end

    AC->>AS: authenticate(authDto)
    AS->>SM: authenticate(UsernamePasswordAuthenticationToken)
    SM->>CUD: loadUserByUsername(email)
    CUD-->>SM: UserDetails (roles, SCOPE_VERIFIED)
    SM-->>AS: Authentication válida

    AS->>JWT: generateAccessToken(userDetails)
    JWT-->>AS: accessToken (15 min)
    AS->>JWT: generateRefreshToken(userDetails)
    JWT-->>AS: refreshToken (7 dias)

    AS-->>AC: AuthDto (tokens, perfis, accountId)
    
    AC->>CM: addAuthCookies(response, tokens)
    CM->>Resp: Set-Cookie: access_token=...; HttpOnly; Secure; SameSite=Lax
    CM->>Resp: Set-Cookie: refresh_token=...; HttpOnly; Secure; SameSite=Lax

    AC-->>C: 200 OK { accessToken, refreshToken, profiles, accountId }
```

---

## 🚪 Fluxo de Logout e Invalidação de Sessão

O endpoint `POST /v1/auth/logout` limpa os cookies do cliente e adiciona o token atual à lista de revogação no Redis:

```mermaid
sequenceDiagram
    autonumber
    participant C as 💻 Cliente Web
    participant AC as AuthController
    participant TBS as TokenBlocklistService (Resilience4j)
    participant Redis as ⚡ Redis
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

---

## 🛡️ Matriz de Permissões e Proteção de Rotas

As permissões do sistema são configuradas no `SecurityConfig` e refinadas via `@PreAuthorize` nos controladores:

| Rota / Endpoint | Método | Autenticação | Papéis / Escopos Necessários | Descrição |
|---|---|---|---|---|
| `/v1/auth/login` | `POST` | Pública | Nenhuma (Rate Limited por IP) | Autenticação e geração de tokens |
| `/v1/auth/refresh` | `POST` | Pública | Refresh Token válido | Renovação de Access Token |
| `/v1/auth/logout` | `POST` | Autenticada | Qualquer usuário autenticado | Limpeza de cookies e revogação |
| `/v1/accounts/register` | `POST` | Pública | Nenhuma | Cadastro de nova conta |
| `/v1/accounts/verifications/request` | `POST` | Autenticada | Usuário ativo | Solicitação de e-mail de ativação |
| `/v1/accounts/verifications/confirm` | `POST` | Pública | Token UUID válido | Confirmação de conta (`SCOPE_VERIFIED`) |
| `/v1/accounts/password/forgot` | `POST` | Pública | Nenhuma (Rate Limited) | Solicitação de recuperação |
| `/v1/accounts/password/reset` | `POST` | Pública | Token UUID válido (Rate Limited) | Redefinição de senha |
| `/v1/accounts/password` | `PATCH` | Autenticada | Usuário logado | Troca de senha autenticada |
| `/v1/terms/active` | `GET` | Pública | Nenhuma | Consulta da versão ativa dos Termos |
| `/v1/shelters/register` | `POST` | Autenticada | `SCOPE_VERIFIED` | Criação de perfil de abrigo |
| `/v1/pets/register` | `POST` | Autenticada | `ROLE_SHELTER` + `SCOPE_VERIFIED` | Cadastro de animal (Legado V1) |
| `/v2/pets` | `GET` | Pública | Nenhuma | Catálogo público paginado (`PageResponse`) |
| `/v2/pets/{id}` | `GET` | Pública | Nenhuma | Detalhes públicos e galeria do pet |
| `/v2/pets` | `POST` | Autenticada | `ROLE_SHELTER` + `SCOPE_VERIFIED` | Cadastro de pet V2 (Guardião do Token) |
| `/v2/pets/{id}` | `PUT` | Autenticada | Guardião Dono ou `ROLE_ADMIN` | Edição com proteção IDOR |

---

## ⚙️ Configuração no `application.yml`

```yaml
buddy:
  security:
    cors:
      allowed-origins:
        - "http://localhost:3000"
        - "https://buddy.app"
    jwt:
      secret: "${JWT_SECRET}"
      access-token-expiration: 900000 # 15 minutos (em ms)
      refresh-token-expiration: 604800000 # 7 dias (em ms)
  rate-limit:
    capacity: 10
    refill-tokens: 10
    refill-duration-seconds: 60

resilience4j:
  retry:
    instances:
      tokenBlocklist:
        max-attempts: 3
        wait-duration: 500ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
```

---

## 🧩 Componentes Principais

### 1. `JwtAuthenticationFilter`
Intercepta requisições HTTP e extrai o token JWT prioritariamente do cookie `access_token` e alternativamente do cabeçalho `Authorization: Bearer <token>`. Valida a assinatura, expiração e consulta o `TokenBlocklistService` para garantir que o token não foi revogado antes de alimentar o `SecurityContextHolder`.

### 2. `CookieManager`
Utilitário responsável por fixar e invalidar cookies de sessão HTTP de forma padronizada, garantindo atributos `HttpOnly`, `Secure` e `SameSite=Lax`.

### 3. `RateLimitAspect`
Componente AOP que intercepta métodos anotados com `@RateLimited`. Extrai a chave de limite (IP remoto via `HttpRequestExtractor` ou E-mail via SpEL) e consulta os baldes de fichas no Redis gerenciados pelo **Bucket4j**.

### 4. `TokenBlocklistService`
Encapsula o armazenamento de tokens revogados no Redis com TTL correspondente ao tempo restante do token JWT. Protegido com `@Retry` do Resilience4j para evitar falhas em oscilações transitórias de rede.