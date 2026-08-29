# 📋 Débitos Técnicos e Roadmap Arquitetural

Este documento registra os marcos de refatoração concluídos e o backlog priorizado de débitos técnicos da **Buddy API**.

---

## 🏆 Refatorações Recentes Concluídas

| Refatoração | Impacto | Status |
|---|---|---|
| **Pets V2 REST API (`/v2/pets`)** | Nova API REST com `PageResponse<T>`, galeria ordenada e autorização IDOR. | 🟢 Concluído |
| **Specifications Modulares** | Decomposição de `PetV2Specifications` em 4 classes especializadas (`Basic`, `Text`, `Metric`, `Relationship`). | 🟢 Concluído |
| **Consistência de Modelo (M4)** | Validação XOR de `ImageEntity` via `@PrePersist`, CHECK constraints e migrations Flyway `V20260827_1` a `V20260827_3`. | 🟢 Concluído |
| **Script de Backfill Idempotente** | Migração automática de dados legados para o schema V2 (`V20260827_4`). | 🟢 Concluído |
| **CORS Nativo & Rate Limiting** | Eliminação de `auth.allowed-origins`, CORS nativo do Spring e Bucket4j distribuído no Redis. | 🟢 Concluído |
| **Resiliência e Consistência Transacional** | Resilience4j `@Retry` no Redis e revogação de tokens via `@TransactionalEventListener(AFTER_COMMIT)`. | 🟢 Concluído |
| **Padronização Rigorosa de Testes** | Erradicação de comentários de fase, dados fixos e `any()` em mocks, com 100% de cobertura. | 🟢 Concluído |

---

## 📋 Backlog de Débitos Técnicos Ativos

| ID | Descrição | Prioridade | Solução |
|---|---|---|---|
| **DT-001** | **Depreciação e Purga do Modelo V1** | Média | Remover controladores, serviços e tabelas legadas V1 (`shelter`, `pet`, `pet_image`) após migração total dos consumidores. |
| **DT-002** | **Inversão de Dependência no EmailSender (DIP)** | Baixa | Criar interface `NotificationPort` no domínio `account` e desacoplar de `ManagerService`. |
| **DT-003** | **Otimização de Concorrência para Virtual Threads (Loom)** | Baixa | Substituir blocos `synchronized(tokenLock)` no `ManagerService` por `ReentrantLock` com `tryLock()` não bloqueante. |
| **DT-004** | **Realocação de Enums de Commons para Domínio** | Baixa | Mover enums de negócio residuais em `commons.enums` para seus respectivos pacotes de domínio (`domains.pet.enums`). |
