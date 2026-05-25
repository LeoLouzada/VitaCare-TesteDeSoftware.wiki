# CT-PE-07 — Cadastro de consulta sem médico informado (classe inválida)

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-07 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T9 — Rejeição de cadastro de consulta sem médico |
| **Requisito / MF** | R3 |
| **Responsável** | Mario Eduardo |
| **Estado** | A |

## Objetivo
Verificar que o sistema rejeita o cadastro de consulta quando o campo "médico" pertence à classe inválida (string vazia).

## Classes de Equivalência

| Campo | Classe Válida | Classe Inválida (testada) |
|---|---|---|
| medico | String não vazia | **String vazia ← testado** |
| especialidade | Valor da lista | Fora da lista |
| data | Data válida | Formato inválido / nulo |

## Pré-condições
- Backend e frontend em execução

## Dados de Entrada

| Campo | Valor | Classe |
|---|---|---|
| medico | _(em branco)_ | ❌ Inválida |
| especialidade | Geriatra | ✅ Válida |
| data | (amanhã) | ✅ Válida |
| status | AGENDADA | ✅ Válida |

## Passos de Execução
1. Abrir formulário **+ Nova Consulta**
2. Deixar o campo médico em branco
3. Preencher especialidade e data
4. Clicar no campo médico e depois fora
5. Tentar clicar em Salvar

## Resultado Esperado
- Mensagem **"Obrigatório"** exibida abaixo do campo médico
- Botão **"Salvar"** permanece desabilitado
- Nenhuma requisição enviada

## Resultado Obtido
Ao interagir com o campo médico e sair sem preencher, a mensagem **"Obrigatório"** foi exibida em vermelho abaixo do campo. O botão "Salvar" permaneceu desabilitado. Nenhuma requisição `POST` foi enviada ao backend, confirmado pela ausência de novas entradas na aba Network do DevTools. O comportamento foi idêntico ao deixar o campo especialidade ou data vazio — todos os campos obrigatórios bloqueiam o envio independentemente.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
