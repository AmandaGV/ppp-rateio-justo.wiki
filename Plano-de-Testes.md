## 1. Introdução

Este Plano de Testes descreve a estratégia, o escopo e os recursos utilizados para validar funcionalmente a API REST do RateioJusto (projeto "ppp-rateio-justo"). A API é implementada em Node.js/Express (`backend/src`), expõe seus endpoints sob o prefixo `/api`, usa autenticação JWT e armazena os dados em um MongoDB em memória (`mongodb-memory-server`), recriado e populado com dados de seed de IDs fixos a cada start.

A página [07. Casos de Teste da API](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Casos-de-Teste-da-API) complementa este plano, detalhando cada cenário no formato ID / Título / Prioridade / Rastreabilidade / Pré-Condições / Passos / Pós-Condições, com execução via Postman.


## 2. Objetivo

- Validar que cada endpoint da API responde com o código de status, o código de erro semântico (`erro`) e o corpo esperados para cenários positivos e negativos.

- Validar as regras de negócio de grupos, membros e despesas (papéis ADMIN/MEMBRO, limites de participantes, status ABERTO/FECHADO, despesa QUITADA).

- Validar os cálculos de rateio (IGUALITARIO, PERCENTUAL, VALOR_EXATO), desconto, arredondamento em centavos e balanço/transferências.

- Confirmar a autenticação e a autorização (401 / 403) em todas as rotas protegidas.

- Registrar divergências entre a documentação (Swagger/README/wiki) e o comportamento real implementado.


## 3. Escopo
### 3.1 Dentro do escopo
- endpoints de autenticação (`/api/auth`)
- endpoints de grupos (`/api/grupos`)
- endpoints de membros (`/api/grupos/{id}/membros`)
- endpoints de despesas (`/api/grupos/{id}/despesas`)
- endpoint de balanço (`/api/grupos/{id}/balanco`)
- endpoints utilitários (`/api/health`, `/api/test/reset`)
- tratamento de erros (JSON inválido, rota inexistente, ID inválido)

### 3.2 Fora do escopo
- Interface web (`frontend/`, React): é consumidora da API; será coberta por testes E2E em plano próprio.
- Testes de carga e performance (planejados em suíte separada, usando `GET /api/health` e `BCRYPT_ROUNDS` reduzido).
- Testes de segurança aprofundados (pentest, força bruta, injeção).
- Testes unitários dos serviços internos (`rateioService`, `balancoService` etc.): cobertos por testes de nível de código, não por esta suíte de API.


## 4. Itens de Teste (Endpoints)


|            |                                                  |                                                                        |
|------------|--------------------------------------------------|------------------------------------------------------------------------|
| **Método** | **Endpoint**                                     | **Descrição**                                                          |
| GET        | /health                                          | Health-check (sem autenticação)                                        |
| POST       | /test/reset                                      | Restaura o banco para os dados de seed                                 |
| POST       | /auth/register                                   | Cadastra usuário (e-mail único, política de senha)                     |
| POST       | /auth/login                                      | Autentica e retorna JWT válido por 2 horas                             |
| GET        | /auth/me                                         | Retorna o usuário autenticado                                          |
| GET        | /grupos                                          | Lista os grupos do usuário, com papel, status e totais                 |
| POST       | /grupos                                          | Cria grupo; criador vira ADMIN e status inicial ABERTO                 |
| GET        | /grupos/{id}                                     | Detalha grupo (somente participantes)                                  |
| DELETE     | /grupos/{id}                                     | Exclui grupo e suas despesas (somente ADMIN)                           |
| PATCH      | /grupos/{id}/fechar                              | Fecha grupo, ABERTO → FECHADO (somente ADMIN)                          |
| GET        | /grupos/{id}/membros                             | Lista os membros do grupo                                              |
| POST       | /grupos/{id}/membros                             | Adiciona membro por e-mail (somente ADMIN, limite de 20)               |
| DELETE     | /grupos/{id}/membros/{usuarioId}                 | Remove membro (somente ADMIN; não remove ADMIN nem membro com despesa) |
| GET        | /grupos/{id}/despesas                            | Lista as despesas do grupo                                             |
| POST       | /grupos/{id}/despesas                            | Cria despesa com rateio, desconto e pagador                            |
| GET        | /grupos/{id}/despesas/{despesaId}                | Detalha uma despesa                                                    |
| PUT        | /grupos/{id}/despesas/{despesaId}                | Edita despesa (autor ou ADMIN; não QUITADA; grupo ABERTO)              |
| DELETE     | /grupos/{id}/despesas/{despesaId}                | Exclui despesa (autor ou ADMIN; não QUITADA; grupo ABERTO)             |
| PATCH      | /grupos/{id}/despesas/{despesaId}/quitar         | Marca a despesa como QUITADA (autor ou ADMIN)                          |
| GET        | /grupos/{id}/balanco                             | Retorna saldos por membro e transferências simplificadas               |


## 5. Estratégia de Testes

Os testes são funcionais, de caixa-preta, executados diretamente contra a API HTTP (sem mocks), combinando:

- Testes de contrato: código de status HTTP, código de erro semântico (`erro`) e formato do corpo da resposta para cada endpoint.

- Testes de regra de negócio: limites (valores, desconto, participantes), permissões por papel, transições de status (ABERTO → FECHADO, despesa → QUITADA) e cálculos (rateio, arredondamento, balanço), validados consultando os GETs após a operação.

- Testes de autenticação e autorização: token ausente, inválido ou expirado (401); usuário não participante ou sem o papel exigido (403).

- Testes negativos: dados inexistentes ou inválidos (IDs, e-mails, campos obrigatórios ausentes, duplicidade, JSON malformado).

- Teste de rota inexistente: validação do catch-all 404.

- Análise de valor limite: valorTotal (0 / 0,01 / 50.000,00 / 50.000,01), desconto (50% / 50,01%), participantes (20 / 21), soma de percentuais (99,9% / 100% / 101%).

Prioridades dos casos: Alta (cálculos de rateio e balanço, regras com efeito sobre os dados e permissões), Média (validações de negócio e cenários negativos), Baixa (listagens somente leitura e utilitários).

## 6. Ferramentas e Ambiente de Teste

### 6.1 Ferramenta principal: Postman

A execução dos casos de teste é feita através da coleção Postman "RateioJusto - API", organizada em pastas por recurso (Utilitários, Autenticação, Grupos, Membros, Despesas, Balanço, Rotas inexistentes). Cada requisição da coleção possui scripts de teste (`pm.test`) que validam automaticamente o código de status, o campo `erro` e os campos-chave do corpo da resposta. O token é obtido no login e salvo em variável de ambiente (`{{token_ana}}`, `{{token_bruno}}` etc.).

- Execução manual: Postman Desktop/Web.

- Execução via linha de comando (opcional, para futura integração com pipeline de CI): Newman — comando "newman run rateiojusto-api.postman_collection.json -e rateiojusto-api.postman_environment.json".

Ferramenta de apoio: Swagger UI em `http://localhost:3001/api-docs`, para exploração e conferência dos contratos.

### 6.2 Ambiente sob teste

- Backend: Node.js >= 18, Express 5, executado localmente a partir da raiz (`npm run start:backend`), porta padrão 3001 (`{{base_url}}` = `http://localhost:3001/api`).

- Base de dados: MongoDB em memória (`mongodb-memory-server`), populado com o seed de IDs fixos (24 usuários, 5 grupos, 7 despesas).

- Autenticação: JWT no header `Authorization: Bearer <token>`. Senha de todos os usuários de seed: `Senha@123`.

Como o banco é em memória, cada reinício da API volta ao estado do seed. Entre cenários que alteram dados, executar `POST /api/test/reset` para restaurar o estado conhecido sem reiniciar a API.

## 7. Critérios de Entrada e Saída

### 7.1 Critérios de entrada

- Backend em execução e `GET {{base_url}}/health` respondendo `200`.

- `POST {{base_url}}/test/reset` disponível (`ENABLE_TEST_ROUTES=true`) e retornando os totais do seed (24 usuários, 5 grupos, 7 despesas).

- Coleção e ambiente do Postman importados.

### 7.2 Critérios de saída

- 100% dos casos de teste executados.

- Todos os casos de prioridade Alta aprovados (sem divergência entre resultado esperado e obtido).

- Divergências encontradas registradas com evidência (request/response) e classificadas por severidade.

## 8. Matriz de Rastreabilidade

Códigos de regra de negócio (RN) e requisito funcional (REQ) referenciados no campo "Rastreabilidade" dos Casos de Teste.

|            |                                                                                                                                                       |                    |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| **Código** | **Descrição**                                                                                                                                         | **Casos de Teste** |
| RN1        | E-mail único, sem diferenciar maiúsculas/minúsculas (POST /auth/register).                                                                            | CT02               |
| RN2        | Política de senha: mínimo 8 caracteres, 1 maiúscula, 1 número e 1 caractere especial; uma mensagem por regra violada.                                 | CT03               |
| RN3        | Rotas de grupos, membros, despesas e balanço exigem `Authorization: Bearer <token>` válido.                                                            | CT06               |
| RN4        | Quem cria o grupo vira ADMIN; status inicial ABERTO (POST /grupos).                                                                                   | CT07               |
| RN5        | Quem não participa do grupo não acessa grupo, membros, despesas nem balanço (403).                                                                    | CT08               |
| RN6        | Limite máximo de 20 participantes por grupo; o 21º é recusado (POST /grupos/{id}/membros).                                                            | CT09               |
| RN7        | O ADMIN não pode ser removido do grupo (DELETE /grupos/{id}/membros/{usuarioId}).                                                                     | CT10               |
| RN8        | Membro que participa de despesas (autor, pagador ou rateio) não pode ser removido.                                                                    | CT11               |
| RN9        | Somente o ADMIN fecha o grupo; ABERTO → FECHADO é irreversível (PATCH /grupos/{id}/fechar).                                                           | CT12               |
| RN10       | Rateio IGUALITARIO: piso(líquido / n) e centavos restantes, um a um, para os primeiros participantes.                                                  | CT13               |
| RN11       | Rateio PERCENTUAL: soma dos percentuais exatamente 100% (tolerância zero).                                                                            | CT14               |
| RN12       | Rateio VALOR_EXATO: soma dos valores individuais igual ao valor líquido, ao centavo.                                                                  | CT15               |
| RN13       | valorTotal entre R$ 0,01 e R$ 50.000,00, inclusive.                                                                                                   | CT16               |
| RN14       | Desconto acima de 50% só pode ser lançado pelo ADMIN do grupo.                                                                                        | CT17               |
| RN15       | Em grupo FECHADO não é possível criar, editar nem excluir despesas.                                                                                   | CT18               |
| RN16       | Apenas o autor da despesa ou o ADMIN do grupo pode editar/excluir a despesa.                                                                          | CT19               |
| RN17       | Despesa QUITADA não pode ser editada nem excluída por ninguém.                                                                                        | CT20               |
| RN18       | Quitar despesa (autor ou ADMIN) é irreversível e remove a despesa do cálculo de saldos.                                                               | CT21               |
| RN19       | Balanço: saldo = totalPago − totalDevido (apenas despesas não quitadas), soma dos saldos = 0 e transferências simplificadas (maior devedor → maior credor). | CT21, CT22    |
| REQ1       | Cadastro de usuário com dados válidos (POST /auth/register).                                                                                          | CT01               |
| REQ2       | Login com JWT válido por 2 horas e mensagem genérica para credenciais inválidas (POST /auth/login).                                                   | CT04, CT05         |
| REQ3       | ID inexistente ou em formato inválido retorna 404 NAO_ENCONTRADO.                                                                                     | CT23               |
| REQ4       | Tratamento padrão de rota inexistente (404 catch-all).                                                                                                | CT24               |
| REQ5       | Restauração do banco para o seed (POST /test/reset).                                                                                                  | CT25               |

## 9. Riscos e Achados do Levantamento Técnico

Os pontos abaixo foram identificados durante a preparação deste plano e devem ser tratados como cenários de teste de atenção, não como bugs confirmados:

- Rota de reset sem autenticação: `POST /api/test/reset` apaga e recria todos os dados sem exigir token. É desabilitada quando `NODE_ENV=production` (ou `ENABLE_TEST_ROUTES=false`); garantir essa configuração em qualquer ambiente compartilhado.

- Segredo JWT padrão: sem a variável `JWT_SECRET`, a API usa `rateiojusto-segredo-dev`, que está no código-fonte. Em ambientes compartilhados, o segredo deve ser substituído.

- Mensagem de 404 inconsistente: um ID em formato inválido retorna "Grupo não encontrado(a)." e um ID válido inexistente retorna "Grupo não encontrado.". O código `erro` (`NAO_ENCONTRADO`) é o mesmo; asserções devem validar o código, não o texto exato.

- Exclusão de grupo FECHADO: o ADMIN pode excluir um grupo FECHADO (e todas as suas despesas, inclusive as quitadas). Não há regra documentada que impeça; confirmar com o time se é o comportamento desejado.

- Dados voláteis: o banco é em memória; reiniciar a API durante a execução da suíte apaga os dados criados pelos testes e invalida os IDs gerados dinamicamente (os IDs do seed permanecem os mesmos).

- Verbos e Content-Types não suportados (heurística VADER): pelo código, um verbo não aceito em rota existente cai no tratamento de rota inexistente (404, e não 405), e um corpo que não seja `application/json` é ignorado, o que deve gerar 400 de campo ausente em vez de 415. Verificar na Missão 4 de [12. Testes Exploratórios](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Relat%C3%B3rios-de-Sess%C3%A3o).

- Requisitos de performance não documentados: não há meta de tempo de resposta (percentil e limite) acordada com o PO, o que impede aprovar ou reprovar testes de performance.

- Primeiro start depende de internet: o `mongodb-memory-server` baixa o binário do MongoDB (~100 MB) na primeira execução; sem acesso à internet, a API não sobe.
