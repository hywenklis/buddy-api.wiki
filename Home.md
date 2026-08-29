# 🐾 Buddy API — Wiki Técnica

Bem-vindo à documentação técnica oficial da **Buddy API**, a plataforma open source que conecta abrigos e tutores para promover a adoção responsável de animais.

Esta wiki centraliza as decisões arquiteturais, fluxos de autenticação, catálogo de endpoints, modelo de dados relacional e padrões de qualidade do ecossistema.

---

## 🚀 Visão Geral do Sistema

A **Buddy API** é um backend robusto desenvolvido em **Java 21** e **Spring Boot 4.0.1**, construído com **Gradle** e estruturado em uma **Arquitetura em Camadas por Domínio** (Package-by-Domain) com limites estritos inspirados em Hexagonal e Clean Architecture.

- **Status Atual:** 🟢 Modelo V2 ativo, API REST de Pets V2 concluída, CORS nativo, Rate Limiting distribuído e cobertura de testes em 100%.
- **Repositório:** [`github.com/hywenklis/buddy-api`](https://github.com/hywenklis/buddy-api)
- **Frontend Oficial:** [`github.com/genesluna/buddy-client`](https://github.com/genesluna/buddy-client) (Next.js 15 App Router · FSD)

---

## 📋 Sumário da Documentação

Navegue pelas seções técnicas abaixo:

### 🏛️ Arquitetura e Engenharia
- [Arquitetura da Aplicação](Arquitetura-da-Aplicação) — Organização em camadas por domínio, portas/adaptadores e isolamento de serviços.
- [Modelo de Dados e Evolução](Modelo-de-Dados-e-Evolução) — Schema PostgreSQL, entidades JPA, migrações Flyway e evolução V1 → V2.
- [Cache e Serialização (Redis)](Cache-e-Serializacao) — Configuração Jackson segura, proteção contra polimorfismo, rate limiting distribuído e eventos pós-commit.
- [Padrões de Testes e Qualidade](Padroes-de-Testes-e-Qualidade) — TDD rigoroso, erradicação de `any()`, dados dinâmicos, Testcontainers e 100% de cobertura.
- [Débitos Técnicos e Evoluções](Débitos-Técnicos-e-Evoluções) — Registro de débitos técnicos, status de refatorações e roadmap arquitetural.

### 🔐 Segurança e Autenticação
- [Fluxo de Autenticação e Segurança](Fluxo-de-Autenticação-e-Segurança) — JWT, cookies HttpOnly, CORS nativo, RBAC e proteção de rotas.
- [Fluxo de Recuperação de Senha](Fluxo-de-Recuperação-de-Senha) — Solicitação de token de uso único no Redis, Rate Limiting e eventos de revogação.
- [Fluxo de Troca de Senha Autenticada](Fluxo-de-Troca-de-Senha-Autenticada) — Validação de senha atual, revogação global de tokens e auditoria.
- [Fluxo de Verificação de E-mail](Fluxo-de-Verificação-de-E-mail) — Validação canônica de conta, tokens temporários e envio assíncrono via ACL.

### 🐾 Catálogo e Domínios
- [Catálogo e Endpoints — Pets V2](Catalogo-e-Endpoints-Pets-V2) — Nova API REST `/v2/pets`, `PageResponse<T>`, Specifications modulares, galeria ordenada e autorização IDOR.
- [Integrações (Manager API)](Integrações-(Manager-API)) — Anti-Corruption Layer (ACL), clientes Feign, tratamento de erros e envio de notificações.

---

## 🛠️ Stack Tecnológica

| Componente | Tecnologia / Ferramenta |
|---|---|
| **Linguagem & Runtime** | Java 21 (LTS) |
| **Framework Base** | Spring Boot 4.0.1 |
| **Build & Dependências** | Gradle |
| **Banco de Dados Relacional** | PostgreSQL 15 |
| **Migrações de Schema** | Flyway |
| **Cache & Sessão Distribuída** | Redis (Lettuce) |
| **Rate Limiting** | Bucket4j + Redis AOP |
| **Resiliência & Tolerância a Falhas** | Resilience4j (@Retry, Fallback) |
| **Mapeamento Objeto-DTO** | MapStruct (Constructor Injection) |
| **Documentação de API** | OpenAPI 3 / Swagger-UI |
| **Testes Automatizados** | JUnit 5 · Mockito · AssertJ · Testcontainers · WireMock |
| **Análise Estática & Cobertura** | Checkstyle · PMD · SpotBugs · JaCoCo (100% coverage gate) · Codecov v5 |
