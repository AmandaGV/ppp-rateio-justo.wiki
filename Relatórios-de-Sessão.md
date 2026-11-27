## Sobre esta página

Planejamento dos testes exploratórios do RateioJusto no formato **Session-Based Test Management** (James Bach, 2001). Cada missão segue o modelo de Elisabeth Hendrickson: *Explore* [alvo] *Com* [recursos] *Para descobrir* [informação].

As missões abaixo definem o **norte** de cada sessão, sem engessar o passo a passo. Durante a execução, o testador preenche o Relatório de Sessão (modelo no fim da página) em tempo real, com notas, defeitos e perguntas. Os defeitos encontrados devem ser registrados no [13. Registro de Defeitos](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Registro-de-Defeitos).

**Antes de cada sessão:** subir a API e a interface e restaurar o banco com `POST http://localhost:3001/api/test/reset`. Senha de todos os usuários do seed: `Senha@123`.

---

## Missão 1 — Autenticação, sessão e navegação

**Test Charter:**
*Explore* o cadastro, o login, o logout e o acesso direto a URLs
*Com* usuários do seed, um usuário novo, token adulterado no localStorage e a heurística "Principais erros em aplicações web" (validações de formulário, problemas de sessão, mensagens de erro inadequadas e não amigáveis)
*Para descobrir* se a sessão é protegida de ponta a ponta e se o usuário recebe mensagens claras em cada desvio

**Tamanho da Sessão:** 30 minutos

**Ideias para explorar:**
- Acessar uma página privada com parâmetros na URL (ex.: `/grupos/{id}?aba=balanco`) sem sessão, entrar e ver para onde o sistema leva.
- Sair e tentar voltar com o botão Voltar do navegador e pela barra de endereço.
- Alterar ou apagar o token `rateiojusto:token` no localStorage e recarregar a página.
- Cadastrar e-mail duplicado com maiúsculas, e-mail com dois `@`, senha que cumpre só parte das regras.
- Conferir se cada ação concluída (criar grupo, excluir grupo) mostra a confirmação, e se ela some depois de recarregar a página.
- Acessar grupo de que não participa, ID inválido (`/grupos/abc`) e rota inexistente, observando o texto de cada mensagem.
- Observar o console do navegador durante os erros esperados.

---

## Missão 2 — Despesas, membros e balanço

**Test Charter:**
*Explore* o formulário de despesa, as ações por papel, a aba Membros e a aba Balanço
*Com* Ana (ADMIN) e Bruno (MEMBRO), valores no formato brasileiro, valores limite, os 3 tipos de rateio e a heurística de erros de cálculo e processamento
*Para descobrir* se a interface calcula e exibe os valores corretamente, esconde ações não permitidas e mostra ao usuário as regras aplicadas pela API

**Tamanho da Sessão:** 45 minutos

**Ideias para explorar:**
- Comparar a prévia do rateio igualitário ("≈ R$ …") com a divisão real depois de salvar (ex.: R$ 100,00 entre 3).
- Digitar valores como `1.234,56`, `12,345`, `abc`, `-50`, `50000,01` e conferir o valor líquido exibido fazendo a conta à mão.
- Enviar o formulário com a soma de percentuais ou de valores exatos incorreta.
- Desmarcar todos os participantes no rateio igualitário.
- Fechar o formulário com ESC, clicando fora ou em Cancelar com dados preenchidos.
- Entrar como MEMBRO e procurar botões de ação em despesas de outro autor, além de tentar desconto acima de 50%.
- Adicionar membro em grupo lotado (20/20) e remover membro que participa de despesas.
- Quitar uma despesa e conferir à mão os saldos e as transferências do balanço.
- Abrir um grupo FECHADO e conferir quais ações continuam disponíveis.

---

## Missão 3 — Acessibilidade e responsividade

**Test Charter:**
*Explore* as telas de login, cadastro, dashboard, as três abas do grupo e os modais
*Com* a extensão axe DevTools (WCAG 2 A/AA), navegação só por teclado, leitor de tela (NVDA ou VoiceOver) e o modo Responsive do Chrome em 375 px, 768 px e 1440 px
*Para descobrir* se pessoas que usam leitor de tela ou teclado conseguem usar a aplicação e se o layout se adapta a telas pequenas

**Tamanho da Sessão:** 45 minutos

**Ideias para explorar:**
- Rodar o Full Page Scan em cada tela e com mensagens de erro visíveis.
- Navegar com Tab e Shift+Tab: a ordem faz sentido? O foco é sempre visível?
- Abrir cada modal pelo teclado: o foco entra no modal? O Tab fica preso dentro dele? Ao fechar, o foco volta ao botão de origem?
- Ouvir com o leitor de tela os alertas de erro e de sucesso, os badges de status e os valores do balanço.
- Em 375 px, verificar se as tabelas de despesas e de balanço continuam legíveis e se fica claro que há colunas fora da tela.
- Verificar se o formulário de despesa cabe na tela do celular e permite chegar ao botão de envio.

---

## Missão 4 — API com a heurística VADER

**Test Charter:**
*Explore* os endpoints da API fora do caminho feliz
*Com* a heurística VADER (Verbs, Authorization, Data, Errors, Responsiveness), o Postman e o Swagger
*Para descobrir* se a API responde a verbos, formatos e dados inesperados com status e mensagens que representam o erro real

**Tamanho da Sessão:** 45 minutos

**Ideias para explorar:**
- **V**: enviar verbos não suportados em rotas existentes (ex.: `PUT /api/grupos/{id}`, `GET /api/auth/login`). O esperado é 405.
- **A**: sem token, token inválido, token expirado (subir a API com `JWT_EXPIRES_IN=10s`), esquema diferente de Bearer, MEMBRO em ação de ADMIN, usuário de fora do grupo.
- **D**: tipos trocados (`valorTotal` como string, `nome` numérico), campos ausentes, textos no limite de tamanho, despesa de R$ 0,01 entre 3 participantes, desconto que zera o valor líquido.
- **E**: corpo com `Content-Type: text/plain` (o esperado é 415), JSON malformado, conferindo se nenhuma resposta expõe stack trace.
- **R**: tempo de resposta de login, listagem de grupos e balanço com o Runner do Postman, olhando o P95.

---

## Modelo de Relatório de Sessão

Preencher durante a sessão. Notas podem ser **(I)**nformações ou **(R)**iscos.

| Data e Hora do Início | Nome do Testador | Módulo |
|---|---|---|
| | | |

**Test Charter:**
*Explore* <Alvo>
*Com* <Recursos>
*Para descobrir* <Informação>

**Tamanho da Sessão:**
<duração>

**Notas:**
- (I) …
- (R) …

**Defeitos:**
1. <ID do defeito no [13. Registro de Defeitos](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Registro-de-Defeitos)>

**Perguntas:**
1. …
