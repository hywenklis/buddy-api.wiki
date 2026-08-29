# Débitos Técnicos e Roadmap

Este documento registra os marcos de refatoração concluídos e a lista priorizada de débitos técnicos da Buddy API.

## Refatorações Concluídas

| Refatoração | Módulo | Descrição do Trabalho Realizado |
|---|---|---|
| **Pets V2 REST API (`/v2/pets`)** | `domains.pet` | Criada API REST com `PageResponse<T>`, galeria ordenada e validação anti-IDOR. |
| **Specifications Modulares** | `domains.pet` | `PetV2Specifications` decomposta em 4 classes especializadas (`Basic`, `Text`, `Metric`, `Relationship`) e uma fachada simples. |
| **Consistência de Modelo (M4)** | `domains.*` | Validação XOR de `ImageEntity` via `@PrePersist`, CHECK constraints e migrations Flyway `V20260827_1` a `V20260827_3`. |
| **Script de Backfill Idempotente** | `db.migration` | Migration `V20260827_4` em bloco `DO $$` transacional migrando dados de `shelter`/`pet` para o V2. |
| **CORS Nativo & Rate Limiting** | `commons.security` | Migrado CORS para `BuddySecurityProperties` e aplicado Bucket4j distribuído em endpoints sensíveis. |
| **Resiliência e Pós-Commit** | `commons` / `domains` | Adicionado `@Retry` Resilience4j no Redis e revogação de tokens via `@TransactionalEventListener(AFTER_COMMIT)`. |
| **Padronização Rigorosa de Testes** | `src/test/java` | Erradicados comentários de fase, dados hardcoded e `any()` em mocks, mantendo 100% de cobertura. |

## Backlog de Débitos Técnicos Ativos

| ID | Débito Técnico | Prioridade | Impacto | Ação Planejada |
|---|---|---|---|---|
| **DT-001** | **Remoção do Modelo Legado V1** | Média | Código legado consumindo espaço | Quando os consumidores migrarem para `/v2/pets`, remover controladores `/v1/pets`, serviços V1 e dropar tabelas legadas via Flyway. |
| **DT-002** | **Inversão de Dependência no EmailSender (DIP)** | Baixa | Acoplamento leve de domínio a integração Feign | Criar interface `NotificationPort` em `domains.account` e implementar o adaptador em `integrations`. |
| **DT-003** | **Concorrência não-bloqueante no ManagerService** | Baixa | Possível pinning em Virtual Threads (Loom) | Trocar blocos `synchronized(tokenLock)` por `ReentrantLock` com `tryLock()` no gerenciamento de tokens externos. |
| **DT-004** | **Mover Enums de Commons para Domínio** | Baixa | Coesão de pacotes | Mover enums de negócio residuais em `commons.enums` para seus respectivos pacotes de domínio (`domains.pet.enums`). |
