# 🗄️ Schemas — Processo de Adoção e Acompanhamento

Este documento descreve as tabelas e entidades responsáveis pelo ciclo completo de solicitação de adoção, questionários, histórico de status e relatórios pós-adoção.

---

## 🗺️ Diagrama ER — Adoção V2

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
        varchar residence_type "HOUSE | APARTMENT"
        varchar motivation "Motivação"
    }

    adoption_status_history {
        UUID status_id PK
        UUID adoption_request_v2_id FK
        UUID profile_id FK "Autor da mudança"
        varchar adoption_status "CHECK constraint"
        text comments
        timestamp creation_date
    }

    adoption_post_follow_up {
        UUID follow_up_id PK
        UUID adoption_request_v2_id FK
        UUID profile_id FK "Avaliador"
        varchar adaptation_status "IN_PROGRESS | ADAPTED | STRUGGLING | RETURNED"
        text report
        timestamp creation_date
    }

    adoption_request_v2 ||--|| adoption_questionnaire : "possui"
    adoption_request_v2 ||--o{ adoption_status_history : "possui histórico"
    adoption_request_v2 ||--o{ adoption_post_follow_up : "possui relatórios"
```

---

## 🧩 CHECK Constraints e Enums

1. **`AdaptationStatusEnum`:** Padronizado com 4 estados (`IN_PROGRESS`, `ADAPTED`, `STRUGGLING`, `RETURNED`) com validação no PostgreSQL via migration `V20260827_2`.
2. **`adoption_status_history`:** Campo `adoption_status` padronizado via migration `V20260827_3`.
