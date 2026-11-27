## Base da API

A API em `backend/` usa Express e expõe os endpoints com prefixo `/api`, na porta `3001` por padrão.

- `/api/auth`
- `/api/grupos`
- `/api/grupos/{id}/membros`
- `/api/grupos/{id}/despesas`
- `/api/grupos/{id}/balanco`
- `/api/health` e `/api/test/reset` (utilitários)

A documentação interativa Swagger fica disponível em:

- `/api-docs` (a raiz `/` redireciona para cá)
- `/api-docs.json` (especificação OpenAPI em JSON)

## Autenticação

Exceto `health`, `test/reset`, `auth/register` e `auth/login`, todas as rotas exigem o header:

```
Authorization: Bearer <token>
```

O token é obtido em `POST /api/auth/login`. Sem token, com formato inválido, token inválido ou expirado, a API responde `401 NAO_AUTENTICADO`.

## Endpoints principais

### Autenticação

- `POST /api/auth/register`
  - Cadastra um usuário.
  - Payload: `nome`, `email`, `senha`.
  - Retorna `201` com `id`, `nome`, `email`, `criadoEm` (a senha nunca é retornada).
- `POST /api/auth/login`
  - Payload: `email`, `senha`.
  - Retorna `200` com `token`, `tipo` (`Bearer`), `expiraEm`, `expiresIn` (7200) e `usuario`.
- `GET /api/auth/me`
  - Retorna os dados do usuário autenticado.

### Grupos

- `GET /api/grupos`
  - Lista os grupos de que o usuário participa, com `status`, `meuPapel`, `totalMembros`, `quantidadeDespesas` e `totalGasto`.
- `POST /api/grupos`
  - Cria um grupo. O criador vira `ADMIN` e o status inicial é `ABERTO`.
  - Payload: `nome`, `descricao` (opcional).
- `GET /api/grupos/{id}`
  - Detalha um grupo (somente participantes).
- `DELETE /api/grupos/{id}`
  - Exclui o grupo e todas as suas despesas (somente `ADMIN`). Retorna `204`.
- `PATCH /api/grupos/{id}/fechar`
  - Fecha o grupo (`ABERTO` → `FECHADO`, irreversível; somente `ADMIN`).

### Membros

- `GET /api/grupos/{id}/membros`
  - Lista os participantes do grupo.
- `POST /api/grupos/{id}/membros`
  - Adiciona um usuário já cadastrado, por e-mail, como `MEMBRO` (somente `ADMIN`).
  - Payload: `email`.
- `DELETE /api/grupos/{id}/membros/{usuarioId}`
  - Remove um membro (somente `ADMIN`). Retorna `204`.

### Despesas

- `GET /api/grupos/{id}/despesas`
  - Lista as despesas do grupo (mais recentes primeiro).
- `POST /api/grupos/{id}/despesas`
  - Cria uma despesa.
  - Payload: `descricao`, `valorTotal`, `tipoRateio` (`IGUALITARIO` | `PERCENTUAL` | `VALOR_EXATO`), `descontoPercentual` (opcional), `pagoPorId` (opcional, padrão: autor), `data` (opcional, ISO 8601), `participantes` (opcional, para `IGUALITARIO`) ou `divisoes` (obrigatório para `PERCENTUAL` / `VALOR_EXATO`).
- `GET /api/grupos/{id}/despesas/{despesaId}`
  - Detalha uma despesa.
- `PUT /api/grupos/{id}/despesas/{despesaId}`
  - Edita a despesa (substituição completa, mesmo payload da criação). Somente autor ou `ADMIN`.
- `DELETE /api/grupos/{id}/despesas/{despesaId}`
  - Exclui a despesa. Somente autor ou `ADMIN`. Retorna `204`.
- `PATCH /api/grupos/{id}/despesas/{despesaId}/quitar`
  - Marca a despesa como `QUITADA` (irreversível). Somente autor ou `ADMIN`.

### Balanço

- `GET /api/grupos/{id}/balanco`
  - Retorna `totalGasto`, `totalPendente`, `totalQuitado`, o saldo de cada membro (`totalPago`, `totalDevido`, `saldo`, `situacao`) e a lista simplificada de `transferencias`.

### Utilitários

- `GET /api/health`
  - Health-check sem autenticação: `{ "status": "ok", "timestamp": "..." }`.
- `POST /api/test/reset`
  - Limpa o banco e recarrega os dados de seed. Disponível quando `ENABLE_TEST_ROUTES=true` (padrão fora de produção).

## Swagger / OpenAPI

A especificação OpenAPI 3.0 é escrita em `backend/src/docs/swagger.js` e servida com `swagger-ui-express` em `/api-docs`. Ela contém schemas, exemplos de payload e exemplos de erro para cada código HTTP. Para testar rotas protegidas, clique em **Authorize** e cole o token obtido no login (a autorização persiste entre recarregamentos).

## Observações

- O frontend (`frontend/`, React + Vite) consome esta mesma API pelo proxy do Vite (`VITE_API_PROXY`, padrão `http://localhost:3001`). Se a API não estiver rodando, o Vite registra `http proxy error ... ECONNREFUSED`.
- IDs inexistentes ou em formato inválido (não-ObjectId) retornam `404 NAO_ENCONTRADO`, e não `400`.
