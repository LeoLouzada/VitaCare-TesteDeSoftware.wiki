# CT-TD-05 — Filtro de consultas — status e existência de registros

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-05 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | T22, T23 |
| **Requisito / MF** | R9 / F18, F19 |
| **Responsável** | Kaua Evarsito |
| **Estado** | A |

## Objetivo
Verificar o comportamento do filtro de consultas para combinações entre status selecionado e existência de registros.

## Tabela de Decisão

| # | Filtro | Registros com esse status | Ação esperada |
|---|---|---|---|
| R1 | Todas | — | Todos exibidos |
| R2 | AGENDADA | ✅ | Apenas agendadas |
| R3 | AGENDADA | ❌ | Lista vazia (sem erro) |
| R4 | REALIZADA | ✅ | Apenas realizadas |
| R5 | CANCELADA | ✅ | Apenas canceladas |
| R6 | Todas (após filtro) | — | Todos restaurados |

## Pré-condições
- 1 consulta de cada status cadastrada

## Resultado Obtido

**R1 — Todas:** Sem filtro ativo, todas as consultas (3) foram exibidas com seus respectivos badges coloridos. ✅

**R2 — Agendadas com registros:** Apenas as consultas com badge azul foram exibidas. URL: `?status=AGENDADA`. HTTP 200. ✅

**R3 — Agendadas sem registros:** Após excluir todas as agendadas, ao filtrar por "Agendadas" a lista ficou vazia sem exibir erro. HTTP 200 com array vazio `[]`. ✅

**R4 — Realizadas:** Apenas consultas com badge verde exibidas. `?status=REALIZADA` na URL. ✅

**R5 — Canceladas:** Apenas consultas com badge vermelho exibidas. `?status=CANCELADA` na URL. ✅

**R6 — Restaurar para Todas:** Após qualquer filtro, ao clicar em "Todas" a requisição `GET /api/consultas` foi enviada **sem parâmetro `status`**, retornando todos os registros. ✅

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
