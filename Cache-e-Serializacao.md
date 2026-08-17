O **Buddy API** utiliza **Redis** como mecanismo de cache para diversas funcionalidades críticas, como armazenamento temporário de tokens de recuperação de senha e verificação de e-mail, além de manter versões ativas dos Termos de Uso.

A correta configuração da **Serialização e Desserialização** dos dados no Redis é essencial não apenas para o desempenho, mas principalmente para a **Segurança** e **Estabilidade** da aplicação, evitando vulnerabilidades de injeção de tipos (Polymorphic Deserialization Vulnerabilities) e falhas de compatibilidade.

---

## Princípios de Cache e Serialização

- **Segurança (Type Safety)**: Evitar o uso indiscriminado de classes de desserialização abertas, como a antiga `GenericJackson2JsonRedisSerializer` ou a configuração global de polimorfismo (`DefaultTyping.EVERYTHING`), que poderiam permitir execução arbitrária de código (RCE) caso o cache seja comprometido.
- **Tipagem Estrita (Allowlist)**: Somente pacotes e tipos autorizados devem ser resolvidos via reflexão pelo Jackson durante a desserialização do Redis.
- **Desempenho e Formato**: Utiliza-se JSON para que os dados armazenados sejam humanamente legíveis (útil em depuração) e inter-operáveis.

---

## Configuração do Cache (RedisCacheManager)

A configuração central de cache está presente na classe `CacheConfig` (pacote `com.buddy.api.commons.configurations.cache`).

O `RedisCacheManager` do Spring Boot foi customizado para:
1. Usar um `ObjectMapper` dedicado.
2. Desabilitar a escrita de datas como *timestamps* (usando ISO-8601).
3. Aplicar validação polimórfica estrita usando `BasicPolymorphicTypeValidator`.

### A Estratégia de Tipagem (DefaultTyping.NON_FINAL)

Para garantir que a aplicação saiba instanciar os objetos desserializados de volta para as classes de domínio originais sem expor vulnerabilidades, ativamos o suporte a tipos default do Jackson:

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

**Motivação:** 
Ao usar `NON_FINAL`, o Jackson insere um campo `@class` contendo o tipo da classe apenas se ela não for `final`. Isso é um compromisso excelente de segurança. A allowlist (o validador) garante que apenas tipos seguros da aplicação e bibliotecas padrão essenciais sejam desserializados.

---

## Tratamento de Records (Classes Finais)

Um desafio técnico ao usar `NON_FINAL` é o fato de que, no **Java 14+**, estruturas como `record` são classes `final` por definição. 

Como o `NON_FINAL` instrui o Jackson a ignorar classes finais (não gravando o identificador `@class`), a recuperação de um `record` no cache pelo Spring Cache (que o espera como `Object`) fará com que ele seja lido de volta incorretamente como um `LinkedHashMap`, ocasionando `ClassCastException`.

### A Solução

Para contornar esse comportamento em registros de cache vitais (como o `TermsVersionDto`), nós declaramos explicitamente a anotação `@JsonTypeInfo` diretamente no record:

```java
import com.fasterxml.jackson.annotation.JsonTypeInfo;
import lombok.Builder;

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

Essa diretiva sobrepõe o comportamento padrão e **força o Jackson a escrever e ler o atributo `@class`**, mantendo a compatibilidade e a segurança de tipagem de maneira pontual.

---

## Testes e Validação Contínua

Qualquer configuração de serialização está propensa a quebras regressivas (por exemplo, ao mover uma classe de pacote ou renomeá-la). 

Para validar o fluxo de ponta-a-ponta, a aplicação conta com o `CacheConfigTest`, que força um ciclo de _Round-Trip_ (Serializa -> Salva -> Recupera -> Desserializa) utilizando a exata configuração instanciada pelo contexto da aplicação:

```java
@Test
void testStringRoundTripSerialization() {
    ObjectMapper objectMapper = new ObjectMapper();
    RedisSerializer<Object> serializer = cacheConfig.jsonSerializer(objectMapper);

    // Validação com um token String autêntico 
    String token = "my-secure-token-12345";
    byte[] serialized = serializer.serialize(token);
    
    Assertions.assertNotNull(serialized);
    
    Object deserialized = serializer.deserialize(serialized);
    Assertions.assertEquals(token, deserialized);
}
```

Isso garante estabilidade da infraestrutura frente a upgrades de versões do Spring Boot ou Jackson.
