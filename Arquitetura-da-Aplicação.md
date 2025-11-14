# Arquitetura da Aplicação

A arquitetura do Buddy API é uma **Arquitetura em Camadas por Domínio** (Layered Architecture by Domain). Ela é implementada como um **Monolito com Separação por Pacotes** (Package-by-Domain).

Esta abordagem é fortemente inspirada na Arquitetura Hexagonal (Portas e Adaptadores) e na Arquitetura Limpa (Clean Architecture), mas aplicada de forma pragmática e comum em ecossistemas Spring.

O objetivo principal é o mesmo: **isolar a lógica de negócio (o Domínio) das preocupações tecnológicas (Web, Banco de Dados, etc.)**.

## Diagrama da Arquitetura

Este diagrama mostra as camadas e como elas se comunicam. As setas sólidas (`-->`) mostram o fluxo de chamada principal, e as setas pontilhadas (`-.->`) mostram dependências de suporte.

```mermaid
graph TD
    Web("Camada Web (Controllers) com.buddy.api.web")
    
    Domain("Camada de Domínio (Núcleo) Serviços, Entidades e Portas (Interfaces) com.buddy.api.domains")
    
    Integrations("Camada de Integração (Adapters) Clientes Feign, Serviços de Cliente com.buddy.api.integrations")
    
    Commons("Camada 'Commons' (Suporte Técnico) com.buddy.api.commons")

    Web --> Domain
    Domain --> Integrations
    
    Web -.-> Commons
    Domain -.-> Commons
    Integrations -.-> Commons

    style Web fill:#D6EAF8,stroke:#333
    style Domain fill:#F9E79F,stroke:#333
    style Integrations fill:#D5F5E3,stroke:#333
    style Commons fill:#EAECEE,stroke:#333
```



### Diagrama de Contexto do Sistema

```mermaid
graph TD
    subgraph "Clientes"
        adopter("Adotante / Tutor")
        shelter("Abrigo / Guardião")
    end

    subgraph "Sistema Buddy"
        buddy_api("Buddy API Sistema Atual")
    end

    subgraph "Sistemas Externos"
        frontend("Frontend Buddy Client")
        manager_api("Manager API E-mails")
        config_server("Jaiminho Config Server")
        jenkins("Jenkins Deploy")
    end

    adopter -- "Usa" --> frontend
    shelter -- "Usa" --> frontend
    frontend -- "Faz chamadas API" --> buddy_api
    
    buddy_api -- "Envia e-mails via" --> manager_api
    buddy_api -- "Lê configs de" --> config_server
    jenkins -- "Faz deploy de" --> buddy_api

    style buddy_api fill:#F9E79F,stroke:#333
```


#### Divisão de Pacotes
A arquitetura é refletida diretamente na nossa estrutura de pacotes:

1. com.buddy.api.web (Adaptador Primário)
Responsabilidade: Lidar com a tecnologia de "entrada" (HTTP).

Contém os @RestControllers.

Recebe Requests (ex: AccountRequest), valida-os (@Valid) e usa Mappers (MapStruct) para convertê-los em DTOs de domínio.

Chama as Portas do domínio para executar a lógica de negócio.

Nunca deve conter lógica de negócio.

2. com.buddy.api.domains (O Núcleo / Hexágono)
Responsabilidade: A lógica de negócio pura e agnóstica de tecnologia.

É dividido por contexto de negócio (ex: account, pet, adoption).

*.services (Interfaces/Portas): Define as "Portas" (ex: FindAccount). Elas são o contrato público do domínio.

*.services.impls (Serviços): A implementação da lógica de negócio. Depende apenas de outras interfaces (Portas), incluindo as de saída.

*.entities e *.repositories: Embora as interfaces do repositório (Portas de Persistência) estejam aqui, a implementação é gerenciada pelo Spring Data JPA (um adaptador).

3. com.buddy.api.integrations (Adaptador Secundário)
Responsabilidade: Lidar com a tecnologia de "saída" para APIs de terceiros (HTTP).

Contém clientes OpenFeign (ex: ManagerClient).

Implementa o padrão Anti-Corruption Layer (ACL), traduzindo as necessidades do domínio em chamadas de API externas e tratando os erros. Veja a página [Integrações (Manager API)](https://www.google.com/search?q=httpsa://github.com/hywenklis/buddy-api/wiki/Integra%C3%A7%C3%B5es-(Manager-API)) para detalhes.

4. com.buddy.api.commons (Núcleo Técnico)
Responsabilidade: Código de infraestrutura compartilhado e agnóstico de negócio.

Contém a hierarquia de exceções (DomainException), configurações (CacheConfig, SecurityConfig), e utilitários (PageableBuilder).