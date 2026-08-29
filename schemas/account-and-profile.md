# 🗄️ Schemas — Contas, Perfis e Endereços

Este documento descreve o modelo relacional de autenticação, contas, múltiplos perfis e endereços no **PostgreSQL 15** da **Buddy API**.

---

## 🗺️ Diagrama ER — Contas e Perfis

```mermaid
erDiagram
    account {
        UUID account_id PK
        varchar email UK "E-mail de autenticação"
        varchar password "Hash BCrypt"
        boolean is_verified "E-mail verificado (SCOPE_VERIFIED)"
        timestamp creation_date
        timestamp updated_date
    }

    profile {
        UUID profile_id PK
        UUID account_id FK
        varchar name "Nome de exibição"
        varchar profile_type "USER | SHELTER | ADMIN"
        boolean is_deleted "Soft delete"
        timestamp creation_date
        timestamp updated_date
    }

    address {
        UUID address_id PK
        UUID profile_id FK
        varchar street "Logradouro"
        varchar number "Número"
        varchar city "Cidade"
        varchar state "Estado (UF)"
        varchar zip_code "CEP"
        decimal latitude "Latitude"
        decimal longitude "Longitude"
    }

    security_audit_event {
        UUID audit_id PK
        UUID account_id FK
        varchar event_type "PASSWORD_CHANGED | ACCOUNT_BLOCKED"
        varchar ip_address "IP de origem"
        timestamp creation_date
    }

    account ||--o{ profile : "possui 1..N"
    account ||--o{ security_audit_event : "gera"
    profile ||--o{ address : "possui 0..N"
```

---

## 🧩 Regras de Negócio do Modelo Multi-Perfil

1. **Agregado Raiz `account`:** Mantém as credenciais de segurança e o status global de verificação (`is_verified`).
2. **Cardinalidade 1:N com `profile`:** Uma única conta autenticada pode possuir múltiplos perfis associados (ex.: um usuário pode ser adotante `USER` e guardião de abrigo `SHELTER`).
3. **Resolução Automática:** As operações de domínio utilizam o método canônico `FindProfile.findActiveShelterProfileByAccountId` para desambiguar e carregar o perfil de abrigo ativo nas rotas de criação de animais.
