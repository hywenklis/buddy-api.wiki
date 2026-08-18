O fluxo de **Troca de Senha Autenticada** do **Buddy API** permite que usuários redefinam senhas quando já estão logados e conhecem a senha atual. O processo é um endpoint seguro (`/v1/accounts/password`) acessado com token JWT.

---

## Princípios do Sistema

- **Segurança Rigorosa**: Exige a verificação exata da senha anterior antes de permitir qualquer modificação.
- **Revogação Total (Zero-Trust)**: Imediatamente após a troca, todos os tokens ativos daquele usuário são invalidados no Redis, forçando um novo login em todos os dispositivos.
- **Isolamento de Domínio (Service-to-Service)**: O serviço `ChangePasswordServiceImpl` não acessa diretamente o `AccountRepository`. Ele depende dos serviços especializados `FindAccount` e `UpdateAccount` para manter as regras de negócio centralizadas.
- **Auditoria**: O evento da troca de senha fica registrado em uma tabela própria de auditoria (`SecurityAuditEventEntity`).

---

## Fluxo de Troca de Senha

O diagrama de sequência abaixo detalha o processo de validação, alteração e revogação.

```mermaid
sequenceDiagram
    participant C as Cliente (App)
    participant AC as ChangePasswordController
    participant CPS as ChangePasswordService
    participant FA as FindAccount (Service)
    participant UA as UpdateAccount (Service)
    participant JRM as JwtRevocationManager
    participant TM as EmailSender
    participant AE as SecurityAuditEventRepository

    %% Fase Única: Alteração
    rect rgb(240, 248, 255)
    Note over C, AE: Troca de Senha via JWT
    C->>AC: PATCH /v1/accounts/password (current_password, new_password) + JWT
    AC->>CPS: changePassword(userEmail, request)
    CPS->>FA: findByEmail(userEmail)
    FA-->>CPS: AccountEntity
    
    CPS->>CPS: valida current_password contra hash salvo
    alt Senha Incorreta
        CPS-->>AC: InvalidCurrentPasswordException
        AC-->>C: 400 Bad Request
    else Senha Correta
        CPS->>UA: updatePassword(AccountEntity, new_password)
        UA-->>CPS: AccountEntity atualizado
        
        CPS->>JRM: revokeAllTokensForUser(userEmail)
        Note right of JRM: Limpa cache e lista negra no Redis
        
        CPS->>AE: salva SecurityAuditEvent (tipo: PASSWORD_CHANGED)
        
        CPS-)TM: sendPasswordChangedEmailAsync(userEmail)
        
        CPS-->>AC: void
        AC-->>C: 204 No Content
    end
    end
```

### Explicação do Fluxo

**Fase Única: Alteração (`/v1/accounts/password`)**
1. O cliente, logado, envia a requisição contendo sua senha antiga e a nova desejada.
2. O controller repassa o e-mail (extraído do Spring Security Token) para o serviço.
3. **Isolamento de Domínio**: Em vez de fazer query no BD, usa-se a interface do serviço correspondente `FindAccount` para obter a entidade real.
4. Se a senha antiga estiver correta, o serviço `UpdateAccount` atua e criptografa a nova senha, persistindo no banco.
5. Em seguida, os tokens do usuário são apagados através do `JwtRevocationManager`.
6. Um evento de segurança do tipo `PASSWORD_CHANGED` é inserido usando o repositório de Auditoria.
7. O usuário recebe um e-mail informando que as sessões dele caíram e que a senha foi redefinida com sucesso.
8. Status `204 No Content` indica sucesso sem retorno de corpo.

---

## Benefícios Arquiteturais

- **Desacoplamento Limpo**: Evita repetições do CRUD e lógica complexa nas regras de senhas através do padrão Hexagonal de usar *interfaces injetadas* ao invés dos repositórios nativos (JPA).
- **Trilha de Auditoria**: Qualquer alteração comprometedora fica rastreável.
- **Segurança Ativa**: A quebra forçada da sessão via revogação global dos tokens JWT impede que janelas de acesso permaneçam abertas em outros computadores, mitigando sequestros de sessão ativos.

