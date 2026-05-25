# CT-PE-06 — Cadastro de consulta com status válido AGENDADA

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-06 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T8 — Cadastro bem-sucedido de consulta |
| **Requisito / MF** | R3 |
| **Responsável** | Kaua Evarsito |
| **Estado** | A |

## Objetivo
Verificar que o sistema aceita o cadastro de uma consulta quando todos os campos obrigatórios são preenchidos com valores válidos.

## Classes de Equivalência

| Campo | Classe Válida | Classe Inválida |
|---|---|---|
| medico | String não vazia | Vazio ou nulo |
| especialidade | Valor da lista | Fora da lista / nulo |
| data | Data válida | Formato inválido / nulo |
| status | AGENDADA, REALIZADA ou CANCELADA | Valor fora do enum |

## Pré-condições
- Backend e frontend em execução

## Dados de Entrada

| Campo | Valor | Classe |
|---|---|---|
| medico | Dr. João Silva | ✅ Válida |
| especialidade | Cardiologista | ✅ Válida |
| data | (data futura) | ✅ Válida |
| local | Hospital São Lucas | ✅ Válida |
| status | AGENDADA (padrão) | ✅ Válida |

## Passos de Execução
1. Acessar `http://localhost:4200/consultas`
2. Clicar em **+ Nova Consulta**
3. Preencher os campos e selecionar data futura
4. Verificar status padrão como "Agendada"
5. Clicar em **Salvar**

## Resultado Esperado
- Mensagem **"Consulta cadastrada!"** exibida
- Consulta aparece com badge azul **"Agendada"**
- HTTP **201** retornado

## Resultado Obtido
O formulário de nova consulta foi aberto com o campo Status já preenchido com "Agendada" por padrão. Após preencher todos os campos e clicar em Salvar, a consulta foi cadastrada com sucesso. A snackbar exibiu **"Consulta cadastrada!"** e a consulta apareceu na lista com o badge azul "Agendada". Requisição `POST /api/consultas` retornou **HTTP 201** com `"status": "AGENDADA"` no corpo da resposta. O campo `data` foi enviado no formato correto `"yyyy-MM-dd"` conforme verificado no DevTools.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado

