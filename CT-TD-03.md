# CT-TD-03 — Cadastro de consulta — combinações de campos obrigatórios

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-03 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | T8, T9, T10 |
| **Requisito / MF** | R3 |
| **Responsável** | Mario Eduardo |
| **Estado** | A |

## Objetivo
Verificar o comportamento do sistema para as combinações de ausência dos campos obrigatórios no cadastro de consulta.

## Tabela de Decisão

| # | Médico | Especialidade | Data | Ação esperada |
|---|---|---|---|---|
| R1 | ✅ | ✅ | ✅ | Consulta cadastrada — HTTP 201 |
| R2 | ❌ | ✅ | ✅ | Erro no campo médico |
| R3 | ✅ | ❌ | ✅ | Erro no campo especialidade |
| R4 | ✅ | ✅ | ❌ | Erro no campo data |
| R5 | ❌ | ❌ | ❌ | Erros em todos os campos |

## Pré-condições
- Backend e frontend em execução

## Resultado Obtido

**R1 — Todos válidos:** Consulta cadastrada com sucesso. HTTP 201, `status: "AGENDADA"`, data no formato `yyyy-MM-dd`. Snackbar "Consulta cadastrada!" exibida. ✅

**R2 — Sem médico:** Mensagem "Obrigatório" exibida abaixo do campo médico. Botão desabilitado. ✅

**R3 — Sem especialidade:** O campo especialidade usa `<mat-select>` e sem seleção o `Validators.required` disparou corretamente com mensagem "Obrigatório". ✅

**R4 — Sem data:** Ao limpar o campo data, o datepicker ficou inválido e a mensagem "Obrigatório" foi exibida. O botão Salvar ficou desabilitado. ✅

**R5 — Todos em branco:** Todos os erros exibidos simultaneamente após interagir com cada campo. Formulário bloqueado corretamente. ✅

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
