# Integrações e Anti-Corruption Layer (ACL)

A camada de integrações (`com.buddy.api.integrations`) gerencia a comunicação HTTP com APIs de terceiros. Seu objetivo é impedir que modelos de dados e exceções de serviços externos vazem para as regras de negócio do Buddy API.

## Padrão Anti-Corruption Layer (ACL)

A integração atual conecta o Buddy API à **Manager API**, serviço externo responsável pelo envio de e-mails transacionais (ativação de conta, recuperação de senha e avisos de alteração).

```
[Domínio Account]
       │ (1) Dispara evento de notificação
       ▼
[ManagerService (ACL)]
       │ (2) Consulta ou renova token JWT no Redis
       │ (3) Mapeia dados internos para DTO externo
       ▼
[ManagerClient (OpenFeign)]
       │ (4) Chamada HTTP POST /gateway
       ▼
[Manager API Externa]
```

### Componentes da Integração

1. **`ManagerClient`:** Interface OpenFeign que declara os endpoints da API remota (`/auth/login` e `/gateway`).
2. **`ManagerService`:** Adaptador de negócio que gerencia o ciclo de vida do token de integração. Salva o token JWT obtido no login remoto dentro do Redis com TTL de 1 hora.
3. **`CustomErrorDecoder`:** Intercepta respostas HTTP 4xx e 5xx da Manager API e as traduz para exceções específicas do domínio (`ClientUnauthorizedException`, `ClientBadRequestException`, `ManagerApiException`).
4. **`EmailSenderImpl`:** Serviço de domínio que executa o disparo em thread separada com `@Async`, liberando a resposta HTTP para o cliente imediatamente com `202 ACCEPTED`.

## Testes de Integração com WireMock

Para garantir que a camada de integração funcione sem depender da Manager API real em tempo de desenvolvimento ou CI:

- Os testes em `src/test/java/com/buddy/api/integrations/` inicializam um servidor **WireMock** local.
- O WireMock simula respostas `200 OK`, cenários de token expirado (`401 Unauthorized`) e erros de indisponibilidade (`500 Internal Server Error`), validando o comportamento do `CustomErrorDecoder` e dos retries.
