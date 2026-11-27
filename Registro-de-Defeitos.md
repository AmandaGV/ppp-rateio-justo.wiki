## Sobre esta página

Defeitos encontrados na execução dos casos de teste e nas sessões exploratórias, no modelo de Defeito baseado na ISO/IEC/IEEE 29119-3.

- **Severidade**: o impacto técnico no usuário ou no negócio, definido pelo QA.
- **Prioridade**: a urgência da correção, normalmente definida pelo PO. Os valores abaixo são sugestões do QA.

Os passos para reproduzir partem do estado do seed (`POST /api/test/reset`), com senha `Senha@123` para todos os usuários.

## Resumo

| ID | Título | Camada | Severidade | Prioridade | Status |
|---|---|---|---|---|---|
| DEF-01 | Nenhuma mensagem de sucesso ao criar grupo | Web | Baixa | Média | Aberto |
| DEF-02 | Mensagem de grupo excluído reaparece após recarregar o dashboard | Web | Baixa | Baixa | Aberto |
| DEF-03 | Mensagem "Grupo não encontrado(a)." para ID em formato inválido | API / Web | Baixa | Baixa | Aberto |
| DEF-04 | Modais não recebem nem prendem o foco do teclado | Web (acessibilidade) | Média | Média | Aberto |
| DEF-05 | Violações de acessibilidade moderadas e menores | Web (acessibilidade) | Baixa | Baixa | Aberto |
| DEF-06 | Verbo HTTP não suportado retorna 404 em vez de 405 | API | Baixa | Baixa | Aberto |
| DEF-07 | Content-Type não suportado retorna 400 com mensagem enganosa em vez de 415 | API | Baixa | Baixa | Aberto |

Por severidade: 0 alta · 1 média · 6 baixas.

---

### DEF-01 — Nenhuma mensagem de sucesso ao criar grupo

| | |
|---|---|
| **ID** | DEF-01 |
| **Título** | Nenhuma mensagem de sucesso ao criar grupo |
| **Testador** | Amanda |
| **Data e Hora** | 27/11/2026, 17:49 |
| **Resultado Esperado** | Depois de criar o grupo, o usuário vê a confirmação 'Grupo "Casa de Praia" criado com sucesso.', como acontece nas demais ações (excluir grupo, lançar despesa, quitar, fechar grupo). |
| **Resultado Atual** | O usuário é levado para a página do novo grupo sem nenhuma mensagem. Nenhum alerta (`role="status"` ou `role="alert"`) existe na página. |
| **Passos para reproduzir** | 1. Entrar com `ana@rateiojusto.com`.<br>2. Clicar em "+ Novo grupo", informar "Casa de Praia" e clicar em "Criar grupo".<br>3. Observar a página do grupo. |
| **Evidências** | ![Página do grupo sem mensagem](evidencias/s1-10-grupo-criado-sem-mensagem.png)<br>Causa provável: `frontend/src/pages/DashboardPage.jsx`, no `aoCriar` do `NovoGrupoModal`. O código chama `setSucesso(...)` e logo em seguida `navigate('/grupos/{id}')`; o dashboard é desmontado e a mensagem nunca é exibida. A página do grupo não lê nenhuma mensagem do `location.state`. |
| **Prioridade** | Média |
| **Severidade** | Baixa |
| **Informações sobre o Software** |  |
| **Rastreabilidade** | CTW07 (Passo 3) · RW8 · Sessão 1 |
| **Status** | Aberto |

---

### DEF-02 — Mensagem de grupo excluído reaparece após recarregar o dashboard

| | |
|---|---|
| **ID** | DEF-02 |
| **Título** | Mensagem de grupo excluído reaparece após recarregar o dashboard |
| **Testador** | Amanda |
| **Data e Hora** | 27/11/2026, 17:49 |
| **Resultado Esperado** | A mensagem 'Grupo "Casa de Praia" excluído.' aparece uma única vez, logo após a exclusão. |
| **Resultado Atual** | Ao recarregar a página (F5), a mesma mensagem volta a aparecer, como se o grupo tivesse sido excluído de novo. Ela continua reaparecendo até o usuário navegar para outra página. |
| **Passos para reproduzir** | 1. Entrar com qualquer usuário e criar um grupo.<br>2. Na página do grupo, clicar em "Excluir grupo" e confirmar.<br>3. No dashboard, conferir a mensagem e pressionar F5. |
| **Evidências** | ![Mensagem após F5](evidencias/s1-11-mensagem-exclusao-apos-reload.png)<br>Causa provável: a mensagem vem de `location.state.mensagem` (`DashboardPage.jsx`), que o navegador preserva no histórico ao recarregar. |
| **Prioridade** | Baixa |
| **Severidade** | Baixa |
| **Informações sobre o Software** |  |
| **Rastreabilidade** | CTW18 (Passo 2) · RW8 · Sessão 1 |
| **Status** | Aberto |

---

### DEF-03 — Mensagem "Grupo não encontrado(a)." para ID em formato inválido

| | |
|---|---|
| **ID** | DEF-03 |
| **Título** | Mensagem "Grupo não encontrado(a)." para ID em formato inválido |
| **Testador** | Amanda  |
| **Data e Hora** | 27/11/2026, 17:49 |
| **Resultado Esperado** | "Grupo não encontrado.", a mesma mensagem usada para um ID válido inexistente. |
| **Resultado Atual** | A API responde 404 com "Grupo não encontrado(a)." e a interface exibe o texto como veio. A forma "(a)" é genérica e não combina com o substantivo. O mesmo acontece com "Despesa não encontrado(a)." e "Membro não encontrado(a).". |
| **Passos para reproduzir** | 1. Entrar com `ana@rateiojusto.com`.<br>2. Acessar `http://localhost:5173/grupos/abc`.<br>3. Comparar com `http://localhost:5173/grupos/660000000000000000000099`. |
| **Evidências** | ![ID inválido](evidencias/s1-12-id-invalido.png)<br>API: `GET /api/grupos/abc` → `404 {"erro":"NAO_ENCONTRADO","mensagem":"Grupo não encontrado(a)."}`.<br>Causa provável: `backend/src/utils/validacao.js`, função `exigirIdValido`, que monta a mensagem como `` `${recurso} não encontrado(a).` `` para qualquer recurso. |
| **Prioridade** | Baixa |
| **Severidade** | Baixa |
| **Informações sobre o Software** |  |
| **Rastreabilidade** | CTW19 (Passo 2) · CT23 · REQ3 · RW11 · Sessão 1 |
| **Status** | Aberto |

---

### DEF-04 — Modais não recebem nem prendem o foco do teclado

| | |
|---|---|
| **ID** | DEF-04 |
| **Título** | Modais não recebem nem prendem o foco do teclado |
| **Testador** | Amanda  |
| **Data e Hora** | 26/11/2026, 18:51 |
| **Resultado Esperado** | Ao abrir um modal, o foco vai para o primeiro campo dele. Enquanto o modal está aberto, Tab e Shift+Tab circulam apenas pelos elementos do modal. Ao fechar, o foco volta ao botão que o abriu (WCAG 2.4.3 Ordem do Foco; padrão de diálogo modal do WAI-ARIA). |
| **Resultado Atual** | Modal de despesa: ao abrir (pelo mouse ou com Enter), o foco continua no botão "+ Nova despesa", atrás do modal.<br>Todos os modais: depois do último botão, o Tab sai do modal e passa a navegar pela página de fundo (navbar, botões, linhas da tabela), que está coberta pela camada escura. Quem usa só teclado ou leitor de tela perde a referência de onde está. |
| **Passos para reproduzir** | 1. Entrar com `ana@rateiojusto.com` e abrir o grupo Viagem Floripa 2026.<br>2. Com Tab, chegar ao botão "+ Nova despesa" e pressionar Enter.<br>3. Observar onde está o foco e pressionar Tab várias vezes.<br>4. Repetir com "+ Novo grupo" no dashboard. |
| **Evidências** | Registro da sessão 3:<br>`foco ao abrir modal despesa = expense-create-button`<br>`modal grupo Tab = M:create-group-description-input → M:create-group-cancel-button → M:create-group-submit-button → FORA:BODY → FORA:navbar-logo-link → FORA:navbar-logout-button → …`<br>Causa provável: `frontend/src/components/comum/Modal.jsx` não move o foco para dentro do diálogo nem limita o Tab; apenas o `NovoGrupoModal` usa `autoFocus` no primeiro campo. |
| **Prioridade** | Média |
| **Severidade** | Média |
| **Informações sobre o Software** |  |
| **Rastreabilidade** | CTW20 (Passos 3 e 4) · RNF1 · Sessão 3 |
| **Status** | Aberto |

---

### DEF-05 — Violações de acessibilidade moderadas e menores

| | |
|---|---|
| **ID** | DEF-05 |
| **Título** | Violações de acessibilidade moderadas e menores (landmark, ordem de títulos, cabeçalho de tabela vazio) |
| **Testador** | Amanda  |
| **Data e Hora** | 26/11/2026, 18:59 |
| **Resultado Esperado** | Nenhuma violação nas regras WCAG 2 A/AA e de boas práticas do axe-core. |
| **Resultado Atual** | 1. Login e cadastro: `landmark-one-main` e `region` (moderadas). A página não tem `<main>`, então o conteúdo fica fora de qualquer região navegável.<br>2. Dashboard: `heading-order` (moderada). O `h1` "Meus grupos" é seguido de `h3` nos cartões, sem `h2`.<br>3. Aba Despesas: `empty-table-header` (menor). A coluna de ações tem `<th aria-label="Ações">` sem texto visível. |
| **Passos para reproduzir** | Abrir cada tela citada e rodar o Full Page Scan do axe DevTools (ou `axe.run()` com as tags `wcag2a`, `wcag2aa` e `best-practice`). |
| **Evidências** | Saída do axe-core 4.14.1 registrada na sessão 3 (ver [12. Relatórios de Sessão](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Relat%C3%B3rios-de-Sess%C3%A3o)). Nenhuma violação crítica ou séria foi encontrada. |
| **Prioridade** | Baixa |
| **Severidade** | Baixa |
| **Informações sobre o Software** | ) |
| **Rastreabilidade** | CTW20 (Passo 1) · RNF1 · Sessão 3 |
| **Status** | Aberto |

---

### DEF-06 — Verbo HTTP não suportado retorna 404 em vez de 405

| | |
|---|---|
| **ID** | DEF-06 |
| **Título** | Verbo HTTP não suportado retorna 404 em vez de 405 |
| **Testador** | Amanda  |
| **Data e Hora** | 26/11/2026, ~19:25 |
| **Resultado Esperado** | Um verbo não aceito por uma rota existente retorna `405 Method Not Allowed`, de preferência com o header `Allow` listando os verbos aceitos (heurística VADER, "V"). |
| **Resultado Atual** | Retorna `404 NAO_ENCONTRADO` "Rota … não encontrada.", como se a rota não existisse. Exemplos: `PATCH /api/grupos`, `PUT /api/grupos/{id}`, `GET /api/auth/login`, `DELETE /api/auth/login`. |
| **Passos para reproduzir** | `curl -i -X PUT http://localhost:3001/api/grupos/660000000000000000000001 -H "Authorization: Bearer <token>"` |
| **Evidências** | `PUT /grupos/660000000000000000000001 → 404 {"erro":"NAO_ENCONTRADO","mensagem":"Rota PUT /api/grupos/660000000000000000000001 não encontrada."}`<br>Causa provável: o middleware `rotaNaoEncontrada` (`backend/src/middlewares/erros.js`) trata qualquer combinação de método e caminho sem rota como 404. |
| **Prioridade** | Baixa |
| **Severidade** | Baixa |
| **Informações sobre o Software** |  |
| **Rastreabilidade** | RNF3 · CND18 · Sessão 4 |
| **Status** | Aberto |

---

### DEF-07 — Content-Type não suportado retorna 400 com mensagem enganosa em vez de 415

| | |
|---|---|
| **ID** | DEF-07 |
| **Título** | Content-Type não suportado retorna 400 com mensagem enganosa em vez de 415 |
| **Testador** | Amanda  |
| **Data e Hora** | 26/11/2026, ~19:25 |
| **Resultado Esperado** | Um corpo enviado com Content-Type diferente de `application/json` é recusado com `415 Unsupported Media Type` e uma mensagem que explique o formato aceito (heurística VADER, "E"). |
| **Resultado Atual** | A API ignora o corpo e responde `400 VALIDACAO` dizendo "O e-mail é obrigatório." e "A senha é obrigatória.", embora os dois campos tenham sido enviados. A mensagem leva quem integra com a API a procurar o erro no lugar errado. |
| **Passos para reproduzir** | `curl -i -X POST http://localhost:3001/api/auth/login -H "Content-Type: text/plain" -d '{"email":"ana@rateiojusto.com","senha":"Senha@123"}'` |
| **Evidências** | `POST /auth/login (text/plain) → 400 {"erro":"VALIDACAO","mensagem":"Dados inválidos. Verifique os campos informados.","detalhes":[{"campo":"email","mensagem":"O e-mail é obrigatório."}, …]}`<br>Causa provável: `express.json()` só interpreta `application/json` e deixa o corpo vazio nos demais casos, sem que a aplicação verifique o Content-Type. |
| **Prioridade** | Baixa |
| **Severidade** | Baixa |
| **Informações sobre o Software** |  |
| **Rastreabilidade** | RNF3 · CND18 · Sessão 4 |
| **Status** | Aberto |
