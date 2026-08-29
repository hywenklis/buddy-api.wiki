# Cache, Serialização e Resiliência

O Buddy API utiliza o Redis 7 como camada de cache de leitura, armazenamento temporário de tokens efêmeros e lista de revogação de sessões. A configuração foi projetada para prevenir falhas de desserialização polimórfica, eliminar contenção de threads e manter consistência com o banco PostgreSQL.

## 1. Segurança de Desserialização no Jackson

Serializadores genéricos de Redis com polimorfismo irrestrito abrem espaço para execução remota de código (RCE) caso dados arbitrários sejam injetados no cache.

Na classe `CacheConfig` (`com.buddy.api.commons.configurations.cache`), o `RedisCacheManager` utiliza um `ObjectMapper` configurado com `BasicPolymorphicTypeValidator` restrito:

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

### Serialização de Records no Java
No modo `NON_FINAL`, o Jackson omite a propriedade `@class` em classes declaradas como `final`. Como Records no Java são final por definição, a recuperação de um record sem anotação explícita retorna um `LinkedHashMap`, disparando `ClassCastException`.

Para os records cacheados (como `TermsVersionDto`), a anotação `@JsonTypeInfo` é declarada explicitamente no record:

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

## 2. Encerramento Gracioso do Lettuce (Shutdown)

O driver Lettuce gerencia pools de threads do Netty para executar I/O assíncrono. Sem o descarte explícito no shutdown do Spring, essas threads podem vazar durante o encerramento do processo:

```java
@Bean(destroyMethod = "shutdown")
public RedisClient bucket4jRedisClient() {
    return RedisClient.create(RedisURI.create(redisHost, redisPort));
}
```

O atributo `destroyMethod = "shutdown"` instrui o Spring Framework a fechar as conexões ativas primeiro e, em seguida, destruir as thread pools do Netty.

## 3. Consistência Dual-Write via Eventos Pós-Commit

Quando um fluxo precisa atualizar o banco de dados relacional e revogar tokens no Redis (por exemplo, na redefinição de senha ou troca autenticada), disparar a chamada do Redis no meio da transação do banco causa inconsistência: se o PostgreSQL fizer rollback após o Redis ser alterado, o estado fica dessincronizado.

A solução adotada utiliza o `ApplicationEventPublisher` e `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`:

1. O serviço de domínio (`ResetPasswordServiceImpl`) persiste a alteração no PostgreSQL dentro da transação e publica o evento `PasswordResetEvent`.
2. O listener só executa após o commit ser confirmado no banco:

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void handlePasswordReset(PasswordResetEvent event) {
    tokenBlocklistService.revokeAllUserTokens(event.getEmail());
}
```

## 4. Resiliência com Resilience4j no TokenBlocklistService

Operações de rede contra o Redis podem sofrer com timeouts momentâneos. O `TokenBlocklistService` é protegido com a anotação `@Retry(name = "tokenBlocklist")`:

- Executa até 3 tentativas com backoff exponencial (500ms inicial, multiplicador 2x).
- Caso o Redis permaneça indisponível após todas as tentativas, o método de fallback registra log de erro estruturado sem interromper a execução do fluxo principal da aplicação.
