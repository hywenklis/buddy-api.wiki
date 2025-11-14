O sistema de autenticação do **Buddy API** utiliza **Spring Security** com **JWT (JSON Web Tokens)** e **Cookies HttpOnly** para garantir segurança e flexibilidade. Ele suporta dois tipos de clientes:

- **Clientes Web (Browser)**: Recebem tokens em cookies `HttpOnly` e `Secure`, protegendo contra ataques XSS.
- **Clientes Mobile/Scripts**: Recebem tokens no corpo da resposta JSON e devem enviá-los no header `Authorization: Bearer <token>`.

O design prioriza **segurança**, **escalabilidade** e **facilidade de uso**, adaptando-se dinamicamente ao tipo de cliente por meio de detecção de origem.

---

## Princípios do Sistema

- **Segurança**: Uso de cookies `HttpOnly` e `Secure` para clientes web e validação rigorosa de JWTs.
- **Flexibilidade**: Suporte a múltiplos tipos de clientes (web, mobile, scripts) com fluxos adaptados.
- **Separação de Responsabilidades**: Componentes modulares (ex.: `JwtAuthenticationFilter`, `CookieManager`) com funções específicas.
- **Configurabilidade**: Lista de origens permitidas (`auth.allowed-origins`) definida no `application.yml`.

---

## Fluxo de Login

O diagrama de sequência abaixo detalha o processo de autenticação, desde a requisição do cliente até a resposta com tokens.

```mermaid
sequenceDiagram
    participant C as Cliente (Web/Mobile)
    participant AC as AuthController
    participant AS as AuthService
    participant SM as Spring AuthManager
    participant CUD as CustomUserDetailsService
    participant JWT as JwtUtil
    participant CM as CookieManager
    participant CD as ClientTypeDetector
    participant Resp as HttpServletResponse

    C->>AC: POST /v1/auth/login (email, senha)
    AC->>AS: authenticate(authDto)
    AS->>SM: authenticate(email, senha)
    SM->>CUD: loadUserByUsername(email)
    CUD-->>SM: UserDetails (roles)
    SM-->>AS: Autenticação OK

    AS->>JWT: generateAccessToken(userDetails)
    JWT-->>AS: accessToken
    AS->>JWT: generateRefreshToken(userDetails)
    JWT-->>AS: refreshToken

    AS-->>AC: AuthDto (tokens, perfis)
    AC->>CM: handleCookies(request, response, tokens)
    CM->>CD: detectClientType(request)
    CD-->>CM: ClientType (WEB/MOBILE/UNKNOWN)

    alt Cliente Web
        CM->>Resp: setCookie("access_token", HttpOnly, Secure)
        CM->>Resp: setCookie("refresh_token", HttpOnly, Secure)
    else Cliente Mobile/Script
        CM->>Resp: Invalida cookies existentes
    end

    CM-->>AC: void
    AC-->>C: 200 OK (Body: tokens, perfis | Header: Set-Cookie)
```

### Explicação do Fluxo
1. O cliente envia uma requisição `POST /v1/auth/login` com `email` e `senha`.
2. O `AuthController` delega a autenticação ao `AuthService`.
3. O `AuthService` usa o `Spring AuthManager` para validar as credenciais, consultando o `CustomUserDetailsService`.
4. Após autenticação bem-sucedida, o `JwtUtil` gera os tokens `access_token` e `refresh_token`.
5. O `CookieManager`, com auxílio do `ClientTypeDetector`, decide se os tokens serão enviados em cookies (para clientes web) ou no corpo da resposta (para mobile/scripts).
6. A resposta inclui os tokens e os perfis do usuário, com cookies configurados adequadamente para clientes web.

---

## Componentes Chave

### 1. `JwtAuthenticationFilter` (Filtro de Autenticação)
- **Responsabilidade**: Proteger endpoints autenticados, validando JWTs em cada requisição.
- **Funcionamento**:
  - Extrai o JWT do header `Authorization: Bearer <token>`.
  - Se não encontrado, tenta extrair do cookie `access_token` (para clientes web).
  - Valida o token usando `JwtUtil`.
  - Define o objeto `Authentication` no `SecurityContextHolder` para autorizar a requisição.
- **Exemplo**: Uma requisição a `/v1/accounts` é interceptada e só prossegue se o token for válido.

### 2. `CookieManager` (Gerenciador de Cookies)
- **Responsabilidade**: Configurar ou invalidar cookies com base no tipo de cliente.
- **Funcionamento**:
  - Usa o `ClientTypeDetector` para identificar o tipo de cliente.
  - Para clientes web: Define cookies `HttpOnly` e `Secure` para `access_token` e `refresh_token`.
  - Para clientes mobile/scripts: Invalida quaisquer cookies existentes.
- **Exemplo**: Após login, um cliente web recebe `Set-Cookie: access_token=...; HttpOnly; Secure`.

### 3. `ClientTypeDetector` (Detector de Tipo de Cliente)
- **Responsabilidade**: Identificar o tipo de cliente (WEB, MOBILE, TOOLS, UNKNOWN).
- **Funcionamento**:
  - Lê o header `Origin` da requisição.
  - Compara com a lista de origens permitidas (`auth.allowed-origins`) no `application.yml`.
  - Retorna o tipo de cliente para o `CookieManager`.
- **Exemplo**: Um `Origin: https://buddy-web.com` é classificado como `WEB`.

### 4. `JwtUtil` (Utilitário de JWT)
- **Responsabilidade**: Gerar e validar tokens JWT.
- **Funcionamento**:
  - Gera `access_token` (curta duração, ex.: 15 minutos) e `refresh_token` (longa duração, ex.: 7 dias).
  - Valida tokens verificando assinatura, expiração e integridade.
- **Exemplo**: Gera um token com payload `{sub: userId, roles: [ROLE_USER]}`.

### 5. `AuthService` (Serviço de Autenticação)
- **Responsabilidade**: Orquestrar o processo de autenticação e geração de tokens.
- **Funcionamento**:
  - Coordena chamadas ao `Spring AuthManager` e `JwtUtil`.
  - Retorna um `AuthDto` com tokens e perfis do usuário.
- **Exemplo**: Autentica um usuário e retorna `{accessToken, refreshToken, roles}`.

---

## Configuração no `application.yml`

```yaml
auth:
  allowed-origins:
    web: ["https://buddy-web.com", "https://tools.buddy.com"]
    mobile: ["https://mobile.buddy.com"]
  jwt:
    secret: "<chave-secreta>"
    access-token-expiration: 900000 # 15 minutos
    refresh-token-expiration: 604800000 # 7 dias
```

- **`allowed-origins`**: Define as origens confiáveis para detecção de clientes.
- **`jwt.secret`**: Chave para assinatura dos tokens.
- **`expiration`**: Configura a validade dos tokens.

---

## Benefícios do Sistema

- **Segurança**: Cookies `HttpOnly` e `Secure` protegem contra XSS; JWTs assinados evitam falsificação.
- **Flexibilidade**: Suporte a clientes web e mobile com fluxos distintos.
- **Escalabilidade**: Tokens stateless (sem armazenamento no servidor) permitem escalabilidade horizontal.
- **Manutenibilidade**: Componentes modulares facilitam testes e alterações.

---

## Limitações

- **Complexidade de Cookies**: A gestão de cookies para clientes web adiciona overhead.
- **Dependência de Configuração**: Erros em `auth.allowed-origins` podem afetar a detecção de clientes.
---

## Diagrama de Componentes

O diagrama abaixo mostra como os componentes de autenticação interagem dentro do Buddy API.

```mermaid
graph TD
    subgraph Camada_Web
        AC[AuthController]
        JAF[JwtAuthenticationFilter]
    end
    subgraph Camada_Servicos
        AS[AuthService]
        CM[CookieManager]
        CD[ClientTypeDetector]
        JWT[JwtUtil]
    end
    subgraph Spring_Security
        SM[Spring AuthManager]
        CUD[CustomUserDetailsService]
    end

    AC -->|Chama| AS
    AC -->|Usa| CM
    JAF -->|Valida| JWT
    AS -->|Autentica| SM
    SM -->|Consulta| CUD
    AS -->|Gera Tokens| JWT
    CM -->|Consulta| CD
    JAF -->|Define| SM

    style AC fill:#D6EAF8,stroke:#333
    style JAF fill:#D6EAF8,stroke:#333
    style AS fill:#F9E79F,stroke:#333
    style CM fill:#F9E79F,stroke:#333
    style CD fill:#F9E79F,stroke:#333
    style JWT fill:#F9E79F,stroke:#333
    style SM fill:#D5F5E3,stroke:#333
    style CUD fill:#D5F5E3,stroke:#333
```

---

## Referências

- [Spring Security Documentation](https://spring.io/projects/spring-security)
- [JWT Introduction](https://jwt.io/introduction)
- [HttpOnly Cookies](https://owasp.org/www-community/HttpOnly)
- [Buddy API Wiki](https://github.com/hywenklis/buddy-api/wiki)