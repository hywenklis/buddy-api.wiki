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