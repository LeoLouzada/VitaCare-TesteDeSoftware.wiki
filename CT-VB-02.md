# CT-VB-02 — Cadastro de medicamento com nome vazio — 0 caracteres (abaixo do mínimo)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-02 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | T2 — Rejeição de cadastro com nome em branco |
| **Requisito / MF** | R1 / F1 |
| **Responsável** | Leonardo Louzada |
| **Estado** | A |

## Objetivo
Verificar que o sistema rejeita o valor imediatamente abaixo do mínimo válido para o campo "nome": 0 caracteres.

## Análise de Valores de Borda

| Valor | Posição na borda | Classe | Esperado |
|---|---|---|---|
| **_(vazio)_ — 0 chars** | **❌ Abaixo do mínimo (testado)** | Inválida | Rejeitado |
| "A" — 1 char | Mínimo válido | Válida | Aceito |

## Pré-condições
- Backend e frontend em execução

## Dados de Entrada

| Campo | Valor | Borda |
|---|---|---|
| nome | _(vazio — 0 chars)_ | ❌ Abaixo do mínimo |
| dosagem | 50mg | — |
| horario | 08:00 | — |
| frequencia | Diário | — |

## Passos de Execução
1. Abrir formulário **+ Novo Remédio**
2. Deixar o campo **Nome** em branco
3. Preencher os demais campos
4. Interagir com o campo nome e sair
5. Tentar clicar em **Salvar**

## Resultado Esperado
- Mensagem **"Nome é obrigatório"** exibida
- Botão desabilitado

## Resultado Obtido
Com 0 caracteres no campo nome, o sistema exibiu a mensagem de validação **"Nome é obrigatório"** imediatamente após a saída do campo. O botão "Salvar" permaneceu desabilitado. Complementando o CT-VB-01, a diferença de comportamento entre 0 e 1 caractere é clara: 0 chars → rejeitado; 1 char → aceito. A borda mínima de 1 caractere está corretamente implementada pela anotação `@NotBlank` do Spring e pela validação `Validators.required` do Angular.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
