# CT-VB-07 — Cadastro de consulta com data de ontem (abaixo da borda)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-07 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | TF6 — Validação de data no passado |
| **Requisito / MF** | F6 |
| **Responsável** | Yves Wallace |
| **Estado** | R |

## Objetivo
Verificar que o sistema identifica e sinaliza a data de ontem como valor abaixo da borda, exibindo aviso ao usuário.

## Análise de Valores de Borda

| Valor | Posição | Classe | Esperado |
|---|---|---|---|
| **Ontem** | **❌ Abaixo da borda (testado)** | Passado | Aceito com aviso |
| Hoje | Borda | Presente | Aceito |
| Amanhã | Acima | Futuro | Aceito normalmente |

## Pré-condições
- Backend e frontend em execução

## Dados de Entrada

| Campo | Valor | Borda |
|---|---|---|
| medico | Dr. Passado | — |
| especialidade | Geriatra | — |
| data | _(data de ontem)_ | ❌ Abaixo da borda |
| status | AGENDADA | — |

## Passos de Execução
1. Abrir formulário **+ Nova Consulta**
2. Selecionar a data de ontem no datepicker
3. Observar comportamento
4. Preencher demais campos e salvar

## Resultado Esperado
- Aviso **"A data selecionada já passou"** exibido
- Sugestão para alterar status para "Realizada"

## Resultado Obtido
O datepicker **não exibiu nenhum aviso** ao selecionar a data de ontem. Nenhuma mensagem de alerta foi exibida no formulário. O sistema aceitou a data passada e a consulta foi cadastrada com status "AGENDADA" e data de ontem, sem qualquer indicação visual de que a data já havia passado. A funcionalidade de alerta para datas no passado **não está implementada** na versão atual do sistema — a RN06 prevê esse comportamento, mas não há lógica de comparação de datas no componente Angular nem validação correspondente.

## Status Final
[ ] Aprovado  [x] Reprovado  [ ] Bloqueado

> **Defeito identificado (MF06):** O sistema não valida nem sinaliza datas no passado. Ação corretiva: adicionar no `ConsultaFormComponent` um listener no campo data que compare o valor selecionado com `new Date()` e exiba um aviso, além de sugerir a alteração automática do status para `REALIZADA`.
