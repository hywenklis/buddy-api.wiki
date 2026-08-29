# 🐾 Endpoints — Pets V2 (`/v2/pets`)

Este documento detalha o catálogo moderno de endpoints REST de Pets V2, incluindo contratos de paginação imutável `PageResponse<T>`, busca filtrada modular, galeria com foto de capa e proteção anti-IDOR.

---

## 1. `GET /v2/pets` — Listagem e Busca Filtrada

Retorna uma listagem paginada de animais disponíveis com suporte a múltiplos filtros combinatórios e foto de capa (`coverImageUrl`).

- **Módulo:** `pet`
- **Autenticação:** Pública (acesso anônimo permitido)
- **Rate Limit:** Não

### Parâmetros de Query
| Parâmetro | Tipo | Padrão | Descrição |
|---|---|---|---|
| `page` | `int` | `0` | Índice da página (0-indexed). |
| `size` | `int` | `10` | Quantidade de itens por página. |
| `sort` | `string` | `createdDate,desc` | Ordenação (ex: `name,asc`). |
| `species` | `string` | — | `DOG` ou `CAT`. |
| `gender` | `string` | — | `MALE` ou `FEMALE`. |
| `name` | `string` | — | Busca parcial por nome (normalizada). |
| `neutered` | `boolean` | — | Filtro por castração. |
| `isForAdoption` | `boolean` | `true` | Disponibilidade para adoção. |
| `minSize` / `maxSize` | `decimal` | — | Faixa de porte em cm (`@PositiveOrZero`). |
| `minWeight` / `maxWeight` | `decimal` | — | Faixa de peso em kg (`@PositiveOrZero`). |
| `minAge` / `maxAge` | `int` | — | Faixa de idade (`@Min(0)`). |
| `guardianProfileId` | `UUID` | — | Identificador do guardião/abrigo. |

### Response — `200 OK`
```json
{
  "content": [
    {
      "petV2Id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
      "guardianProfileId": "f9e8d7c6-b5a4-3210-fedc-ba9876543210",
      "guardianName": "Abrigo Esperança Animal",
      "name": "Thor",
      "species": "DOG",
      "gender": "MALE",
      "approximateAge": 24,
      "size": 45.5,
      "weight": 14.2,
      "neutered": true,
      "isForAdoption": true,
      "description": "Cão dócil, brincalhão e sociável.",
      "coverImageUrl": "https://cdn.buddy.app/images/pets/thor-cover.jpg",
      "creationDate": "2026-08-28T10:15:30Z",
      "updatedDate": "2026-08-28T10:15:30Z"
    }
  ],
  "page": 0,
  "size": 10,
  "totalElements": 1,
  "totalPages": 1,
  "first": true,
  "last": true
}
```

---

## 2. `GET /v2/pets/{id}` — Detalhes Completos do Pet

Retorna o perfil completo do animal acompanhado de sua galeria completa de imagens ordenadas pelo campo `display_order`.

- **Módulo:** `pet`
- **Autenticação:** Pública
- **Path Variable:** `id` (UUID)

### Response — `200 OK`
```json
{
  "petV2Id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "guardianProfileId": "f9e8d7c6-b5a4-3210-fedc-ba9876543210",
  "guardianName": "Abrigo Esperança Animal",
  "name": "Thor",
  "species": "DOG",
  "gender": "MALE",
  "approximateAge": 24,
  "ageReportDate": "2026-08-28",
  "size": 45.5,
  "weight": 14.2,
  "neutered": true,
  "isForAdoption": true,
  "description": "Cão dócil, brincalhão e sociável.",
  "images": [
    {
      "imageId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "filePath": "https://cdn.buddy.app/images/pets/thor-cover.jpg",
      "displayOrder": 0,
      "isAvatar": false
    },
    {
      "imageId": "8d0f7780-8536-41ef-a55c-f18fd2f01bf8",
      "filePath": "https://cdn.buddy.app/images/pets/thor-playing.jpg",
      "displayOrder": 1,
      "isAvatar": false
    }
  ],
  "creationDate": "2026-08-28T10:15:30Z",
  "updatedDate": "2026-08-28T10:15:30Z"
}
```

---

## 3. `POST /v2/pets` — Cadastro de Novo Animal

Registra um novo pet. O `guardianProfileId` é resolvido automaticamente a partir do token JWT autenticado.

- **Módulo:** `pet`
- **Autenticação:** Requerida (`ROLE_SHELTER` + `SCOPE_VERIFIED`)
- **Rate Limit:** Sim (`@RateLimited(useIp = true)`)

### Request Payload
```json
{
  "name": "Luna",
  "species": "CAT",
  "gender": "FEMALE",
  "approximateAge": 12,
  "size": 25.0,
  "weight": 3.8,
  "neutered": true,
  "isForAdoption": true,
  "description": "Gata carinhosa e castrada."
}
```

### Response — `201 Created`
```json
{
  "petV2Id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "guardianProfileId": "f9e8d7c6-b5a4-3210-fedc-ba9876543210",
  "guardianName": "Abrigo Esperança Animal",
  "name": "Luna",
  "species": "CAT",
  "gender": "FEMALE",
  "approximateAge": 12,
  "size": 25.0,
  "weight": 3.8,
  "neutered": true,
  "isForAdoption": true,
  "description": "Gata carinhosa e castrada.",
  "images": [],
  "creationDate": "2026-08-28T11:00:00Z",
  "updatedDate": "2026-08-28T11:00:00Z"
}
```

---

## 4. `PUT /v2/pets/{id}` — Atualização com Proteção IDOR

Atualiza os dados cadastrais de um animal existente. Valida posse legítima pelo guardião autenticado ou permissão administrativa (`ROLE_ADMIN`).

- **Módulo:** `pet`
- **Autenticação:** Requerida (Guardião Dono ou `ROLE_ADMIN`)

### Request Payload
```json
{
  "name": "Luna",
  "species": "CAT",
  "gender": "FEMALE",
  "approximateAge": 14,
  "size": 25.5,
  "weight": 4.1,
  "neutered": true,
  "isForAdoption": true,
  "description": "Gata carinhosa, adaptada e castrada."
}
```

### Response — `200 OK`
Retorna o DTO completo do pet atualizado.

---

## ⚠️ Tabela de Erros da API Pets V2

| Status HTTP | Código de Domínio | Causa / Descrição |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | Ranges numéricos inválidos (`minAge > maxAge`, peso negativo) ou campos obrigatórios nulos. |
| `401 Unauthorized` | `UNAUTHORIZED` | Token JWT ausente ou expirado. |
| `403 Forbidden` | `ACCESS_DENIED` | Usuário sem perfil de abrigo, e-mail não verificado ou tentativa de editar animal de outro guardião (IDOR). |
| `404 Not Found` | `NOT_FOUND` | Pet não encontrado para o UUID informado. |
| `422 Unprocessable Entity` | `ACTIVE_SHELTER_PROFILE_NOT_FOUND` | Conta autenticada não possui perfil de abrigo ativo no PostgreSQL. |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Limite de criação de pets excedido. |
