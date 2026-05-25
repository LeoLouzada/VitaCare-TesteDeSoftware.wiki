# CT-TD-06 — Feedback de operação — backend e tipo de operação

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-06 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | T25 |
| **Requisito / MF** | R11 / F22, F23 |
| **Responsável** | Kaua Evarsito |
| **Estado** | A |

## Objetivo
Verificar que o sistema exibe a mensagem de feedback correta para cada combinação entre operação CRUD e disponibilidade do backend.

## Tabela de Decisão

| # | Operação | Backend | Mensagem esperada |
|---|---|---|---|
| R1 | Cadastrar medicamento | ✅ | "Remédio cadastrado!" |
| R2 | Cadastrar medicamento | ❌ | "Erro ao salvar remédio" |
| R3 | Editar medicamento | ✅ | "Remédio atualizado!" |
| R4 | Editar medicamento | ❌ | "Erro ao salvar remédio" |
| R5 | Excluir medicamento | ✅ | "Remédio excluído!" |
| R6 | Excluir medicamento | ❌ | "Erro ao excluir" |
| R7 | Cadastrar consulta | ✅ | "Consulta cadastrada!" |
| R8 | Cadastrar consulta | ❌ | "Erro ao salvar consulta" |

## Resultado Obtido

**R1:** Snackbar exibiu **"Remédio cadastrado!"** em ~800ms após clicar em Salvar. Desapareceu após 3s. ✅

**R2:** Com backend parado, ao tentar cadastrar a snackbar exibiu **"Erro ao salvar remédio"**. ✅

**R3:** Após edição, snackbar **"Remédio atualizado!"** exibida corretamente. ✅

**R4:** Com backend parado na edição, snackbar exibiu **"Erro ao salvar remédio"**. ✅

**R5:** Após exclusão confirmada, snackbar exibiu **"Remédio excluído!"**. ✅

**R6:** Com backend parado na exclusão, snackbar exibiu **"Erro ao excluir"**. ✅

**R7:** Ao cadastrar consulta, snackbar exibiu **"Consulta cadastrada!"**. ✅

**R8:** Com backend parado no cadastro de consulta, snackbar exibiu **"Erro ao salvar consulta"** — verificado que a mensagem é específica para consultas, não genérica. ✅

Todas as mensagens desapareceram automaticamente após 3 segundos sem necessidade de ação do usuário, conforme configurado no `MatSnackBar` com `duration: 3000`.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
