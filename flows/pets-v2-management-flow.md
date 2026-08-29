# 🔄 Fluxo — Gestão de Pets V2

Este documento detalha o fluxo de busca com Specifications modulares, criação de pets com resolução de guardião a partir do token e validação anti-IDOR na edição.

---

## 🗺️ Diagrama de Sequência — Busca Paginada (`GET /v2/pets`)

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
    Specs-->>FP: Specification<PetV2Entity> (Composta)
    FP->>Repo: findAll(spec, pageable)
    Repo-->>FP: Page<PetV2Entity>
    FP-->>PC: PageResponse<PetV2Response>
    PC-->>C: 200 OK (PageResponse imutável)
```

---

## 🗺️ Diagrama de Sequência — Criação de Pet com Multi-Perfil (`POST /v2/pets`)

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente HTTP (SHELTER)
    participant PC as PetV2Controller
    participant CP as CreatePetV2 (Service)
    participant FA as FindAccount (Canônico)
    participant FP as FindProfile (Domínio)
    participant Repo as PetV2Repository (JPA)

    C->>PC: POST /v2/pets { name, species, gender, ... } (Token JWT)
    PC->>PC: Extrai accountId do SecurityContextHolder
    PC->>CP: create(dto, accountId)
    CP->>FA: findActiveById(accountId)
    FA-->>CP: AccountEntity (válida e verificada)
    CP->>FP: findActiveShelterProfileByAccountId(accountId)
    FP-->>CP: ProfileEntity (Perfil SHELTER ativo)
    CP->>Repo: save(petV2Entity)
    Repo-->>CP: PetV2Entity persistida
    CP-->>PC: PetV2Response
    PC-->>C: 201 Created
```
