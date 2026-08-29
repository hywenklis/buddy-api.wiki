# 📜 Endpoints — Pets V1 (Legado)

Este documento registra os endpoints legados da versão 1 (`/v1/pets`), mantidos temporariamente para retrocompatibilidade e destinados à depreciação.

---

## 1. `GET /v1/pets` — Listagem Legada (HATEOAS)

- **Status:** 🟡 Depreciado em favor de `GET /v2/pets`.
- **Formato de Saída:** Utiliza links HATEOAS (`_links`, `PagedModel`).
- **Limitação:** Utiliza Specifications legadas baseadas em strings soltas, propensas a falhas de refatoração.

---

## 2. `POST /v1/pets/register` — Cadastro de Pet Legado

- **Status:** 🟡 Depreciado em favor de `POST /v2/pets`.
- **Autenticação:** Requerida (`ROLE_SHELTER` + `SCOPE_VERIFIED`).
- **Limitação:** Exige envio explícito de IDs de relacionamentos legados (`shelter_id`).

---

## 🗓️ Plano de Descontinuação (Deprecation Roadmap)

1. **Migração do Frontend:** O frontend oficial passa a consumir exclusivamente a rota `/v2/pets`.
2. **Desativação de Rotas:** Os endpoints `/v1/pets/*` retornarão cabeçalho HTTP `Sunset` e `Warning: 299 - "Deprecated API"`.
3. **Purga do Código:** Remoção definitiva das classes de controle e serviços legados V1 após homologação do V2.
