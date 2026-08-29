# 🧪 Padrões de Testes e Qualidade Contínua

A **Buddy API** adota uma política inegociável de **TDD Rigoroso** e **Qualidade Contínua**, com meta obrigatória de **100% de cobertura de linhas e branches** no JaCoCo e Codecov.

---

## 🏛️ Guardrails Invioláveis de Código e Testes

### 1. Zero Comentários de Fase
Comentários de etapas de teste (`// Arrange`, `// Act`, `// Assert`, `// Given`, `// When`, `// Then`, `// Setup`, `// Verify`) são **estritamente proibidos**. O código de teste deve ser autoexplicativo, limpo e fluente.

### 2. Geração Dinâmica de Dados de Teste
Strings fixas (como `"John Doe"`, `"user@email.com"`, `"Password123"`) são proibidas em massa de testes para prevenir falsos positivos:
- Strings e textos: `RandomStringUtils.secure().nextAlphabetic(...)` ou test builders.
- E-mails e CPFs: `RandomEmailUtils` e `RandomCpfUtils`.
- Identificadores: `UUID.randomUUID()`.

### 3. Proibição Absoluta de Matchers Permissivos (`any()`)
O uso de matchers genéricos (`any()`, `anyString()`, `anyLong()`, `ArgumentMatchers.any`) em mocks do Mockito é proibido:
- Argumentos escalares e objetos conhecidos: usar `eq(...)` ou instâncias exatas.
- Objetos complexos com propriedades dinâmicas: usar matchers tipados `argThat(...)` com validações explícitas de atributos.

```java
// ❌ PROIBIDO
when(findPetV2.findById(any())).thenReturn(petResponse);

// ✅ CORRETO
when(findPetV2.findById(eq(petId))).thenReturn(petResponse);
```

### 4. Cobertura Integral (100% Lines & Branches)
Todo método novo ou refatorado deve conter suítes cobrindo:
- Cenário de sucesso (Happy Path).
- Cenários de borda (coleções nulas/vazias, limites de ranges numéricos).
- Cenários de erro e exceções de domínio tipadas.

---

## 🔬 Infraestrutura de Testes Integrados

- **Testcontainers:** Execução de instâncias efêmeras reais do **PostgreSQL 15** e **Redis 7** via Docker com `@ServiceConnection`.
- **WireMock:** Simulação de APIs HTTP externas para validação de timeouts, headers e decodificação de payloads.
- **Linters de Qualidade:** Checkstyle, SpotBugs, PMD e JaCoCo integrados ao `./gradlew check`.
