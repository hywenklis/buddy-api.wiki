# Schemas — Modelo V1 (Legado) e Backfill

Registro das tabelas legadas do modelo V1 e funcionamento da migração de dados para o modelo V2.

## Diagrama Entidade-Relacionamento (V1)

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

## Migração Idempotente de Backfill (`V20260827_4`)

A migration `V20260827_4__backfill_pet_to_pet_v2.sql` executa um bloco anônimo `DO $$` no PostgreSQL para transferir os dados legados para o novo schema sem perda de histórico:

1. Localiza registros na tabela `shelter` e insere contas na tabela `account` e perfis do tipo `SHELTER` na tabela `profile` (caso ainda não existam).
2. Converte as linhas da tabela `pet` para `pet_v2`, associando o `profile_id` gerado para o abrigo responsável.
3. Migra URLs da tabela `pet_image` para a tabela `image`, fixando `display_order = 0` para a foto principal.
4. O script utiliza cláusulas `WHERE NOT EXISTS` para garantir idempotência completa (pode ser executado múltiplas vezes sem duplicar linhas).
