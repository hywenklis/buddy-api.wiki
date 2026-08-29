# 🐾 Buddy API — Documentação Técnica da Wiki

Bem-vindo à wiki técnica oficial da **Buddy API**, o backend open source da plataforma Buddy voltada para a gestão de abrigos, catálogo de animais e processos de adoção responsável.

Esta wiki documenta **exclusivamente a engenharia da API REST** (`buddy-api`), incluindo arquitetura em camadas por domínio, contratos de endpoints, modelo de dados relacional, infraestrutura de segurança e fluxos de negócio.

---

## 🛠️ Stack Tecnológica

- **Linguagem & Runtime:** Java 21 (LTS)
- **Framework Base:** Spring Boot 4.0.1
- **Gerenciador de Build:** Gradle
- **Banco de Dados Relacional:** PostgreSQL 15 com controle de versões pelo Flyway
- **Cache & Sessão Distribuída:** Redis 7 (Lettuce)
- **Controle de Taxa:** Bucket4j + Redis AOP
- **Tolerância a Falhas:** Resilience4j (@Retry, CircuitBreaker, Fallbacks)
- **Mapeamento de Objetos:** MapStruct (Constructor Injection)
- **Documentação de Contratos:** OpenAPI 3 / Swagger-UI
- **Testes & Qualidade:** JUnit 5, AssertJ, Mockito, Testcontainers (PostgreSQL/Redis), WireMock, JaCoCo (100% de cobertura)

---

## 🗺️ Mapa de Navegação da Wiki

```
buddy-api.wiki/
├── 🌐 Endpoints/                       # Catálogo completo de rotas REST
│   ├── authentication.md               # Login, Refresh Token e Logout
│   ├── accounts.md                     # Cadastro, Senha, Verificação e Reset
│   ├── profiles.md                     # Gestão de perfis (USER, SHELTER, ADMIN)
│   ├── shelters.md                     # Cadastro e vinculação de abrigos
│   ├── pets-v2.md                      # Catálogo V2, PageResponse, filtros e galeria
│   ├── pets-v1-legacy.md               # Endpoints legados V1 e plano de depreciação
│   └── terms.md                        # Consulta e ativação de Termos de Uso
│
├── 🏛️ Architecture/                    # Decisões e padrões de engenharia
│   ├── overview.md                     # Arquitetura em camadas por domínio (Package-by-Domain)
│   ├── authentication-and-security.md  # Spring Security, JWT, CORS nativo e RBAC
│   ├── caching-and-resilience.md       # Redis, Jackson Type-Safety, Bucket4j e AFTER_COMMIT
│   ├── integrations.md                 # Anti-Corruption Layer (ACL) e OpenFeign
│   ├── testing-and-quality.md          # Guardrails de TDD, erradicação de any() e 100% coverage
│   └── technical-debt.md               # Roadmap técnico e registro de débitos
│
├── 🗄️ Schemas/                         # Modelo de dados relacional e entidades JPA
│   ├── account-and-profile.md          # account, profile, address, auditoria
│   ├── pet-v2-and-image.md             # pet_v2, image (XOR constraint) e enums
│   ├── adoption.md                     # adoption_request_v2, questionários, histórico
│   └── legacy-v1.md                    # Schemas legados V1 e migrations de migração
│
└── 🔄 Flows/                            # Diagramas de sequência e fluxos operacionais
    ├── authentication-flow.md          # Ciclo completo de autenticação e revogação
    ├── email-verification-flow.md      # Validação canônica, tokens e SCOPE_VERIFIED
    ├── password-recovery-flow.md       # Esqueci a senha, single-use token e consistência ACID
    ├── password-change-flow.md         # Troca de senha autenticada e revogação Zero-Trust
    └── pets-v2-management-flow.md      # Busca modular, resolução de guardião e IDOR
```

---

## 🚀 Guia de Início Rápido para Desenvolvedores

### Pré-requisitos
- JDK 21 instalado
- Docker e Docker Compose (para Testcontainers e banco local)

### Build e Execução de Testes
```bash
# Executar a suíte de testes com validação estática e relatório JaCoCo
./gradlew clean check jacocoTestReport

# Compilar e gerar pacote da aplicação
./gradlew clean build
```

---

## 📌 Links Rápidos

- [Endpoints de Pets V2](endpoints/pets-v2)
- [Padrões de Testes e Qualidade](architecture/testing-and-quality)
- [Arquitetura da Aplicação](architecture/overview)
- [Autenticação e Segurança](architecture/authentication-and-security)
- [Modelo Relacional V2](schemas/pet-v2-and-image)
