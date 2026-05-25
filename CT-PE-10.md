# CT-PE-10 — Busca de medicamento com termo sem correspondência

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-10 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T24 / TF20 |
| **Requisito / MF** | R10 / F20 |
| **Responsável** | Rafael Chagas |
| **Estado** | A |

## Objetivo
Verificar que o sistema retorna lista vazia sem erros quando o termo buscado não corresponde a nenhum medicamento.

## Classes de Equivalência

| Termo buscado | Classe | Comportamento esperado |
|---|---|---|
| Substring existente | Válida | Retorna correspondências |
| **"xyz" — sem correspondência** | **❌ Inválida semântica (testada)** | Lista vazia, sem erro |

## Pré-condições
- Medicamentos cadastrados: "Losartana", "Atenolol", "Metformina"

## Dados de Entrada

| Campo | Valor | Classe |
|---|---|---|
| Termo de busca | xyz | ❌ Inválida semântica |

## Passos de Execução
1. Acessar `http://localhost:4200/remedios`
2. Digitar `xyz` no campo de busca
3. Observar o resultado

## Resultado Esperado
- Lista vazia sem mensagem de erro
- HTTP 200 com array vazio `[]`

## Resultado Obtido
Ao digitar "xyz", a tabela ficou vazia — nenhum dos três medicamentos foi exibido. O sistema não exibiu mensagem de erro nem travou. A requisição `GET /api/remedios?nome=xyz` retornou **HTTP 200** com array vazio `[]`. O estado de lista vazia não exibiu o componente de "estado vazio" (com ícone e botão de cadastro) pois esse componente só aparece quando a lista completa está vazia — durante a busca o comportamento correto é simplesmente não exibir linhas, o que foi o caso.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
