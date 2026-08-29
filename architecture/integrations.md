# 🔌 Arquitetura de Integrações e Anti-Corruption Layer (ACL)

A camada de integrações da **Buddy API** (`com.buddy.api.integrations`) gerencia a comunicação com serviços e APIs externas, isolando o núcleo de domínio através do padrão **Anti-Corruption Layer (ACL)**.

---

## 🏛️ Princípios da ACL

1. **Isolamento de Contratos:** O Domínio nunca consome DTOs de terceiros. Os adaptadores de integração convertem as estruturas de terceiros para modelos e Value Objects internos.
2. **Clientes Declarativos (OpenFeign):** Chamadas HTTP são estruturadas através de interfaces `@FeignClient` com decodificadores de erro especializados (`CustomErrorDecoder`).
3. **Cache de Tokens Externos:** Tokens de autenticação de serviços terceiros (como a `Manager API`) são armazenados no Redis com renovação atômica.
4. **Testabilidade com WireMock:** 100% das integrações são validadas em testes integrados utilizando servidores WireMock locais.

---

## 🗺️ Fluxo de Notificações com a Manager API

```mermaid
sequenceDiagram
    autonumber
    participant D as Domínio (EmailSenderImpl)
    participant ACL as ManagerService (ACL)
    participant Redis as Redis (Token Cache)
    participant Feign as ManagerClient (OpenFeign)
    participant Ext as Manager API Externa

    D->>ACL: sendVerificationEmail(email, token)
    ACL->>Redis: get("manager-api:token")
    alt Token Ausente / Expirado
        ACL->>Feign: POST /auth/login
        Feign->>Ext: Autenticação
        Ext-->>Feign: 200 OK Token
        Feign-->>ACL: Token
        ACL->>Redis: set("manager-api:token", token, TTL: 1h)
    end
    ACL->>Feign: POST /gateway (Payload ACL)
    Feign->>Ext: Disparo do E-mail
    Ext-->>Feign: 200 OK
    Feign-->>ACL: void
    ACL-->>D: void
```
