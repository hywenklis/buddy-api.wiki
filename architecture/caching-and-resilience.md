# ⚡ Arquitetura de Cache, Serialização e Resiliência

A infraestrutura de cache e resiliência da **Buddy API** combina o **Redis 7** (via Lettuce), segurança polimórfica com **Jackson**, controle de taxa com **Bucket4j**, tolerância a falhas com **Resilience4j** e eventos de consistência transacional pós-commit.

---

## 🔒 1. Segurança Jackson contra Desserialização Polimórfica

Para impedir vulnerabilidades de execução arbitrária de código (RCE), o `RedisCacheManager` utiliza um `ObjectMapper` restrito via `BasicPolymorphicTypeValidator` com Allowlist explícita de pacotes:

```java
BasicPolymorphicTypeValidator ptv = BasicPolymorphicTypeValidator.builder()
    .allowIfSubType("com.buddy.api")
    .allowIfSubType("java.util.ArrayList")
    .allowIfSubType("java.util.UUID")
    .allowIfSubType("java.util.HashMap")
    .allowIfSubType("java.time")
    .allowIfSubType("java.lang.String")
    .build();

objectMapper.activateDefaultTyping(ptv, 
    ObjectMapper.DefaultTyping.NON_FINAL, 
    JsonTypeInfo.As.PROPERTY);
```

### Serialização de Records
Java Records cacheados (como `TermsVersionDto`) utilizam `@JsonTypeInfo(use = JsonTypeInfo.Id.CLASS, property = "@class")` para preservar seu tipo original e evitar conversão indevida para `LinkedHashMap`.

---

## ⏱️ 2. Rate Limiting Distribuído (Bucket4j)

- **Algoritmo:** Token Bucket atômico executado via scripts Lua no Redis.
- **Capacidade Padrão:** 10 fichas com reposição contínua.
- **Anotação `@RateLimited`:** Intercepta controladores via AOP, resolvendo a chave pelo IP remoto ou expressão SpEL sobre o e-mail.

---

## 🔄 3. Sincronização Transacional Pós-Commit (`AFTER_COMMIT`)

Para evitar inconsistências de Dual-Write entre o banco relacional (PostgreSQL) e o Redis:
- Métodos de redefinição de senha e alteração autenticada realizam alterações no banco e publicam eventos de domínio (`PasswordResetEvent`, `PasswordChangedEvent`).
- O listener consome os eventos na fase `TransactionPhase.AFTER_COMMIT`, garantindo que a revogação no Redis só aconteça após o commit no banco.

---

## 🛡️ 4. Resiliência com Resilience4j no TokenBlocklistService

O `TokenBlocklistService` conta com política de `@Retry(name = "tokenBlocklist")` com **Backoff Exponencial** (3 tentativas com multiplicador 2x) e métodos de fallback estruturados para absorver picos de latência ou desconexões transitórias do cluster Redis sem quebrar a requisição do usuário.
