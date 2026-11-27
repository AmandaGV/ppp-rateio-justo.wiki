## Objetivo

Esta página registra **o que** testar no RateioJusto antes do **como**. Ela segue o modelo de Condições de Teste da ISO/IEC/IEEE 29119-3 e aplica as técnicas de modelagem Partição de Equivalência, Análise do Valor Limite e Tabela de Decisão sobre as regras de negócio.

As condições valem para as duas camadas:
- **API**: casos detalhados em [07. Casos de Teste da API](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Casos-de-Teste-da-API).
- **Interface web**: casos detalhados em [10. Casos de Teste da Aplicação Web](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Casos-de-Teste-Web).

Os códigos **RN** e **REQ** são os da Matriz de Rastreabilidade do [06. Plano de Testes da API](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Plano-de-Testes). Os códigos **RW** (requisitos da interface) e **RNF** (não funcionais) estão em [09. Plano de Testes da Aplicação Web](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Plano-de-Testes-Web).

## 1. Condições de Teste

| ID | Requisito testado | Condição de Teste | Prioridade |
|---|---|---|---|
| CND01 | REQ1, RN1, RN2 | Cadastro aceita dados válidos e recusa e-mail duplicado (sem diferenciar maiúsculas) e senha fora da política | Alta |
| CND02 | REQ2, RN3 | Login emite token de 2 horas; credencial inválida recebe mensagem genérica; rotas protegidas recusam token ausente, inválido ou expirado | Alta |
| CND03 | RW1, RW2, RW3 | Na interface, página privada exige sessão; logout e sessão inválida levam ao login | Alta |
| CND04 | RN4, RN5 | Criador do grupo vira ADMIN com status ABERTO; quem não participa não acessa o grupo | Alta |
| CND05 | RN6, RN7, RN8 | Grupo aceita de 1 a 20 participantes; ADMIN e membro com despesas não podem ser removidos | Média |
| CND06 | RN9, RN15 | Somente o ADMIN fecha o grupo; grupo FECHADO bloqueia criar, editar e excluir despesas | Alta |
| CND07 | RN13 | Valor total da despesa respeita R$ 0,01 a R$ 50.000,00 e no máximo 2 casas decimais | Alta |
| CND08 | RN14 | Desconto de 0% a 50% para qualquer participante; acima de 50% só ADMIN; fora de 0–100% é recusado | Alta |
| CND09 | RN10, RN11, RN12 | Rateio IGUALITARIO distribui centavos de forma determinística; PERCENTUAL soma exatamente 100%; VALOR_EXATO soma o valor líquido | Alta |
| CND10 | RN16, RN17, RN18 | Editar, excluir e quitar só pelo autor ou ADMIN; despesa QUITADA é imutável | Alta |
| CND11 | RN19, RW10 | Balanço calcula saldos só com despesas pendentes, soma zero e transferências simplificadas; a interface exibe os mesmos valores | Alta |
| CND12 | RW5, RW7 | Formulário de despesa aceita formato brasileiro (1.234,56), mostra prévia de líquido e somas, e exibe as mensagens de regra da API | Alta |
| CND13 | RW6 | Botões de ação aparecem apenas para quem pode executá-los, conforme papel, autor e status | Média |
| CND14 | RW8 | Toda ação concluída exibe mensagem de sucesso, e apenas uma vez | Média |
| CND15 | REQ3, REQ4, RW11 | ID inexistente ou inválido e rota inexistente têm tratamento e mensagens adequadas | Baixa |
| CND16 | RNF1 | Telas sem violações de acessibilidade críticas ou sérias (WCAG 2 A/AA) e operáveis por teclado | Média |
| CND17 | RNF2 | Telas utilizáveis em 375 px, 768 px e 1440 px | Baixa |
| CND18 | RNF3 | API responde aos verbos HTTP e Content-Types não suportados com o status adequado (heurística VADER) | Baixa |

## 2. Partição de Equivalência e Análise do Valor Limite

### 2.1 Valor total da despesa (`valorTotal`)

| Partição | Faixa | Valor de partição (aleatório) | Resultado esperado |
|---|---|---|---|
| P1 — inválida (abaixo) | ≤ 0 | −50 | 422 `VALOR_FORA_DO_LIMITE` |
| P2 — válida | 0,01 a 50.000,00 | 1.234,56 | 201 |
| P3 — inválida (acima) | > 50.000,00 | 72.000 | 422 `VALOR_FORA_DO_LIMITE` |
| P4 — inválida (formato) | mais de 2 casas decimais | 10,555 | 400 `VALIDACAO` |
| P5 — inválida (tipo) | não numérico / ausente | "100" (string), "abc" | 400 `VALIDACAO` (na interface: erro no campo) |

Análise de três pontos nas fronteiras:

| Fronteira | Abaixo | Limite exato | Acima |
|---|---|---|---|
| Mínimo (0,01) | 0,00 → 422 | 0,01 → 201 | 0,02 → 201 |
| Máximo (50.000,00) | 49.999,99 → 201 | 50.000,00 → 201 | 50.000,01 → 422 |

### 2.2 Desconto (`descontoPercentual`) × papel

| Partição | Faixa | Resultado esperado |
|---|---|---|
| D1 — inválida | < 0 | 422 `DESCONTO_FORA_DO_LIMITE` |
| D2 — livre | 0 a 50 | 201 para qualquer participante |
| D3 — restrita | > 50 e ≤ 100 | 201 para ADMIN; 403 `DESCONTO_REQUER_ADMIN` para MEMBRO |
| D4 — inválida | > 100 | 422 `DESCONTO_FORA_DO_LIMITE` |
| D5 — líquido zerado | desconto que leva o líquido a < R$ 0,01 (ex.: 100%) | 422 `VALOR_LIQUIDO_INVALIDO` |

Valores limite: 50,00 (MEMBRO → 201) · 50,01 (MEMBRO → 403; ADMIN → 201) · 100,00 (líquido zero → 422) · 100,01 (→ 422 `DESCONTO_FORA_DO_LIMITE`).

### 2.3 Participantes do grupo

| Fronteira | Abaixo | Limite exato | Acima |
|---|---|---|---|
| Máximo (20) | 19 → adicionar aceito (201) | 20 → adicionar aceito (201) | 21º → 422 `LIMITE_PARTICIPANTES_EXCEDIDO` |
| Mínimo (1) | — | 1 (só o ADMIN) → remover o ADMIN dá 422 | 2 → remover o MEMBRO sem despesas dá 204 |

### 2.4 Soma dos percentuais (rateio PERCENTUAL)

| Abaixo | Limite exato | Acima |
|---|---|---|
| 99,99% → 422 `SOMA_PERCENTUAIS_INVALIDA` | 100,00% → 201 | 100,01% → 422 `SOMA_PERCENTUAIS_INVALIDA` |

Percentual individual: 0 → 422 `PERCENTUAL_INVALIDO` · 0,01 → aceito · 100 → aceito · 100,01 → 422.

### 2.5 Tamanho dos textos

| Campo | Limite | Abaixo | Limite exato | Acima |
|---|---|---|---|---|
| Nome do usuário / do grupo | 100 | 99 → aceito | 100 → aceito | 101 → 400 |
| Descrição do grupo / da despesa | 200 | 199 → aceito | 200 → aceito | 201 → 400 |
| Senha (mínimo) | 8 | 7 → 400 | 8 → aceito | 9 → aceito |

## 3. Tabelas de Decisão

### 3.1 Editar ou excluir despesa

Condições: papel de quem altera, se é o autor, status do grupo e se a despesa está quitada (2 × 2 × 2 × 2 = 16 combinações, reduzidas pela ordem das validações).

| Regra | Grupo FECHADO? | Despesa QUITADA? | É autor? | É ADMIN? | Resultado |
|---|---|---|---|---|---|
| R1 | Sim | — | — | — | 409 `GRUPO_FECHADO` |
| R2 | Não | Sim | — | — | 409 `DESPESA_QUITADA` |
| R3 | Não | Não | Sim | — | 200 (editar) / 204 (excluir) |
| R4 | Não | Não | Não | Sim | 200 / 204 |
| R5 | Não | Não | Não | Não | 403 `ACESSO_NEGADO` |

"—" significa que a condição não influencia o resultado, porque uma validação anterior já decidiu.

### 3.2 Quitar despesa

| Regra | Despesa já QUITADA? | É autor ou ADMIN? | Grupo FECHADO? | Resultado |
|---|---|---|---|---|
| Q1 | Sim | — | — | 409 `DESPESA_JA_QUITADA` |
| Q2 | Não | Não | — | 403 `ACESSO_NEGADO` |
| Q3 | Não | Sim | Não | 200 |
| Q4 | Não | Sim | Sim | 200 (quitar é permitido após o fechamento) |

### 3.3 Visibilidade dos botões na aba Despesas (interface)

| Regra | Grupo ABERTO? | Despesa pendente? | Autor ou ADMIN? | Editar / Excluir | Quitar |
|---|---|---|---|---|---|
| B1 | Sim | Sim | Sim | Exibe | Exibe |
| B2 | Sim | Sim | Não | Oculta | Oculta |
| B3 | Sim | Não | — | Oculta | Oculta |
| B4 | Não | Sim | Sim | Oculta | Exibe |
| B5 | Não | Sim | Não | Oculta | Oculta |
| B6 | Não | Não | — | Oculta | Oculta |

### 3.4 Desconto × papel

| Desconto | MEMBRO | ADMIN |
|---|---|---|
| 0% a 50% | 201 | 201 |
| > 50% a < 100% | 403 `DESCONTO_REQUER_ADMIN` | 201 |
| 100% | 403 `DESCONTO_REQUER_ADMIN` | 422 `VALOR_LIQUIDO_INVALIDO` |
| < 0% ou > 100% | 422 `DESCONTO_FORA_DO_LIMITE` | 422 `DESCONTO_FORA_DO_LIMITE` |

## 4. Heurísticas utilizadas

- **VADER** (APIs REST): Verbs, Authorization, Data, Errors, Responsiveness. Base da Missão 4 em [12. Testes Exploratórios](https://github.com/AmandaGV/ppp-rateio-justo/wiki/Relat%C3%B3rios-de-Sess%C3%A3o).
- **Principais erros em aplicações web** (Módulo 6): validações de formulário, links quebrados, fluxo interrompido, cálculo, mensagens de erro inadequadas, sessão e mensagens não amigáveis. Base das Missões 1 e 2.
- **Acessibilidade (WCAG 2 A/AA) e responsividade**. Base da Missão 3.
