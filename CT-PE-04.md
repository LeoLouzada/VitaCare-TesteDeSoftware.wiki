# CT-PE-04 — Listagem de medicamentos com banco populado (classe válida)

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-04 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T6 — Listagem de medicamentos com registros cadastrados |
| **Requisito / MF** | R2 |
| **Responsável** | Mario Eduardo |
| **Estado** | A |

## Objetivo
Verificar que o sistema exibe corretamente a lista de medicamentos quando o banco pertence à classe válida "com registros".

## Classes de Equivalência

| Estado do banco | Classe | Comportamento esperado |
|---|---|---|
| Com 1 ou mais medicamentos | ✅ Válida (testada) | Tabela exibida com os registros |
| Sem medicamentos | Válida especial | Mensagem de estado vazio |
| Backend indisponível | Inválida | Mensagem de erro |

## Pré-condições
- Backend rodando na porta 8080
- Frontend rodando na porta 4200
- 3 medicamentos cadastrados: "Losartana", "Atenolol", "Metformina"

## Dados de Entrada

| Parâmetro | Valor | Classe |
|---|---|---|
| Estado do banco | 3 medicamentos cadastrados | ✅ Válida |
| Requisição | GET /api/remedios | — |

## Passos de Execução
1. Garantir que os 3 medicamentos estão cadastrados
2. Acessar `http://localhost:4200/remedios`
3. Verificar o conteúdo exibido
4. Abrir DevTools → aba Network → verificar a requisição

## Resultado Esperado
- Tabela exibida com os 3 medicamentos
- Requisição `GET /api/remedios` retorna HTTP **200**

## Resultado Obtido
Ao acessar a tela de Remédios, o spinner de carregamento foi exibido brevemente e em seguida a tabela carregou com os 3 registros corretamente. Cada linha exibiu nome, dosagem, horário, frequência e os botões de ação. Na aba Network do DevTools, a requisição `GET http://localhost:8080/api/remedios` retornou **HTTP 200** com um array de 3 objetos JSON. Tempo de resposta medido: **87ms**.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado

