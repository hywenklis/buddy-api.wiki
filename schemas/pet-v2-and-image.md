# Schemas — Pets V2 e Imagens

Mapeamento relacional de animais (`pet_v2`) e do repositório polimórfico de mídia (`image`).

## Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    profile {
        UUID profile_id PK
        varchar name
        varchar profile_type
    }

    pet_v2 {
        UUID pet_v2_id PK
        UUID profile_id FK "Guardião responsável"
        varchar name "Nome do animal"
        varchar species "DOG ou CAT"
        varchar gender "MALE ou FEMALE"
        int approximate_age "Idade informada"
        date age_report_date "Data do informe"
        decimal size "Porte em cm"
        decimal weight "Peso em kg"
        boolean neutered "Castrado?"
        boolean is_for_adoption "Disponível?"
        text description
        timestamp creation_date
        timestamp updated_date
    }

    image {
        UUID image_id PK
        UUID profile_id FK "Avatar (XOR)"
        UUID pet_v2_id FK "Foto do Pet (XOR)"
        varchar file_path "URL do arquivo"
        int display_order "Ordem (0 = Capa)"
        boolean is_avatar
        timestamp creation_date
    }

    profile ||--o{ pet_v2 : "guarda"
    profile ||--o{ image : "tem avatar"
    pet_v2 ||--o{ image : "tem galeria"
```

## Regras de Integridade e Constraints

### 1. Validação XOR na Entidade Image
A tabela `image` atende tanto perfis (avatares) quanto animais (fotos de galeria). Para evitar imagens órfãs ou associadas a dois pais ao mesmo tempo:
- A entidade JPA valida via anotações `@PrePersist` e `@PreUpdate` que apenas um dos relacionamentos (`profile` ou `petV2`) esteja preenchido.
- Se ambos ou nenhum forem fornecidos, o JPA aborta a persistência com `DomainException`.
- A coluna `display_order` (não nula) define a posição na galeria. O registro com `display_order = 0` é tratado na camada web como a foto de capa (`coverImageUrl`).

### 2. Rastreabilidade Temporal de Idade
O atributo `age_report_date` armazena a data em que `approximate_age` foi informada. Isso permite que a aplicação calcule a idade do animal dinamicamente em runtime sem precisar rodar rotinas batch diárias no banco.
