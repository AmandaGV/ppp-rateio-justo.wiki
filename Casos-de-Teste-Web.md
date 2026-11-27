# Casos de Teste

Aplicação Web do RateioJusto

*Baseado no modelo de Caso de Teste da ISO/IEC/IEEE 29119-3*

## Introdução

Este documento reúne os casos de teste funcionais e não funcionais da interface web do RateioJusto (`frontend/`, porta 5173). Cada caso segue o modelo ISO/IEC/IEEE 29119-3: ID, Título, Prioridade, Rastreabilidade, Pré-Condições, Passos (Ação / Resultado Esperado) e Pós-Condições.

A Rastreabilidade usa os códigos RW e RNF do [09. Plano de Testes da Aplicação Web](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Plano-de-Testes-Web) e os códigos RN e REQ do [06. Plano de Testes da API](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Plano-de-Testes).

Os elementos são indicados pelo `data-testid` entre crases, para que o caso sirva de roteiro manual e de base para a automação com Cypress. Salvo indicação contrária, todos os casos partem do estado do seed: executar `POST http://localhost:3001/api/test/reset` antes de cada caso que altera dados. Senha de todos os usuários: `Senha@123`.


### CTW01 — Acessar página privada sem sessão e voltar a ela após o login

| | | |
|---|---|---|
| **ID** | CTW01 | |
| **Título** | Acessar página privada sem sessão e voltar a ela após o login | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RW1 | |
| **Pré-Condições** | - Nenhum usuário logado no navegador (localStorage vazio). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Acessar `http://localhost:5173/grupos/660000000000000000000001?aba=balanco` | O navegador é redirecionado para `/login` e o formulário `login-form` é exibido |
| Passo 2 | Informar `ana@rateiojusto.com` / `Senha@123` e clicar em `login-submit-button` | O usuário é levado de volta para `/grupos/660000000000000000000001` (página `group-details-page` do grupo Viagem Floripa 2026) |
| **Pós-Condições** | - Sessão da Ana ativa no navegador. | |


### CTW02 — Validar campos obrigatórios e credenciais inválidas no login

| | | |
|---|---|---|
| **ID** | CTW02 | |
| **Título** | Validar campos obrigatórios e credenciais inválidas no login | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RW7, REQ2 | |
| **Pré-Condições** | - Página `/login` aberta, sem sessão. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Clicar em `login-submit-button` com os campos vazios | `login-email-error` = "Informe o e-mail." e `login-password-error` = "Informe a senha."; nenhuma requisição é enviada |
| Passo 2 | Informar `ana@rateiojusto.com` / `Errada@123` e clicar em Entrar | `login-error-alert` = "E-mail ou senha inválidos."; o usuário continua em `/login` |
| **Pós-Condições** | - Nenhuma sessão é criada. | |


### CTW03 — Encerrar a sessão com o botão Sair

| | | |
|---|---|---|
| **ID** | CTW03 | |
| **Título** | Encerrar a sessão com o botão Sair | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RW2 | |
| **Pré-Condições** | - Ana logada, na página `/grupos`. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Clicar em `navbar-logout-button` | O usuário vai para `/login`; a chave `rateiojusto:token` deixa de existir no localStorage |
| Passo 2 | Digitar na barra de endereço `http://localhost:5173/grupos` | O usuário é redirecionado para `/login`; nenhum dado de grupo é exibido |
| **Pós-Condições** | - Nenhuma sessão ativa. | |


### CTW04 — Abrir a aplicação com token inválido no navegador

| | | |
|---|---|---|
| **ID** | CTW04 | |
| **Título** | Abrir a aplicação com token inválido no navegador | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RW3 | |
| **Pré-Condições** | - Ana logada. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | No console do navegador, executar `localStorage.setItem('rateiojusto:token', 'token.adulterado.x')` | O valor é gravado |
| Passo 2 | Acessar `/grupos` | O usuário é levado para `/login` e `login-session-alert` exibe um aviso de sessão inválida |
| **Pós-Condições** | - O token inválido é removido do localStorage. | |


### CTW05 — Validar regras de senha e confirmação no cadastro

| | | |
|---|---|---|
| **ID** | CTW05 | |
| **Título** | Validar regras de senha e confirmação no cadastro | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RW4, RN2 | |
| **Pré-Condições** | - Página `/cadastro` aberta, sem sessão. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Digitar `senha` em `register-password-input` | Os 4 itens `register-password-rule-{tamanho,maiuscula,numero,especial}` ficam com `data-valid="false"` |
| Passo 2 | Digitar `Senha@123` | Os 4 itens passam a `data-valid="true"` (marcados com ✓) |
| Passo 3 | Preencher nome e e-mail válidos, confirmação `outra` e clicar em `register-submit-button` | `register-password-confirm-error` = "As senhas não conferem."; nenhuma requisição é enviada |
| Passo 4 | Corrigir a confirmação, trocar o e-mail para `ANA@rateiojusto.com` e enviar | `register-error-alert` = "Já existe um usuário cadastrado com este e-mail." |
| **Pós-Condições** | - Nenhum usuário é criado. | |


### CTW06 — Cadastrar usuário e ser levado ao login com mensagem de sucesso

| | | |
|---|---|---|
| **ID** | CTW06 | |
| **Título** | Cadastrar usuário e ser levado ao login com mensagem de sucesso | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | REQ1, RW8 | |
| **Pré-Condições** | - O e-mail `gabi@rateiojusto.com` não está cadastrado. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Em `/cadastro`, preencher nome "Gabi Teste", e-mail `gabi@rateiojusto.com`, senha e confirmação `Senha@123` e clicar em Cadastrar | O usuário vai para `/login` e `login-success-alert` = "Cadastro realizado com sucesso! Faça login para continuar." |
| Passo 2 | Entrar com o novo usuário | O dashboard abre com `dashboard-empty-state` = "Você ainda não participa de nenhum grupo." e o botão `dashboard-empty-create-group-button` |
| **Pós-Condições** | - Usuário criado (removido pelo próximo reset). | |


### CTW07 — Criar grupo pelo dashboard

| | | |
|---|---|---|
| **ID** | CTW07 | |
| **Título** | Criar grupo pelo dashboard | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN4, RW8 | |
| **Pré-Condições** | - Usuário logado. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Clicar em `dashboard-create-group-button` e, com o nome vazio, clicar em `create-group-submit-button` | `create-group-name-error` = "Informe o nome do grupo." |
| Passo 2 | Informar "Casa de Praia" e clicar em Criar grupo | O usuário é levado para a página do novo grupo; `group-status-badge` = ABERTO e `group-role-badge` = ADMIN |
| Passo 3 | Conferir a confirmação da ação | Uma mensagem de sucesso informa que o grupo "Casa de Praia" foi criado |
| **Pós-Condições** | - Grupo criado com o usuário como único participante. | |


### CTW08 — Filtrar grupos por status no dashboard

| | | |
|---|---|---|
| **ID** | CTW08 | |
| **Título** | Filtrar grupos por status no dashboard | |
| **Prioridade** | Baixa | |
| **Rastreabilidade** | RW9 | |
| **Pré-Condições** | - Ana logada (participa de 4 grupos: 3 ABERTOS e 1 FECHADO). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Na página `/grupos`, conferir a lista com o filtro Todos | 4 cartões `group-card-{id}` |
| Passo 2 | Clicar em `dashboard-filter-aberto-button` | 3 cartões, todos com `data-status="ABERTO"` no badge |
| Passo 3 | Clicar em `dashboard-filter-fechado-button` | 1 cartão: Festa de Fim de Ano |
| **Pós-Condições** | - Nenhum dado alterado. | |


### CTW09 — Lançar despesa IGUALITARIO e conferir a divisão dos centavos

| | | |
|---|---|---|
| **ID** | CTW09 | |
| **Título** | Lançar despesa IGUALITARIO e conferir a divisão dos centavos | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN10, RW5, RW8 | |
| **Pré-Condições** | - Ana logada, no grupo Viagem (aba Despesas). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Clicar em `expense-create-button`, informar descrição "Pedágio" e valor `100` | `expense-net-amount` = R$ 100,00; os 3 participantes marcados com prévia "≈ R$ 33,33" |
| Passo 2 | Clicar em `expense-submit-button` | O modal fecha; `expenses-success-alert` = 'Despesa "Pedágio" lançada.'; a linha aparece na tabela |
| Passo 3 | Clicar na descrição da despesa (`-toggle-details-button`) | A divisão mostra Ana Souza R$ 33,34 · Bruno Lima R$ 33,33 · Carla Mendes R$ 33,33 |
| **Pós-Condições** | - Despesa criada e incluída no balanço. | |


### CTW10 — Indicar a soma do rateio PERCENTUAL e exibir o erro da API

| | | |
|---|---|---|
| **ID** | CTW10 | |
| **Título** | Indicar a soma do rateio PERCENTUAL e exibir o erro da API | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN11, RW5, RW7 | |
| **Pré-Condições** | - Ana logada, formulário de nova despesa aberto no grupo Viagem. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Informar descrição e valor `200` e selecionar `expense-split-type-percentual-radio` | São exibidos os campos `expense-percentage-input-{usuarioId}` |
| Passo 2 | Informar Ana `50` e Bruno `49,9` | `expense-percentage-total` = "Soma: 99,9% de 100%" com `data-valid="false"` |
| Passo 3 | Clicar em Lançar despesa | `expense-form-error-alert` = "A soma dos percentuais deve ser exatamente 100%. Soma recebida: 99.9%."; o modal continua aberto |
| Passo 4 | Trocar Bruno para `50` e enviar | Indicador com `data-valid="true"`; despesa lançada com Ana R$ 100,00 e Bruno R$ 100,00 |
| **Pós-Condições** | - Apenas a despesa do Passo 4 é criada. | |


### CTW11 — Indicar a soma do rateio VALOR_EXATO

| | | |
|---|---|---|
| **ID** | CTW11 | |
| **Título** | Indicar a soma do rateio VALOR_EXATO | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RN12, RW5 | |
| **Pré-Condições** | - Ana logada, formulário de nova despesa aberto no grupo Viagem. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Informar valor `150`, selecionar `expense-split-type-valor_exato-radio` e informar Ana `50`, Bruno `50`, Carla `49,99` | `expense-exact-total` = "Soma: R$ 149,99 de R$ 150,00" com `data-valid="false"` |
| Passo 2 | Trocar Carla para `50` | "Soma: R$ 150,00 de R$ 150,00" com `data-valid="true"` |
| **Pós-Condições** | - Nenhuma despesa criada (fechar o modal com Cancelar). | |


### CTW12 — Validar o campo Valor total (formato e limites)

| | | |
|---|---|---|
| **ID** | CTW12 | |
| **Título** | Validar o campo Valor total (formato e limites) | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN13, RW5, RW7 | |
| **Pré-Condições** | - Ana logada, formulário de nova despesa aberto no grupo Viagem. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Informar valor `1.234,56` e desconto `10` | `expense-net-amount` = R$ 1.111,10 |
| Passo 2 | Informar valor `abc`, preencher a descrição e enviar | `expense-amount-error` = "Valor inválido. Use números, ex.: 150,50."; nenhuma requisição é enviada |
| Passo 3 | Informar valor `50000,01`, limpar o desconto e enviar | `expense-form-error-alert` = "O valor total deve estar entre R$ 0,01 e R$ 50.000,00. Valor recebido: 50000.01." |
| Passo 4 | Informar valor `10,555` e enviar | `expense-amount-error` = "O valor total deve ter no máximo 2 casas decimais." |
| **Pós-Condições** | - Nenhuma despesa criada. | |


### CTW13 — Restringir ações e desconto acima de 50% para MEMBRO

| | | |
|---|---|---|
| **ID** | CTW13 | |
| **Título** | Restringir ações e desconto acima de 50% para MEMBRO | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN14, RN16, RW6, RW7 | |
| **Pré-Condições** | - Bruno logado (MEMBRO no grupo Viagem), aba Despesas. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Conferir a linha da despesa Hospedagem (autora: Ana) | Sem os botões Editar, Excluir e Quitar |
| Passo 2 | Conferir a linha da despesa Combustível (autor: Bruno) | Botões Editar, Excluir e Quitar visíveis |
| Passo 3 | Conferir o cabeçalho do grupo e as abas Membros e Balanço | Sem `delete-group-button`, sem `add-member-form` (exibe `members-admin-only-info`) e sem `close-group-button` |
| Passo 4 | Lançar despesa "Souvenir" de `100` com desconto `60` | `expense-form-error-alert` = "Descontos acima de 50% só podem ser lançados pelo ADMIN do grupo." |
| **Pós-Condições** | - Nenhuma despesa criada. | |


### CTW14 — Quitar despesa e conferir o balanço

| | | |
|---|---|---|
| **ID** | CTW14 | |
| **Título** | Quitar despesa e conferir o balanço | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN18, RN19, RW8, RW10 | |
| **Pré-Condições** | - Estado do seed. Ana logada no grupo Viagem. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Abrir a aba Balanço | `balance-total-spent` R$ 1.905,00 · `balance-total-pending` R$ 1.725,00 · `balance-total-settled` R$ 180,00; transferências Carla Mendes → Ana Souza R$ 285,00 e Bruno Lima → Ana Souza R$ 265,00 |
| Passo 2 | Na aba Despesas, clicar em Quitar na Hospedagem e confirmar em `settle-expense-modal-confirm-button` | Badge da linha = QUITADA; botões da linha somem; mensagem de sucesso exibida |
| Passo 3 | Abrir a aba Balanço | Totais R$ 1.905,00 / R$ 525,00 / R$ 1.380,00; transferências Ana Souza → Bruno Lima R$ 135,00 e Ana Souza → Carla Mendes R$ 115,00 |
| **Pós-Condições** | - Hospedagem QUITADA (restaurar com reset). | |


### CTW15 — Exibir grupo FECHADO sem ações de alteração de despesas

| | | |
|---|---|---|
| **ID** | CTW15 | |
| **Título** | Exibir grupo FECHADO sem ações de alteração de despesas | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN15, RW6 | |
| **Pré-Condições** | - Ana logada (ADMIN da Festa de Fim de Ano, FECHADO). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Abrir o grupo Festa de Fim de Ano | `expenses-group-closed-alert` visível; sem `expense-create-button` |
| Passo 2 | Conferir a linha da despesa Buffet | Sem Editar e Excluir; botão Quitar visível (quitar é permitido após o fechamento) |
| Passo 3 | Abrir a aba Balanço | Sem `close-group-button` |
| **Pós-Condições** | - Nenhum dado alterado. | |


### CTW16 — Fechar grupo pela aba Balanço

| | | |
|---|---|---|
| **ID** | CTW16 | |
| **Título** | Fechar grupo pela aba Balanço | |
| **Prioridade** | Alta | |
| **Rastreabilidade** | RN9, RW6, RW8 | |
| **Pré-Condições** | - Ana logada, grupo Viagem ABERTO. | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Na aba Balanço, clicar em `close-group-button` | O modal `close-group-modal` explica que a ação é irreversível |
| Passo 2 | Confirmar em `close-group-modal-confirm-button` | `balance-success-alert` = "Grupo fechado com sucesso."; `group-status-badge` = FECHADO; o botão Fechar Grupo some |
| Passo 3 | Abrir a aba Despesas | Sem botão Nova despesa e com o aviso de grupo FECHADO |
| **Pós-Condições** | - Grupo Viagem FECHADO (restaurar com reset). | |


### CTW17 — Exibir erros da API ao gerenciar membros

| | | |
|---|---|---|
| **ID** | CTW17 | |
| **Título** | Exibir erros da API ao gerenciar membros | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RN6, RN8, RW7 | |
| **Pré-Condições** | - Ana logada (ADMIN do Grupo Lotado e da Viagem). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | No Grupo Lotado, aba Membros, conferir o contador | `members-count` = "20/20 participantes" |
| Passo 2 | Informar `eva@rateiojusto.com` e clicar em Adicionar | `members-error-alert` = "O grupo já atingiu o limite máximo de 20 participantes." |
| Passo 3 | Informar `eva@@rateiojusto` e clicar em Adicionar | `add-member-email-error` = "Formato de e-mail inválido." |
| Passo 4 | No grupo Viagem, clicar em Remover na Carla e confirmar | O modal continua aberto e `remove-member-modal-error-alert` = "Não é possível remover um membro que participa de despesas do grupo." |
| **Pós-Condições** | - Nenhum membro adicionado ou removido. | |


### CTW18 — Excluir grupo e ver a mensagem de sucesso uma única vez

| | | |
|---|---|---|
| **ID** | CTW18 | |
| **Título** | Excluir grupo e ver a mensagem de sucesso uma única vez | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RW8 | |
| **Pré-Condições** | - Usuário logado e ADMIN de um grupo criado para o teste (ex.: "Casa de Praia"). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Na página do grupo, clicar em `delete-group-button` e confirmar | O usuário volta ao dashboard e `dashboard-success-alert` = 'Grupo "Casa de Praia" excluído.' |
| Passo 2 | Recarregar a página (F5) | A mensagem de exclusão **não** é exibida novamente |
| **Pós-Condições** | - Grupo e despesas excluídos. | |


### CTW19 — Tratar grupo sem permissão, ID inválido e rota inexistente

| | | |
|---|---|---|
| **ID** | CTW19 | |
| **Título** | Tratar grupo sem permissão, ID inválido e rota inexistente | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RN5, REQ3, RW11 | |
| **Pré-Condições** | - Eva logada (não participa de nenhum grupo do seed). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Acessar `/grupos/660000000000000000000001` | `group-error-alert` = "Acesso negado: você não é participante deste grupo." e o botão `group-back-button` |
| Passo 2 | Acessar `/grupos/abc` | `group-error-alert` = "Grupo não encontrado." |
| Passo 3 | Acessar `/qualquer-coisa` | `not-found-page` com "Página não encontrada" e o link `not-found-home-link` |
| **Pós-Condições** | - Nenhum dado alterado. | |


### CTW20 — Verificar acessibilidade das telas e dos modais

| | | |
|---|---|---|
| **ID** | CTW20 | |
| **Título** | Verificar acessibilidade das telas e dos modais | |
| **Prioridade** | Média | |
| **Rastreabilidade** | RNF1 | |
| **Pré-Condições** | - Extensão axe DevTools instalada no Chrome (ou axe-core no script de automação). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Rodar o Full Page Scan no login, cadastro, dashboard e nas três abas do grupo | Nenhuma violação crítica ou séria |
| Passo 2 | No login, navegar só com Tab | Ordem: e-mail → senha → Entrar → Cadastre-se |
| Passo 3 | Abrir o formulário de nova despesa pelo teclado (Enter no botão) | O foco vai para o primeiro campo do modal |
| Passo 4 | Pressionar Tab repetidamente com o modal aberto | O foco circula apenas dentro do modal; ESC fecha o modal e o foco volta ao botão que o abriu |
| **Pós-Condições** | - Nenhum dado alterado. | |


### CTW21 — Verificar responsividade em celular, tablet e desktop

| | | |
|---|---|---|
| **ID** | CTW21 | |
| **Título** | Verificar responsividade em celular, tablet e desktop | |
| **Prioridade** | Baixa | |
| **Rastreabilidade** | RNF2 | |
| **Pré-Condições** | - Ana logada; DevTools em modo Responsive (Toggle Device Toolbar). | |
| **Passos** | **Ação** | **Resultados Esperados** |
| Passo 1 | Em 375×667 (iPhone SE), abrir dashboard, aba Despesas e aba Balanço do grupo Viagem | A página não tem rolagem horizontal; as tabelas rolam dentro do próprio quadro |
| Passo 2 | Em 375×667, abrir o formulário de nova despesa | O modal cabe na largura da tela e permite rolar até o botão Lançar despesa |
| Passo 3 | Repetir o Passo 1 em 768×1024 e 1440×900 | Layout sem sobreposição de elementos e sem rolagem horizontal da página |
| **Pós-Condições** | - Nenhum dado alterado. | |
