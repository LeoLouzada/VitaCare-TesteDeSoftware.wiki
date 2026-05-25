# CT-VB-01 — Cadastro de medicamento com nome de 1 caractere (mínimo válido)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-01 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | T1 — Cadastro bem-sucedido de medicamento |
| **Requisito / MF** | R1 |
| **Responsável** | Leonardo Louzada |
| **Estado** | A |

## Objetivo
Verificar que o sistema aceita o valor de borda mínimo válido para o campo "nome": uma string de exatamente 1 caractere.

## Análise de Valores de Borda

| Valor | Posição na borda | Classe | Esperado |
|---|---|---|---|
| _(vazio)_ — 0 chars | Abaixo do mínimo | ❌ Inválida | Rejeitado |
| **"A" — 1 char** | **✅ Mínimo válido (testado)** | Válida | Aceito |
| "Ab" — 2 chars | Acima do mínimo | Válida | Aceito |

## Pré-condições
- Backend e frontend em execução

## Dados de Entrada

| Campo | Valor | Borda |
|---|---|---|
| nome | A | ✅ Mínimo válido (1 char) |
| dosagem | 10mg | — |
| horario | 07:00 | — |
| frequencia | Diário | — |

## Passos de Execução
1. Abrir o formulário **+ Novo Remédio**
2. Digitar apenas `A` no campo Nome
3. Preencher os demais campos
4. Clicar em **Salvar**

## Resultado Esperado
- Medicamento com nome "A" cadastrado com sucesso
- HTTP **201** retornado

## Resultado Obtido
O campo Nome aceitou a entrada de 1 único caractere "A" sem exibir qualquer erro de validação. O botão "Salvar" ficou habilitado normalmente. Ao salvar, a snackbar exibiu **"Remédio cadastrado!"** e o medicamento "A" apareceu na lista. A requisição `POST /api/remedios` retornou **HTTP 201**. A validação `@NotBlank` do Spring aceita qualquer string não vazia, incluindo strings de 1 caractere, conforme esperado.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
