# 🗄️ Schemas — Pets V2 e Galeria de Imagens

Este documento detalha a estrutura de dados de animais do modelo V2 (`pet_v2`) e o repositório de imagens polimórfico (`image`).

---

## 🗺️ Diagrama ER — Pets V2 e Imagens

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
        varchar species "DOG | CAT"
        varchar gender "MALE | FEMALE"
        int approximate_age "Idade informada"
        date age_report_date "Data do informe"
        decimal size "Porte (cm)"
        decimal weight "Peso (kg)"
        boolean neutered "Castrado?"
        boolean is_for_adoption "Disponível?"
        text description
        timestamp creation_date
        timestamp updated_date
    }

    image {
        UUID image_id PK
        UUID profile_id FK "Avatar (opcional XOR)"
        UUID pet_v2_id FK "Foto do Pet (opcional XOR)"
        varchar file_path "URL do arquivo"
        int display_order "Ordem (0 = Capa)"
        boolean is_avatar
        timestamp creation_date
    }

    profile ||--o{ pet_v2 : "é guardião de"
    profile ||--o{ image : "possui avatar"
    pet_v2 ||--o{ image : "possui fotos"
```

---

## 🧩 Regras de Integridade e Constraints

### 1. Constraint XOR de Imagens
A tabela `image` atua de forma polimórfica para avatares e fotos de pets:
- A entidade JPA valida via anotações `@PrePersist` e `@PreUpdate` que exatamente um relacionamento (`profile` OU `petV2`) esteja preenchido, lançando `DomainException` caso ambos ou nenhum estejam definidos.
- O campo `display_order` (`nullable = false`) estabelece a ordenação da galeria. A foto com `display_order = 0` é tratada automaticamente como a foto de capa (`coverImageUrl`).

### 2. Rastreabilidade Temporal de Idade
O campo `age_report_date` registra a data exata em que o `approximate_age` foi cadastrado, permitindo o cálculo dinâmico da idade sem necessidade de rotinas batch de atualização diária.
