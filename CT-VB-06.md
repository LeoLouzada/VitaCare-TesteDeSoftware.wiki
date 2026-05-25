# CT-VB-06 — Cadastro de consulta com data de hoje (borda inferior futura)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-06 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | T8 — Cadastro bem-sucedido de consulta |
| **Requisito / MF** | R3 |
| **Responsável** | Kaua Evaristo |
| **Estado** | A |

## Objetivo
Verificar o comportamento ao usar a data de hoje como valor de borda para o campo "data" de uma consulta.

## Análise de Valores de Borda

| Valor | Posição | Classe | Esperado |
|---|---|---|---|
| Ontem | Abaixo da borda | Passado | Aceito com aviso |
| **Hoje** | **✅ Borda (testado)** | Presente | Aceito |
| Amanhã | Acima da borda | Futuro | Aceito normalmente |

## Pré-condições
- Backend e frontend em execução

## Dados de Entrada

| Campo | Valor | Borda |
|---|---|---|
| medico | Dr. Borda | — |
| especialidade | Clínico Geral | — |
| data | _(data de hoje)_ | ✅ Borda (presente) |
| status | AGENDADA | — |

## Passos de Execução
1. Abrir formulário **+ Nova Consulta**
2. Selecionar a data de hoje no datepicker
3. Preencher os demais campos
4. Clicar em Salvar

## Resultado Esperado
- Consulta cadastrada com sucesso
- HTTP 201 com data no formato `yyyy-MM-dd`

## Resultado Obtido
O datepicker permitiu selecionar a data de hoje sem qualquer restrição visual. A consulta foi cadastrada com sucesso (HTTP 201). Nenhum aviso sobre "data atual" foi exibido. O campo `data` foi enviado e persistido no formato correto `"2025-05-25"`. Na listagem, a data apareceu formatada como `dd/MM/yyyy` pelo pipe `date:'dd/MM/yyyy'` do Angular.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
