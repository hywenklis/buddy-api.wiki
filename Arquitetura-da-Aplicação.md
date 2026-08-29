O **Buddy API** adota uma **Arquitetura em Camadas por Domínio** (Layered Architecture by Domain), estruturada como um **Monolito Modular com Separação por Pacotes** (Package-by-Domain). Essa abordagem é fundamentada nos princípios da **Arquitetura Hexagonal** (Ports and Adapters) e da **Clean Architecture**, balanceadas de forma pragmática para o ecossistema **Java 21** e **Spring Boot 4.0.1**.

O objetivo central é **isolar rigorosamente a lógica de negócio** (o Domínio) dos detalhes tecnológicos (frameworks, persistência, bibliotecas de serialização e clientes HTTP), garantindo testabilidade determinística, baixo acoplamento e manutenibilidade a longo prazo.

---

## 🏛️ Princípios Arquiteturais Fundamentais

1. **Isolamento e Pureza do Domínio:** A lógica de negócio reside exclusivamente nos serviços e entidades de domínio (`com.buddy.api.domains.*`). Nenhum repositório ou serviço de infraestrutura vaza regras para fora de sua fronteira.
2. **Inversão de Dependências (DIP):** As camadas externas (Web, Integrations, Commons) dependem de contratos públicos e abstrações (Portas/Interfaces) expostas pelo Domínio.
3. **Comunicação Inter-Domínio Estrita:** Um domínio não pode injetar diretamente repositórios JPA de outro domínio. Toda interação entre contextos ocorre exclusivamente através de interfaces de serviço (ex.: `CreatePetV2Impl` utiliza `FindAccount` e `FindProfile`, nunca `AccountRepository` ou `ProfileRepository`).
4. **Imutabilidade e Records:** Contratos de API (Requests, Responses e paginação com `PageResponse<T>`) utilizam Java Records imutáveis.
5. **Constructor Injection Obrigatório:** Eliminação de Field Injection (`@Autowired` em atributos privados) em favor de injeção por construtor (`final` fields com Lombok `@RequiredArgsConstructor` ou interfaces MapStruct com `injectionStrategy = InjectionStrategy.CONSTRUCTOR`).
6. **Sincronização Transacional Confiável:** Operações que afetam múltiplos subsistemas (ex.: PostgreSQL e Redis) utilizam eventos de domínio com `@TransactionalEventListener(phase = AFTER_COMMIT)`, eliminando inconsistências de Dual-Write.

---

## 🗺️ Diagrama da Arquitetura Interna

O diagrama abaixo ilustra o fluxo de controle e as dependências entre camadas:

```mermaid
graph TD
    subgraph Camada_Adaptadores_Primarios["Camada Web (Adaptadores Primários — com.buddy.api.web)"]
        WebControllers["@RestController (ex: PetV2Controller, AuthController)"]
        WebMappers["MapStruct Interfaces (Constructor Injection)"]
        WebContracts["Requests & Responses (Java Records, PageResponse<T>)"]
    end

    subgraph Camada_Dominio_Nucleo["Camada de Domínio (Núcleo de Negócio — com.buddy.api.domains)"]
        DomainPorts["Portas de Entrada (Interfaces de Serviço ex: CreatePetV2, FindProfile)"]
        DomainServices["Implementações de Domínio (ex: CreatePetV2Impl, FindAccountImpl)"]
        DomainEntities["Entidades JPA (ex: PetV2Entity, AccountEntity)"]
        DomainRepositories["Repositórios JPA (ex: PetV2Repository, ProfileRepository)"]
        DomainEvents["Eventos de Domínio (ex: PasswordResetEvent)"]
    end

    subgraph Camada_Adaptadores_Secundarios["Camada de Integrações (Adaptadores Secundários — com.buddy.api.integrations)"]
        FeignClients["Clientes Feign (ex: ManagerClient)"]
        ACLServices["Anti-Corruption Layer (ex: ManagerService)"]
        ErrorDecoders["CustomErrorDecoder & Resiliência"]
    end

    subgraph Camada_Suporte_Infra["Camada Commons & Infraestrutura (com.buddy.api.commons)"]
        Security["Spring Security (JWT, Cookies HttpOnly, CORS)"]
        RateLimit["Rate Limiting AOP (Bucket4j + Redis)"]
        Resilience["Resilience4j (@Retry, CircuitBreakers)"]
        CacheInfra["RedisCacheManager (Jackson Polymorphic Protection)"]
        Exceptions["Hierarquia de Exceções (DomainException, etc.)"]
    end

    WebControllers -->|1. Valida & Mapeia DTO| WebMappers
    WebControllers -->|2. Invoca Porta| DomainPorts
    DomainPorts -.->|Implementada por| DomainServices
    DomainServices -->|3. Persiste & Consulta| DomainRepositories
    DomainServices -->|4. Regras de Entidade| DomainEntities
    DomainServices -->|5. Publica Eventos| DomainEvents
    DomainServices -->|6. Interage com outros domínios via| DomainPorts
    DomainServices -->|7. Dispara Integração| ACLServices
    ACLServices -->|8. HTTP Externo| FeignClients
    
    Camada_Adaptadores_Primarios -->|Aplica Guardrails| Camada_Suporte_Infra
    Camada_Dominio_Nucleo -->|Aplica Guardrails| Camada_Suporte_Infra
    Camada_Adaptadores_Secundarios -->|Aplica Guardrails| Camada_Suporte_Infra

    style Camada_Adaptadores_Primarios fill:#D6EAF8,stroke:#2980B9,stroke-width:2px
    style Camada_Dominio_Nucleo fill:#F9E79F,stroke:#D4AC0D,stroke-width:2px
    style Camada_Adaptadores_Secundarios fill:#D5F5E3,stroke:#27AE60,stroke-width:2px
    style Camada_Suporte_Infra fill:#EAECEE,stroke:#7F8C8D,stroke-width:2px
```

---

## 🌐 Diagrama de Contexto do Sistema

Visão macro das interações entre usuários, frontends, APIs e sistemas externos:

```mermaid
graph LR
    subgraph Usuarios["Usuários Finais"]
        Adopter["🧑 Adotante / Tutor"]
        ShelterUser["🏠 Abrigo / Guardião"]
        AdminUser["🛡️ Administrador"]
    end

    subgraph Frontend["Clientes Web & Mobile"]
        ClientApp["💻 Buddy Client (Next.js 15 · FSD)"]
    end

    subgraph Backend["Buddy API (Spring Boot 4.0.1)"]
        APIGateway["REST API (CORS Nativo, Rate Limit Bucket4j)"]
        AuthModule["Módulo de Autenticação & RBAC"]
        PetV2Module["Módulo de Pets V2 (PageResponse, Specs Modulares)"]
        AccountModule["Módulo de Contas & Perfis Multi-Perfil"]
    end

    subgraph Infraestrutura["Armazenamento & Cache"]
        PostgresDB[("🐘 PostgreSQL 15\n(Flyway Migrations)")]
        RedisCache[("⚡ Redis 7\n(Tokens, Cache, Rate Limit)")]
    end

    subgraph SistemasExternos["Sistemas Externos"]
        ManagerAPI["📧 Manager API (Serviço de E-mails)"]
    end

    Adopter -->|Navega & Adota| ClientApp
    ShelterUser -->|Cadastra Pets & Abrigo| ClientApp
    AdminUser -->|Gerencia & Modera| ClientApp

    ClientApp -->|HTTP + Cookies HttpOnly| APIGateway
    APIGateway --> AuthModule
    APIGateway --> PetV2Module
    APIGateway --> AccountModule

    AuthModule --> PostgresDB
    AuthModule --> RedisCache
    PetV2Module --> PostgresDB
    AccountModule --> PostgresDB

    AuthModule -->|Disparo Assíncrono| ManagerAPI
    AccountModule -->|Notificação de Verificação| ManagerAPI
```

---

## 📦 Estrutura Detalhada de Pacotes

A estrutura do código-fonte em `src/main/java/com/buddy/api/` organiza-se por camadas e contextos funcionais:

### 1. `com.buddy.api.web` (Adaptador Primário Web)
- **Controladores (`*.controllers`):** Recebem requisições HTTP REST, aplicam documentação OpenAPI Swagger (`*ControllerDoc`), validam parâmetros de entrada com Bean Validation (`@Valid`, `@PositiveOrZero`, etc.) e delegam a execução para as portas de serviço de domínio.
- **Requisições & Respostas (`*.requests`, `*.responses`):** Records Java imutáveis representando o contrato de entrada e saída da API.
- **Mapeadores (`*.mappers`):** Interfaces MapStruct com `injectionStrategy = InjectionStrategy.CONSTRUCTOR` responsáveis por converter DTOs web para modelos de domínio e vice-versa.
- **Paginação Padronizada (`PageResponse<T>`):** Record genérico contendo `content`, `page`, `size`, `totalElements`, `totalPages` e flags de paginação (`first`, `last`), substituindo completamente frameworks pesados de HATEOAS.

### 2. `com.buddy.api.domains` (Núcleo de Domínio)
Cada subpacote representa um contexto delimitado de negócio (`account`, `profile`, `pet`, `image`, `terms`, `shelter`, `adoption`):
- **Portas de Serviço (`*.services`):** Interfaces que expõem as capacidades do domínio (ex.: `FindAccount`, `CreatePetV2`, `FindProfile`, `FindImage`).
- **Implementações de Domínio (`*.services.impl`):** Implementam as regras de negócio puras, orquestram persistência e validam invariantes.
- **Entidades JPA (`*.entities`):** Mapeamentos relacionais com convenções estritas (UUIDs como PK, colunas auditáveis em snake_case, `@PrePersist` para validações de integridade).
- **Repositórios JPA (`*.repositories`):** Extensões de `JpaRepository` e `JpaSpecificationExecutor` para consultas estruturadas.
- **Specifications Modulares (`*.specifications`):** Predicados JPA modulares decompostos por responsabilidade única (básicos, texto, métricas, relacionamentos) compostos através de fachadas funcionais.

### 3. `com.buddy.api.integrations` (Adaptador Secundário / ACL)
- **Anti-Corruption Layer (ACL):** Isola os modelos internos da API das estruturas exigidas por provedores externos (como a `Manager API`).
- **Clientes Declarativos (`@FeignClient`):** Interfaces OpenFeign para comunicação HTTP estruturada.
- **Decodificadores de Erro (`CustomErrorDecoder`):** Interceptam respostas 4xx/5xx das APIs externas e convertem em exceções tipadas de integração.

### 4. `com.buddy.api.commons` (Infraestrutura Técnica Compartilhada)
- **Segurança (`*.configurations.security`):** Configuração do Spring Security 6+, `SecurityFilterChain`, `JwtAuthenticationFilter`, `CookieManager`, `BuddySecurityProperties` (CORS nativo).
- **Controle de Taxa (`*.configurations.ratelimit`):** Anotação `@RateLimited`, `RateLimitAspect` (Bucket4j + Redis) com chaves flexíveis (IP / Email).
- **Resiliência (`*.configurations.resilience`):** Políticas de Retry e Circuit Breaker via Resilience4j.
- **Cache Seguro (`*.configurations.cache`):** `CacheConfig` com `RedisCacheManager` e validação polimórfica restrita no Jackson (`BasicPolymorphicTypeValidator`).
- **Tratamento Global de Erros (`*.handlers`):** `GlobalExceptionHandler` (`@RestControllerAdvice`) que padroniza retornos RFC 7807 (`ProblemDetail`) ou payload canônico de erros.

---

## 🎯 Benefícios Arquiteturais Consolidados

- **100% Testabilidade Sem Efeitos Colaterais:** Toda classe de serviço pode ser testada isoladamente com mocks precisos (`eq(...)`, `argThat(...)`) e sem injeção oculta por reflexão.
- **Resistência a Regressões em Queries:** Specifications modulares funcionais eliminam construções frágeis baseadas em strings soltas e queries manuais propensas a `NullPointerException`.
- **Integridade Transacional Dual-Write Zero:** A revogação de tokens no Redis só é executada após o `COMMIT` bem-sucedido no PostgreSQL, prevenindo descompassos de estado.
- **Evolução Fluida V1 → V2:** A criação limpa de endpoints V2 desacoplados permite que o frontend migre gradualmente sem quebrar consumidores legados.