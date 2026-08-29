# Endpoints de Pets V2 (`/v2/pets`)

Catálogo REST de animais na Buddy API, estruturado com paginação imutável `PageResponse<T>`, busca filtrada modular via JPA Specifications, galeria de fotos ordenada e autorização anti-IDOR.

---

## 1. Listagem Filtrada e Paginada
`GET /v2/pets`

Retorna animais disponíveis para adoção de acordo com os critérios informados. A resposta resumida inclui automaticamente a foto de capa (`coverImageUrl`) baseada em `display_order = 0`.

- **Autenticação:** Pública

### Parâmetros de Query
| Parâmetro | Tipo | Padrão | Descrição |
|---|---|---|---|
| `page` | `int` | `0` | Índice da página (inicia em 0). |
| `size` | `int` | `10` | Quantidade de itens por página. |
| `sort` | `string` | `createdDate,desc` | Campo e direção de ordenação. |
| `species` | `string` | — | `DOG` ou `CAT`. |
| `gender` | `string` | — | `MALE` ou `FEMALE`. |
| `name` | `string` | — | Busca parcial por nome (normalizada). |
| `neutered` | `boolean` | — | Filtro por animais castrados. |
| `isForAdoption` | `boolean` | `true` | Disponibilidade para adoção. |
| `minSize` / `maxSize` | `decimal` | — | Intervalo de porte em cm (`min <= max`). |
| `minWeight` / `maxWeight` | `decimal` | — | Intervalo de peso em kg (`min <= max`). |
| `minAge` / `maxAge` | `int` | — | Intervalo de idade (`min <= max`). |
| `guardianProfileId` | `UUID` | — | Filtrar por abrigo ou guardião específico. |

### Response (200 OK)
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

## 2. Detalhes do Pet
`GET /v2/pets/{id}`

Retorna todas as informações do animal e sua galeria completa de fotos ordenada por `display_order`.

- **Autenticação:** Pública
- **Path Variable:** `id` (UUID)

### Response (200 OK)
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

## 3. Cadastro de Pet
`POST /v2/pets`

Cadastra um novo animal. O guardião é resolvido automaticamente a partir da conta autenticada (`FindProfile.findActiveShelterProfileByAccountId`), sem necessidade de enviar IDs no body.

- **Autenticação:** Requerida (`ROLE_SHELTER` + `SCOPE_VERIFIED`)
- **Rate Limit:** `@RateLimited(useIp = true)`

### Request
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

### Response (201 Created)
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

## 4. Atualização de Dados (Proteção IDOR)
`PUT /v2/pets/{id}`

Edita os dados cadastrais do animal. O serviço valida se o usuário autenticado é o guardião responsável pelo pet. Usuários com `ROLE_ADMIN` possuem autorização para editar sem ser o guardião.

- **Autenticação:** Requerida (Guardião Responsável ou `ROLE_ADMIN`)

### Request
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

### Response (200 OK)
Retorna o DTO completo atualizado do pet.

---

## Tabela de Erros da API V2

| Status | Código | Causa |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | Intervalos inválidos (`min > max`), números negativos ou campos nulos. |
| `401 Unauthorized` | `UNAUTHORIZED` | Token JWT ausente, expirado ou inválido. |
| `403 Forbidden` | `ACCESS_DENIED` | Usuário sem permissão ou tentativa de editar pet de outro abrigo (IDOR). |
| `404 Not Found` | `NOT_FOUND` | Pet não encontrado para o UUID fornecido. |
| `422 Unprocessable Entity` | `ACTIVE_SHELTER_PROFILE_NOT_FOUND` | A conta não possui perfil de abrigo ativo no PostgreSQL. |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Limite de requisições excedido. |
