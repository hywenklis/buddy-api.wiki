# Endpoints de Contas (`/v1/accounts`)

Operações de cadastro de usuários, gestão de credenciais e verificação de e-mail na Buddy API.

---

## 1. Cadastro de Conta
`POST /v1/accounts`

Cria uma nova conta no banco de dados vinculada à versão ativa dos Termos de Uso. A conta é criada com `is_verified = false`.

- **Autenticação:** Pública

### Request
```json
{
  "email": "user@example.com",
  "password": "Password123!",
  "termsVersionId": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d"
}
```

### Regras de Validação
- `email`: Formato de e-mail válido (`@NotBlank`, `@Email`).
- `password`: Mínimo 8 caracteres contendo ao menos uma letra maiúscula, uma minúscula, um número e um caractere especial (`PasswordPolicy.STRONG_PASSWORD_REGEX`).
- `termsVersionId`: UUID de uma versão de Termos de Uso com `isActive = true`.

### Response (201 Created)
```json
{
  "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "user@example.com",
  "isVerified": false,
  "creationDate": "2026-08-28T10:00:00Z"
}
```

### Erros Mapeados
| Status | Código | Causa |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | Senha fraca ou campos obrigatórios ausentes. |
| `409 Conflict` | `EMAIL_ALREADY_REGISTERED` | O e-mail informado já está em uso. |
| `422 Unprocessable Entity` | `TERMS_VERSION_NOT_ACTIVE` | O `termsVersionId` informado não está ativo. |

---

## 2. Troca de Senha Autenticada
`PATCH /v1/accounts/password`

Permite ao usuário autenticado trocar sua senha. Exige o envio da senha atual para validação com o hash BCrypt salvo no banco. Após a troca, invalida todas as sessões ativas do usuário no Redis via evento pós-commit.

- **Autenticação:** Requerida (usuário autenticado via JWT)

### Request
```json
{
  "currentPassword": "OldPassword123!",
  "newPassword": "NewSecurePassword123!"
}
```

### Response (204 No Content)
Sem corpo de retorno.

### Erros Mapeados
| Status | Código | Causa |
|---|---|---|
| `400 Bad Request` | `INVALID_CURRENT_PASSWORD` | A senha atual informada está incorreta. |
| `400 Bad Request` | `PASSWORD_POLICY_VIOLATION` | A nova senha não cumpre a política de complexidade. |

---

## 3. Solicitação de Recuperação de Senha
`POST /v1/accounts/password/forgot`

Gera um token UUID de uso único no Redis (TTL de 15 minutos) e envia o link de redefinição por e-mail de forma assíncrona.

- **Autenticação:** Pública
- **Rate Limit:** `@RateLimited(useIp = true)`

### Request
```json
{
  "email": "user@example.com"
}
```

### Response (202 Accepted)
```json
{
  "message": "If the email is registered, a password recovery link has been sent."
}
```
*A API retorna 202 Accepted de forma padronizada mesmo se o e-mail não existir na base, prevenindo varredura de usuários (anti-enumeration).*

---

## 4. Redefinição de Senha
`POST /v1/accounts/password/reset`

Aplica a nova senha na conta associada ao token UUID. O token é apagado do Redis no mesmo instante para impedir reutilização (replay attacks).

- **Autenticação:** Pública
- **Rate Limit:** `@RateLimited(useIp = true)`

### Request
```json
{
  "token": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "newPassword": "NewStrongPassword123!"
}
```

### Response (200 OK)
```json
{
  "message": "Password updated successfully."
}
```

---

## 5. Solicitação de Verificação de E-mail
`POST /v1/accounts/verifications/request`

Gera token no Redis e dispara e-mail com link de confirmação para a conta autenticada.

- **Autenticação:** Requerida (conta ativa)

### Response (202 Accepted)
Sem corpo de retorno.

---

## 6. Confirmação de E-mail
`POST /v1/accounts/verifications/confirm`

Valida o token enviado no link de e-mail, atualiza `is_verified = true` no PostgreSQL e remove o token do Redis.

- **Autenticação:** Pública

### Request
```json
{
  "token": "8d0f7780-8536-41ef-a55c-f18fd2f01bf8"
}
```

### Response (200 OK)
```json
{
  "message": "Account successfully verified."
}
```
