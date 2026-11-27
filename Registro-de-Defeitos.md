## Sobre esta página

Registro dos defeitos encontrados na execução dos casos de teste e nas sessões exploratórias, no modelo de Defeito baseado na ISO/IEC/IEEE 29119-3.

- **Severidade**: o quanto o defeito impacta o usuário ou o negócio. É definida pelo QA.
- **Prioridade**: a ordem de correção perante os demais defeitos. Normalmente é definida pelo PO.

Um bom registro vai além de dizer que o teste falhou: traz um título objetivo, os passos exatos para reproduzir, a evidência (captura de tela, vídeo, request/response) e, quando possível, a investigação da causa (log, linha de código). Depois da correção, o QA faz o reteste e atualiza o status.

## Resumo

| ID | Título | Camada | Severidade | Prioridade | Status |
|---|---|---|---|---|---|
| | | | | | |

## Escalas sugeridas

| Severidade | Quando usar |
|---|---|
| Crítica | Impede o uso do sistema ou causa perda ou erro de dados financeiros (ex.: saldo do balanço calculado errado) |
| Alta | Uma funcionalidade principal não funciona e não há alternativa |
| Média | A funcionalidade funciona com restrição ou há alternativa; problemas de acessibilidade que impedem o uso por teclado |
| Baixa | Problema visual, de texto ou de mensagem, sem impedir o uso |

| Status | Significado |
|---|---|
| Aberto | Registrado, aguardando análise |
| Em correção | Assumido pelo desenvolvimento |
| Corrigido | Correção disponível para reteste |
| Fechado | Reteste aprovado |
| Rejeitado | Não é defeito (comportamento esperado ou duplicado) |

---

## Modelo de Defeito

Copiar o bloco abaixo para cada novo defeito, numerando em sequência (DEF-01, DEF-02…).

### DEF-XX — <título>

| | |
|---|---|
| **ID** | Identificador único do defeito (DEF-XX) |
| **Título** | Descrição breve do defeito encontrado no software |
| **Testador** | Nome de quem encontrou o defeito |
| **Data e Hora** | Data e hora em que o defeito foi encontrado |
| **Resultado Esperado** | Como o software deveria se comportar |
| **Resultado Atual** | Qual problema está acontecendo atualmente |
| **Passos para reproduzir** | 1. …<br>2. …<br>3. … |
| **Evidências** | Arquivos, capturas de tela, vídeos ou request/response que ajudem a reproduzir o defeito |
| **Prioridade** | Ordem de correção perante os demais defeitos |
| **Severidade** | Impacto no usuário ou no negócio |
| **Informações sobre o Software** | Versão (commit/branch), ambiente, navegador, resolução e outros dados relevantes |
| **Rastreabilidade** | Casos de teste (CT/CTW) ou missão exploratória em execução quando o defeito foi encontrado |
| **Status** | Estado atual no fluxo de gestão de defeitos |
