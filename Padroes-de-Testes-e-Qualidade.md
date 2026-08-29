A engenharia de software da **Buddy API** opera sob uma política inegociável de **TDD Rigoroso** e **Qualidade Contínua**. Nenhum código de produção é mesclado na branch principal sem a suíte correspondente de testes automatizados, cobertura integral de linhas/branches e aprovação em todos os linters estáticos.

---

## 🏛️ Guardrails Invioláveis de Testes

### 1. Zero Comentários de Fase
É **estritamente proibido** poluir suítes de testes com comentários redundantes de etapas de teste (`// Arrange`, `// Act`, `// Assert`, `// Given`, `// When`, `// Then`, `// Setup`, `// Verify`). O código deve ser fluente, autoexplicativo e limpo.

### 2. Zero Dados Hardcoded (Geração Dinâmica de Massa de Testes)
Strings fixas (como `"John Doe"`, `"test@email.com"`, `"Password123"`) são proibidas para evitar acoplamento oculto e falsos positivos em asserções.
- **Strings e Textos:** Gerados dinamicamente via `RandomStringUtils.secure().nextAlphabetic(...)` ou builders de teste.
- **E-mails e CPFs:** Gerados via geradores seguros (`RandomEmailUtils`, `RandomCpfUtils`).
- **Identificadores:** Instanciados via `UUID.randomUUID()`.

### 3. Erradicação Absoluta de Matchers Permissivos (`any()`)
O uso de matchers genéricos em mocks do Mockito (`any()`, `anyString()`, `anyLong()`, `anyList()`, `ArgumentMatchers.any`) é **proibido**:
- Para valores escalares e objetos conhecidos: usar sempre `eq(...)` ou a instância exata esperada.
- Para objetos complexos com partes dinâmicas: usar sempre matchers tipados `argThat(...)` com validações explícitas de atributos.

```java
// ❌ PROIBIDO
when(findPetV2.findById(any())).thenReturn(petResponse);

// ✅ CORRETO
when(findPetV2.findById(eq(petId))).thenReturn(petResponse);

// ✅ CORRETO (com validação estrita de contrato)
verify(petV2Repository).save(argThat(entity -> 
    entity.getName().equals(expectedName) &&
    entity.getSpecies().equals(SpeciesEnum.DOG) &&
    entity.getApproximateAge() == 24
));
```

### 4. Meta Obrigatória de 100% de Cobertura de Código
O gate do JaCoCo e do Codecov exige **100% de cobertura de instruções e 100% de cobertura de branches** para qualquer código novo ou refatorado. Todo método deve cobrir:
- Happy Path.
- Edge Cases (listas vazias, valores nulos, limites de ranges).
- Error Paths (exceções tipadas, validações de negócio, recursos não encontrados).

---

## 🧪 Estrutura e Camadas de Testes

A suíte de testes em `src/test/java/com/buddy/api/` é organizada em duas categorias claras:

### 1. Testes Unitários (`units.*`)
- Focados em isolar classes individuais (Services, Mappers, Validators, Utils, Controllers).
- Utilizam **JUnit 5**, **Mockito** e **AssertJ**.
- Execução ultrarrápida em memória sem subir contexto do Spring.

### 2. Testes de Integração (`integrations.*`)
- Focados em validar a integração real entre componentes e infraestrutura.
- Utilizam `@SpringBootTest` com contexto real do Spring Boot.
- **Testcontainers:** Instâncias efêmeras e reais de **PostgreSQL 15** e **Redis 7** executadas via Docker com `@ServiceConnection`.
- **WireMock:** Simulação de chamadas HTTP externas (ex.: `Manager API`) para validar timeouts, status codes e serialização ACL.

---

## 🔍 Ferramentas de Análise Estática

O pipeline de build `./gradlew clean build` executa nativamente um conjunto de analisadores de código:

| Ferramenta | Escopo de Validação |
|---|---|
| **Checkstyle** | Convenções de estilo, indentação, limites de caracteres por linha (< 120 chars) e imports não utilizados. |
| **PMD** | Detecção de code smells, complexidade ciclomática excessiva, variáveis não utilizadas e anti-patterns Java. |
| **SpotBugs** | Análise estática de bytecode para detecção de vulnerabilidades, potenciais `NullPointerException` e vazamentos de recursos. |
| **JaCoCo** | Verificação métrica de cobertura de linhas e branches com geração de relatórios XML para o Codecov. |

---

## 🚀 Como Executar a Suíte Localmente

```bash
# Executar todos os testes com validação estática e relatório JaCoCo
./gradlew clean check jacocoTestReport

# Executar apenas testes unitários
./gradlew test

# Executar build completo de release
./gradlew clean build
```

Se qualquer task falhar ou a cobertura for inferior a 100%, o build quebra imediatamente.
