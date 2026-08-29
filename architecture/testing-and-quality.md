# Padrões de Testes e Qualidade Contínua

O desenvolvimento no Buddy API segue TDD rigoroso. Nenhuma alteração é integrada sem testes automatizados correspondentes e aprovação em todos os linters estáticos.

## Regras Obrigatórias de Escrita de Testes

### 1. Sem Comentários de Fase
Comentários de bloco (`// Arrange`, `// Act`, `// Assert`, `// Given`, `// When`, `// Then`, `// Setup`, `// Verify`) são proibidos. O código do teste deve ser autoexplicativo, com separação visual feita apenas por quebras de linha limpas.

### 2. Sem Dados Fixos ou Mágicos
Strings hardcoded (como `"John Doe"`, `"user@email.com"`, `"Password123!"`) geram acoplamento invisível e mascaram bugs.
- Textos e nomes: gerados dinamicamente via `RandomStringUtils.secure().nextAlphabetic(...)` ou builders de teste.
- E-mails: gerados via `RandomEmailUtils`.
- CPFs: gerados via `RandomCpfUtils`.
- IDs: instanciados com `UUID.randomUUID()`.

### 3. Proibição de `any()` em Mocks
O uso de matchers permissivos (`any()`, `anyString()`, `anyLong()`, `anyList()`, `ArgumentMatchers.any`) em stubs do Mockito é proibido:
- Argumentos escalares e instâncias conhecidas: use sempre o valor exato ou `eq(...)`.
- Objetos complexos com propriedades dinâmicas: use `argThat(...)` com validações explícitas de atributos.

```java
// Errado: permissivo, mascara erros de contrato
when(findPetV2.findById(any())).thenReturn(petResponse);

// Correto: argumento estrito
when(findPetV2.findById(eq(petId))).thenReturn(petResponse);

// Correto: matcher tipado validando propriedades críticas
verify(petV2Repository).save(argThat(entity -> 
    entity.getName().equals(expectedName) &&
    entity.getSpecies().equals(SpeciesEnum.DOG) &&
    entity.getApproximateAge() == 24
));
```

### 4. Cobertura Mínima de 100%
O pipeline de build exige 100% de cobertura em linhas e branches monitoradas pelo JaCoCo e Codecov. Todo método deve cobrir o fluxo principal, cenários de borda (listas vazias, valores nulos, limites de ranges numéricos) e exceções esperadas.

## Estrutura das Suítes de Teste

```
src/test/java/com/buddy/api/
├── units/          # Testes unitários isolados (JUnit 5 + Mockito + AssertJ)
└── integrations/   # Testes integrados com Spring Boot Test + Testcontainers
```

- **Testes Unitários:** Execução rápida em memória sem subir contexto do Spring Framework.
- **Testes Integrados:** Utilizam instâncias reais do PostgreSQL 15 e Redis 7 gerenciadas via **Testcontainers** e anotadas com `@ServiceConnection`.

## Comandos de Validação Local

```bash
# Executar suíte completa com linters (Checkstyle, PMD, SpotBugs) e JaCoCo
./gradlew clean check jacocoTestReport

# Executar apenas testes unitários
./gradlew test

# Build completo de produção
./gradlew clean build
```
