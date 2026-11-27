# Casos de Teste

API do RateioJusto

*Baseado no modelo de Caso de Teste da ISO/IEC/IEEE 29119-3*

Execução recomendada via Postman — coleção "RateioJusto - API"

## Introdução

Este documento reúne os casos de teste funcionais da API do RateioJusto (backend Node/Express, endpoints sob /api). Cada caso segue o modelo de Caso de Teste baseado na ISO/IEC/IEEE 29119-3: ID, Título, Prioridade, Rastreabilidade, Pré-Condições, Passos (Ação / Resultado Esperado) e Pós-Condições. A execução dos passos é feita através da coleção Postman "RateioJusto - API" (ver [06. Plano de Testes da API](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Plano-de-Testes)).

A coluna "Rastreabilidade" referencia os códigos RN (Regra de Negócio) e REQ (Requisito Funcional) definidos na Matriz de Rastreabilidade do Plano de Testes.

**Dados de seed usados nos casos (IDs fixos, senha de todos: `Senha@123`):**

| Referência | ID | Descrição |
|---|---|---|
| Ana | `650000000000000000000001` | ana@rateiojusto.com |
| Bruno | `650000000000000000000002` | bruno@rateiojusto.com |
| Carla | `650000000000000000000003` | carla@rateiojusto.com |
| Diego | `650000000000000000000004` | diego@rateiojusto.com |
| Eva | `650000000000000000000005` | eva@rateiojusto.com (sem grupos) |
| Viagem | `660000000000000000000001` | Viagem Floripa 2026 — ABERTO, ADMIN Ana, membros Bruno e Carla |
| República | `660000000000000000000002` | República Centro — ABERTO, ADMIN Bruno, membros Ana e Diego |
| Festa | `660000000000000000000003` | Festa de Fim de Ano — FECHADO, ADMIN Ana |
| Lotado | `660000000000000000000004` | Grupo Lotado — 20 participantes, ADMIN Ana |
| Churrasco | `660000000000000000000005` | Churrasco do Diego — 1 participante (Diego, ADMIN) |
| Hospedagem | `670000000000000000000001` | Despesa da Viagem, autor Ana, não quitada |
| Passeio de barco | `670000000000000000000004` | Despesa da Viagem, autor Bruno, QUITADA |

Salvo indicação contrária, todos os casos partem do estado do seed: executar `POST /test/reset` antes de cada caso que altera dados.


### CT01 — Cadastrar usuário com dados válidos

| | | |
|---|---|---|
| **ID** | CT01 | |
| **Título** | Cadastrar usuário com dados válidos | |
| **Prioridade** | Média | |
| **Rastreabilidade** | REQ1 | |
| **Pré-Condições** | - A API está em execução.<br>- O e-mail "fernanda.teste@rateiojusto.com" não está cadastrado. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Selecionar a requisição "Autenticação > POST /auth/register" na coleção "RateioJusto - API" | A requisição é exibida |
| Passo 2 | Preencher o body com { nome: "Fernanda Teste", email: "fernanda.teste@rateiojusto.com", senha: "Senha@123" } e clicar em "Send" | A requisição é enviada para a API |
| Passo 3 | Conferir o código de status HTTP da resposta | Código de status 201 |
| Passo 4 | Conferir o corpo da resposta | Corpo contém id, nome "Fernanda Teste", email "fernanda.teste@rateiojusto.com" e criadoEm; **não** contém senha nem senhaHash |
| **Pós-Condições** | - O usuário é criado e consegue fazer login com a senha informada. | |


### CT02 — Tentar cadastrar usuário com e-mail já cadastrado (maiúsculas/minúsculas diferentes)

| | | |
|---|---|---|
| **ID** | CT02 | |
| **Título** | Tentar cadastrar usuário com e-mail já cadastrado (maiúsculas/minúsculas diferentes) | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RN1 | |
| **Pré-Condições** | - O usuário "ana@rateiojusto.com" existe (seed). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /auth/register com { nome: "Ana 2", email: "ANA@RateioJusto.com", senha: "Senha@123" } | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 409 |
| Passo 3 | Conferir o corpo da resposta | erro = "EMAIL_JA_CADASTRADO"; mensagem = "Já existe um usuário cadastrado com este e-mail." |
| **Pós-Condições** | - Nenhum usuário novo é criado. | |


### CT03 — Tentar cadastrar usuário com senha que viola todas as regras da política

| | | |
|---|---|---|
| **ID** | CT03 | |
| **Título** | Tentar cadastrar usuário com senha que viola todas as regras da política | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RN2 | |
| **Pré-Condições** | - A API está em execução. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /auth/register com { nome: "Teste", email: "x@rateiojusto.com", senha: "abc" } | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 400 |
| Passo 3 | Conferir o corpo da resposta | erro = "VALIDACAO"; detalhes contém 4 itens com campo "senha": mínimo de 8 caracteres, 1 letra maiúscula, 1 número e 1 caractere especial |
| **Pós-Condições** | - Nenhum usuário é criado. | |


### CT04 — Realizar login com credenciais válidas e receber JWT de 2 horas

| | | |
|---|---|---|
| **ID** | CT04 | |
| **Título** | Realizar login com credenciais válidas e receber JWT de 2 horas | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | REQ2 | |
| **Pré-Condições** | - O usuário "ana@rateiojusto.com" existe com a senha "Senha@123" (seed). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /auth/login com { email: "ana@rateiojusto.com", senha: "Senha@123" } | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 200 |
| Passo 3 | Conferir o corpo da resposta | Contém token (JWT), tipo = "Bearer", expiresIn = 7200, expiraEm (data ISO 2 horas à frente) e usuario com id "650000000000000000000001" |
| Passo 4 | Enviar GET /auth/me com o header Authorization: Bearer {{token}} | Código de status 200 e corpo com os dados da Ana |
| **Pós-Condições** | - O token fica salvo na variável de ambiente para os próximos casos. | |


### CT05 — Tentar login com senha incorreta e com e-mail inexistente

| | | |
|---|---|---|
| **ID** | CT05 | |
| **Título** | Tentar login com senha incorreta e com e-mail inexistente | |
| **Prioridade** | Média | |
| **Rastreabilidade** | REQ2 | |
| **Pré-Condições** | - O usuário "ana@rateiojusto.com" existe (seed). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /auth/login com { email: "ana@rateiojusto.com", senha: "Errada@123" } | Código de status 401; erro = "NAO_AUTENTICADO"; mensagem = "E-mail ou senha inválidos." |
| Passo 2 | Enviar POST /auth/login com { email: "naoexiste@rateiojusto.com", senha: "Senha@123" } | Código de status 401 com **a mesma** mensagem do Passo 1 (não revela se o e-mail existe) |
| **Pós-Condições** | - Nenhum token é emitido. | |


### CT06 — Acessar rota protegida sem token e com token inválido

| | | |
|---|---|---|
| **ID** | CT06 | |
| **Título** | Acessar rota protegida sem token e com token inválido | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN3 | |
| **Pré-Condições** | - A API está em execução. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar GET /grupos sem o header Authorization | Código de status 401; erro = "NAO_AUTENTICADO"; mensagem informa que o token está ausente |
| Passo 2 | Enviar GET /grupos com Authorization: Bearer abc.def.ghi | Código de status 401; erro = "NAO_AUTENTICADO"; mensagem = "Token inválido." |
| Passo 3 | Enviar GET /grupos com Authorization: Token {{token}} (esquema diferente de Bearer) | Código de status 401; mensagem informa formato do token inválido |
| **Pós-Condições** | - Nenhum dado é retornado ou alterado. | |


### CT07 — Criar grupo e verificar que o criador vira ADMIN e o status é ABERTO

| | | |
|---|---|---|
| **ID** | CT07 | |
| **Título** | Criar grupo e verificar que o criador vira ADMIN e o status é ABERTO | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN4 | |
| **Pré-Condições** | - Token da Eva obtido via login. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /grupos (token da Eva) com { nome: "Viagem Serra 2027", descricao: "Teste" } | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 201 |
| Passo 3 | Conferir o corpo da resposta | status = "ABERTO"; meuPapel = "ADMIN"; totalMembros = 1; limiteMembros = 20; membros[0].usuarioId = Eva com papel "ADMIN" |
| Passo 4 | Enviar GET /grupos (token da Eva) | A lista contém o grupo criado |
| **Pós-Condições** | - O grupo existe com a Eva como única participante e ADMIN. | |


### CT08 — Tentar acessar grupo do qual o usuário não participa

| | | |
|---|---|---|
| **ID** | CT08 | |
| **Título** | Tentar acessar grupo do qual o usuário não participa | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN5 | |
| **Pré-Condições** | - Token da Eva obtido via login.<br>- Eva não participa do grupo Viagem. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar GET /grupos/660000000000000000000001 (token da Eva) | Código de status 403; erro = "ACESSO_NEGADO"; mensagem = "Você não é participante deste grupo." |
| Passo 2 | Repetir com GET /grupos/660000000000000000000001/despesas, /membros e /balanco | Código de status 403 em todos |
| **Pós-Condições** | - Nenhum dado do grupo é exposto. | |


### CT09 — Tentar adicionar o 21º participante em grupo lotado

| | | |
|---|---|---|
| **ID** | CT09 | |
| **Título** | Tentar adicionar o 21º participante em grupo lotado | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN6 | |
| **Pré-Condições** | - O grupo Lotado possui 20 participantes (seed).<br>- Token da Ana (ADMIN do grupo). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /grupos/660000000000000000000004/membros com { email: "eva@rateiojusto.com" } | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 422 |
| Passo 3 | Conferir o corpo da resposta | erro = "LIMITE_PARTICIPANTES_EXCEDIDO"; detalhes = { limite: 20, atual: 20 } |
| **Pós-Condições** | - O grupo continua com 20 participantes. | |


### CT10 — Tentar remover o ADMIN do grupo

| | | |
|---|---|---|
| **ID** | CT10 | |
| **Título** | Tentar remover o ADMIN do grupo | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RN7 | |
| **Pré-Condições** | - O grupo Churrasco possui apenas o Diego, como ADMIN (seed).<br>- Token do Diego. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar DELETE /grupos/660000000000000000000005/membros/650000000000000000000004 | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 422 |
| Passo 3 | Conferir o corpo da resposta | erro = "REMOCAO_ADMIN_NAO_PERMITIDA" |
| **Pós-Condições** | - O Diego continua como ADMIN e único participante do grupo. | |


### CT11 — Tentar remover membro que participa de despesas

| | | |
|---|---|---|
| **ID** | CT11 | |
| **Título** | Tentar remover membro que participa de despesas | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RN8 | |
| **Pré-Condições** | - Carla é autora e participa do rateio de despesas no grupo Viagem (seed).<br>- Token da Ana (ADMIN). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar DELETE /grupos/660000000000000000000001/membros/650000000000000000000003 | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 409 |
| Passo 3 | Conferir o corpo da resposta | erro = "MEMBRO_COM_DESPESAS" |
| **Pós-Condições** | - Carla continua como membro do grupo Viagem. | |


### CT12 — Fechar grupo: MEMBRO recebe 403, ADMIN fecha e novo fechamento retorna 409

| | | |
|---|---|---|
| **ID** | CT12 | |
| **Título** | Fechar grupo: MEMBRO recebe 403, ADMIN fecha e novo fechamento retorna 409 | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN9 | |
| **Pré-Condições** | - O grupo República está ABERTO; Bruno é ADMIN e Ana é MEMBRO (seed).<br>- Tokens da Ana e do Bruno. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar PATCH /grupos/660000000000000000000002/fechar com o token da Ana | Código de status 403; erro = "ACESSO_NEGADO"; mensagem = "Apenas o ADMIN do grupo pode fechar o grupo." |
| Passo 2 | Enviar a mesma requisição com o token do Bruno | Código de status 200; status = "FECHADO"; fechadoEm preenchido |
| Passo 3 | Repetir a requisição do Passo 2 | Código de status 409; erro = "GRUPO_JA_FECHADO" |
| **Pós-Condições** | - O grupo República fica FECHADO (restaurar com POST /test/reset). | |


### CT13 — Criar despesa IGUALITARIO com distribuição de centavos restantes

| | | |
|---|---|---|
| **ID** | CT13 | |
| **Título** | Criar despesa IGUALITARIO com distribuição de centavos restantes | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN10 | |
| **Pré-Condições** | - O grupo Viagem está ABERTO com Ana, Bruno e Carla (nessa ordem).<br>- Token da Ana. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /grupos/660000000000000000000001/despesas com { descricao: "Pedágio", valorTotal: 100, tipoRateio: "IGUALITARIO" } | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 201 |
| Passo 3 | Conferir o corpo da resposta | valorLiquido = 100; divisoes = Ana 33,34 · Bruno 33,33 · Carla 33,33 (soma = 100,00); pagoPor = Ana (padrão: autor) |
| Passo 4 | Enviar GET /grupos/660000000000000000000001/despesas | A nova despesa aparece na lista |
| **Pós-Condições** | - A despesa é criada e passa a compor o balanço do grupo. | |


### CT14 — Tentar criar despesa PERCENTUAL com soma diferente de 100%

| | | |
|---|---|---|
| **ID** | CT14 | |
| **Título** | Tentar criar despesa PERCENTUAL com soma diferente de 100% | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN11 | |
| **Pré-Condições** | - O grupo Viagem está ABERTO.<br>- Token da Ana. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /grupos/660000000000000000000001/despesas com { descricao: "Mercado", valorTotal: 200, tipoRateio: "PERCENTUAL", divisoes: [{ usuarioId: Ana, percentual: 50 }, { usuarioId: Bruno, percentual: 49.9 }] } | Código de status 422; erro = "SOMA_PERCENTUAIS_INVALIDA"; detalhes.somaPercentuais = 99.9 |
| Passo 2 | Repetir com percentuais 60 e 41 | Código de status 422; erro = "SOMA_PERCENTUAIS_INVALIDA"; detalhes.somaPercentuais = 101 |
| Passo 3 | Repetir com percentuais 60 e 40 | Código de status 201; divisoes = Ana 120,00 (60%) · Bruno 80,00 (40%) |
| **Pós-Condições** | - Apenas a despesa do Passo 3 é criada. | |


### CT15 — Tentar criar despesa VALOR_EXATO com soma diferente do valor líquido

| | | |
|---|---|---|
| **ID** | CT15 | |
| **Título** | Tentar criar despesa VALOR_EXATO com soma diferente do valor líquido | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN12 | |
| **Pré-Condições** | - O grupo Viagem está ABERTO.<br>- Token da Ana. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /grupos/660000000000000000000001/despesas com { descricao: "Ingressos", valorTotal: 150, tipoRateio: "VALOR_EXATO", divisoes: [{ usuarioId: Ana, valor: 50 }, { usuarioId: Bruno, valor: 50 }, { usuarioId: Carla, valor: 49.99 }] } | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 422 |
| Passo 3 | Conferir o corpo da resposta | erro = "SOMA_VALORES_INVALIDA"; detalhes = { somaValores: 149.99, valorLiquido: 150 } |
| **Pós-Condições** | - Nenhuma despesa é criada. | |


### CT16 — Validar os limites do valor total da despesa (valor limite)

| | | |
|---|---|---|
| **ID** | CT16 | |
| **Título** | Validar os limites do valor total da despesa (valor limite) | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN13 | |
| **Pré-Condições** | - O grupo Viagem está ABERTO.<br>- Token da Ana. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /grupos/660000000000000000000001/despesas com { descricao: "Teste", valorTotal: 50000.01, tipoRateio: "IGUALITARIO" } | Código de status 422; erro = "VALOR_FORA_DO_LIMITE"; detalhes = { minimo: 0.01, maximo: 50000, recebido: 50000.01 } |
| Passo 2 | Repetir com valorTotal: 0 | Código de status 422; erro = "VALOR_FORA_DO_LIMITE" |
| Passo 3 | Repetir com valorTotal: 50000 | Código de status 201 (limite superior é inclusivo) |
| Passo 4 | Repetir com valorTotal: 10.555 | Código de status 400; erro = "VALIDACAO" (mais de 2 casas decimais) |
| **Pós-Condições** | - Apenas a despesa do Passo 3 é criada. | |


### CT17 — Tentar lançar desconto acima de 50% sendo MEMBRO

| | | |
|---|---|---|
| **ID** | CT17 | |
| **Título** | Tentar lançar desconto acima de 50% sendo MEMBRO | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN14 | |
| **Pré-Condições** | - No grupo Viagem, Bruno é MEMBRO e Ana é ADMIN (seed).<br>- Tokens da Ana e do Bruno. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /grupos/660000000000000000000001/despesas (token do Bruno) com { descricao: "Souvenir", valorTotal: 100, descontoPercentual: 60, tipoRateio: "IGUALITARIO" } | Código de status 403; erro = "DESCONTO_REQUER_ADMIN" |
| Passo 2 | Enviar a mesma requisição com o token da Ana | Código de status 201; valorDesconto = 60; valorLiquido = 40 |
| **Pós-Condições** | - Apenas a despesa lançada pela Ana é criada. | |


### CT18 — Tentar criar despesa em grupo FECHADO

| | | |
|---|---|---|
| **ID** | CT18 | |
| **Título** | Tentar criar despesa em grupo FECHADO | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN15 | |
| **Pré-Condições** | - O grupo Festa está FECHADO (seed).<br>- Token da Ana (ADMIN do grupo). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /grupos/660000000000000000000003/despesas com { descricao: "Bebidas", valorTotal: 80, tipoRateio: "IGUALITARIO" } | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 409 |
| Passo 3 | Conferir o corpo da resposta | erro = "GRUPO_FECHADO"; mensagem = "Não é permitido criar despesas em um grupo FECHADO." |
| **Pós-Condições** | - Nenhuma despesa é criada; o grupo continua com 1 despesa (Buffet). | |


### CT19 — Tentar editar despesa sem ser o autor nem o ADMIN

| | | |
|---|---|---|
| **ID** | CT19 | |
| **Título** | Tentar editar despesa sem ser o autor nem o ADMIN | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN16 | |
| **Pré-Condições** | - A despesa Hospedagem foi criada pela Ana no grupo Viagem; Carla é MEMBRO (seed).<br>- Token da Carla. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar PUT /grupos/660000000000000000000001/despesas/670000000000000000000001 com { descricao: "Hospedagem", valorTotal: 1000, tipoRateio: "IGUALITARIO" } | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 403 |
| Passo 3 | Conferir o corpo da resposta | erro = "ACESSO_NEGADO"; mensagem = "Apenas o autor da despesa ou o ADMIN do grupo pode editar esta despesa." |
| Passo 4 | Enviar DELETE para a mesma despesa com o token da Carla | Código de status 403; erro = "ACESSO_NEGADO" |
| **Pós-Condições** | - A despesa Hospedagem continua com valorTotal 1.200,00. | |


### CT20 — Tentar editar e excluir despesa QUITADA

| | | |
|---|---|---|
| **ID** | CT20 | |
| **Título** | Tentar editar e excluir despesa QUITADA | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN17 | |
| **Pré-Condições** | - A despesa Passeio de barco está QUITADA (seed).<br>- Token da Ana (ADMIN do grupo Viagem). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar PUT /grupos/660000000000000000000001/despesas/670000000000000000000004 com { descricao: "Passeio", valorTotal: 200, tipoRateio: "IGUALITARIO" } | Código de status 409; erro = "DESPESA_QUITADA"; mensagem = "Despesa QUITADA não pode ser editada." |
| Passo 2 | Enviar DELETE /grupos/660000000000000000000001/despesas/670000000000000000000004 | Código de status 409; erro = "DESPESA_QUITADA"; mensagem = "Despesa QUITADA não pode ser excluída." |
| **Pós-Condições** | - A despesa continua inalterada e quitada, mesmo para o ADMIN. | |


### CT21 — Quitar despesa e verificar o efeito no balanço

| | | |
|---|---|---|
| **ID** | CT21 | |
| **Título** | Quitar despesa e verificar o efeito no balanço | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN18, RN19 | |
| **Pré-Condições** | - Estado do seed (executar POST /test/reset).<br>- A despesa Hospedagem (R$ 1.200,00, paga pela Ana) não está quitada.<br>- Token da Ana (autora e ADMIN). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar PATCH /grupos/660000000000000000000001/despesas/670000000000000000000001/quitar | Código de status 200; quitada = true; quitadaEm preenchido |
| Passo 2 | Repetir a requisição do Passo 1 | Código de status 409; erro = "DESPESA_JA_QUITADA" |
| Passo 3 | Enviar GET /grupos/660000000000000000000001/balanco | totalGasto = 1905; totalPendente = 525; totalQuitado = 1380; quantidadeDespesasPendentes = 2 |
| Passo 4 | Conferir os saldos por membro | Ana: pago 0, devido 250, saldo −250 (A_PAGAR) · Bruno: pago 300, devido 165, saldo +135 (A_RECEBER) · Carla: pago 225, devido 110, saldo +115 (A_RECEBER) |
| Passo 5 | Conferir as transferências | Ana → Bruno 135,00 · Ana → Carla 115,00 |
| **Pós-Condições** | - A despesa Hospedagem fica QUITADA (restaurar com POST /test/reset). | |


### CT22 — Consultar o balanço do grupo e validar saldos e transferências (oráculo do seed)

| | | |
|---|---|---|
| **ID** | CT22 | |
| **Título** | Consultar o balanço do grupo e validar saldos e transferências (oráculo do seed) | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN19 | |
| **Pré-Condições** | - Estado do seed (executar POST /test/reset).<br>- Token da Ana. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar GET /grupos/660000000000000000000001/balanco | Código de status 200 |
| Passo 2 | Conferir os totais | totalGasto = 1905; totalPendente = 1725; totalQuitado = 180; quantidadeDespesas = 4; quantidadeDespesasPendentes = 3 |
| Passo 3 | Conferir os saldos por membro | Ana: pago 1200, devido 650, saldo +550 (A_RECEBER) · Bruno: pago 300, devido 565, saldo −265 (A_PAGAR) · Carla: pago 225, devido 510, saldo −285 (A_PAGAR); soma dos saldos = 0 |
| Passo 4 | Conferir as transferências | Carla → Ana 285,00 · Bruno → Ana 265,00 (maior devedor primeiro) |
| **Pós-Condições** | - Nenhum dado é alterado (operação somente leitura). | |


### CT23 — Consultar grupo com ID inexistente e com ID em formato inválido

| | | |
|---|---|---|
| **ID** | CT23 | |
| **Título** | Consultar grupo com ID inexistente e com ID em formato inválido | |
| **Prioridade** | Média | |
| **Rastreabilidade** | REQ3 | |
| **Pré-Condições** | - Token da Ana. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar GET /grupos/660000000000000000000099 (ObjectId válido, inexistente) | Código de status 404; erro = "NAO_ENCONTRADO" |
| Passo 2 | Enviar GET /grupos/abc123 (formato inválido) | Código de status 404 (e não 400); erro = "NAO_ENCONTRADO" |
| **Pós-Condições** | - Nenhum dado é alterado. | |


### CT24 — Acessar rota inexistente

| | | |
|---|---|---|
| **ID** | CT24 | |
| **Título** | Acessar rota inexistente | |
| **Prioridade** | Baixa | |
| **Rastreabilidade** | REQ4 | |
| **Pré-Condições** | - A API está em execução. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar GET /rota-inexistente | A requisição é enviada para a API |
| Passo 2 | Conferir o código de status HTTP da resposta | Código de status 404 |
| Passo 3 | Conferir o corpo da resposta | erro = "NAO_ENCONTRADO"; mensagem = "Rota GET /api/rota-inexistente não encontrada." |
| **Pós-Condições** | - Nenhum dado é alterado. | |


### CT25 — Restaurar o banco para os dados de seed

| | | |
|---|---|---|
| **ID** | CT25 | |
| **Título** | Restaurar o banco para os dados de seed | |
| **Prioridade** | Baixa | |
| **Rastreabilidade** | REQ5 | |
| **Pré-Condições** | - API em execução com ENABLE_TEST_ROUTES habilitado.<br>- Algum dado foi alterado (ex.: CT12 ou CT21 executado). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Enviar POST /test/reset (sem token) | Código de status 200 |
| Passo 2 | Conferir o corpo da resposta | mensagem = "Banco restaurado para os dados de seed."; usuarios = 24; grupos = 5; despesas = 7 |
| Passo 3 | Enviar GET /grupos/660000000000000000000001/balanco (com novo login da Ana) | Valores iguais ao oráculo do CT22 |
| **Pós-Condições** | - O banco volta ao estado do seed; usuários e grupos criados pelos testes são removidos. | |
