## Estado atual

Não há um pipeline de CI configurado no repositório (`.github/workflows/` não está presente). Também não existe suíte de testes automatizados neste repositório: por decisão de projeto, a automação fica em um projeto separado (ver [04. Testes da API](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Testes)).

## Recomendação de pipeline

A API é Node.js (`backend/`) com banco em memória, então o pipeline não precisa de serviço de banco de dados:

1. **Checkout** do repositório.
2. **Instalação de dependências**:
   - `npm ci --prefix backend`
   - `npm ci --prefix frontend`
3. **Cache do binário do MongoDB** usado pelo `mongodb-memory-server` (`~/.cache/mongodb-binaries`), para evitar o download de ~100 MB a cada execução.
4. **Build do frontend**:
   - `npm run build:frontend`
5. **Smoke test da API** (etapa mínima possível hoje, sem depender de uma suíte nova):
   - subir a API (`npm run start:backend`) em background;
   - aguardar `GET /api/health` responder `200`;
   - fazer login com um usuário do seed e chamar uma rota protegida (ex.: `GET /api/grupos`);
   - encerrar o processo do servidor.
6. **Testes de API do projeto de automação** (quando existir): subir a API, chamar `POST /api/test/reset` e executar a suíte externa (ex.: Newman com a coleção Postman, ou Mocha + Supertest + Chai com relatório Mochawesome).
7. **Testes E2E da interface** (quando existir): subir API e frontend, chamar o reset e rodar o Cypress em modo headless (`npx cypress run`), publicando o relatório do Cypress Mochawesome Reporter, os screenshots de falha e os vídeos como artefatos.
8. **Smoke de performance** (quando existir): rodar o script k6 com poucos usuários e os thresholds acordados com o PO; o k6 retorna código de saída diferente de zero quando um threshold é violado, o que reprova o pipeline.

## Workflow sugerido

- disparar em `push` e `pull_request` para as branches principais;
- usar matriz de versões do Node (por exemplo, `18.x`, `20.x`), alinhada ao `engines.node` do `backend/package.json` (`>=18`);
- configurar cache de `npm` (`actions/setup-node` com `cache: npm`, apontando para `backend/package-lock.json` e `frontend/package-lock.json`);
- definir `ENABLE_TEST_ROUTES=true` e um `JWT_SECRET` próprio do ambiente de CI.

## Resultados esperados

- build verde se o build do frontend e os testes de API passarem;
- relatórios de falha claros, com código de saída e saída do processo Node;
- validação de que a API sobe, carrega o seed (`Seed carregado: 24 usuários, 5 grupos, 7 despesas`) e responde nos endpoints básicos após cada alteração.

## Observação

Esta página registra a necessidade de criar o pipeline e o plano de ação sugerido. Ao configurar o workflow, atualize a seção "Estado atual".
