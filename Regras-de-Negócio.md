## Formato de erro

Todas as respostas de erro seguem o formato:

```json
{ "erro": "CODIGO_SEMANTICO", "mensagem": "Texto legível", "detalhes": "opcional" }
```

| Status | Uso |
|---|---|
| 400 `VALIDACAO` / `JSON_INVALIDO` | Campo obrigatório ausente, tipo ou formato inválido, JSON malformado |
| 401 `NAO_AUTENTICADO` | Token ausente, malformado, inválido ou expirado; login inválido |
| 403 `ACESSO_NEGADO` / `DESCONTO_REQUER_ADMIN` | Não participante, papel insuficiente |
| 404 `NAO_ENCONTRADO` | Recurso ou rota inexistente, ID em formato inválido |
| 409 (vários códigos) | Conflito de estado (duplicidade, grupo fechado, despesa quitada) |
| 422 (vários códigos) | Regra de negócio violada (limites, somas do rateio) |

## Usuários e autenticação

- **Cadastro**: `nome`, `email` e `senha` são obrigatórios. Nome com até 100 caracteres.
- **E-mail**: deve ter formato válido e ser **único**, sem diferenciar maiúsculas/minúsculas (é salvo em minúsculas). Duplicado → `409 EMAIL_JA_CADASTRADO`.
- **Senha**: mínimo **8** caracteres, ao menos **1 maiúscula**, **1 número** e **1 caractere especial**. Cada regra violada gera uma mensagem em `detalhes`.
- A senha é armazenada com hash `bcrypt` e nunca é retornada.
- **Login** retorna JWT válido por **2 horas** (`expiresIn: 7200`). E-mail inexistente e senha errada retornam a mesma mensagem (`401`), para não revelar quais e-mails existem.

## Grupos e membros

- Quem cria o grupo vira **ADMIN**; o status inicial é **ABERTO**.
- Nome do grupo é obrigatório (até 100 caracteres); descrição é opcional (até 200).
- Somente o ADMIN adiciona membros, **por e-mail de usuário já cadastrado**; eles entram como **MEMBRO**.
  - E-mail não cadastrado → `404`.
  - Usuário que já participa → `409 MEMBRO_JA_EXISTE`.
- Limite de **1 a 20 participantes**. Adicionar o 21º → `422 LIMITE_PARTICIPANTES_EXCEDIDO`.
- O **ADMIN não pode ser removido** (o grupo sempre tem um ADMIN) → `422 REMOCAO_ADMIN_NAO_PERMITIDA`.
- Membro que participa de alguma despesa (como autor, pagador ou no rateio) não pode ser removido → `409 MEMBRO_COM_DESPESAS`.
- Somente o ADMIN **fecha** o grupo. `ABERTO → FECHADO` é irreversível. Fechar de novo → `409 GRUPO_JA_FECHADO`.
- Somente o ADMIN **exclui** o grupo; as despesas são excluídas junto.
- Quem não participa do grupo não vê grupo, membros, despesas nem balanço → `403 ACESSO_NEGADO`.

## Despesas

- **Grupo FECHADO**: não é possível criar, editar nem excluir despesas → `409 GRUPO_FECHADO`. Quitar continua permitido (acerto após o fechamento).
- **Valor total**: entre **R$ 0,01** e **R$ 50.000,00** (inclusive) → fora disso `422 VALOR_FORA_DO_LIMITE`. Valor ausente, não numérico ou com mais de 2 casas decimais → `400 VALIDACAO`.
- **Desconto** (`descontoPercentual`): opcional, padrão 0.
  - Entre 0% e 50%: qualquer participante.
  - Acima de 50%: somente o ADMIN → `403 DESCONTO_REQUER_ADMIN`.
  - Menor que 0% ou maior que 100% → `422 DESCONTO_FORA_DO_LIMITE`.
- **Valor líquido** = total − desconto, arredondado ao centavo (meio para cima). Precisa ser ≥ R$ 0,01 → `422 VALOR_LIQUIDO_INVALIDO` (ex.: desconto de 100%).
- **Quem pagou** (`pagoPorId`): opcional (padrão: o autor), mas precisa ser membro → `422 PAGADOR_NAO_MEMBRO`.
- **Permissões**: apenas o **autor** da despesa ou o **ADMIN** do grupo pode editar, excluir ou quitar → `403 ACESSO_NEGADO`.
- **Despesa QUITADA** não pode ser editada nem excluída por ninguém → `409 DESPESA_QUITADA`. Quitar de novo → `409 DESPESA_JA_QUITADA`.
- **Edição** (PUT) é substituição completa; o autor original é mantido e o limite de desconto > 50% é avaliado pelo papel de quem está editando.

## Tipos de rateio

- **IGUALITARIO**: divide o valor líquido igualmente entre `participantes` (se omitido, entre todos os membros).
- **PERCENTUAL**: `divisoes: [{ usuarioId, percentual }]`.
  - Cada percentual > 0 e ≤ 100, com até 2 casas → senão `422 PERCENTUAL_INVALIDO`.
  - A soma deve ser **exatamente 100%** (99,9% ou 101% falham) → `422 SOMA_PERCENTUAIS_INVALIDA`.
- **VALOR_EXATO**: `divisoes: [{ usuarioId, valor }]`.
  - Cada valor ≥ R$ 0,01, com até 2 casas → senão `422 VALOR_INDIVIDUAL_INVALIDO`.
  - A soma deve ser **igual ao valor líquido**, ao centavo → `422 SOMA_VALORES_INVALIDA`.
- Em todos os tipos, os participantes devem ser membros do grupo (`PARTICIPANTE_NAO_MEMBRO`), sem repetição (`PARTICIPANTE_DUPLICADO`) e com pelo menos 1 (`PARTICIPANTES_VAZIO`), todos `422`.

## Arredondamento

Todos os cálculos são feitos em centavos inteiros e são determinísticos:

- **IGUALITARIO**: cada um recebe `piso(líquido / n)`; os centavos que sobram vão, um a um, para os **primeiros participantes na ordem enviada**. Ex.: R$ 100,00 / 3 = 33,34 · 33,33 · 33,33.
- **PERCENTUAL**: cada parte = `piso(líquido × percentual)`; as sobras vão, uma a uma, na ordem de `divisoes`.
- **Desconto**: arredondamento meio para cima no centavo.

## Balanço e acerto de contas

- `totalGasto` = soma dos valores líquidos de **todas** as despesas do grupo (inclui as quitadas).
- `totalPendente` e `totalQuitado` separam o que ainda compõe os saldos do que já foi acertado.
- Por membro, `totalPago` e `totalDevido` consideram **apenas despesas não quitadas**.
- `saldo = totalPago − totalDevido`: positivo = tem a receber (`A_RECEBER`); negativo = deve pagar (`A_PAGAR`); zero = `QUITE`. A soma dos saldos é sempre 0.
- `transferencias`: lista simplificada de "quem paga quanto para quem". Algoritmo guloso: o maior devedor paga ao maior credor até zerar (no máximo N−1 transferências). Desempate por nome e depois por id.

## Ordem das validações

Útil para saber qual erro esperar quando há mais de um problema na mesma requisição:

- **Criar despesa**: `401 → 404 grupo → 403 não participante → 409 grupo FECHADO → 400 estrutura → 422 valor/desconto fora do limite → 403 desconto > 50% sem ser ADMIN → 422 valor líquido → 422 pagador → 422 rateio`
- **Editar/Excluir despesa**: `401 → 404 grupo → 403 não participante → 404 despesa → 409 grupo FECHADO → 409 despesa QUITADA → 403 não é autor nem ADMIN → (editar) mesmas validações da criação`
- **Quitar despesa**: `401 → 404 grupo → 403 não participante → 404 despesa → 409 já QUITADA → 403 não é autor nem ADMIN`

## Observações importantes

- Os limites (participantes, valores, desconto, tamanhos de texto) estão centralizados em `backend/src/utils/regras.js`.
- O frontend só bloqueia campos vazios ou não numéricos; as regras de negócio são validadas pela API e exibidas na interface.
