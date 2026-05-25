# CT-TD-02 — Exclusão de medicamento — confirmação e backend

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-02 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | T17, T18, T19 |
| **Requisito / MF** | R7 / F15, F16 |
| **Responsável** | Leonardo Louzada |
| **Estado** | A |

## Objetivo
Verificar o comportamento para todas as combinações entre confirmação do usuário e disponibilidade do backend no fluxo de exclusão.

## Tabela de Decisão

| # | Usuário confirma | Backend disponível | Ação esperada |
|---|---|---|---|
| R1 | ❌ Cancela | — | Medicamento permanece |
| R2 | ✅ Confirma | ✅ | Excluído + "Remédio excluído!" |
| R3 | ✅ Confirma | ❌ | "Erro ao excluir" + permanece |

## Pré-condições
- Medicamento "Atenolol" cadastrado

## Resultado Obtido

**R1 — Cancelamento:** A caixa de confirmação `confirm('Excluir "Atenolol"?')` foi exibida. Ao clicar em Cancelar, o `confirm()` retornou `false`, o método retornou imediatamente sem chamar o serviço, e "Atenolol" permaneceu na lista. Nenhuma requisição HTTP foi enviada. ✅

**R2 — Confirmação + backend OK:** Ao confirmar, a requisição `DELETE /api/remedios/{id}` retornou **HTTP 204 No Content**. A snackbar exibiu **"Remédio excluído!"** e o item foi removido da lista imediatamente com nova chamada ao `carregar()`. ✅

**R3 — Confirmação + backend fora:** Com o backend parado, ao confirmar a exclusão a requisição falhou com erro de rede. O bloco `error` do `subscribe` foi acionado e a snackbar exibiu **"Erro ao excluir"**. O medicamento permaneceu na lista. Ao reiniciar o backend, o dado ainda estava persistido corretamente. ✅

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
