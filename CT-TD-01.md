# CT-TD-01 — Cadastro de medicamento — combinações de campos obrigatórios

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-01 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | T1, T2, T3, T4 |
| **Requisito / MF** | R1 / F1 |
| **Responsável** | Leonardo Louzada |
| **Estado** | A |

## Objetivo
Verificar o comportamento do sistema para todas as combinações de preenchimento dos campos obrigatórios do cadastro de medicamento.

## Tabela de Decisão

| # | Nome | Dosagem | Horário | Frequência | Ação esperada |
|---|---|---|---|---|---|
| R1 | ✅ | ✅ | ✅ | ✅ | Cadastro realizado — HTTP 201 |
| R2 | ❌ | ✅ | ✅ | ✅ | Erro: "Nome é obrigatório" |
| R3 | ✅ | ❌ | ✅ | ✅ | Erro: "Dosagem é obrigatória" |
| R4 | ✅ | ✅ | ❌ | ✅ | Erro: "Horário é obrigatório" |
| R5 | ❌ | ❌ | ❌ | ❌ | Todos os erros exibidos |

## Pré-condições
- Backend e frontend em execução

## Resultado Obtido

**R1 — Todos válidos:** Cadastro realizado com sucesso. HTTP 201. Snackbar "Remédio cadastrado!" exibida. ✅

**R2 — Nome em branco:** Mensagem "Nome é obrigatório" exibida abaixo do campo. Botão "Salvar" desabilitado. Nenhuma requisição disparada. ✅

**R3 — Dosagem em branco:** Mensagem "Dosagem é obrigatória" exibida. Botão desabilitado. A validação `@NotBlank` no campo dosagem funcionou corretamente tanto no Angular (`Validators.required`) quanto na API (HTTP 400 com `"dosagem": "Dosagem é obrigatória"`). ✅

**R4 — Horário em branco:** Mensagem "Horário é obrigatório" exibida. Botão desabilitado. Comportamento idêntico ao campo nome e dosagem. ✅

**R5 — Todos em branco:** Ao interagir com todos os campos sem preencher, as 3 mensagens de validação foram exibidas simultaneamente. O botão "Salvar" permaneceu desabilitado enquanto qualquer campo obrigatório estivesse vazio. O formulário Reactive Form do Angular agrega todos os erros corretamente. ✅

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
