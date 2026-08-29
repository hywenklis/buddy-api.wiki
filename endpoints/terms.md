# Endpoints de Termos de Uso (`/v1/terms`)

Consulta e administração de versões dos Termos de Uso no Buddy API.

---

## 1. Consulta da Versão Ativa
`GET /v1/terms/active`

Retorna a versão vigente dos Termos de Uso. O resultado é armazenado no Redis com tipagem restrita via Jackson.

- **Autenticação:** Pública
- **Cache:** Redis (`terms:active`)

### Response (200 OK)
```json
{
  "termsVersionId": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "versionTag": "v1.0.0",
  "content": "# Termos de Uso do Buddy\n\nAo utilizar a plataforma...",
  "isActive": true,
  "publicationDate": "2026-08-01"
}
```

---

## 2. Criação de Nova Versão
`POST /v1/terms`

Cadastra uma nova minuta de termos no banco em estado inativo.

- **Autenticação:** Requerida (`ROLE_ADMIN`)

### Request
```json
{
  "versionTag": "v1.1.0",
  "content": "# Termos de Uso Atualizados...",
  "publicationDate": "2026-09-01"
}
```

---

## 3. Ativação de Versão
`PATCH /v1/terms/{id}/activate`

Marca a versão especificada como ativa, desativa a versão anterior e invalida a chave de cache no Redis.

- **Autenticação:** Requerida (`ROLE_ADMIN`)
