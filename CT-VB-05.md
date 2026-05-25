# CT-VB-05 — Observações com 0 caracteres (mínimo válido — campo opcional)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-05 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | T5 — Cadastro com observações em branco |
| **Requisito / MF** | R1 |
| **Responsável** | Kaua Evaristo |
| **Estado** | A |

## Objetivo
Verificar que o sistema aceita 0 caracteres no campo opcional "observações", confirmando que sua ausência não impede o cadastro.

## Análise de Valores de Borda

| Valor | Posição | Classe | Esperado |
|---|---|---|---|
| **0 chars (vazio)** | **✅ Mínimo válido (testado)** | Válida (opcional) | Aceito |
| 1 char | Acima do mínimo | Válida | Aceito |

## Pré-condições
- Backend e frontend em execução

## Dados de Entrada

| Campo | Valor | Borda |
|---|---|---|
| nome | Dipirona | — |
| dosagem | 500mg | — |
| horario | 08:00 | — |
| frequencia | Diário | — |
| observacoes | _(vazio)_ | ✅ Mínimo válido (0 chars) |

## Passos de Execução
1. Abrir formulário, preencher apenas os campos obrigatórios
2. Deixar Observações em branco
3. Clicar em Salvar

## Resultado Esperado
- Cadastro realizado com sucesso
- HTTP 201 com `observacoes: null` ou `""`

## Resultado Obtido
O campo Observações vazio não gerou nenhuma mensagem de erro. O botão "Salvar" ficou habilitado e o cadastro foi realizado com sucesso. A snackbar exibiu **"Remédio cadastrado!"**. No response body da requisição `POST /api/remedios`, o campo `observacoes` retornou como `null`. Na listagem, a coluna Observações exibiu `-` para esse medicamento, conforme tratado no template com o operador ternário `r.observacoes ? ... : '-'`.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
