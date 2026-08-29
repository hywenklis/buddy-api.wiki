# Fluxos de Gestão de Pets V2

Sequência de busca paginada com Specifications modulares, cadastro com resolução de guardião via JWT e validação de posse contra IDOR.

## 1. Busca Paginada (`GET /v2/pets`)

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP
    participant PC as PetV2Controller
    participant Map as PetV2RequestMapper
    participant FP as FindPetV2 (Service)
    participant Specs as PetV2Specifications (Fachada)
    participant Repo as PetV2Repository (JPA)

    C->>PC: GET /v2/pets?species=DOG&minAge=10&page=0&size=10
    PC->>Map: toCriteriaDto(request)
    Map-->>PC: PetV2SearchCriteriaDto
    PC->>FP: findByCriteria(criteriaDto, pageable)
    FP->>Specs: withCriteria(criteriaDto)
    Specs-->>FP: Specification combinada
    FP->>Repo: findAll(spec, pageable)
    Repo-->>FP: Page de entidades
    FP-->>PC: PageResponse imutável
    PC-->>C: 200 OK
```

## 2. Cadastro com Resolução de Guardião (`POST /v2/pets`)

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP (SHELTER)
    participant PC as PetV2Controller
    participant CP as CreatePetV2 (Service)
    participant FA as FindAccount (Canônico)
    participant FP as FindProfile (Domínio)
    participant Repo as PetV2Repository (JPA)

    C->>PC: POST /v2/pets (dados do animal + JWT)
    PC->>PC: Extrai accountId do SecurityContextHolder
    PC->>CP: create(dto, accountId)
    CP->>FA: findActiveById(accountId)
    FA-->>CP: Valida conta ativa e verificada
    CP->>FP: findActiveShelterProfileByAccountId(accountId)
    FP-->>CP: ProfileEntity (Perfil SHELTER ativo)
    CP->>Repo: save(petV2Entity)
    Repo-->>CP: PetV2Entity persistida
    CP-->>PC: PetV2Response
    PC-->>C: 201 Created
```
