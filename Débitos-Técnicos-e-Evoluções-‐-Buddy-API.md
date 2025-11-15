Este documento lista os **débitos técnicos** conhecidos do **Buddy API**, suas causas, impactos e propostas de solução. Ele também sugere evoluções arquiteturais para melhorar a manutenibilidade, escalabilidade e robustez da aplicação. Cada item é um ponto de partida para contribuições de refatoração, com explicações detalhadas para orientar desenvolvedores.

---

## Objetivos

- **Reduzir Complexidade**: Eliminar redundâncias e acoplamentos desnecessários.
- **Aumentar Robustez**: Adotar práticas modernas (ex.: QueryDSL, Virtual Threads) para melhorar performance e segurança.
- **Facilitar Manutenção**: Organizar o código de forma coesa e desacoplada.
- **Preparar para Escala**: Garantir que a arquitetura suporte crescimento futuro.

---

## Débitos Técnicos e Propostas de Solução

A tabela abaixo resume os débitos técnicos, suas prioridades, impactos e soluções propostas. Detalhes de cada item seguem após a tabela.

| ID | Débito Técnico | Prioridade | Impacto | Solução Proposta |
|----|----------------|------------|---------|------------------|
| 1  | Unificar Modelos V1 e V2 | Alta | Complexidade de manutenção, duplicação de lógica | Migrar dados e lógicas para V2, remover V1 |
| 2  | Refatorar `PetSpecifications` para QueryDSL | Média | Fragilidade a refatorações, erros em runtime | Reescrever com QueryDSL para buscas type-safe |
| 3  | Mover Enums de Negócio para Domínios | Baixa | Baixa coesão, pacote `commons` poluído | Relocar enums para pacotes de domínio |
| 4  | Inverter Dependência do `EmailSender` (DIP) | Média | Acoplamento do domínio a integrações | Criar interface `NotificationPort` |
| 5  | Otimizar `ManagerService` para Virtual Threads | Alta | Gargalo de performance com Virtual Threads | Substituir `synchronized` por `ReentrantLock` |

---

### 1. Unificar os Modelos de Domínio V1 e V2

- **Débito**: A aplicação mantém dois modelos de dados paralelos:
  - **V1 (Legacy)**: Centrado em `ShelterEntity`, `PetEntity`, `PetImageEntity`.
  - **V2 (Atual)**: Centrado em `AccountEntity`, `ProfileEntity`, `PetV2Entity`, e `Image` (polimórfica).
- **Impacto**:
  - Duplicação de lógica em serviços e repositórios.
  - Sincronização de dados entre V1 e V2 aumenta a complexidade.
  - Carga cognitiva para desenvolvedores que precisam entender ambos os modelos.
- **Solução Proposta**:
  1. Migrar todos os dados do Modelo V1 para o Modelo V2 usando scripts Flyway (ex.: mapear `ShelterEntity` para `ProfileEntity` com `profile_type: SHELTER`).
  2. Atualizar serviços, controladores e especificações (ex.: `PetSpecifications`) para usar apenas o Modelo V2.
  3. Depreciar endpoints V1 e redirecionar para endpoints V2.
  4. Remover entidades V1 e suas migrations Flyway após validação.
- **Benefício**: Código mais simples, manutenção reduzida, e suporte apenas ao modelo moderno.
- **Exemplo de Script Flyway**:
  ```sql
  -- V3__migrate_shelter_to_profile.sql
  INSERT INTO account (account_id, email, password, is_verified)
  SELECT gen_random_uuid(), email, 'TEMP_PASSWORD', true FROM shelter;

  INSERT INTO profile (profile_id, account_id, name, profile_type, is_deleted)
  SELECT gen_random_uuid(), a.account_id, s.name_shelter, 'SHELTER', false
  FROM shelter s JOIN account a ON s.email = a.email;
  ```
- **Prioridade**: Alta, devido ao impacto na manutenção e escalabilidade.

---

### 2. Refatorar `PetSpecifications` (V1) para QueryDSL (V2)

- **Débito**: A classe `PetSpecifications` (Modelo V1) usa a **Criteria API** do JPA, que é complexa e frágil. Nomes de campos (ex.: `"shelter"`) são strings, suscetíveis a erros em refatorações.
- **Impacto**:
  - Código difícil de manter e propenso a erros em runtime.
  - Refatorações no modelo V1 podem quebrar queries silenciosamente.
- **Solução Proposta**:
  1. Migrar a lógica de busca para `PetV2Entity` (Modelo V2).
  2. Reescrever as queries dinâmicas usando **QueryDSL**, que gera classes type-safe (ex.: `QPetV2Entity`).
  3. Configurar o plugin QueryDSL no build (ex.: Maven/Gradle) para gerar classes a partir das entidades.
- **Benefício**: Queries type-safe, legíveis, e seguras contra refatorações, com erros detectados em tempo de compilação.
- **Exemplo de Código**:
  ```java
  // Antes (Criteria API)
  public Specification<PetEntity> byShelter(String shelterName) {
      return (root, query, cb) -> cb.equal(root.get("shelter").get("name_shelter"), shelterName);
  }

  // Depois (QueryDSL)
  QPetV2Entity pet = QPetV2Entity.petV2Entity;
  public Predicate byProfileName(String profileName) {
      return JPAExpressions.selectFrom(pet)
          .where(pet.profile.name.eq(profileName))
          .exists();
  }
  ```
- **Prioridade**: Média, pois depende da migração para o Modelo V2.

---

### 3. Mover Enums de Negócio para seus Domínios

- **Débito**: O pacote `com.buddy.api.commons.enums` mistura enums técnicos (`UniqueType`) com enums de negócio (`AgeRange`, `Gender`, `Species`, `WeightRange`).
- **Impacto**:
  - Baixa coesão no pacote `commons`, que deveria ser agnóstico de negócio.
  - Dificuldade em localizar enums relacionados a domínios específicos.
- **Solução Proposta**:
  1. Mover enums de negócio para seus pacotes de domínio:
     - `AgeRange`, `Gender`, `Species`, `WeightRange` → `com.buddy.api.domains.pet.enums`.
  2. Atualizar referências nos serviços, entidades e controladores.
  3. Manter apenas enums técnicos (ex.: `UniqueType`) em `commons`.
- **Benefício**: Maior coesão, organização clara e facilidade de manutenção.
- **Exemplo**:
  ```java
  // Antes
  package com.buddy.api.commons.enums;
  public enum Species { DOG, CAT }

  // Depois
  package com.buddy.api.domains.pet.enums;
  public enum Species { DOG, CAT }
  ```
- **Prioridade**: Baixa, pois o impacto é organizacional e não crítico.

---

### 4. Inverter a Dependência do `EmailSender` (DIP)

- **Débito**: O `EmailSenderImpl` (domínio `account`) depende diretamente do `ManagerService` (camada `integrations`), violando o **Princípio da Inversão de Dependência (DIP)**.
- **Impacto**:
  - Acoplamento do domínio a detalhes de integração (Feign/HTTP).
  - Dificuldade em mudar a tecnologia de notificação (ex.: para RabbitMQ).
- **Solução Proposta**:
  1. Criar uma interface `NotificationPort` no domínio `account`:
     ```java
     package com.buddy.api.domains.account.ports;
     public interface NotificationPort {
         void sendEmail(String email, String subject, String content);
     }
     ```
  2. Fazer o `EmailSenderImpl` depender da interface `NotificationPort`.
  3. Implementar `NotificationPort` no `ManagerService` (camada `integrations`).
  4. Injetar a implementação via Spring (ex.: `@Qualifier`).
- **Benefício**: Domínio desacoplado, permitindo trocar a tecnologia de notificação sem alterar a lógica de negócio.
- **Exemplo**:
  ```java
  // Antes
  @Service
  public class EmailSenderImpl {
      private final ManagerService managerService;
      public void sendEmail(String email, String content) {
          managerService.sendNotification(email, content);
      }
  }

  // Depois
  @Service
  public class EmailSenderImpl {
      private final NotificationPort notificationPort;
      public void sendEmail(String email, String content) {
          notificationPort.sendEmail(email, "Verification", content);
      }
  }
  ```
- **Prioridade**: Média, devido ao impacto na flexibilidade da arquitetura.

---

### 5. Otimizar `ManagerService` para Virtual Threads (Project Loom)

- **Débito**: O `ManagerService` usa um bloco `synchronized(tokenLock)` para gerenciar o cache de tokens, mas isso causa "pinning" de Virtual Threads em threads do sistema operacional (OS threads), criando gargalos. A aplicação já habilita Virtual Threads (`spring.threads.virtual.enabled: true`).
- **Impacto**:
  - Reduz a eficiência das Virtual Threads, limitando a concorrência.
  - Performance degradada em cenários de alta carga.
- **Solução Proposta**:
  1. Substituir `synchronized` por `java.util.concurrent.ReentrantLock` para evitar pinning.
  2. Avaliar o uso de **Structured Concurrency** (JEP 428) para gerenciar tarefas concorrentes.
- **Benefício**: Melhor aproveitamento das Virtual Threads, aumentando a escalabilidade e reduzindo latência.
- **Exemplo**:
  ```java
  // Antes
  public String getValidToken() {
      String token = redis.get("manager-api:token");
      if (token == null) {
          synchronized (tokenLock) {
              token = redis.get("manager-api:token");
              if (token == null) {
                  token = managerClient.login();
                  redis.set("manager-api:token", token, 3600);
              }
          }
      }
      return token;
  }

  // Depois
  private final ReentrantLock lock = new ReentrantLock();
  public String getValidToken() {
      String token = redis.get("manager-api:token");
      if (token == null) {
          if (lock.tryLock()) {
              try {
                  token = redis.get("manager-api:token");
                  if (token == null) {
                      token = managerClient.login();
                      redis.set("manager-api:token", token, 3600);
                  }
              } finally {
                  lock.unlock();
              }
          } else {
              // Espera a outra thread liberar o lock
              lock.lock();
              try {
                  token = redis.get("manager-api:token");
              } finally {
                  lock.unlock();
              }
          }
      }
      return token;
  }
  ```
- **Prioridade**: Alta, devido ao impacto na performance em cenários de alta concorrência.

---

## Configuração Relevante

```yaml
spring:
  threads:
    virtual:
      enabled: true
  redis:
    host: localhost
    port: 6379
flyway:
  enabled: true
  locations: classpath:db/migration
```

- **`spring.threads.virtual.enabled`**: Habilita Virtual Threads (Project Loom).
- **`spring.redis`**: Configura a conexão com o Redis para cache de tokens.
- **`flyway`**: Gerencia migrações do banco de dados.

---

## Benefícios das Melhorias

- **Manutenibilidade**: Unificação do modelo de dados e organização de enums simplificam o código.
- **Robustez**: QueryDSL e DIP aumentam a segurança e flexibilidade da aplicação.
- **Escalabilidade**: Otimização para Virtual Threads melhora a performance em alta concorrência.
- **Produtividade**: Refatorações reduzem a carga cognitiva para desenvolvedores.

---

## Próximos Passos

- **Priorizar Débitos**: Iniciar pela unificação dos modelos (ID 1) e otimização de Virtual Threads (ID 5) devido à alta prioridade.
- **Automatizar Testes**: Criar testes de integração para validar migrações do Modelo V1 para V2.
- **Monitoramento**: Implementar métricas (ex.: Micrometer com Prometheus) para monitorar o impacto das refatorações (ex.: latência do `ManagerService`).
- **Documentação**: Criar guias detalhados para contribuidores sobre como abordar cada débito.

---

## Referências

- [QueryDSL Documentation](http://querydsl.com/)
- [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
- [Virtual Threads (Project Loom)](https://openjdk.java.net/projects/loom/)
- [Dependency Inversion Principle](https://martinfowler.com/articles/dipInTheLarge.html)
- [Flyway Documentation](https://flywaydb.org/documentation/)
- [Buddy API Wiki](https://github.com/hywenklis/buddy-api/wiki)
