# CT-VB-04 — Observações com 501 caracteres (acima do máximo)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-04 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | TF3 — Truncamento de observações |
| **Requisito / MF** | F3 |
| **Responsável** | Mario Eduardo |
| **Estado** | R |

## Objetivo
Verificar que o sistema rejeita ou bloqueia 501 caracteres no campo "observações" (acima do máximo válido).

## Análise de Valores de Borda

| Valor | Posição na borda | Classe | Esperado |
|---|---|---|---|
| 500 chars | Máximo válido | Válida | Aceito |
| **501 chars** | **❌ Acima do máximo (testado)** | Inválida | Rejeitado com aviso |

## Pré-condições
- Backend e frontend em execução

## Dados de Entrada

| Campo | Valor | Borda |
|---|---|---|
| observacoes | _(string de 501 caracteres)_ | ❌ Acima do máximo |

## Passos de Execução
1. Abrir formulário **+ Novo Remédio**
2. Preencher campos obrigatórios
3. Colar string de 501 chars no campo Observações
4. Tentar clicar em **Salvar**

## Resultado Esperado
- Campo bloqueia ou exibe aviso de limite
- Medicamento **não** salvo com truncamento silencioso

## Resultado Obtido
O campo aceitou os 501 caracteres **sem qualquer aviso ou bloqueio**. O botão "Salvar" ficou habilitado e ao clicar, o medicamento foi cadastrado. A requisição `POST /api/remedios` retornou **HTTP 201**. Ao inspecionar o banco via console H2, o campo `observacoes` foi salvo com **500 caracteres** (último caractere cortado silenciosamente pelo banco H2 respeitando o `length = 500`). O usuário não recebeu nenhuma notificação de que o texto foi truncado — comportamento indesejado confirmado, conforme identificado no MF03.

## Status Final
[ ] Aprovado  [x] Reprovado  [ ] Bloqueado

> **Defeito confirmado (MF03):** 501 caracteres são aceitos silenciosamente com truncamento no banco. Necessário adicionar `@Size(max = 500, message = "Observações devem ter no máximo 500 caracteres")` na entidade e validação `maxLength(500)` no formulário Angular.
