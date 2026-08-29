# 🏛️ Arquitetura da Aplicação — Visão Geral

A **Buddy API** adota uma **Arquitetura em Camadas por Domínio** (Package-by-Domain) estruturada como um **Monolito Modular** com limites estritos inspirados na **Clean Architecture** e **Arquitetura Hexagonal (Portas e Adaptadores)**, balanceadas para o ecossistema moderno **Java 21** e **Spring Boot 4.0.1**.

---

## 📐 Princípios Arquiteturais Centrais

1. **Separação Rígida de Camadas:**
   - **Camada Web (`web`):** Adaptador primário. Gerencia requisições HTTP REST, mapeamento DTO via MapStruct e documentação OpenAPI.
   - **Camada de Domínio (`domains`):** Núcleo agnóstico. Encapsula regras de negócio, serviços, entidades JPA e repositórios.
   - **Camada de Integrações (`integrations`):** Adaptador secundário com Anti-Corruption Layer (ACL) para serviços externos (OpenFeign).
   - **Camada Commons (`commons`):** Infraestrutura técnica transversal (segurança, cache, rate limit, handlers de exceção).
2. **Inversão de Controle e Injeção por Construtor:**
   - Toda dependência é final e injetada via construtor público (`@RequiredArgsConstructor` do Lombok).
   - Interfaces MapStruct configuradas com `injectionStrategy = InjectionStrategy.CONSTRUCTOR`.
3. **Isolamento de Comunicação Inter-Domínio:**
   - Serviços de um domínio não podem acessar diretamente repositórios JPA de outro domínio.
   - Toda interação cruzada ocorre exclusivamente através de interfaces de serviço públicas (ex.: `CreatePetV2Impl` utiliza `FindAccount` e `FindProfile`, nunca repositórios JPA externos).
4. **Imutabilidade e Records:**
   - Todas as classes de Request, Response e o encapsulador de paginação `PageResponse<T>` são Java Records imutáveis.

---

## 🗺️ Diagrama Estrutural da Arquitetura

```mermaid
graph TD
    subgraph Adaptadores_Primarios["Camada Web (@RestController)"]
        Controllers["Controllers REST (ex: PetV2Controller)"]
        WebMappers["MapStruct Mappers (Constructor Injection)"]
        WebRecords["Requests, Responses & PageResponse<T>"]
    end

    subgraph Dominio_Nucleo["Camada de Domínio (Business Core)"]
        ServicePorts["Portas / Interfaces de Serviço (ex: FindAccount, CreatePetV2)"]
        DomainServices["Implementações de Domínio (ex: CreatePetV2Impl)"]
        DomainEntities["Entidades JPA (ex: PetV2Entity)"]
        DomainRepositories["Repositórios JPA & Specifications"]
        DomainEvents["Eventos de Domínio (@TransactionalEventListener)"]
    end

    subgraph Adaptadores_Secundarios["Camada de Integrações (ACL)"]
        ACLService["Anti-Corruption Layer (ex: ManagerService)"]
        FeignClients["Clientes Feign (ex: ManagerClient)"]
    end

    subgraph Infraestrutura_Commons["Camada Commons & Suporte"]
        SecurityConfig["Spring Security (JWT, Cookies, CORS)"]
        RateLimiting["Bucket4j + Redis AOP"]
        Resilience["Resilience4j (@Retry, Fallback)"]
        CacheManager["Redis Cache (Jackson Type-Safety)"]
    end

    Controllers -->|Valida DTO| WebMappers
    Controllers -->|Invoca Porta| ServicePorts
    ServicePorts -.->|Implementada por| DomainServices
    DomainServices --> DomainRepositories
    DomainServices --> DomainEntities
    DomainServices --> DomainEvents
    DomainServices -->|Comunicação Inter-Domínio| ServicePorts
    DomainServices -->|Notificação Externa| ACLService
    ACLService --> FeignClients

    style Adaptadores_Primarios fill:#D6EAF8,stroke:#2980B9,stroke-width:2px
    style Dominio_Nucleo fill:#F9E79F,stroke:#D4AC0D,stroke-width:2px
    style Adaptadores_Secundarios fill:#D5F5E3,stroke:#27AE60,stroke-width:2px
    style Infraestrutura_Commons fill:#EAECEE,stroke:#7F8C8D,stroke-width:2px
```

---

## 📂 Organização de Pacotes em `src/main/java/com/buddy/api/`

- `web/`: Controladores organizados por contexto (`accounts`, `authentication`, `pets/v2`, `profiles`, `shelters`, `terms`).
- `domains/`: Contextos de negócio (`account`, `address`, `adoption`, `audit`, `image`, `pet`, `profile`, `shelter`, `terms`).
- `integrations/`: Adaptadores externos e clientes Feign.
- `commons/`: Configurações de segurança, cache, filtros e utilitários globais.
