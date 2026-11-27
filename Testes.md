## Estratégia de testes

O RateioJusto foi construído para ser a **aplicação-alvo** de uma suíte de Engenharia de Qualidade (testes de API, E2E e performance). Por decisão de projeto, este repositório **não contém automação de testes**: não há `npm test`, suíte unitária ou de integração em `backend/` nem em `frontend/`. A automação deve ficar em um projeto separado.

Para isso, a aplicação oferece:

- **Dados de seed com IDs fixos** (usuários `65…`, grupos `66…`, despesas `67…`), recarregados a cada start da API.
- **`POST /api/test/reset`**, que restaura o banco para o seed sem reiniciar a API.
- **`GET /api/health`**, para health-check em testes de performance.
- **Códigos de erro semânticos** (`erro`) em todas as respostas de erro.
- **`data-testid` semânticos** em botões, inputs, modais e alertas da interface (ver README, seção "Guia para automação").
- **Oráculos documentados**: os balanços esperados dos grupos do seed estão no README.

## Como validar manualmente

```bash
# terminal 1 — API (porta 3001)
npm run start:backend

# terminal 2 — interface web (porta 5173), opcional
npm run start:frontend
```

Depois:

1. Acesse o Swagger em `http://localhost:3001/api-docs`.
2. Faça login em `POST /api/auth/login` com `ana@rateiojusto.com` / `Senha@123`.
3. Clique em **Authorize** e cole o `token`.
4. Execute os endpoints desejados.

## Isolamento dos dados

- O banco é um MongoDB **em memória** (`mongodb-memory-server`): nada persiste entre execuções da API.
- Antes de cada suíte (ou cenário com escrita), chame `POST /api/test/reset` para partir de um estado conhecido.
- Para testar expiração de token, suba a API com `JWT_EXPIRES_IN=10s`.
- Para acelerar testes de carga em cadastro/login, reduza `BCRYPT_ROUNDS`.

## Usuários de teste (senha de todos: `Senha@123`)

| Usuário | Uso sugerido |
|---|---|
| ana@rateiojusto.com | ADMIN em 3 grupos, MEMBRO na República |
| bruno@rateiojusto.com | ADMIN da República, MEMBRO da Viagem |
| carla@rateiojusto.com | MEMBRO |
| diego@rateiojusto.com | MEMBRO; ADMIN do grupo com 1 participante |
| eva@rateiojusto.com | Sem grupos (testes de 403 e para ser adicionada) |
| membro01…19@rateiojusto.com | Ocupam o Grupo Lotado (20 participantes) |

## Camadas e abordagens

| Camada | Abordagem | Documentação |
|---|---|---|
| API | Casos roteirizados (Postman) e heurística VADER | [06. Plano](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Plano-de-Testes) · [07. Casos](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Casos-de-Teste-da-API) |
| Interface web | Casos roteirizados E2E, acessibilidade e responsividade | [09. Plano](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Plano-de-Testes-Web) · [10. Casos](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Casos-de-Teste-Web) |
| Ambas | Condições de teste, partição de equivalência, valor limite e tabela de decisão | [08. Condições e Técnicas](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Condi%C3%A7%C3%B5es-e-T%C3%A9cnicas-de-Teste) |
| Ambas | Cenários de comportamento para refinamento e BDD | [11. Gherkin](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Cen%C3%A1rios-BDD-Gherkin) |
| Ambas | Testes exploratórios baseados em sessão | [12. Testes Exploratórios](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Relat%C3%B3rios-de-Sess%C3%A3o) |
| Ambas | Registro de defeitos | [13. Registro de Defeitos](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Registro-de-Defeitos) |

## Cobertura atual

Não há cobertura automatizada neste repositório. Estão documentados:

- **API**: 25 casos de teste (CT01–CT25).
- **Interface web**: 21 casos de teste (CTW01–CTW21).
- **Exploratórios**: 4 missões (autenticação, despesas, acessibilidade/responsividade e API com VADER).

Candidatos naturais a testes unitários, por serem funções puras e sem acesso a banco:

- `backend/src/services/rateioService.js` (`calcularDivisoes`);
- `backend/src/services/balancoService.js` (`calcularBalanco`, `simplificarTransferencias`);
- `backend/src/utils/dinheiro.js` (conversão para centavos e desconto).
