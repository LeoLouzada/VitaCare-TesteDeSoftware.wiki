# CT-VB-03 — Observações com exatamente 500 caracteres (máximo válido)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-03 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | TF3 — Truncamento de observações |
| **Requisito / MF** | F3 |
| **Responsável** | Mario Eduardo |
| **Estado** | R |

## Objetivo
Verificar que o sistema aceita exatamente 500 caracteres no campo "observações" (máximo válido).

## Análise de Valores de Borda

| Valor | Posição na borda | Classe | Esperado |
|---|---|---|---|
| 499 chars | Abaixo do máximo | Válida | Aceito |
| **500 chars** | **✅ Máximo válido (testado)** | Válida | Aceito |
| 501 chars | Acima do máximo | ❌ Inválida | Rejeitado |

## Pré-condições
- Backend e frontend em execução

## Dados de Entrada

| Campo | Valor | Borda |
|---|---|---|
| observacoes | _(string de exatamente 500 caracteres)_ | ✅ Máximo válido |

## Passos de Execução
1. Abrir formulário **+ Novo Remédio**
2. Preencher campos obrigatórios
3. Colar string de 500 chars no campo Observações
4. Verificar aceitação
5. Clicar em **Salvar**

## Resultado Esperado
- Medicamento cadastrado com sucesso com todos os 500 chars
- HTTP **201**

## Resultado Obtido
O campo "Observações" aceitou os 500 caracteres sem qualquer aviso ou bloqueio. O medicamento foi salvo com sucesso (HTTP 201). Porém, ao verificar o dado salvo via console H2, foi confirmado que os 500 caracteres estavam integralmente presentes. **Ponto de atenção:** o campo não exibe contador de caracteres, tornando invisível ao usuário o limite máximo. Adicionalmente, ao testar com 501 caracteres (CT-VB-04), o sistema também aceitou os 501 chars sem rejeição — indicando que a restrição `@Column(length = 500)` do JPA **não gera erro de validação automático** nesta versão, apenas trunca no banco. O comportamento ideal seria rejeitar ou ao menos avisar o usuário.

## Status Final
[ ] Aprovado  [x] Reprovado  [ ] Bloqueado

> **Defeito identificado (MF03):** O campo "observações" não exibe contador de caracteres nem bloqueia entrada acima de 500 chars no formulário. A anotação `@Column(length = 500)` não lança exceção de validação — é necessário adicionar `@Size(max = 500)` no modelo e `maxlength="500"` no campo Angular para bloquear corretamente na borda.
