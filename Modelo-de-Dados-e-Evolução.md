O **Buddy API** utiliza um banco de dados **PostgreSQL**, gerenciado por **Flyway** para versionamento de esquemas. A evolução do projeto resultou em dois modelos de dados que coexistem atualmente: o **Modelo V1 (Legacy)**, mais simples e centrado em abrigos, e o **Modelo V2 (Atual)**, mais robusto e centrado em contas e perfis. O Modelo V2 é o alvo para todas as novas funcionalidades e representa o futuro da aplicação.

Esta documentação descreve ambos os modelos, seus diagramas ER, e as motivações por trás da transição.

---

## Princípios do Modelo de Dados

- **Flexibilidade**: O Modelo V2 suporta múltiplos tipos de perfis (usuário, abrigo, admin) e cenários complexos de adoção.
- **Escalabilidade**: A estrutura centrada em contas e perfis facilita a adição de novas funcionalidades.
- **Rastreabilidade**: O Modelo V2 inclui histórico de status e acompanhamento pós-adoção para maior transparência.
- **Manutenibilidade**: O uso do Flyway garante migrações controladas e consistentes.

---

## Modelo V1 (Legacy)

O Modelo V1 foi projetado para o caso de uso inicial: conectar abrigos (`shelter`) a pets e gerenciar pedidos de adoção simples. Ele é centrado na entidade `shelter` e possui uma estrutura minimalista.

### Diagrama ER - Modelo V1

```mermaid
erDiagram
    shelter {
        UUID id PK "Identificador do abrigo"
        varchar name_shelter "Nome do abrigo"
        varchar email "E-mail de contato"
        varchar cpf_responsible "CPF do responsável"
    }
    pet {
        UUID id PK "Identificador do pet"
        UUID shelter_id FK "Referência ao abrigo"
        varchar name "Nome do pet"
        varchar specie "Espécie (ex.: cão, gato)"
        varchar gender "Gênero"
    }
    pet_image {
        UUID id PK "Identificador da imagem"
        UUID pet_id FK "Referência ao pet"
        varchar image_url "URL da imagem"
    }
    adoption_request {
        UUID id PK "Identificador do pedido"
        UUID pet_id FK "Referência ao pet"
        UUID shelter_id FK "Referência ao abrigo"
        varchar user_name "Nome do solicitante"
        varchar user_email "E-mail do solicitante"
    }

    shelter ||--o{ pet : "possui"
    pet ||--o{ pet_image : "possui"
    pet ||--o{ adoption_request : "recebe"
    shelter ||--o{ adoption_request : "gerencia"
```

### Características do Modelo V1
- **Simplicidade**: Focado em abrigos como entidade central, com pets vinculados diretamente.
- **Limitações**:
  - Não suporta múltiplos perfis por usuário (ex.: um usuário também ser um abrigo).
  - Pedidos de adoção (`adoption_request`) são básicos, sem suporte a questionários ou rastreamento de status.
  - Não há acompanhamento pós-adoção.
- **Uso Atual**: Mantido para compatibilidade com funcionalidades legadas, mas não recebe novas features.

---

## Modelo V2 (Atual e Futuro)

O Modelo V2 é centrado na entidade `account` como agregado raiz, com `profile` permitindo múltiplos papéis (usuário, abrigo, admin). Ele é mais robusto, suporta fluxos complexos de adoção e inclui rastreamento de status e acompanhamento pós-adoção.

### Diagrama ER - Modelo V2

```mermaid
erDiagram
    account {
        UUID account_id PK "Identificador da conta"
        varchar email "E-mail de autenticação"
        varchar password "Senha criptografada"
        boolean is_verified "Conta verificada?"
    }
    profile {
        UUID profile_id PK "Identificador do perfil"
        UUID account_id FK "Referência à conta"
        varchar name "Nome do perfil"
        varchar profile_type "USER, SHELTER, ADMIN"
        boolean is_deleted "Exclusão lógica"
    }
    address {
        UUID address_id PK "Identificador do endereço"
        UUID profile_id FK "Referência ao perfil"
        varchar street "Rua"
        varchar city "Cidade"
        decimal latitude "Latitude"
        decimal longitude "Longitude"
    }
    pet_v2 {
        UUID pet_v2_id PK "Identificador do pet"
        UUID profile_id FK "Guardião do pet"
        varchar name "Nome do pet"
        varchar species "Espécie"
        boolean is_for_adoption "Disponível para adoção?"
    }
    image {
        UUID image_id PK "Identificador da imagem"
        UUID profile_id FK "Avatar do perfil (opcional)"
        UUID pet_v2_id FK "Foto do pet (opcional)"
        varchar file_path "Caminho do arquivo"
        boolean is_avatar "É avatar do perfil?"
    }
    adoption_questionnaire {
        UUID adoption_questionnaire_id PK "Identificador do questionário"
        boolean has_other_pets "Possui outros pets?"
        varchar motivation "Motivação para adoção"
    }
    adoption_request_v2 {
        UUID adoption_request_v2_id PK "Identificador do pedido"
        UUID pet_v2_id FK "Referência ao pet"
        UUID adopter_profile_id FK "Perfil do adotante"
        UUID pet_guardian_profile_id FK "Perfil do guardião"
        UUID adoption_questionnaire_id FK "Questionário"
    }
    adoption_status_history {
        UUID status_id PK "Identificador do status"
        UUID adoption_request_v2_id FK "Referência ao pedido"
        UUID profile_id FK "Quem alterou o status"
        varchar status_name "Nome do status"
    }
    adoption_post_follow_up {
        UUID follow_up_id PK "Identificador do acompanhamento"
        UUID adoption_request_v2_id FK "Referência ao pedido"
        UUID profile_id FK "Quem criou o relatório"
        text report "Relatório de acompanhamento"
    }

    account ||--o{ profile : "possui"
    profile ||--o{ address : "possui"
    profile ||--o{ pet_v2 : "é guardião de"
    profile ||--o{ image : "possui (avatar)"
    pet_v2 ||--o{ image : "possui (fotos)"
    adoption_request_v2 ||--|| adoption_questionnaire : "contém"
    adoption_request_v2 ||--|| pet_v2 : "é para"
    adoption_request_v2 ||--|| profile : "é solicitado por (adotante)"
    adoption_request_v2 ||--|| profile : "é gerenciado por (guardião)"
    adoption_request_v2 ||--o{ adoption_status_history : "tem"
    adoption_request_v2 ||--o{ adoption_post_follow_up : "tem"
```

### Características do Modelo V2
- **Flexibilidade**: Suporta múltiplos perfis por conta (`profile_type: USER, SHELTER, ADMIN`), substituindo a tabela `shelter` do V1.
- **Robustez**: Inclui questionários de adoção (`adoption_questionnaire`), histórico de status (`adoption_status_history`) e acompanhamento pós-adoção (`adoption_post_follow_up`).
- **Polimorfismo**: A tabela `image` armazena imagens de perfis (avatares) e pets, com um campo `is_avatar` para distinção.
- **Geolocalização**: A tabela `address` inclui coordenadas (`latitude`, `longitude`) para funcionalidades baseadas em localização.
- **Uso Atual**: Base para todas as novas funcionalidades, como fluxos avançados de adoção e verificação de contas.

---

## Comparação: Modelo V1 vs. Modelo V2

| Aspecto                  | Modelo V1 (Legacy)                              | Modelo V2 (Atual)                              |
|--------------------------|------------------------------------------------|-----------------------------------------------|
| **Entidade Central**     | `shelter`                                      | `account` e `profile`                         |
| **Suporte a Perfis**     | Apenas abrigos                                 | Usuários, abrigos e administradores           |
| **Adoção**               | Pedidos simples (`adoption_request`)           | Pedidos complexos com questionários e histórico |
| **Imagens**              | Apenas para pets (`pet_image`)                 | Polimórfica para perfis e pets (`image`)      |
| **Acompanhamento**       | Não suporta                                    | Suporta pós-adoção (`adoption_post_follow_up`) |
| **Geolocalização**       | Não suporta                                    | Suportada via `address`                       |
| **Manutenção**           | Limitada a legado                              | Ativa, com novas funcionalidades              |

---

## Estratégia de Migração

A coexistência dos modelos V1 e V2 é temporária. A migração para o Modelo V2 está em andamento, com as seguintes etapas:

1. **Mapeamento de Dados**:
   - Migrar `shelter` para `account` e `profile` (com `profile_type: SHELTER`).
   - Converter `pet` em `pet_v2`, vinculando ao `profile_id` do guardião.
   - Transferir `pet_image` para `image`, ajustando para o modelo polimórfico.
   - Transformar `adoption_request` em `adoption_request_v2`, incluindo questionários.

2. **Scripts Flyway**:
   - Criar scripts SQL para copiar e transformar dados do Modelo V1 para o Modelo V2.
   - Usar transações para garantir consistência durante a migração.

3. **Refatoração de Código**:
   - Atualizar serviços e controladores para usar apenas o Modelo V2.
   - Depreciar endpoints legados (ex.: `/v1/pets`) e redirecionar para novos endpoints (ex.: `/v2/pets`).

4. **Testes**:
   - Executar testes de integração para validar a migração de dados.
   - Garantir que funcionalidades legadas continuem funcionando até a remoção completa do Modelo V1.

5. **Remoção do Modelo V1**:
   - Após migração completa, dropar tabelas do Modelo V1 via Flyway.

---

## Configuração no Flyway

O Flyway gerencia as migrações do banco de dados com scripts versionados. Exemplo de estrutura:

```bash
src/main/resources/db/migration/
├── V1__create_model_v1.sql        # Criação do Modelo V1
├── V2__create_model_v2.sql        # Criação do Modelo V2
├── V3__migrate_shelter_to_profile.sql  # Migração de shelter para profile
├── V4__migrate_pet_to_pet_v2.sql  # Migração de pet para pet_v2
```

Exemplo de script (`V3__migrate_shelter_to_profile.sql`):

```sql
-- Criar conta para cada shelter
INSERT INTO account (account_id, email, password, is_verified)
SELECT gen_random_uuid(), email, 'TEMP_PASSWORD', true
FROM shelter;

-- Criar perfil para cada shelter
INSERT INTO profile (profile_id, account_id, name, profile_type, is_deleted)
SELECT gen_random_uuid(), a.account_id, s.name_shelter, 'SHELTER', false
FROM shelter s
JOIN account a ON s.email = a.email;
```

---

## Benefícios do Modelo V2

- **Flexibilidade**: Suporta múltiplos tipos de perfis e cenários de uso (ex.: adoção, administração).
- **Rastreabilidade**: Histórico de status e acompanhamento pós-adoção aumentam a transparência.
- **Escalabilidade**: Estrutura modular facilita a adição de novas entidades e funcionalidades.
- **Manutenibilidade**: O uso de Flyway garante migrações seguras e controladas.

---

## Limitações

- **Coexistência Temporária**: A manutenção de dois modelos aumenta a complexidade até a migração completa.
- **Custo de Migração**: A transformação de dados legados exige scripts complexos e testes rigorosos.
- **Performance**: A tabela `image` polimórfica pode exigir índices adicionais para consultas frequentes.

---

## Próximos Passos

- **Concluir Migração**: Finalizar a migração de dados e remover o Modelo V1.
- **Otimização de Consultas**: Criar índices para consultas frequentes em `image` e `adoption_request_v2`.
- **Funcionalidades Avançadas**: Implementar busca por geolocalização usando `latitude` e `longitude` da tabela `address`.
- **Documentação**: Criar guias detalhados para desenvolvedores sobre a interação com o Modelo V2.

---

## Referências

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Flyway Documentation](https://flywaydb.org/documentation/)
- [Entity-Relationship Diagrams with Mermaid](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
- [Buddy API Wiki](https://github.com/hywenklis/buddy-api/wiki)