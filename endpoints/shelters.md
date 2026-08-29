# 🏠 Endpoints — Abrigos (`/v1/shelters`)

Este documento detalha os endpoints responsáveis pelo registro e vinculação de abrigos de animais na **Buddy API**.

---

## 1. `POST /v1/shelters` — Cadastro de Abrigo

Registra um novo abrigo associado à conta autenticada, criando os dados cadastrais, endereço e atribuindo `ROLE_SHELTER`.

- **Módulo:** `shelter`
- **Autenticação:** Requerida (`SCOPE_VERIFIED`)
- **Rate Limit:** Sim (`@RateLimited(useIp = true)`)

### Request Payload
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

### Response — `201 Created`
```json
{
  "shelterId": "8f3b6c41-9a72-4c28-912a-8d1e2f3a4b5c",
  "nameShelter": "Abrigo Esperança Animal",
  "email": "user@example.com",
  "phone": "+55 11 98888-7777",
  "creationDate": "2026-08-28T11:15:00Z"
}
```

### Erros Mapeados
| Status HTTP | Código | Descrição |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | CPF inválido, campos de endereço ausentes ou formato incorreto. |
| `403 Forbidden` | `SCOPE_UNVERIFIED` | Exige e-mail confirmado (`SCOPE_VERIFIED`). |
| `409 Conflict` | `SHELTER_ALREADY_EXISTS` | Conta já possui abrigo cadastrado. |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Limite de criação de abrigos por IP excedido. |
