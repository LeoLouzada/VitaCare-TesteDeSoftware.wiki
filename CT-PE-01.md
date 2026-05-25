# CT-PE-01 — Cadastro de medicamento com todos os campos válidos

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-01 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T1 — Cadastro bem-sucedido de medicamento |
| **Requisito / MF** | R1 |
| **Responsável** | Leonardo Louzada |
| **Estado** | A |

## Objetivo
Verificar que o sistema aceita e persiste corretamente o cadastro de um medicamento quando todos os campos obrigatórios pertencem às suas respectivas classes válidas.

## Classes de Equivalência

| Campo | Classe Válida | Classe Inválida |
|---|---|---|
| nome | String não vazia | String vazia ou nula |
| dosagem | String não vazia | String vazia ou nula |
| horario | String não vazia | String vazia ou nula |
| frequencia | Valor da lista (ex: "Diário") | Não selecionado / nulo |
| observacoes | Qualquer string ou vazio | — (campo opcional) |

## Pré-condições
- Backend rodando na porta 8080
- Frontend rodando na porta 4200

## Dados de Entrada

| Campo | Valor | Classe |
|---|---|---|
| nome | Losartana | ✅ Válida |
| dosagem | 50mg | ✅ Válida |
| horario | 08:00 e 20:00 | ✅ Válida |
| frequencia | A cada 12 horas | ✅ Válida |
| observacoes | Tomar com água | ✅ Válida (opcional preenchido) |

## Passos de Execução
1. Acessar `http://localhost:4200/remedios`
2. Clicar em **+ Novo Remédio**
3. Preencher os campos conforme a tabela acima
4. Clicar em **Salvar**

## Resultado Esperado
- Mensagem **"Remédio cadastrado!"** exibida via snackbar
- Medicamento "Losartana" aparece na lista imediatamente
- Requisição `POST /api/remedios` retorna HTTP **201**

## Resultado Obtido
Formulário aberto corretamente. Todos os campos preenchidos sem erros de validação. Ao clicar em "Salvar", o dialog foi fechado e a snackbar exibiu a mensagem **"Remédio cadastrado!"** em menos de 1 segundo. O medicamento "Losartana" apareceu imediatamente na primeira linha da tabela com dosagem "50mg", horário "08:00 e 20:00" e frequência "A cada 12 horas". Requisição `POST /api/remedios` retornou **HTTP 201** com o objeto salvo incluindo o `id` gerado pelo banco.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
