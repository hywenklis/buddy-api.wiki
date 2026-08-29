# Endpoints de Pets V1 (Legado)

Rotas legadas da versão 1 (`/v1/pets`), mantidas temporariamente para compatibilidade até a migração completa dos clientes.

---

## 1. Listagem Legada
`GET /v1/pets`

- **Status:** Depreciado em favor de `GET /v2/pets`.
- **Formato:** Utiliza paginação HATEOAS com envelopes `_links`.
- **Limitação:** Utiliza Criteria API manual com nomes de colunas em strings puras.

---

## 2. Cadastro Legado
`POST /v1/pets/register`

- **Status:** Depreciado em favor de `POST /v2/pets`.
- **Limitação:** Exige envio de IDs do modelo relacional legado no corpo da requisição.

---

## Cronograma de Desativação

1. **Fase Atual:** Endpoints V1 ativos em modo de compatibilidade.
2. **Próxima Fase:** Emissão de headers HTTP `Sunset` e avisos de depreciação nas respostas.
3. **Fase Final:** Remoção das classes controladoras e entidades JPA legadas.
