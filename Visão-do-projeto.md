## Objetivo

O RateioJusto é um sistema web de gestão e divisão proporcional de despesas compartilhadas em grupos (viagens, eventos, repúblicas). Cada grupo tem participantes com papéis (`ADMIN` / `MEMBRO`), despesas divididas de três formas (igualitária, percentual ou valor exato) e um balanço automático que indica quem paga quanto para quem.

A aplicação foi construída para ser a **aplicação-alvo de uma suíte de Engenharia de Qualidade** (testes de API, E2E e performance). A automação de testes não fica neste repositório: ela deve ficar em um projeto separado.

## Arquitetura

O projeto é um monorepo com duas aplicações:

- `backend/` — API REST em Node.js (Express 5 + Mongoose 8) com Swagger.
- `frontend/` — interface web em React 18 + Vite 6, que consome a API via proxy (`/api` → `http://localhost:3001`).

A documentação abaixo descreve a API do diretório `backend/`.

## Princípios

- **Banco em memória e reprodutível**: a API usa MongoDB em memória (`mongodb-memory-server`). A cada start a base é recriada e populada com dados de seed de **IDs fixos** (24 usuários, 5 grupos, 7 despesas).
- **Separação de camadas**: rotas (`routes/`) → controladores (`controllers/`, camada HTTP e status codes) → serviços (`services/`, regras de negócio) → modelos (`models/`, Mongoose).
- **Regras explícitas e determinísticas**: limites, arredondamento e ordem de validação estão centralizados em `backend/src/utils/regras.js` e documentados.
- **Dinheiro em centavos**: todos os cálculos monetários são feitos com inteiros (centavos), evitando erros de ponto flutuante. A API recebe e devolve reais com 2 casas.
- **Erros semânticos**: toda resposta de erro segue o formato `{ "erro": "CODIGO", "mensagem": "...", "detalhes": ... }`.
- **Documentação automática**: o Swagger (OpenAPI 3.0) é servido em `/api-docs`.

## Pontos-chave

- Autenticação via JWT (validade de 2 horas) e senhas com hash `bcrypt`.
- A lógica de negócio está isolada em `backend/src/services/` (`authService`, `grupoService`, `despesaService`, `rateioService`, `balancoService`).
- `rateioService` e `balancoService` são funções puras (sem acesso a banco), o que facilita testes unitários.
- Os controladores (`backend/src/controllers/`) fazem a ponte entre HTTP e regras de negócio.
- O endpoint `POST /api/test/reset` restaura o banco para o seed sem reiniciar a API (habilitado fora de produção).
- A documentação interativa fica disponível em `http://localhost:3001/api-docs` quando a API está em execução.
