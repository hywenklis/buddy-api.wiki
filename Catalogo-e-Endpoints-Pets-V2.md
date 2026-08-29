A API de **Pets V2** (`/v2/pets`) é o catálogo moderno de animais do **Buddy API**, projetado para oferecer alta performance de consulta, filtros combinatórios type-safe, paginação limpa sem sobrecarga de frameworks e autorização rigorosa contra vulnerabilidades de autorização (como IDOR).

---

## 🏛️ Destaques da Arquitetura V2

1. **Paginação Padronizada com `PageResponse<T>`:**
   - Eliminação total de HATEOAS (`PagedResourcesAssembler`, `PagedModel`, `_links`) em favor de um Record imutável enxuto e serializável diretamente no frontend.
2. **Decomposição Modular de Specifications:**
   - Critérios de busca dinâmicos decompostos em classes especializadas por responsabilidade única:
     - `PetV2BasicSpecifications`: Enums e flags booleanas (`hasSpecies`, `hasGender`, `isNeutered`, `isForAdoption`).
     - `PetV2TextSpecifications`: Busca textual normalizada e sanitizada (`nameContains`).
     - `PetV2MetricSpecifications`: Intervalos numéricos via predicado genérico `rangePredicate` (`sizeBetween`, `weightBetween`, `ageBetween`).
     - `PetV2RelationshipSpecifications`: Vínculo com guardião (`hasGuardianProfileId`).
     - `PetV2Specifications`: Fachada funcional agregadora (< 30 linhas).
3. **Gestão Inteligente de Galeria e Foto de Capa:**
   - A listagem resumida (`GET /v2/pets`) extrai automaticamente a imagem de capa (`coverImageUrl`) baseada em `display_order = 0`.
   - O detalhe (`GET /v2/pets/{id}`) entrega a galeria completa ordenada por `display_order`.
4. **Extração Automática de Guardião & Multi-Perfil:**
   - O endpoint de criação (`POST /v2/pets`) não exige envio manual do `profileId` no body. A API resolve o perfil de abrigo ativo (`FindProfile.findActiveShelterProfileByAccountId`) diretamente a partir do `accountId` autenticado no token JWT.
5. **Proteção Contra IDOR (Insecure Direct Object Reference):**
   - O endpoint `PUT /v2/pets/{id}` valida se o usuário autenticado é o guardião legítimo do animal. Administradores (`ROLE_ADMIN`) possuem bypass seguro de posse, mantendo a validação de conta ativa.

---

## 📋 Catálogo de Endpoints

### 1. `GET /v2/pets` — Listagem e Busca Filtrada de Pets

Retorna uma listagem paginada de animais disponíveis com suporte a múltiplos filtros combinatórios.

- **Autenticação:** Pública (acesso anônimo permitido).
- **Parâmetros de Query:**
  - `page` (int, default: 0) — Índice da página (0-indexed).
  - `size` (int, default: 10) — Quantidade de itens por página.
  - `sort` (string, default: "createdDate,desc") — Critério de ordenação.
  - `species` (string, opcional) — `DOG` ou `CAT`.
  - `gender` (string, opcional) — `MALE` ou `FEMALE`.
  - `name` (string, opcional) — Busca parcial por nome.
  - `neutered` (boolean, opcional) — Filtro por castração.
  - `isForAdoption` (boolean, opcional, default: `true`).
  - `minSize` / `maxSize` (decimal, opcional) — Faixa de tamanho em cm.
  - `minWeight` / `maxWeight` (decimal, opcional) — Faixa de peso em kg.
  - `minAge` / `maxAge` (int, opcional) — Faixa de idade.
  - `guardianProfileId` (UUID, opcional) — Filtrar por abrigo/guardião específico.

#### Exemplo de Resposta — `200 OK`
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
      "description": "Cão dócil, brincalhão e sociável com outros animais.",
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

### 2. `GET /v2/pets/{id}` — Detalhes Completos do Pet

Retorna as informações completas do animal, incluindo a galeria completa de imagens ordenadas.

- **Autenticação:** Pública.
- **Parâmetro de Path:** `id` (UUID).

#### Exemplo de Resposta — `200 OK`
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
  "description": "Cão dócil, brincalhão e sociável com outros animais.",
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

### 3. `POST /v2/pets` — Cadastro de Novo Pet

Registra um novo animal no catálogo.

- **Autenticação:** Requerida (`ROLE_SHELTER` + `SCOPE_VERIFIED`).
- **Rate Limit:** Sim (`@RateLimited(useIp = true)`).

#### Exemplo de Requisição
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

#### Exemplo de Resposta — `201 Created`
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

### 4. `PUT /v2/pets/{id}` — Atualização de Dados do Pet

Atualiza as informações cadastrais de um animal existente.

- **Autenticação:** Requerida (Guardião Dono ou `ROLE_ADMIN`).
- **Validação de Posse:** Se o usuário não for o guardião e não for admin, a requisição é rejeitada com `403 Forbidden`.

#### Exemplo de Requisição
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

#### Exemplo de Resposta — `200 OK`
```json
{
  "petV2Id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "guardianProfileId": "f9e8d7c6-b5a4-3210-fedc-ba9876543210",
  "guardianName": "Abrigo Esperança Animal",
  "name": "Luna",
  "species": "CAT",
  "gender": "FEMALE",
  "approximateAge": 14,
  "size": 25.5,
  "weight": 4.1,
  "neutered": true,
  "isForAdoption": true,
  "description": "Gata carinhosa, adaptada e castrada.",
  "images": [],
  "creationDate": "2026-08-28T11:00:00Z",
  "updatedDate": "2026-08-28T11:30:00Z"
}
```

---

## ⚠️ Códigos de Retorno e Erros Mapeados

| Status HTTP | Código de Erro / Cenário | Descrição |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | Violação de validação Jakarta (ex.: `minAge > maxAge`, tamanho negativo, campos obrigatórios ausentes). |
| `401 Unauthorized` | `UNAUTHORIZED` | Token JWT ausente, expirado ou assinatura inválida. |
| `403 Forbidden` | `ACCESS_DENIED` | Usuário sem `ROLE_SHELTER`, sem `SCOPE_VERIFIED` ou tentativa de editar pet de outro guardião (IDOR). |
| `404 Not Found` | `NOT_FOUND` | Pet não encontrado para o `id` informado. |
| `422 Unprocessable Entity` | `ACTIVE_SHELTER_PROFILE_NOT_FOUND` | Conta autenticada não possui perfil ativo de abrigo (`SHELTER`). |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Limite de requisições por IP excedido no Bucket4j. |
