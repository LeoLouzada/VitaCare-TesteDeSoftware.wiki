# CT-TD-10 — Listagem de consultas — filtro ativo e atualização após operação

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-10 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | T11, T12 |
| **Requisito / MF** | R4 / F4, F5 |
| **Responsável** | Rafael Chagas |
| **Estado** | A |

## Objetivo
Verificar o comportamento da listagem para combinações entre estado do banco, filtro ativo e operações realizadas.

## Tabela de Decisão

| # | Banco com registros | Filtro ativo | Operação | Ação esperada |
|---|---|---|---|---|
| R1 | ✅ | Nenhum | — | Todos exibidos |
| R2 | ❌ | Nenhum | — | Estado vazio |
| R3 | ✅ | AGENDADA | Novo cadastro (AGENDADA) | Nova aparece na lista |
| R4 | ✅ | AGENDADA | Edição → REALIZADA | Consulta some do filtro |
| R5 | ✅ | Nenhum | Exclusão | Removida imediatamente |
| R6 | ✅ | Nenhum | Backend indisponível | Mensagem de erro |

## Resultado Obtido

**R1 — Com registros, sem filtro:** Todas as consultas exibidas com badges coloridos. HTTP 200 com array de todos os registros. ✅

**R2 — Banco vazio:** Após excluir todas as consultas, a tela exibiu o estado vazio com mensagem **"Nenhuma consulta encontrada."** e botão de agendamento. ✅

**R3 — Cadastro com filtro ativo:** Com filtro "Agendadas" ativo, ao cadastrar nova consulta com status AGENDADA, o dialog foi fechado, `carregar()` foi chamado com o filtro ainda aplicado, e a nova consulta apareceu na lista filtrada imediatamente. ✅

**R4 — Edição muda status com filtro:** Com filtro "Agendadas" ativo, ao editar uma consulta e mudar para REALIZADA, após salvar a consulta **desapareceu** da lista filtrada (pois não satisfaz mais o filtro AGENDADA). Ao trocar para "Todas", a consulta reapareceu com badge verde. ✅

**R5 — Exclusão sem filtro:** A consulta foi removida imediatamente da lista após a confirmação, sem recarregar manualmente. `DELETE` retornou HTTP 204. ✅

**R6 — Backend indisponível:** Com o backend parado, ao acessar a tela de consultas a snackbar exibiu **"Erro ao carregar consultas"** em vez de uma lista vazia silenciosa. ✅

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
