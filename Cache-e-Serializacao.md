O **Buddy API** utiliza o **Redis 7** (via driver Lettuce) como mecanismo centralizado de infraestrutura de alta performance para:
1. **Cache de Dados e Entidades:** Armazenamento de versões ativas dos Termos de Uso (`TermsVersionDto`), configurações e consultas de leitura.
2. **Tokens Temporários e de Uso Único:** Gestão de tokens de recuperação de senha e verificação de e-mail com TTL (Time-To-Live).
3. **Lista de Revogação de Sessão (Token Blocklist):** Invalidação imediata de JWTs revogados no logout e alteração de senha.
4. **Rate Limiting Distribuído:** Controle de taxa de requisições por IP e E-mail via **Bucket4j**.

A arquitetura de cache foi projetada para mitigar vulnerabilidades críticas de desserialização (RCE), garantir consistência transacional com o banco relacional (Dual-Write prevention) e tolerar instabilidades de rede com resiliência.

---

## 🔒 1. Segurança e Serialização Jackson (Polymorphic Deserialization)

### O Desafio de Segurança
Configurações globais de serialização permissivas (como `GenericJackson2JsonRedisSerializer` ou `DefaultTyping.EVERYTHING`) tornam aplicações Java vulneráveis a ataques de execução arbitrária de código (RCE) caso a infraestrutura de cache receba payloads maliciosos.

### A Estratégia de Tipagem Segura (Allowlist + NON_FINAL)
Na classe `CacheConfig` (`com.buddy.api.commons.configurations.cache`), o `RedisCacheManager` utiliza um `ObjectMapper` customizado com **Allowlist Estrita** via `BasicPolymorphicTypeValidator`:

```java
BasicPolymorphicTypeValidator ptv = BasicPolymorphicTypeValidator.builder()
    .allowIfSubType("com.buddy.api")
    .allowIfSubType("java.util.ArrayList")
    .allowIfSubType("java.util.UUID")
    .allowIfSubType("java.util.HashMap")
    .allowIfSubType("java.util.HashSet")
    .allowIfSubType("java.time")
    .allowIfSubType("java.lang.String")
    .build();

objectMapper.activateDefaultTyping(ptv, 
    ObjectMapper.DefaultTyping.NON_FINAL, 
    JsonTypeInfo.As.PROPERTY);
```

### Tratamento de Java Records (Classes Finais)
Como `NON_FINAL` instrui o Jackson a ignorar classes declaradas como `final` (e Records no Java são final por definição), a recuperação de um record sem tipagem explícita retornaria um `LinkedHashMap`, causando `ClassCastException`.

Para contornar esse comportamento em records cacheados (como `TermsVersionDto`), declaramos explicitamente a anotação `@JsonTypeInfo`:

```java
@Builder
@JsonTypeInfo(use = JsonTypeInfo.Id.CLASS, property = "@class")
public record TermsVersionDto(
    UUID termsVersionId,
    String versionTag,
    String content,
    boolean isActive,
    LocalDate publicationDate
) implements Serializable { }
```

---

## ⏱️ 2. Rate Limiting Distribuído com Bucket4j + Redis

O controle de taxa utiliza o algoritmo Token Bucket persistido no Redis via extensão do Bucket4j.

- **Anotação `@RateLimited`:** Aplicada nos métodos dos controladores web.
- **Interceptador AOP (`RateLimitAspect`):** Extrai a chave de identificação (IP do cliente resolvido via `HttpRequestExtractor` ou E-mail da requisição).
- **Consumo Atômico de Fichas:** O Bucket4j executa scripts Lua diretamente no Redis garantindo atomicidade estrita em ambientes com múltiplas instâncias da API.
- **Resposta Padronizada:** Se o bucket estiver vazio, o interceptador retorna imediatamente `HTTP 429 Too Many Requests`.

---

## ⚡ 3. Gerenciamento de Conexão e Shutdown Gracioso (Lettuce)

O driver Lettuce aloca internamente pools de threads Netty para operações assíncronas e I/O não bloqueante. Para evitar vazamento de memória e travamento de threads no encerramento da aplicação:

```java
@Bean(destroyMethod = "shutdown")
public RedisClient bucket4jRedisClient() {
    return RedisClient.create(RedisURI.create(redisHost, redisPort));
}
```

Ao declarar `destroyMethod = "shutdown"`, o Spring Framework garante a ordem correta de encerramento: primeiro encerra as conexões ativas (`close`) e, em seguida, destrói os event loops e thread pools do Netty (`shutdown`).

---

## 🔄 4. Prevenção de Dual-Write com Eventos Pós-Commit

Em fluxos que alteram o banco relacional e necessitam invalidar o cache no Redis (como a redefinição de senha e troca de senha autenticada), acionar a revogação no Redis dentro da transação do banco causa o problema de **Dual-Write Inconsistency** (se o banco der rollback, o Redis já foi alterado indevidamente).

### A Solução via `@TransactionalEventListener`
1. O serviço de negócio (`ResetPasswordServiceImpl`) atualiza o PostgreSQL dentro da transação e publica um evento de domínio (`PasswordResetEvent`).
2. O listener de segurança consome o evento exclusivamente na fase `TransactionPhase.AFTER_COMMIT`:

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void handlePasswordReset(PasswordResetEvent event) {
    tokenBlocklistService.revokeAllUserTokens(event.getEmail());
}
```

Isso garante consistência ACID rigorosa: o Redis só é modificado se o banco comitar com sucesso.

---

## 🛡️ 5. Tolerância a Falhas com Resilience4j (@Retry + Fallback)

O `TokenBlocklistService` conta com proteção do **Resilience4j** contra oscilações de rede transitórias no Redis:

```java
@Retry(name = "tokenBlocklist", fallbackMethod = "fallbackRevokeAllTokens")
public void revokeAllUserTokens(String email) {
    // Comunicação com o Redis
}

public void fallbackRevokeAllTokens(String email, Throwable throwable) {
    log.error("Failed to revoke tokens in Redis for email {} after retries. Reason: {}", 
        email, throwable.getMessage(), throwable);
}
```

A política de retry utiliza **Backoff Exponencial** (3 tentativas com multiplicador 2x), garantindo que picos temporários de latência no Redis não quebrem o fluxo do usuário.
