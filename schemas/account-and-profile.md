# Schemas — Contas e Perfis

Estrutura das tabelas de autenticação, contas, perfis e auditoria no PostgreSQL 15 do Buddy API.

## Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    account {
        UUID account_id PK
        varchar email UK "E-mail único de login"
        varchar password "Hash BCrypt"
        boolean is_verified "Ativação de conta"
        timestamp creation_date
        timestamp updated_date
    }

    profile {
        UUID profile_id PK
        UUID account_id FK
        varchar name "Nome de exibição"
        varchar profile_type "USER, SHELTER ou ADMIN"
        boolean is_deleted "Exclusão lógica"
        timestamp creation_date
        timestamp updated_date
    }

    address {
        UUID address_id PK
        UUID profile_id FK
        varchar street "Logradouro"
        varchar number "Número"
        varchar city "Cidade"
        varchar state "Estado"
        varchar zip_code "CEP"
        decimal latitude "Coordenada"
        decimal longitude "Coordenada"
    }

    security_audit_event {
        UUID audit_id PK
        UUID account_id FK
        varchar event_type "PASSWORD_CHANGED, etc."
        varchar ip_address "IP de origem"
        timestamp creation_date
    }

    account ||--o{ profile : "1 conta possui 1..N perfis"
    account ||--o{ security_audit_event : "registra auditoria"
    profile ||--o{ address : "possui endereço"
```

## Regras de Integridade do Modelo

1. **Separação entre Credencial e Papel:** A tabela `account` gerencia exclusivamente dados de acesso (e-mail, senha e confirmação). Os papéis de atuação no sistema residem na tabela `profile`.
2. **Cardinalidade 1:N:** Uma conta pode ter um perfil de adotante (`USER`) e um perfil de abrigo (`SHELTER`) cadastrados.
3. **Auditoria de Segurança:** A tabela `security_audit_event` armazena eventos críticos (como troca de senha), registrando o IP de origem e o timestamp da operação.
