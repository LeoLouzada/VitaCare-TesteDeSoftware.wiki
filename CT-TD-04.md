# CT-TD-04 — Edição de medicamento — formulário e backend

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-04 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | T13, T14 |
| **Requisito / MF** | R5 / F11, F12 |
| **Responsável** | Mario Eduardo |
| **Estado** | A |

## Objetivo
Verificar as combinações entre formulário preenchido e disponibilidade do backend na edição de medicamento.

## Tabela de Decisão

| # | Formulário com dados | Dados alterados | Backend OK | Ação esperada |
|---|---|---|---|---|
| R1 | ✅ | ✅ | ✅ | Edição salva + lista atualizada |
| R2 | ✅ | ✅ | ❌ | Erro ao salvar |
| R3 | ❌ (campos vazios) | — | ✅ | Falha: dados perdidos |
| R4 | ✅ | ❌ (sem alterar) | ✅ | Dados originais mantidos |

## Pré-condições
- Medicamento "Losartana 50mg" cadastrado

## Resultado Obtido

**R1 — Edição bem-sucedida:** Ao clicar em editar, o formulário abriu com campos preenchidos. Dosagem alterada para "100mg". Ao salvar, `PUT /api/remedios/{id}` retornou **HTTP 200**. A lista exibiu imediatamente "100mg" sem recarregar a página. ✅

**R2 — Backend indisponível:** Com o backend parado, ao tentar salvar a edição, a requisição falhou e a snackbar exibiu **"Erro ao salvar remédio"**. A lista manteve o valor original "50mg". ✅

**R3 — Formulário com dados:** O formulário **sempre** abriu com os campos preenchidos corretamente (dados passados via `MAT_DIALOG_DATA`). A falha descrita nessa regra **não foi reproduzida** — os dados são sempre carregados ao abrir o dialog. ✅ (comportamento positivo: o defeito MF11 não se manifesta)

**R4 — Salvar sem alterar:** O formulário abriu com dados existentes, não foi feita nenhuma alteração e o botão Salvar foi clicado. A requisição `PUT` foi enviada com os mesmos dados originais, retornou **HTTP 200**, e a lista continuou exibindo os mesmos valores. ✅

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
