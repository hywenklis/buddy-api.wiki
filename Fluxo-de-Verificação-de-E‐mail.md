Este é um dos fluxos mais complexos da aplicação, pois é **assíncrono** e envolve múltiplos componentes de infraestrutura (Redis, Feign) para garantir resiliência e performance.

## Fluxo de Requisição (Sequence Diagram)

Este diagrama mostra o que acontece quando um usuário autenticado bate no `POST /v1/accounts/verifications/request`.

```mermaid
sequenceDiagram
    autonumber
    participant User as Usuário (com JWT)
    participant EVC as EmailVerificationController
    participant EVS as EmailVerificationService
    participant AV as AccountValidator
    participant RLC as RateLimitChecker (Redis)
    participant TM as TokenManager (Redis)
    participant ES as EmailSender (@Async)
    participant MS as ManagerService
    participant MC as ManagerClient (Feign)
    
    User->>EVC: POST /.../request
    EVC->>EVS: requestEmail(accountDto)
    
    EVS->>AV: validateAccountNotVerified(account)
    AV-->>EVS: OK
    
    EVS->>RLC: checkRateLimit(email)
    RLC-->>EVS: OK (Não excedeu)
    
    EVS->>TM: generateAndStoreToken(email)
    TM-->>EVS: "token-uuid"
    
    EVS->>ES: dispatchVerificationEmail(...)
    EVS-->>User: 202 ACCEPTED
    
    activate ES
    ES->>MS: sendEmailNotification(...)
    MS->>MC: sendNotification(gatewayRequest)
    MC-->>MS: void
    MS-->>ES: void
    deactivate ES
```
Componentes Chave
EmailVerificationController: Apenas o ponto de entrada. Extrai o usuário autenticado (@AuthenticationPrincipal) e chama o serviço.

EmailVerificationService: O orquestrador principal do fluxo.

AccountValidator: Primeiro passo de validação. Garante que a conta já não está verificada (Regra de Negócio).

RateLimitChecker (Redis): Proteção contra abuso. Usa redisTemplate.opsForValue().increment() em uma chave (ex: rate-limit:count:email@ex.com) para contar as tentativas. Se o contador for maior que buddy.rate.limit.max-attempts (definido como 1 no .yml), ele lança TooManyRequestsException (HTTP 429). A chave expira após window-minutes.

TokenManager (Redis): Gera um UUID como token e o armazena no cache do Redis (emailVerificationToken) com um TTL de 15 minutos. O valor da chave é o e-mail do usuário.

EmailSender (@Async): Esta é a parte crucial. O serviço principal chama este método e retorna 202 ACCEPTED imediatamente para o usuário. O envio de e-mail (que é lento) acontece em uma thread separada.

ManagerService: Abstrai a chamada à API externa.

ManagerClient: O cliente Feign que, de fato, dispara a requisição HTTP para a API "Manager" (simulada pelo WireMock em testes).