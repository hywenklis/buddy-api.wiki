# Endpoints de Perfis (`/v1/profiles`)

Gerenciamento de múltiplos perfis (`USER`, `SHELTER`, `ADMIN`) associados a uma única conta no Buddy API.

---

## 1. Criação de Perfil
`POST /v1/profiles`

Cria um perfil para a conta autenticada. Uma conta com e-mail confirmado pode possuir múltiplos perfis ativos simultaneamente.

- **Autenticação:** Requerida (`SCOPE_VERIFIED`)

### Request
```json
{
  "name": "João da Silva",
  "profileType": "USER"
}
```

### Regras de Validação
- `name`: String de 2 a 100 caracteres (`@NotBlank`, `@Size`).
- `profileType`: Valor válido do enum `ProfileTypeEnum` (`USER`, `SHELTER`, `ADMIN`).

### Response (201 Created)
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

### Tabela de Erros
| Status | Código | Causa |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | Nome fora do limite de tamanho ou tipo de perfil inválido. |
| `403 Forbidden` | `SCOPE_UNVERIFIED` | Tentativa de criar perfil com conta não confirmada. |
| `409 Conflict` | `PROFILE_ALREADY_EXISTS` | A conta já possui um perfil ativo desse mesmo tipo. |
