O **Buddy API** adota uma **Arquitetura em Camadas por Domínio** (Layered Architecture by Domain), implementada como um **Monolito com Separação por Pacotes** (Package-by-Domain). Essa abordagem é inspirada na **Arquitetura Hexagonal** (Portas e Adaptadores) e na **Arquitetura Limpa** (Clean Architecture), adaptadas de forma pragmática para o ecossistema **Spring Boot**.

O objetivo principal é **isolar a lógica de negócio** (o Domínio) das camadas tecnológicas, como interfaces web, persistência de dados e integrações externas, promovendo modularidade, testabilidade e manutenção.

---

## Princípios da Arquitetura

- **Separação de Responsabilidades**: Cada camada tem uma função específica, garantindo que a lógica de negócio permaneça independente de tecnologias externas.
- **Inversão de Dependências**: Todas as dependências apontam para o Domínio, que é o núcleo da aplicação.
- **Modularidade**: A separação por pacotes reflete contextos de negócio (ex.: `account`, `pet`, `adoption`), facilitando a evolução para microsserviços, se necessário.
- **Pragmatismo**: A implementação equilibra os conceitos teóricos da Arquitetura Hexagonal e Limpa com as conveniências do Spring Boot.

---

## Diagrama da Arquitetura Interna

O diagrama abaixo ilustra as camadas da aplicação e suas interações. As **setas sólidas** (`→`) representam o fluxo principal de chamadas, enquanto as **setas pontilhadas** (`⤍`) indicam dependências de suporte.

```mermaid
graph TD
    subgraph Camada_de_Adaptadores_Primarios
        Web[Camada Web @RestController com.buddy.api.web]
    end
    subgraph Camada_de_Dominio_Nucleo
        Domain[Domínio Serviços, Entidades, Portas com.buddy.api.domains]
    end
    subgraph Camada_de_Adaptadores_Secundarios
        Integrations[Integrações @FeignClient, @Service com.buddy.api.integrations]
    end
    subgraph Camada_de_Suporte
        Commons[Commons Infraestrutura Técnica com.buddy.api.commons]
    end

    Web -->|Chama| Domain
    Domain -->|Usa| Integrations
    Web -->|Depende| Commons
    Domain -->|Depende| Commons
    Integrations -->|Depende| Commons

    style Web fill:#D6EAF8,stroke:#333
    style Domain fill:#F9E79F,stroke:#333
    style Integrations fill:#D5F5E3,stroke:#333
    style Commons fill:#EAECEE,stroke:#333
```

### Explicação do Diagrama
- **Camada Web**: Recebe requisições HTTP e as converte em chamadas ao Domínio.
- **Domínio**: Contém a lógica de negócio, incluindo serviços, entidades e interfaces (Portas).
- **Integrações**: Gerencia comunicações com sistemas externos via clientes HTTP (ex.: Feign).
- **Commons**: Fornece infraestrutura técnica compartilhada, como exceções e configurações.

---

## Diagrama de Contexto do Sistema

O diagrama de contexto mostra como o **Buddy API** interage com clientes e sistemas externos.

```mermaid
graph TD
    subgraph Clientes
        Adopter[Adotante/Tutor]
        Shelter[Abrigo/Guardião]
    end
    subgraph Sistema_Buddy
        BuddyAPI[Buddy API Sistema Atual]
    end
    subgraph Sistemas_Externos
        Frontend[Frontend Buddy Client]
        ManagerAPI[Manager API E-mails]
        ConfigServer[Jaiminho Config Server]
        Jenkins[Jenkins Deploy]
    end

    Adopter -->|Usa| Frontend
    Shelter -->|Usa| Frontend
    Frontend -->|Chama API| BuddyAPI
    BuddyAPI -->|Envia e-mails| ManagerAPI
    BuddyAPI -->|Lê configurações| ConfigServer
    Jenkins -->|Faz deploy| BuddyAPI

    style BuddyAPI fill:#F9E79F,stroke:#333
    style Frontend fill:#D6EAF8,stroke:#333
    style ManagerAPI fill:#D5F5E3,stroke:#333
    style ConfigServer fill:#D5F5E3,stroke:#333
    style Jenkins fill:#D5F5E3,stroke:#333
    style Adopter fill:#EAECEE,stroke:#333
    style Shelter fill:#EAECEE,stroke:#333
```

### Explicação do Diagrama
- **Clientes**: Adotantes e abrigos interagem via Frontend.
- **Frontend**: Faz chamadas HTTP ao Buddy API.
- **Sistemas Externos**:
  - **Manager API**: Gerencia envio de e-mails.
  - **Jaiminho Config Server**: Fornece configurações dinâmicas.
  - **Jenkins**: Automatiza o deploy do Buddy API.

---

## Estrutura de Pacotes

A organização dos pacotes reflete a arquitetura em camadas e os contextos de negócio:

### 1. `com.buddy.api.web` (Adaptador Primário)
- **Responsabilidade**: Gerenciar a entrada de requisições HTTP.
- **Componentes**:
  - `@RestController`: Controladores que recebem requisições HTTP.
  - **Requests**: Objetos de entrada (ex.: `AccountRequest`) validados com `@Valid`.
  - **Mappers**: Usam MapStruct para converter requisições em DTOs de domínio.
- **Restrições**:
  - Não contém lógica de negócio.
  - Apenas orquestra chamadas ao Domínio via Portas.
- **Exemplo**: Recebe um POST `/accounts`, valida o payload e chama a porta `CreateAccount`.

### 2. `com.buddy.api.domains` (Núcleo / Hexágono)
- **Responsabilidade**: Encapsular a lógica de negócio, agnóstica de tecnologia.
- **Subdivisão por Contexto**:
  - Ex.: `account`, `pet`, `adoption`.
- **Componentes**:
  - **Interfaces/Portas** (`*.services`): Contratos públicos, como `FindAccount` ou `CreatePet`.
  - **Implementações** (`*.services.impl`): Lógica de negócio, dependente apenas de Portas.
  - **Entidades** (`*.entities`): Modelos de domínio (ex.: `AccountEntity`, `PetEntity`).
  - **Repositórios** (`*.repositories`): Interfaces de persistência (Portas), implementadas pelo Spring Data JPA.
- **Exemplo**: O serviço `CreateAccountImpl` valida regras de negócio e usa o `AccountRepository` para persistência.

### 3. `com.buddy.api.integrations` (Adaptador Secundário)
- **Responsabilidade**: Gerenciar integrações com sistemas externos.
- **Componentes**:
  - **Clientes Feign** (ex.: `ManagerClient`): Fazem chamadas HTTP a APIs externas.
  - **Serviços de Integração**: Implementam a lógica de comunicação e tratamento de erros.
- **Padrão Utilizado**: **Anti-Corruption Layer (ACL)**, traduzindo dados externos para o formato do Domínio.
- **Exemplo**: O `ManagerClient` envia e-mails via Manager API, mapeando respostas para o modelo interno.
- **Referência**: Veja a [documentação de integrações](https://github.com/hywenklis/buddy-api/wiki/Integra%C3%A7%C3%B5es-(Manager-API)).

### 4. `com.buddy.api.commons` (Núcleo Técnico)
- **Responsabilidade**: Fornecer infraestrutura técnica compartilhada.
- **Componentes**:
  - **Exceções**: Hierarquia de erros (ex.: `DomainException`).
  - **Configurações**: Classes como `CacheConfig` e `SecurityConfig`.
  - **Utilitários**: Ferramentas genéricas, como `PageableBuilder`.
- **Exemplo**: A classe `DomainException` é usada por todas as camadas para lançar erros consistentes.

---

## Benefícios da Arquitetura

- **Manutenibilidade**: A separação clara entre camadas facilita alterações e refatorações.
- **Testabilidade**: A lógica de negócio pode ser testada isoladamente, sem dependência de frameworks.
- **Escalabilidade**: A estrutura por pacotes suporta uma transição futura para microsserviços.
- **Flexibilidade**: Novas integrações ou tecnologias podem ser adicionadas sem impactar o Domínio.

---

## Limitações

- **Complexidade Inicial**: A configuração inicial pode ser mais trabalhosa devido à separação rigorosa.
- **Monolito**: Embora modular, ainda é um monolito, o que pode limitar a escalabilidade horizontal em cenários de alta carga.
- **Curva de Aprendizado**: Desenvolvedores novos podem precisar de tempo para entender a estrutura.

---

## Referências

- [Arquitetura Hexagonal](https://alistair.cockburn.us/hexagonal-architecture/)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Integrações - Manager API](https://github.com/hywenklis/buddy-api/wiki/Integra%C3%A7%C3%B5es-(Manager-API))