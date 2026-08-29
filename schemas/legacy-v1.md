# 📜 Schemas — Modelo de Dados V1 (Legado)

Este documento registra as tabelas e relacionamentos legados da versão 1, além de descrever o script de backfill idempotente `V20260827_4` utilizado na migração para o V2.

---

## 🗺️ Diagrama ER — Modelo V1 (Legado)

```mermaid
erDiagram
    shelter {
        UUID id PK
        varchar name_shelter
        varchar email
        varchar cpf_responsible
    }

    pet {
        UUID id PK
        UUID shelter_id FK
        varchar name
        varchar specie
        varchar gender
    }

    pet_image {
        UUID id PK
        UUID pet_id FK
        varchar image_url
    }

    adoption_request {
        UUID id PK
        UUID pet_id FK
        UUID shelter_id FK
        varchar user_name
        varchar user_email
    }

    shelter ||--o{ pet : "possui"
    pet ||--o{ pet_image : "possui"
    pet ||--o{ adoption_request : "recebe"
    shelter ||--o{ adoption_request : "gerencia"
```

---

## 🔄 Migração Flyway de Backfill (`V20260827_4`)

A migração `V20260827_4__backfill_pet_to_pet_v2.sql` migra os registros de forma transacional e idempotente através de um bloco `DO $$`:

1. Cria registros em `account` e `profile` para abrigos legados que ainda não possuíam conta.
2. Transfere registros da tabela `pet` para `pet_v2`, associando-os ao `profile_id` correto do guardião.
3. Transfere URLs de `pet_image` para a tabela `image` definindo `display_order = 0` para a primeira foto.
