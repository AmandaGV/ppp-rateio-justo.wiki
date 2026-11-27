## 1. Introdução

Este Plano de Testes descreve a estratégia, o escopo e os recursos para validar a **aplicação web** do RateioJusto (`frontend/`, React 18 + Vite 6 + React Router 6). A interface consome a API REST pelo proxy do Vite (`/api` → `http://localhost:3001`) e não tem regras de negócio próprias além de validações simples de formulário: limites, somas e permissões são decididos pela API e exibidos na tela.

Ele complementa o [06. Plano de Testes da API](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Plano-de-Testes). As condições de teste e as técnicas aplicadas estão em [08. Condições e Técnicas de Teste](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Condi%C3%A7%C3%B5es-e-T%C3%A9cnicas-de-Teste), e os casos detalhados em [10. Casos de Teste da Aplicação Web](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Casos-de-Teste-Web).


## 2. Objetivo

- Validar os fluxos completos do usuário (cadastro → login → grupo → despesas → balanço → fechamento) de ponta a ponta, com a API real.

- Validar que a interface reflete corretamente as regras da API: botões exibidos conforme papel, autor e status; mensagens de erro e de sucesso; valores e saldos formatados em reais.

- Validar o comportamento da sessão (rota protegida, logout, token inválido).

- Avaliar requisitos não funcionais: acessibilidade, responsividade e usabilidade.

- Encontrar, por meio de testes exploratórios, problemas que os casos roteirizados não preveem.


## 3. Escopo
### 3.1 Dentro do escopo
- Páginas: Login, Cadastro, Dashboard (Meus grupos), Detalhes do grupo (abas Despesas, Membros e Balanço), página 404.
- Modais: Novo grupo, Nova/Editar despesa, confirmações (excluir grupo, excluir despesa, quitar despesa, remover membro, fechar grupo).
- Integração da interface com a API (mensagens e estados exibidos a partir das respostas).
- Acessibilidade (WCAG 2 A/AA) e responsividade.

### 3.2 Fora do escopo
- Regras de negócio da API em si (cobertas pelo plano da API).
- Compatibilidade com navegadores além do Chromium (Chrome/Edge). Firefox e Safari ficam como risco aceito.
- Performance de carga (plano de performance separado, com k6) e Lighthouse em produção. A aplicação só roda localmente.
- Segurança aprofundada (XSS, CSRF, pentest).


## 4. Requisitos da interface (RW) e não funcionais (RNF)

Levantados a partir do código do frontend e do "Guia para automação" do README, para serem usados na Rastreabilidade dos casos de teste.

| Código | Descrição |
|---|---|
| RW1 | Páginas privadas exigem sessão. Sem sessão, o usuário vai para o login e, depois de entrar, volta à URL que tentou acessar. |
| RW2 | O logout encerra a sessão: o token é removido e as páginas privadas deixam de ser acessíveis. |
| RW3 | Sessão inválida ou expirada leva ao login com um aviso. |
| RW4 | O cadastro valida no navegador os campos obrigatórios, o formato do e-mail, as regras de senha (com indicador visual) e a confirmação de senha. |
| RW5 | O formulário de despesa mostra campos conforme o tipo de rateio, aceita formato brasileiro (1.234,56), exibe o valor líquido e indica se a soma dos percentuais ou valores está correta. |
| RW6 | Os botões de ação só aparecem para quem pode executá-los: editar/excluir/quitar despesa, fechar e excluir grupo, adicionar e remover membro. |
| RW7 | Erros de regra de negócio devolvidos pela API são exibidos ao usuário em alertas legíveis. |
| RW8 | Toda ação concluída exibe uma mensagem de sucesso, uma única vez. |
| RW9 | O dashboard lista os grupos do usuário e permite filtrar por status (Todos, ABERTO, FECHADO). |
| RW10 | A aba Balanço exibe os totais, saldos por membro e transferências retornados pela API. |
| RW11 | Rota inexistente exibe a página 404; grupo inacessível ou inexistente exibe página de erro com mensagem adequada. |
| RNF1 | Acessibilidade: sem violações críticas ou sérias do axe-core (WCAG 2 A/AA) e operação completa por teclado. |
| RNF2 | Responsividade: telas utilizáveis em 375 px (celular), 768 px (tablet) e 1440 px (desktop), sem rolagem horizontal da página. |
| RNF3 | API trata verbos HTTP e Content-Types não suportados com o status adequado (405 / 415). |


## 5. Estratégia de Testes

A estratégia combina **checagem** (validação algorítmica de regras conhecidas) com **testes exploratórios** (aprendizado e investigação em tempo real):

- **Casos de teste roteirizados** (ISO/IEC/IEEE 29119-3) para os fluxos críticos e para as regras da interface (RW). São os candidatos à automação E2E.

- **Testes exploratórios baseados em sessão** (Session-Based Test Management), com missões no formato de Elisabeth Hendrickson ("Explore… Com… Para descobrir…") e relatório de sessão preenchido durante a execução. Ver [12. Testes Exploratórios](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Relat%C3%B3rios-de-Sess%C3%A3o).

- **Heurística dos principais erros em aplicações web**: validações de formulário, links e botões quebrados, fluxo de navegação interrompido, erros de cálculo, mensagens de erro inadequadas, problemas de sessão e mensagens não amigáveis.

- **Testes não funcionais**: varredura de acessibilidade com axe-core e navegação por teclado; responsividade nas três larguras de referência.

- **Testes isolados com mock** (opcional): o front pode ser testado sem o backend apontando `VITE_API_PROXY` para um mock (ex.: Mockoon) que siga o contrato do Swagger. Útil para forçar respostas difíceis de reproduzir, como 500 ou timeout.

Prioridades dos casos: Alta (fluxos principais e regras com efeito nos dados), Média (validações, permissões e mensagens), Baixa (listagens, filtros e responsividade).

## 6. Ferramentas e Ambiente de Teste

### 6.1 Ferramentas

| Finalidade | Ferramenta |
|---|---|
| Execução manual e exploratória | Google Chrome + DevTools (console, rede, Toggle Device Toolbar) |
| Automação E2E (recomendada) | Cypress, com os `data-testid` já presentes na interface, comandos customizados (login, verificação de alerta) e relatório Cypress Mochawesome Reporter |
| Acessibilidade | axe DevTools (extensão do Chrome) ou axe-core |
| Performance do front-end | Lighthouse (modo Navigation, Desktop). Resultado local tem pouco valor; aplicar em ambiente semelhante à produção |
| Mock da API | Mockoon |

### 6.2 Ambiente sob teste

- API: `npm run start:backend` (porta 3001), com o seed carregado.
- Interface: `npm run start:frontend` (porta 5173).
- Navegador: Chromium/Chrome atual, janela de 1280×800 e as larguras de responsividade.
- Antes de cada caso que altera dados: `POST http://localhost:3001/api/test/reset`.
- Usuários do seed (senha `Senha@123`): Ana (ADMIN), Bruno (MEMBRO na Viagem), Carla, Diego, Eva (sem grupos).

### 6.3 Seletores para automação

Todos os elementos usam `data-testid` no padrão `contexto-elemento-tipo` (ex.: `login-email-input`, `expense-submit-button`). Elementos repetidos recebem o ID do recurso no final (ex.: `expense-row-670000000000000000000001-settle-button`). Alguns também expõem o valor bruto em `data-*` (`data-status`, `data-role`, `data-valid`, `data-value`), o que permite asserções sem depender do texto formatado. A lista completa está no README do repositório.

## 7. Critérios de Entrada e Saída

### 7.1 Critérios de entrada
- API e interface em execução; login com `ana@rateiojusto.com` funcionando.
- Banco restaurado para o seed.

### 7.2 Critérios de saída
- 100% dos casos de teste web executados.
- Todos os casos de prioridade Alta aprovados.
- Defeitos registrados no [13. Registro de Defeitos](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Registro-de-Defeitos), com evidência e classificados por severidade e prioridade.
- Nenhuma violação de acessibilidade crítica ou séria em aberto.

## 8. Matriz de Rastreabilidade

| Código | Casos de Teste |
|---|---|
| RW1 | CTW01 |
| RW2 | CTW03 |
| RW3 | CTW04 |
| RW4 | CTW05 |
| RW5 | CTW09, CTW10, CTW11, CTW12 |
| RW6 | CTW13, CTW15, CTW16 |
| RW7 | CTW02, CTW10, CTW12, CTW13, CTW17 |
| RW8 | CTW06, CTW07, CTW14, CTW16, CTW18 |
| RW9 | CTW08 |
| RW10 | CTW14 |
| RW11 | CTW19 |
| RNF1 | CTW20 |
| RNF2 | CTW21 |
| RN (regras da API vistas pela interface) | RN2 (CTW05), RN4 (CTW07), RN5 (CTW19), RN6 e RN8 (CTW17), RN9 (CTW16), RN10 (CTW09), RN11 (CTW10), RN12 (CTW11), RN13 (CTW12), RN14 e RN16 (CTW13), RN15 (CTW15), RN18 e RN19 (CTW14) |

## 9. Riscos

Pontos identificados na análise do código da interface durante a preparação deste plano. Devem ser tratados como cenários de atenção, não como defeitos confirmados.

- **Validação só na API**: o formulário de despesa não bloqueia valores fora dos limites; ele envia e mostra a mensagem da API. Se a API mudar uma mensagem, a interface muda junto. As asserções devem preferir o `data-testid` do alerta ao texto exato.
- **Rateio com prévia aproximada**: a prévia do IGUALITARIO mostra "≈ R$ 33,33" para todos, mas o primeiro participante recebe R$ 33,34. O valor exato só aparece depois de salvar, ao expandir a despesa.
- **Tabelas no celular**: as tabelas de despesas e de balanço usam rolagem horizontal dentro do próprio quadro; em telas estreitas, colunas como Total, Líquido e Ações podem ficar fora da tela sem indicação visual de que há mais conteúdo (CTW21).
- **Rascunho perdido**: ESC, clique fora ou "Cancelar" fecham o formulário de despesa sem confirmação, e o que foi digitado é descartado.
- **Navegadores**: o plano cobre apenas o Chromium (Chrome/Edge); Firefox e Safari ficam fora do escopo.
- **Mensagens de sucesso**: ao criar um grupo, o código define a mensagem no dashboard e navega em seguida para a página do grupo, o que pode impedir que a confirmação apareça (CTW07). A mensagem de exclusão vem do estado da navegação e pode reaparecer ao recarregar a página (CTW18).
- **Foco nos modais**: o componente de modal não move o foco para dentro do diálogo nem o mantém lá enquanto está aberto (CTW20).
- **Token no localStorage**: a sessão fica no `localStorage` (`rateiojusto:token`), acessível por qualquer script da página. É aceitável para um projeto de estudo, mas deve ser sinalizado.
