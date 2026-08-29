# 🔐 Endpoints — Autenticação

Este documento detalha os endpoints responsáveis pelo gerenciamento de sessão, autenticação, rotação de tokens JWT e logout na **Buddy API**.

---

## 1. `POST /v1/auth/login` — Autenticação de Usuário

Autentica as credenciais de um usuário (`email` e `password`), gerando tokens JWT e configurando cookies de sessão seguros.

- **Módulo:** `authentication`
- **Autenticação:** Pública (acesso anônimo)
- **Rate Limit:** Sim (`@RateLimited(useIp = true)`) — 10 requisições / minuto por IP

### Request Payload
```json
{
  "email": "user@example.com",
  "password": "Password123!"
}
```

### Validações de Entrada
- `email`: Formato de e-mail válido, não nulo (`@NotBlank`, `@Email`).
- `password`: Não nulo (`@NotBlank`).

### Response — `200 OK`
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

### Cabeçalhos de Resposta (Set-Cookie)
```http
Set-Cookie: access_token=eyJ...; Path=/; Max-Age=900; HttpOnly; Secure; SameSite=Lax
Set-Cookie: refresh_token=eyJ...; Path=/; Max-Age=604800; HttpOnly; Secure; SameSite=Lax
```

### Erros Mapeados
| Status HTTP | Código | Descrição |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | Payload com e-mail ou senha ausentes/inválidos. |
| `401 Unauthorized` | `INVALID_CREDENTIALS` | E-mail inexistente ou senha incorreta. |
| `403 Forbidden` | `ACCOUNT_BLOCKED` | Conta bloqueada administrativamente. |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Limite de tentativas de login por IP excedido. |

---

## 2. `POST /v1/auth/refresh` — Renovação de Tokens

Renova o Access Token expirado a partir de um Refresh Token válido recebido via cookie ou corpo da requisição.

- **Módulo:** `authentication`
- **Autenticação:** Pública (exige Refresh Token válido)
- **Rate Limit:** Sim (`@RateLimited(useIp = true)`)

### Request Payload (Opcional se enviado via Cookie)
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Response — `200 OK`
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Erros Mapeados
| Status HTTP | Código | Descrição |
|---|---|---|
| `401 Unauthorized` | `INVALID_REFRESH_TOKEN` | Refresh Token inválido, expirado ou revogado. |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Excesso de requisições de renovação. |

---

## 3. `POST /v1/auth/logout` — Encerramento de Sessão

Invalida a sessão ativa, adicionando o Access Token atual à lista de revogação no Redis e expirando os cookies no cliente.

- **Módulo:** `authentication`
- **Autenticação:** Requerida (qualquer usuário autenticado)

### Request
Sem payload no body. O token é extraído do cookie `access_token` ou do cabeçalho `Authorization: Bearer <token>`.

### Response — `204 No Content`
Sem corpo de resposta.

### Cabeçalhos de Resposta (Limpeza de Cookies)
```http
Set-Cookie: access_token=; Path=/; Max-Age=0; HttpOnly; Secure; SameSite=Lax
Set-Cookie: refresh_token=; Path=/; Max-Age=0; HttpOnly; Secure; SameSite=Lax
```
