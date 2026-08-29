# Arquitetura da Aplicação (Visão Geral)

O backend do Buddy API é construído em Java 21 e Spring Boot 4.0.1. A estrutura adota o padrão Package-by-Domain com isolamento em camadas, organizando o código em torno de regras de negócio em vez de tipos técnicos de arquivo.

## Divisão de Camadas e Responsabilidades

O fluxo de dados segue uma direção única, da borda para o núcleo de domínio:

```
[Cliente HTTP] 
      │
      ▼
[web] ───────── Controllers REST, DTOs (Records) e Mappers MapStruct
      │
      ▼
[domains] ───── Interfaces de Serviço (Portas), Implementações, Entidades JPA e Repositórios
      │
      ▼
[integrations] ─ Clientes OpenFeign e Anti-Corruption Layer (ACL)
```

### 1. Camada Web (`com.buddy.api.web`)
- Recebe requisições HTTP REST e aplica validação inicial com Bean Validation (Jakarta Validation).
- Converte DTOs de entrada (`*Request`) para modelos internos de domínio usando interfaces MapStruct.
- Não contém regras de negócio ou cálculos. Sua função é validar contratos, repassar dados para o domínio e devolver a resposta formatada (`*Response` ou `PageResponse<T>`).
- Todas as injeções de dependência são feitas via construtor com campos `final`. Mappers usam `@Mapper(componentModel = "spring", injectionStrategy = InjectionStrategy.CONSTRUCTOR)`.

### 2. Camada de Domínio (`com.buddy.api.domains`)
- Contém a lógica de negócio pura, entidades JPA e contratos de persistência.
- Cada subpacote (`account`, `pet`, `shelter`, `profile`, `adoption`, `terms`) funciona como um módulo isolado.
- **Regra de Isolamento Inter-Domínio:** Um serviço de um domínio nunca injeta repositórios JPA de outro domínio. Quando um fluxo precisa de dados externos (por exemplo, `CreatePetV2Impl` precisando validar se a conta está ativa), a chamada é feita através da interface de serviço pública (`FindAccount`), nunca via `AccountRepository`.

### 3. Camada de Integrações (`com.buddy.api.integrations`)
- Implementa o padrão Anti-Corruption Layer (ACL).
- Isola a aplicação de contratos de APIs externas (como a Manager API para envio de e-mails), traduzindo exceções e estruturas externas para tipos internos do Buddy API.
- Utiliza OpenFeign com decodificadores de erro dedicados (`CustomErrorDecoder`).

### 4. Camada Commons (`com.buddy.api.commons`)
- Infraestrutura técnica transversal: segurança (filtros JWT, CORS), interceptors de rate limit, configuração de cache Redis e handlers globais de erro (`GlobalExceptionHandler`).

## Diagrama da Arquitetura

```mermaid
graph TD
    subgraph WebLayer["Camada Web (com.buddy.api.web)"]
        Controllers["@RestController (ex: PetV2Controller)"]
        Mappers["MapStruct Mappers"]
        Contracts["Records DTO & PageResponse"]
    end

    subgraph DomainLayer["Camada de Domínio (com.buddy.api.domains)"]
        ServiceInterfaces["Portas de Entrada (ex: CreatePetV2, FindAccount)"]
        ServiceImplementations["Domain Services (ex: CreatePetV2Impl)"]
        JPAEntities["Entidades JPA (ex: PetV2Entity)"]
        JPARepositories["Spring Data Repositories & Specifications"]
        DomainEvents["Eventos de Domínio (@TransactionalEventListener)"]
    end

    subgraph IntegrationsLayer["Camada de Integrações (com.buddy.api.integrations)"]
        ACL["ManagerService (ACL)"]
        Feign["ManagerClient (OpenFeign)"]
    end

    subgraph CommonsLayer["Camada Commons (com.buddy.api.commons)"]
        Security["Spring Security (JWT, CORS, Cookies)"]
        RateLimit["Bucket4j + Redis AOP"]
        Cache["RedisCacheManager (Jackson Type-Safety)"]
    end

    Controllers -->|Valida e mapeia| Mappers
    Controllers -->|Chama contrato| ServiceInterfaces
    ServiceInterfaces -.->|Implementado por| ServiceImplementations
    ServiceImplementations --> JPARepositories
    ServiceImplementations --> JPAEntities
    ServiceImplementations --> DomainEvents
    ServiceImplementations -->|Consulta outro contexto| ServiceInterfaces
    ServiceImplementations -->|Notificação externa| ACL
    ACL --> Feign
```

## Decisões Técnicas de Implementação

- **Eliminação de HATEOAS:** O uso de `PagedModel` e `_links` foi removido. Todas as listagens utilizam o record imutável `PageResponse<T>`, contendo array de dados, número da página, total de elementos e flags booleanas (`first`, `last`). Isso reduz o tamanho do payload e simplifica a desserialização pelos clientes HTTP.
- **Injeção Obrigatória por Construtor:** Field Injection (`@Autowired` direto no atributo) é proibido em todo o projeto. Todas as dependências utilizam campos `final` com `@RequiredArgsConstructor` do Lombok.
- **Convenção de Variáveis:** Toda variável local declarada com inferência de tipo deve utilizar `final var`.
- **Eliminação de Estruturas If/Else Aninhadas:** Fluxos condicionais são tratados com Guard Clauses, métodos de validação com retorno antecipado (`early return`) ou pipelines de `Optional`.
