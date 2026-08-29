# Endpoints de Autenticação

Gerenciamento de login, renovação de tokens e encerramento de sessão na Buddy API.

---

## 1. Login de Usuário
`POST /v1/auth/login`

Valida as credenciais (`email` e `password`), gera o par de tokens JWT e anexa os cookies de sessão com atributos de proteção.

- **Autenticação:** Pública
- **Rate Limit:** 10 requisições / minuto por IP (`@RateLimited(useIp = true)`)

### Request
```json
{
  "email": "user@example.com",
  "password": "Password123!"
}
```

### Response (200 OK)
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "profiles": [
    {
      "profileId": "8f3b6c41-9a72-4c28-912a-8d1e2f3a4b5c",
      "name": "Abrigo Esperança",
      "profileType": "SHELTER"
    }
  ]
}
```

### Headers Retornados
```http
Set-Cookie: access_token=eyJ...; Path=/; Max-Age=900; HttpOnly; Secure; SameSite=Lax
Set-Cookie: refresh_token=eyJ...; Path=/; Max-Age=604800; HttpOnly; Secure; SameSite=Lax
```

### Tabela de Erros
| Status | Código | Causa |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | E-mail ou senha ausentes/inválidos no payload. |
| `401 Unauthorized` | `INVALID_CREDENTIALS` | Credenciais não conferem com nenhuma conta ativa. |
| `403 Forbidden` | `ACCOUNT_BLOCKED` | Conta suspensa por motivos de moderação/segurança. |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Limite de tentativas por IP atingido. |

---

## 2. Renovação de Token
`POST /v1/auth/refresh`

Emite um novo Access Token sem exigir digitação de senha, validando a assinatura e o tempo de vida do Refresh Token.

- **Autenticação:** Pública (exige Refresh Token válido via cookie ou body)
- **Rate Limit:** `@RateLimited(useIp = true)`

### Request (Opcional se enviado via Cookie)
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Response (200 OK)
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

## 3. Logout
`POST /v1/auth/logout`

Registra o token JWT atual na lista de revogação do Redis (com expiração programada para o tempo restante do token) e instrui o cliente a descartar os cookies de sessão.

- **Autenticação:** Requerida (qualquer usuário com token válido)

### Request
Sem payload no body. O token é extraído do cookie `access_token` ou do cabeçalho `Authorization: Bearer <token>`.

### Response (204 No Content)
Sem corpo de retorno.

### Headers Retornados
```http
Set-Cookie: access_token=; Path=/; Max-Age=0; HttpOnly; Secure; SameSite=Lax
Set-Cookie: refresh_token=; Path=/; Max-Age=0; HttpOnly; Secure; SameSite=Lax
```
