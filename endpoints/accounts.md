# 👤 Endpoints — Contas (`/v1/accounts`)

Este documento detalha os endpoints responsáveis pelo cadastro de contas, ciclo de vida de senhas e verificação de e-mail na **Buddy API**.

---

## 1. `POST /v1/accounts` — Cadastro de Nova Conta

Registra uma nova conta no sistema vinculada à aceitação dos Termos de Uso vigentes.

- **Módulo:** `account`
- **Autenticação:** Pública
- **Rate Limit:** Não

### Request Payload
```json
{
  "email": "user@example.com",
  "password": "Password123!",
  "termsVersionId": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d"
}
```

### Validações de Entrada
- `email`: Formato de e-mail RFC 5322 válido (`@NotBlank`, `@Email`).
- `password`: Mínimo de 8 caracteres, maiúscula, minúscula, número e caractere especial (`PasswordPolicy.STRONG_PASSWORD_REGEX`).
- `termsVersionId`: UUID válido de uma versão ativa de Termos de Uso.

### Response — `201 Created`
```json
{
  "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "user@example.com",
  "isVerified": false,
  "creationDate": "2026-08-28T10:00:00Z"
}
```

### Erros Mapeados
| Status HTTP | Código | Descrição |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | Senha fraca ou campos obrigatórios ausentes. |
| `409 Conflict` | `EMAIL_ALREADY_REGISTERED` | O e-mail informado já pertence a outra conta. |
| `422 Unprocessable Entity` | `TERMS_VERSION_NOT_ACTIVE` | O `termsVersionId` não corresponde a uma versão ativa. |

---

## 2. `PATCH /v1/accounts/password` — Troca de Senha Autenticada

Altera a senha de uma conta ativa, exigindo a confirmação da senha anterior e invalidando todas as sessões ativas no Redis via evento pós-commit.

- **Módulo:** `account`
- **Autenticação:** Requerida (usuário logado)

### Request Payload
```json
{
  "currentPassword": "OldPassword123!",
  "newPassword": "NewSecurePassword123!"
}
```

### Response — `204 No Content`
Sem corpo de resposta.

### Erros Mapeados
| Status HTTP | Código | Descrição |
|---|---|---|
| `400 Bad Request` | `INVALID_CURRENT_PASSWORD` | A senha atual informada não confere com o hash salvo. |
| `400 Bad Request` | `PASSWORD_POLICY_VIOLATION` | A nova senha não atende aos requisitos de complexidade. |
| `401 Unauthorized` | `UNAUTHORIZED` | Token JWT inválido ou ausente. |

---

## 3. `POST /v1/accounts/password/forgot` — Solicitação de Recuperação de Senha

Gera um token efêmero de uso único no Redis (TTL de 15 minutos) e envia e-mail assíncrono de recuperação.

- **Módulo:** `account`
- **Autenticação:** Pública
- **Rate Limit:** Sim (`@RateLimited(useIp = true)`)

### Request Payload
```json
{
  "email": "user@example.com"
}
```

### Response — `202 Accepted`
```json
{
  "message": "If the email is registered, a password recovery link has been sent."
}
```
*Nota: Retorna `202 Accepted` de forma constante para evitar enumeração de usuários.*

---

## 4. `POST /v1/accounts/password/reset` — Redefinição de Senha

Redefine a senha utilizando o token de recuperação recebido por e-mail. O token é imediatamente destruído após o consumo.

- **Módulo:** `account`
- **Autenticação:** Pública
- **Rate Limit:** Sim (`@RateLimited(useIp = true)`)

### Request Payload
```json
{
  "token": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "newPassword": "NewStrongPassword123!"
}
```

### Response — `200 OK`
```json
{
  "message": "Password updated successfully."
}
```

### Erros Mapeados
| Status HTTP | Código | Descrição |
|---|---|---|
| `400 Bad Request` | `PASSWORD_POLICY_VIOLATION` | Nova senha não atende aos critérios de segurança. |
| `404 Not Found` | `TOKEN_NOT_FOUND` | Token inexistente, expirado ou já utilizado. |

---

## 5. `POST /v1/accounts/verifications/request` — Solicitação de Verificação de E-mail

Solicita o disparo do e-mail de verificação para a conta autenticada.

- **Módulo:** `account`
- **Autenticação:** Requerida (conta ativa)

### Response — `202 Accepted`
Sem corpo de resposta.

---

## 6. `POST /v1/accounts/verifications/confirm` — Confirmação de E-mail

Valida o token de verificação, marca `is_verified = true` no banco e habilita a authority `SCOPE_VERIFIED` para os próximos tokens.

- **Módulo:** `account`
- **Autenticação:** Pública

### Request Payload
```json
{
  "token": "8d0f7780-8536-41ef-a55c-f18fd2f01bf8"
}
```

### Response — `200 OK`
```json
{
  "message": "Account successfully verified."
}
```
