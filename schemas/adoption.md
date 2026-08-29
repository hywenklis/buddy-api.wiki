# Schemas — Adoção e Pós-Adoção

Estrutura de dados para o ciclo de pedidos de adoção, questionários de perfil, histórico de alterações de status e relatórios de adaptação.

## Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    adoption_request_v2 {
        UUID adoption_request_v2_id PK
        UUID pet_v2_id FK "Animal solicitado"
        UUID adopter_profile_id FK "Adotante"
        UUID pet_guardian_profile_id FK "Guardião"
        UUID adoption_questionnaire_id FK
        varchar current_status
        timestamp creation_date
    }

    adoption_questionnaire {
        UUID adoption_questionnaire_id PK
        boolean has_other_pets "Outros animais?"
        varchar residence_type "HOUSE ou APARTMENT"
        varchar motivation "Motivo da adoção"
    }

    adoption_status_history {
        UUID status_id PK
        UUID adoption_request_v2_id FK
        UUID profile_id FK "Quem alterou"
        varchar adoption_status "CHECK constraint"
        text comments
        timestamp creation_date
    }

    adoption_post_follow_up {
        UUID follow_up_id PK
        UUID adoption_request_v2_id FK
        UUID profile_id FK "Avaliador"
        varchar adaptation_status "CHECK constraint"
        text report
        timestamp creation_date
    }

    adoption_request_v2 ||--|| adoption_questionnaire : "possui"
    adoption_request_v2 ||--o{ adoption_status_history : "tem histórico"
    adoption_request_v2 ||--o{ adoption_post_follow_up : "tem relatórios"
```

## CHECK Constraints no PostgreSQL

- **`adoption_post_follow_up.adaptation_status`:** Validado via migration `V20260827_2` para aceitar exclusivamente os valores: `IN_PROGRESS`, `ADAPTED`, `STRUGGLING`, `RETURNED`.
- **`adoption_status_history.adoption_status`:** Campo padronizado via migration `V20260827_3`.
