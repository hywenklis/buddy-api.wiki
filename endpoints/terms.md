# 📜 Endpoints — Termos de Uso (`/v1/terms`)

Este documento descreve os endpoints para consulta de versões ativas dos Termos de Uso, criação de novas revisões e ativação administrativa.

---

## 1. `GET /v1/terms/active` — Consulta dos Termos Ativos

Retorna a versão atualmente vigente dos Termos de Uso para exibição no cadastro de contas. O resultado é cacheado no Redis com tipagem polimórfica estrita (`TermsVersionDto`).

- **Módulo:** `terms`
- **Autenticação:** Pública
- **Cache:** Redis (Chave: `terms:active`)

### Response — `200 OK`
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

## 2. `POST /v1/terms` — Criação de Nova Versão

Cadastra uma nova revisão de Termos de Uso em estado inativo.

- **Módulo:** `terms`
- **Autenticação:** Requerida (`ROLE_ADMIN`)

### Request Payload
```json
{
  "versionTag": "v1.1.0",
  "content": "# Termos de Uso Atualizados...",
  "publicationDate": "2026-09-01"
}
```

### Response — `201 Created`
Retorna a entidade criada com `isActive = false`.

---

## 3. `PATCH /v1/terms/{id}/activate` — Ativação de Versão

Define a versão informada como ativa, desativando automaticamente a versão anterior e invalidando o cache no Redis.

- **Módulo:** `terms`
- **Autenticação:** Requerida (`ROLE_ADMIN`)

### Response — `200 OK`
Retorna a versão atualizada com `isActive = true`.
