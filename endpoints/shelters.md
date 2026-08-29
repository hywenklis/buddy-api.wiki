# Endpoints de Abrigos (`/v1/shelters`)

Cadastro e vinculação de abrigos de animais na Buddy API.

---

## 1. Cadastro de Abrigo
`POST /v1/shelters`

Registra uma entidade de abrigo para a conta autenticada, criando endereço, dados de contato e concedendo o perfil de abrigo.

- **Autenticação:** Requerida (`SCOPE_VERIFIED`)
- **Rate Limit:** `@RateLimited(useIp = true)`

### Request
```json
{
  "nameShelter": "Abrigo Esperança Animal",
  "cpfResponsible": "123.456.789-00",
  "phone": "+55 11 98888-7777",
  "address": {
    "street": "Rua dos Animais",
    "number": "100",
    "city": "São Paulo",
    "state": "SP",
    "zipCode": "01234-567",
    "latitude": -23.55052,
    "longitude": -46.633308
  }
}
```

### Response (201 Created)
```json
{
  "shelterId": "8f3b6c41-9a72-4c28-912a-8d1e2f3a4b5c",
  "nameShelter": "Abrigo Esperança Animal",
  "email": "user@example.com",
  "phone": "+55 11 98888-7777",
  "creationDate": "2026-08-28T11:15:00Z"
}
```

### Tabela de Erros
| Status | Código | Causa |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | CPF inválido ou campos de endereço ausentes. |
| `403 Forbidden` | `SCOPE_UNVERIFIED` | Exige e-mail confirmado (`SCOPE_VERIFIED`). |
| `409 Conflict` | `SHELTER_ALREADY_EXISTS` | A conta já possui abrigo registrado. |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Limite de criação por IP atingido. |
