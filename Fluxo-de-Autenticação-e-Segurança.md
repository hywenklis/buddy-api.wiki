Nosso sistema de autenticação usa **Spring Security** com **JWT (JSON Web Tokens)** e **Cookies HttpOnly**.

O fluxo é projetado para suportar dois tipos de clientes:
1.  **Clientes Web (Browser):** Recebem os tokens em cookies `HttpOnly` e `Secure` para proteção contra XSS.
2.  **Clientes Mobile/Scripts:** Recebem os tokens diretamente no corpo (body) da resposta JSON e devem enviá-los no header `Authorization: Bearer ...`.

## Fluxo de Login (Sequence Diagram)

```mermaid
sequenceDiagram
    participant C as Cliente (Web/Mobile)
    participant AC as AuthController
    participant CM as CookieManager
    participant CD as ClientTypeDetector
    participant AS as AuthService
    participant SM as Spring AuthManager
    participant CUD as CustomUserDetailsService
    participant JWT as JwtUtil
    participant Resp as HttpServletResponse

    C->>AC: POST /v1/auth/login (email, senha)
    AC->>AS: authenticate(authDto)
    AS->>SM: authenticate(email, senha)
    SM->>CUD: loadUserByUsername(email)
    CUD-->>SM: Retorna UserDetails (com roles)
    SM-->>AS: Autenticação OK
    
    AS->>JWT: generateAccessToken(...)
    JWT-->>AS: accessToken
    AS->>JWT: generateRefreshToken(...)
    JWT-->>AS: refreshToken
    
    AS-->>AC: Retorna AuthDto (com tokens e perfis)
    
    AC->>CM: handleCookies(request, response, tokens)
    CM->>CD: detectClientType(request)
    CD-->>CM: ClientType.WEB
    
    CM->>Resp: setCookie("access_token", ...)
    CM->>Resp: setCookie("refresh_token", ...)
    CM-->>AC: void
    
    AC-->>C: 200 OK (Body: tokens, Perfis | Header: Set-Cookie)
```

Componentes Chave
1. JwtAuthenticationFilter (O Guarda)
Este filtro é o "guarda" em cada requisição autenticada.

Ele primeiro tenta extrair o JWT do header Authorization: Bearer ....

Se falhar, ele tenta extrair o JWT do cookie access_token.

Se encontrar um token, ele o valida usando JwtUtil e define o Authentication no SecurityContextHolder.

2. CookieManager (O Gerenciador de Cookies)
Chamado pelo AuthController nos endpoints de login e refresh.

Sua função é decidir se os cookies devem ser setados.

3. ClientTypeDetector (O Detector)
Usado pelo CookieManager, este detector lê o header Origin da requisição.

Ele compara o Origin com a lista auth.allowed-origins do application.yml.

Se a origem for WEB ou TOOLS: O CookieManager seta os cookies HttpOnly.

Se a origem for MOBILE ou UNKNOWN: O CookieManager invalida quaisquer cookies, forçando o cliente a usar os tokens do corpo da resposta.