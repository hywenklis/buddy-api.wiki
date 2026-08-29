O banco de dados do **Buddy API** é baseado no **PostgreSQL 15**, com versionamento de schema estritamente controlado pelo **Flyway**.

A aplicação passou por uma evolução estrutural significativa: a transição do **Modelo V1 (Legacy)**, centrado na figura isolada do abrigo, para o **Modelo V2 (Moderno)**, um modelo relacional robusto centrado no agregado de **Contas e Perfis Multi-Perfil** com suporte a múltiplos papéis (`USER`, `SHELTER`, `ADMIN`), catálogo avançado de pets (`pet_v2`), galeria de imagens ordenada e fluxo completo de adoção.

---

## 🏗️ Princípios de Modelagem de Dados

1. **Chaves Primárias UUID:** Todas as tabelas utilizam identificadores universais únicos (`UUID`), prevenindo enumeração sequencial e facilitando integrações distribuídas.
2. **Separação entre Identidade (`account`) e Papel (`profile`):** Uma conta autenticável possui credenciais únicas (e-mail e senha) e pode possuir múltiplos perfis associados (ex.: um usuário pode ser adotante `USER` e simultaneamente membro de um abrigo `SHELTER`).
3. **Auditoria Padronizada:** Campos temporais padronizados em snake_case (`creation_date`, `updated_date`, `deletion_date`) para rastreabilidade de lifecycle.
4. **Validações de Integridade em Dupla Camada:**
   - **Banco de Dados (PostgreSQL):** Chaves estrangeiras com `ON DELETE RESTRICT` ou `CASCADE`, constraints `NOT NULL`, e `CHECK constraints` para enums.
   - **Camada JPA:** Validações de invariantes via anotações `@PrePersist` / `@PreUpdate` e Bean Validation no Java.
5. **Idempotência em Migrações Flyway:** Scripts SQL construídos com blocos transacionais seguros (`DO $$`) para permitir execuções repetidas sem efeitos colaterais.

---

## 🗺️ Diagrama Entidade-Relacionamento — Modelo V2 (Moderno)

```mermaid
erDiagram
    account {
        UUID account_id PK "Identificador único da conta"
        varchar email UK "E-mail de login (único)"
        varchar password "Hash BCrypt da senha"
        boolean is_verified "E-mail confirmado (SCOPE_VERIFIED)"
        timestamp creation_date "Data de criação"
        timestamp updated_date "Data de atualização"
    }

    profile {
        UUID profile_id PK "Identificador único do perfil"
        UUID account_id FK "Vínculo com a conta"
        varchar name "Nome de exibição ou Razão Social"
        varchar profile_type "USER | SHELTER | ADMIN"
        boolean is_deleted "Exclusão lógica (soft delete)"
        timestamp creation_date "Data de criação"
        timestamp updated_date "Data de atualização"
    }

    address {
        UUID address_id PK "Identificador do endereço"
        UUID profile_id FK "Perfil associado"
        varchar street "Logradouro"
        varchar number "Número"
        varchar city "Cidade"
        varchar state "Estado (UF)"
        varchar zip_code "CEP"
        decimal latitude "Coordenada Latitude"
        decimal longitude "Coordenada Longitude"
    }

    pet_v2 {
        UUID pet_v2_id PK "Identificador do pet V2"
        UUID profile_id FK "Guardião responsável (SHELTER / USER)"
        varchar name "Nome do animal"
        varchar species "DOG | CAT"
        varchar gender "MALE | FEMALE"
        int approximate_age "Idade aproximada (em meses ou anos)"
        date age_report_date "Data de referência do registro da idade"
        decimal size "Porte / Tamanho"
        decimal weight "Peso estimado (kg)"
        boolean neutered "Castrado?"
        boolean is_for_adoption "Disponível para adoção?"
        text description "Histórico e descrição"
        timestamp creation_date "Data de cadastro"
        timestamp updated_date "Data de atualização"
    }

    image {
        UUID image_id PK "Identificador da imagem"
        UUID profile_id FK "Avatar do perfil (opcional XOR)"
        UUID pet_v2_id FK "Foto do pet V2 (opcional XOR)"
        varchar file_path "URL ou caminho de armazenamento"
        int display_order "Ordem de exibição (0 = foto de capa)"
        boolean is_avatar "Flag indicativa de avatar"
        timestamp creation_date "Data de upload"
    }

    adoption_request_v2 {
        UUID adoption_request_v2_id PK "Identificador do pedido"
        UUID pet_v2_id FK "Pet solicitado"
        UUID adopter_profile_id FK "Perfil do adotante"
        UUID pet_guardian_profile_id FK "Perfil do guardião / abrigo"
        UUID adoption_questionnaire_id FK "Questionário preenchido"
        varchar current_status "Status atual do processo"
        timestamp creation_date "Data do pedido"
    }

    adoption_status_history {
        UUID status_id PK "Identificador do histórico"
        UUID adoption_request_v2_id FK "Pedido de adoção"
        UUID profile_id FK "Autor da mudança de status"
        varchar adoption_status "Status (CHECK constraint)"
        text comments "Observações da mudança"
        timestamp creation_date "Data do evento"
    }

    adoption_post_follow_up {
        UUID follow_up_id PK "Identificador do acompanhamento"
        UUID adoption_request_v2_id FK "Adoção concluída"
        UUID profile_id FK "Avaliador / Guardião"
        varchar adaptation_status "IN_PROGRESS | ADAPTED | STRUGGLING | RETURNED"
        text report "Relatório de adaptação do animal"
        timestamp creation_date "Data do relatório"
    }

    account ||--o{ profile : "possui 1..N"
    profile ||--o{ address : "possui 0..N"
    profile ||--o{ pet_v2 : "é guardião de 0..N"
    profile ||--o{ image : "possui avatar (XOR)"
    pet_v2 ||--o{ image : "possui galeria de fotos (XOR)"
    pet_v2 ||--o{ adoption_request_v2 : "recebe pedidos"
    profile ||--o{ adoption_request_v2 : "solicita como adotante"
    adoption_request_v2 ||--o{ adoption_status_history : "possui histórico"
    adoption_request_v2 ||--o{ adoption_post_follow_up : "possui relatórios pós-adoção"
```

---

## 🧩 Detalhamento das Entidades e Regras de Integridade

### 1. `ImageEntity` e a Constraint XOR
A tabela `image` atua como repositório polimórfico de mídia. Para garantir integridade estrita:
- Uma imagem **deve** pertencer a um `profile` (avatar) OU a um `pet_v2` (galeria do animal), **mas nunca a ambos e nunca a nenhum**.
- Essa regra é validada na entidade JPA via método `@PrePersist` / `@PreUpdate`:
  ```java
  @PrePersist
  @PreUpdate
  private void validateExclusiveRelationship() {
      boolean hasProfile = this.profile != null;
      boolean hasPet = this.petV2 != null;
      if (hasProfile == hasPet) {
          throw new DomainException("Image must be associated with either a Profile or a PetV2, but not both or neither.");
      }
  }
  ```
- O atributo `display_order` (`nullable = false`) estabelece a ordem da galeria. O registro com `display_order = 0` é automaticamente selecionado como `coverImageUrl` no resumo de listagem (`GET /v2/pets`).

### 2. `PetV2Entity` e Rastreabilidade Temporal de Idade
- O campo `approximate_age` armazena a idade no momento do cadastro.
- O campo `age_report_date` é preenchido automaticamente com `LocalDate.now()` pelo serviço de domínio. Isso permite que a aplicação calcule a idade aproximada atualizada em tempo de execução sem necessitar de rotinas batch de atualização diária.

### 3. Enums e CHECK Constraints (Milestone 4)
- **`AdaptationStatusEnum`:** Padronizado com 4 estados (`IN_PROGRESS`, `ADAPTED`, `STRUGGLING`, `RETURNED`) com validação no PostgreSQL via migration `V20260827_2`.
- **`adoption_status_history`:** Coluna padronizada para `adoption_status` com CHECK constraint via migration `V20260827_3`.
- **`ShelterMemberEntity`:** Correção do typo de auditoria `enty_date` → `entry_date` via migration `V20260827_1`.

---

## 📜 Histórico de Migrações Flyway

As migrações do banco de dados residem em `src/main/resources/db/migration/`:

| Versão | Descrição | Objetivo |
|---|---|---|
| `V1__init_schema.sql` | Criação do schema inicial V1 | Tabelas legadas `shelter`, `pet`, `pet_image`, `adoption_request` |
| `V2__init_schema_v2.sql` | Criação das tabelas do Modelo V2 | Tabelas `account`, `profile`, `address`, `pet_v2`, `image`, `adoption_request_v2` |
| `V20260827_1__fix_shelter_member_audit_columns.sql` | Correção de colunas de auditoria | Renomeia `enty_date` → `entry_date` e padroniza `creation_date`/`updated_date` |
| `V20260827_2__add_adaptation_status_check_constraint.sql` | CHECK Constraint em `adoption_post_follow_up` | Valida estados `IN_PROGRESS`, `ADAPTED`, `STRUGGLING`, `RETURNED` |
| `V20260827_3__fix_adoption_status_history_column_name.sql` | Padronização em `adoption_status_history` | Renomeia `status_name` → `adoption_status` com CHECK constraint |
| `V20260827_4__backfill_pet_to_pet_v2.sql` | Script idempotente de migração de dados | Transfere dados de `shelter`/`pet` legados para `profile`, `pet_v2` e `image` |

---

## 🔄 Script de Backfill Idempotente (`V20260827_4`)

Para garantir uma migração suave sem perda de dados históricos, a migration `V20260827_4` executa um bloco anônimo transacional (`DO $$`) no PostgreSQL:

1. Localiza registros em `shelter` e cria contas/perfis correspondentes no V2 (se ainda não existirem).
2. Converte registros da tabela legada `pet` para `pet_v2`, associando ao `profile_id` correto do guardião.
3. Transfere URLs de `pet_image` para a tabela `image`, definindo `display_order = 0` para a primeira imagem.
4. O script é 100% idempotente (pode ser executado repetidas vezes sem duplicar linhas ou lançar violações de chave primária).