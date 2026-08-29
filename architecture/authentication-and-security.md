# Autenticação e Segurança

O sistema de segurança do Buddy API roda sobre Spring Security 6 com autenticação stateless por JWT, suporte a cookies HttpOnly, rate limiting distribuído no Redis e controle de acesso baseado em papéis e escopos (RBAC).

## Estratégia de Tokens e Cookies

A aplicação opera com dois tokens em cada autenticação:

1. **Access Token (15 minutos):** JWT de vida curta contendo subject (`accountId`), papéis (`roles`) e autoridades de escopo (`scopes`). Usado para autorizar requisições aos endpoints protegidos.
2. **Refresh Token (7 dias):** JWT de vida longa utilizado para gerar novos pares de tokens sem exigir reautenticação manual por senha.

### Entrega de Tokens
- **Cookies HttpOnly:** O componente `CookieManager` anexa os cookies `access_token` e `refresh_token` nas respostas de login e refresh com flags `HttpOnly`, `Secure` e `SameSite=Lax`. Isso impede que código JavaScript em navegadores leia os tokens.
- **Header Authorization:** A resposta JSON também retorna os tokens no body (`accessToken`, `refreshToken`), permitindo que clientes não baseados em navegador enviem o token via cabeçalho `Authorization: Bearer <token>`.
- O filtro `JwtAuthenticationFilter` lê primeiro o cookie `access_token`. Se não encontrar, busca o token no header `Authorization`.

## CORS Nativo do Spring

O controle de origens permitidas é configurado diretamente no Spring Security via properties tipadas:

```yaml
buddy:
  security:
    cors:
      allowed-origins:
        - "http://localhost:3000"
        - "https://buddy.app"
```

A classe `BuddySecurityProperties` (record com `@ConfigurationProperties`) faz o bind dessas propriedades e alimenta o `CorsConfigurationSource`. O mecanismo anterior baseado em cabeçalhos manuais (`X-Origin-Code` ou `auth.allowed-origins`) foi totalmente eliminado.

## Rate Limiting com Bucket4j e Redis

Endpoints sensíveis (login, refresh, esqueci a senha, redefinição de senha e cadastro de entidades) utilizam a anotação `@RateLimited(useIp = true)`.

- O interceptor AOP (`RateLimitAspect`) extrai o IP remoto do cliente através do `HttpRequestExtractor` (que trata headers `X-Forwarded-For` de proxies reversos).
- O controle de fichas é executado de forma atômica no Redis pelo Bucket4j.
- Se o número de requisições por minuto for ultrapassado, a requisição é rejeitada imediatamente com código `HTTP 429 Too Many Requests`.

## Matriz de Papéis e Permissões

A autorização nos controladores utiliza anotações `@PreAuthorize`:

| Endpoint | Método | Requisito de Acesso | Justificativa |
|---|---|---|---|
| `/v1/auth/login` | `POST` | Público (Rate Limited) | Autenticação inicial. |
| `/v1/auth/refresh` | `POST` | Público (Refresh Token) | Renovação de sessão. |
| `/v1/auth/logout` | `POST` | Autenticado | Revogação de tokens no Redis e limpeza de cookies. |
| `/v1/accounts` | `POST` | Público | Cadastro de novos usuários. |
| `/v1/accounts/verifications/request` | `POST` | Autenticado | Solicitação de e-mail de ativação de conta. |
| `/v1/accounts/verifications/confirm` | `POST` | Público | Ativação da conta via token UUID. |
| `/v1/accounts/password` | `PATCH` | Autenticado | Troca de senha exigindo validação da senha atual. |
| `/v1/profiles` | `POST` | `SCOPE_VERIFIED` | Criação de perfil exige e-mail confirmado. |
| `/v1/shelters` | `POST` | `SCOPE_VERIFIED` | Registro de abrigo exige e-mail confirmado. |
| `/v2/pets` | `GET` | Público | Listagem pública para adotantes. |
| `/v2/pets/{id}` | `GET` | Público | Detalhes públicos e fotos do animal. |
| `/v2/pets` | `POST` | `ROLE_SHELTER` + `SCOPE_VERIFIED` | Apenas abrigos verificados cadastram pets. |
| `/v2/pets/{id}` | `PUT` | Guardião Dono ou `ROLE_ADMIN` | Prevenção de IDOR: só o dono ou admin edita o pet. |
| `/v1/terms` | `POST`, `PATCH` | `ROLE_ADMIN` | Gestão de versões de Termos de Uso. |

## Revogação de Sessão e Token Blocklist

Quando um usuário faz logout ou altera sua senha, os tokens vigentes precisam ser invalidados imediatamente, mesmo sendo stateless:
- O `TokenBlocklistService` grava o token no Redis com TTL igual ao tempo restante de validade do JWT.
- A cada requisição, o `JwtAuthenticationFilter` consulta o Redis para garantir que o token apresentado não está na blocklist.
- Para tolerar oscilações de rede no Redis, o `TokenBlocklistService` conta com `@Retry(name = "tokenBlocklist")` do Resilience4j com backoff exponencial.
