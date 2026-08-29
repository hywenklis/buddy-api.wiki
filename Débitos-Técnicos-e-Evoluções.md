Este documento registra o status de evolução arquitetural, as refatorações concluídas e os **débitos técnicos mapeados** da **Buddy API**, servindo como guia de governança e roadmap para colaboradores do projeto.

---

## 🏆 Evoluções e Refatorações Concluídas

A tabela abaixo resume as melhorias estruturais implementadas recentemente no ecossistema:

| Item / Refatoração | Módulo / Escopo | Status | Benefício Alcançado |
|---|---|---|---|
| **API REST Pets V2 (`/v2/pets`)** | `buddy-api` (Milestone 5) | 🟢 Concluído | Nova API REST com `PageResponse<T>`, galeria de imagens ordenada por `display_order`, autorização IDOR e suporte a multi-perfil. |
| **Decomposição Modular de Specifications** | `buddy-api.domains.pet` | 🟢 Concluído | `PetV2Specifications` decomposta em 4 classes especializadas (`Basic`, `Text`, `Metric`, `Relationship`) e fachada limpa (< 30 linhas). |
| **Consistência de Modelo & JPA (M4)** | `buddy-api` (Milestone 4) | 🟢 Concluído | Validação XOR de `ImageEntity` via `@PrePersist`, CHECK constraints e migrations Flyway `V20260827_1`, `V20260827_2` e `V20260827_3`. |
| **Script de Backfill Idempotente** | `db.migration` (`V20260827_4`) | 🟢 Concluído | Migração automática e transacional de dados legados (`shelter`/`pet`) para o Modelo V2. |
| **CORS Nativo & Remoção de UUIDs de Origem** | `commons.security` | 🟢 Concluído | Eliminação de `auth.allowed-origins` e `X-Origin-Code` em favor do CORS nativo do Spring (`BuddySecurityProperties`). |
| **Rate Limiting Distribuído (Bucket4j)** | `commons.ratelimit` | 🟢 Concluído | Proteção contra ataques de força bruta e DoS em endpoints sensíveis com Redis distribuído. |
| **Resiliência com Resilience4j** | `commons.security` | 🟢 Concluído | `@Retry` com backoff exponencial e métodos de fallback no `TokenBlocklistService`. |
| **Consistência ACID Pós-Commit** | `domains.account` | 🟢 Concluído | Revogação de tokens no Redis via `@TransactionalEventListener(phase = AFTER_COMMIT)` em alteração e reset de senha. |
| **Erradicação de `any()` e Comentários em Testes** | `src/test/java` | 🟢 Concluído | Padronização rigorosa de TDD com dados aleatórios dinâmicos, `eq(...)`, `argThat(...)` tipado e 100% de cobertura. |
| **Hardening de CI/CD e Scorecard** | `.github/workflows` | 🟢 Concluído | SHA pinning de 40 chars em Actions, `permissions: read-all`, governança `codecov.yml` e Codecov Action v5. |

---

## 📋 Débitos Técnicos Ativos & Roadmap

| ID | Débito Técnico | Prioridade | Impacto | Solução Proposta |
|---|---|---|---|---|
| **DT-001** | **Depreciação e Remoção Total do Modelo V1** | Média | Complexidade residual de código legado | Após migração completa do frontend para os endpoints `/v2/*`, purgar controladores legados (`/v1/pets`, etc.), entidades V1 e dropar tabelas legadas via Flyway. |
| **DT-002** | **Inversão de Dependência do `EmailSender` (DIP)** | Baixa | Acoplamento leve de domínio à integração Feign | Criar interface `NotificationPort` no domínio `account` e implementar o adaptador na camada `integrations`. |
| **DT-003** | **Otimização de Concorrência para Virtual Threads (Loom)** | Baixa | Pinning potencial de threads em `synchronized` | Substituir blocos `synchronized(tokenLock)` no `ManagerService` por `ReentrantLock` com `tryLock()` não bloqueante. |
| **DT-004** | **Migração de Enums Residuais de Commons para Domínio** | Baixa | Organização de pacotes | Mover enums de domínio restantes em `commons.enums` para seus respectivos pacotes de domínio (`domains.pet.enums`). |

---

## 🛠️ Como Contribuir com um Débito Técnico

1. Escolha um item da tabela de **Débitos Técnicos Ativos**.
2. Abra uma issue ou consulte a [especificação técnica](https://github.com/hywenklis/buddy-api/issues).
3. Siga rigorosamente os [Padrões de Testes e Qualidade](Padroes-de-Testes-e-Qualidade).
4. Submeta seu Pull Request com cobertura 100% e build `./gradlew clean build` validado sem alertas.
