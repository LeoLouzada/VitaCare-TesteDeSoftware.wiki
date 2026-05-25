# CT-PE-03 — Cadastro de medicamento com dosagem textual sem unidade (classe inválida)

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-03 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T3 — Rejeição de cadastro com dosagem inválida |
| **Requisito / MF** | R1 / F2 |
| **Responsável** | Leonardo Louzada |
| **Estado** | R |

## Objetivo
Verificar que o sistema rejeita o cadastro de um medicamento quando a dosagem é preenchida com texto puro sem valor numérico, pertencendo à classe inválida de formato de dosagem.

## Classes de Equivalência

| Campo | Classe Válida | Classe Inválida (testada) |
|---|---|---|
| dosagem | String com valor numérico + unidade (ex: "50mg") | **String apenas textual (ex: "muito") ← testado** |

## Pré-condições
- Backend rodando na porta 8080
- Frontend rodando na porta 4200

## Dados de Entrada

| Campo | Valor | Classe |
|---|---|---|
| nome | Vitamina C | ✅ Válida |
| dosagem | muito | ❌ Inválida (texto sem unidade numérica) |
| horario | 12:00 | ✅ Válida |
| frequencia | Diário | ✅ Válida |

## Passos de Execução
1. Acessar `http://localhost:4200/remedios`
2. Clicar em **+ Novo Remédio**
3. Preencher o campo **Dosagem** com o valor `muito`
4. Preencher os demais campos normalmente
5. Clicar em **Salvar**

## Resultado Esperado
- Mensagem de erro exibida no campo dosagem
- Botão **"Salvar"** permanece desabilitado ou operação é rejeitada
- Nenhum medicamento é persistido no banco

## Resultado Obtido
O sistema **não** bloqueou a entrada do texto "muito" no campo dosagem. O campo aceitou o valor sem exibir mensagem de erro, o botão "Salvar" permaneceu habilitado e, ao clicar em salvar, o medicamento foi cadastrado com dosagem "muito". A requisição `POST /api/remedios` retornou **HTTP 201**. A validação de formato de dosagem **não está implementada** no frontend nem no backend — o campo `dosagem` possui apenas a anotação `@NotBlank`, que valida ausência de valor mas não o formato.

## Status Final
[ ] Aprovado  [x] Reprovado  [ ] Bloqueado

> **Defeito identificado (MF02):** O sistema não valida o formato do campo dosagem. Qualquer string não vazia é aceita, incluindo textos sem valor numérico. Ação corretiva: adicionar validação de padrão no campo (ex: `@Pattern(regexp = "^[0-9].*")`) no backend e máscara/validação no formulário Angular.
