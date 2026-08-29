# 👥 Endpoints — Perfis (`/v1/profiles`)

Este documento descreve os endpoints responsáveis pela gestão de múltiplos perfis (`USER`, `SHELTER`, `ADMIN`) vinculados a uma mesma conta na **Buddy API**.

---

## 1. `POST /v1/profiles` — Criação de Perfil Multi-Perfil

Cria um novo perfil associado à conta autenticada. Permite que uma conta de usuário (`USER`) crie também um perfil de abrigo (`SHELTER`) ou perfil de adotante.

- **Módulo:** `profile`
- **Autenticação:** Requerida (`SCOPE_VERIFIED`)
- **Rate Limit:** Não

### Request Payload
```json
{
  "name": "João da Silva",
  "profileType": "USER"
}
```

### Validações de Entrada
- `name`: Não nulo, entre 2 e 100 caracteres (`@NotBlank`, `@Size`).
- `profileType`: Valor válido do enum `ProfileTypeEnum` (`USER`, `SHELTER`, `ADMIN`).

### Response — `201 Created`
```json
{
  "profileId": "f9e8d7c6-b5a4-3210-fedc-ba9876543210",
  "accountId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "João da Silva",
  "profileType": "USER",
  "isDeleted": false,
  "creationDate": "2026-08-28T11:00:00Z"
}
```

### Erros Mapeados
| Status HTTP | Código | Descrição |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | Nome inválido ou tipo de perfil desconhecido. |
| `403 Forbidden` | `SCOPE_UNVERIFIED` | Conta com e-mail não verificado. |
| `409 Conflict` | `PROFILE_ALREADY_EXISTS` | A conta já possui um perfil ativo com este tipo. |
