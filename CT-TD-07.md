# CT-TD-07 — Edição de consulta — status, data e backend

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-07 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | T15, T16 |
| **Requisito / MF** | R6 / F13, F14 |
| **Responsável** | Yves Wallace |
| **Estado** | A |

## Objetivo
Verificar as combinações entre validade da data, status e disponibilidade do backend na edição de consulta.

## Tabela de Decisão

| # | Data válida | Status | Backend | Ação esperada |
|---|---|---|---|---|
| R1 | ✅ | REALIZADA | ✅ | Edição salva + badge verde |
| R2 | ❌ (vazio) | ✅ | ✅ | Erro no campo data |
| R3 | ✅ | REALIZADA | ❌ | Erro ao salvar |
| R4 | ✅ | CANCELADA | ✅ | Badge vermelho na lista |

## Pré-condições
- Consulta com status "AGENDADA" cadastrada

## Resultado Obtido

**R1 — Alterar para REALIZADA:** O formulário de edição abriu com dados corretos. Status alterado para "Realizada" e salvo. A requisição `PUT /api/consultas/{id}` retornou **HTTP 200**. O badge na lista mudou imediatamente para verde "Realizada" sem recarregar a página. ✅

**R2 — Data vazia:** Ao limpar o campo data no formulário de edição, a mensagem "Obrigatório" foi exibida e o botão Salvar ficou desabilitado. Nenhuma requisição foi enviada. ✅

**R3 — Backend fora:** Com o backend parado, ao tentar salvar a edição, a requisição falhou e a snackbar exibiu **"Erro ao salvar consulta"**. O badge na lista permaneceu como "Agendada". ✅

**R4 — Alterar para CANCELADA:** Status alterado para CANCELADA e salvo com sucesso. Badge na lista mudou imediatamente para vermelho "Cancelada". HTTP 200. ✅

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
