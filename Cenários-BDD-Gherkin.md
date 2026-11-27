## Objetivo

Esta página descreve os comportamentos principais do RateioJusto em **Gherkin**, uma linguagem legível para pessoas de negócio, QA e desenvolvimento. Os cenários podem ser usados no refinamento para validar critérios de aceitação com o PO, cadastrados em uma ferramenta de gestão de testes (ex.: Zephyr, vinculados às histórias do Jira) ou automatizados com Cucumber.

Cada cenário referencia, nas tags, o código da regra (RN/RW) e o caso de teste correspondente (CT/CTW).

---

## Funcionalidade: Lançar despesa com rateio

```gherkin
# language: pt
@despesas @rateio
Funcionalidade: Lançar despesa com rateio
  Como participante de um grupo de rateio
  Quero lançar uma despesa e escolher como ela será dividida
  Para que cada pessoa saiba exatamente quanto deve

  Contexto:
    Dado que estou logado como "ana@rateiojusto.com"
    E estou na aba "Despesas" do grupo "Viagem Floripa 2026"
    E o grupo tem os membros "Ana Souza", "Bruno Lima" e "Carla Mendes", nessa ordem

  Regra: no rateio igualitário, os centavos que sobram vão para os primeiros participantes

    @RN10 @CT13 @CTW09
    Cenário: Dividir R$ 100,00 igualmente entre 3 participantes
      Quando eu lanço a despesa "Pedágio" de "100" com rateio "Igualitário"
      Então vejo a mensagem 'Despesa "Pedágio" lançada.'
      E a divisão da despesa é:
        | participante | valor     |
        | Ana Souza    | R$ 33,34  |
        | Bruno Lima   | R$ 33,33  |
        | Carla Mendes | R$ 33,33  |

  Regra: no rateio percentual, a soma deve ser exatamente 100%

    @RN11 @CT14 @CTW10
    Esquema do Cenário: Recusar percentuais que não somam 100%
      Quando eu lanço uma despesa de "200" com rateio "Percentual"
      E informo "<ana>" para Ana Souza e "<bruno>" para Bruno Lima
      Então o indicador de soma mostra "<indicador>"
      E vejo o erro "A soma dos percentuais deve ser exatamente 100%. Soma recebida: <soma>%."

      Exemplos:
        | ana | bruno | indicador              | soma |
        | 50  | 49,9  | Soma: 99,9% de 100%    | 99.9 |
        | 60  | 41    | Soma: 101% de 100%     | 101  |

    @RN11 @CTW10
    Cenário: Aceitar percentuais que somam 100%
      Quando eu lanço a despesa "Mercado" de "200" com rateio "Percentual"
      E informo "50" para Ana Souza e "50" para Bruno Lima
      Então a despesa é lançada com Ana Souza "R$ 100,00 (50%)" e Bruno Lima "R$ 100,00 (50%)"

  Regra: no rateio por valor exato, a soma deve ser igual ao valor líquido

    @RN12 @CT15 @CTW11
    Cenário: Indicar soma diferente do valor líquido
      Quando eu informo o valor "150" com rateio "Valor exato"
      E informo "50" para Ana Souza, "50" para Bruno Lima e "49,99" para Carla Mendes
      Então o indicador de soma mostra "Soma: R$ 149,99 de R$ 150,00" como inválido

  Regra: o valor total deve estar entre R$ 0,01 e R$ 50.000,00

    @RN13 @CT16 @CTW12
    Esquema do Cenário: Validar os limites do valor total
      Quando eu lanço a despesa "Teste" de "<valor>" com rateio "Igualitário"
      Então o resultado é "<resultado>"

      Exemplos:
        | valor     | resultado                                                                              |
        | 0         | O valor total deve estar entre R$ 0,01 e R$ 50.000,00. Valor recebido: 0.              |
        | 0,01      | despesa lançada                                                                        |
        | 50000     | despesa lançada                                                                        |
        | 50000,01  | O valor total deve estar entre R$ 0,01 e R$ 50.000,00. Valor recebido: 50000.01.       |
        | 10,555    | O valor total deve ter no máximo 2 casas decimais.                                     |

  Regra: desconto acima de 50% só pode ser lançado pelo ADMIN

    @RN14 @CT17 @CTW13
    Cenário: MEMBRO tenta lançar desconto de 60%
      Dado que estou logado como "bruno@rateiojusto.com"
      Quando eu lanço a despesa "Souvenir" de "100" com desconto de "60" por cento
      Então vejo o erro "Descontos acima de 50% só podem ser lançados pelo ADMIN do grupo."

    @RN14 @CT17
    Cenário: ADMIN lança desconto de 60%
      Quando eu lanço a despesa "Souvenir" de "100" com desconto de "60" por cento
      Então a despesa é lançada com valor líquido "R$ 40,00"
```

---

## Funcionalidade: Acerto de contas

```gherkin
# language: pt
@balanco
Funcionalidade: Acerto de contas do grupo
  Como participante de um grupo
  Quero ver quanto cada um pagou e deve
  Para acertar as contas com o menor número de transferências

  Contexto:
    Dado que o banco está no estado do seed
    E estou logado como "ana@rateiojusto.com"

  Regra: os saldos consideram apenas despesas pendentes e sempre somam zero

    @RN19 @CT22 @CTW14
    Cenário: Consultar o balanço da Viagem Floripa 2026
      Quando eu abro a aba "Balanço" do grupo "Viagem Floripa 2026"
      Então vejo total gasto "R$ 1.905,00", pendente "R$ 1.725,00" e quitado "R$ 180,00"
      E as transferências são:
        | de           | para      | valor      |
        | Carla Mendes | Ana Souza | R$ 285,00  |
        | Bruno Lima   | Ana Souza | R$ 265,00  |

    @RN18 @RN19 @CT21 @CTW14
    Cenário: Quitar uma despesa remove-a dos saldos
      Dado que estou na aba "Despesas" do grupo "Viagem Floripa 2026"
      Quando eu quito a despesa "Hospedagem"
      Então a despesa aparece como "QUITADA" e sem botões de ação
      E na aba "Balanço" vejo pendente "R$ 525,00" e quitado "R$ 1.380,00"
      E as transferências passam a ser "Ana Souza → Bruno Lima R$ 135,00" e "Ana Souza → Carla Mendes R$ 115,00"
```

---

## Funcionalidade: Ciclo de vida do grupo

```gherkin
# language: pt
@grupos
Funcionalidade: Ciclo de vida do grupo
  Como ADMIN de um grupo
  Quero fechar o grupo quando a viagem ou evento terminar
  Para que ninguém altere as despesas depois do acerto

  Regra: somente o ADMIN fecha o grupo, e o fechamento é irreversível

    @RN9 @CT12 @CTW13
    Cenário: MEMBRO não vê o botão de fechar grupo
      Dado que estou logado como "bruno@rateiojusto.com"
      Quando eu abro a aba "Balanço" do grupo "Viagem Floripa 2026"
      Então não vejo o botão "Fechar Grupo"

    @RN9 @CTW16
    Cenário: ADMIN fecha o grupo
      Dado que estou logado como "ana@rateiojusto.com"
      E estou na aba "Balanço" do grupo "Viagem Floripa 2026"
      Quando eu clico em "Fechar Grupo" e confirmo
      Então vejo a mensagem "Grupo fechado com sucesso."
      E o status do grupo é "FECHADO"

  Regra: em grupo fechado não se cria, edita nem exclui despesa, mas ainda se quita

    @RN15 @CT18 @CTW15
    Cenário: Abrir um grupo fechado
      Dado que estou logado como "ana@rateiojusto.com"
      Quando eu abro o grupo "Festa de Fim de Ano"
      Então vejo o aviso "Este grupo está FECHADO: não é possível criar, editar ou excluir despesas."
      E não vejo o botão "Nova despesa"
      E a despesa "Buffet" mostra apenas o botão "Quitar"

  Regra: o grupo tem no máximo 20 participantes

    @RN6 @CT09 @CTW17
    Cenário: Adicionar o 21º participante
      Dado que estou logado como "ana@rateiojusto.com"
      E estou na aba "Membros" do grupo "Grupo Lotado" com "20/20 participantes"
      Quando eu adiciono o e-mail "eva@rateiojusto.com"
      Então vejo o erro "O grupo já atingiu o limite máximo de 20 participantes."
```

---

## Funcionalidade: Acesso e sessão

```gherkin
# language: pt
@autenticacao
Funcionalidade: Acesso e sessão
  Como usuário do RateioJusto
  Quero que só eu acesse meus grupos
  Para manter meus dados financeiros protegidos

  Regra: páginas privadas exigem sessão

    @RW1 @CTW01
    Cenário: Voltar à página desejada após o login
      Dado que não estou logado
      Quando eu acesso a página do grupo "Viagem Floripa 2026"
      Então sou levado para a tela de login
      E ao entrar como "ana@rateiojusto.com" volto para a página do grupo

    @RW2 @CTW03
    Cenário: Sair encerra a sessão
      Dado que estou logado como "ana@rateiojusto.com"
      Quando eu clico em "Sair"
      E tento acessar "/grupos" pela barra de endereço
      Então sou levado para a tela de login

  Regra: credenciais inválidas não revelam se o e-mail existe

    @REQ2 @CT05 @CTW02
    Esquema do Cenário: Login inválido
      Quando eu tento entrar com "<email>" e "<senha>"
      Então vejo o erro "E-mail ou senha inválidos."

      Exemplos:
        | email                      | senha       |
        | ana@rateiojusto.com        | Errada@123  |
        | naoexiste@rateiojusto.com  | Senha@123   |
```

## Observação

As tags `@RNx`, `@RWx`, `@CTxx` e `@CTWxx` permitem filtrar a execução por regra ou por caso (ex.: `--tags @rateio`) e mantêm a rastreabilidade quando os cenários forem automatizados.
