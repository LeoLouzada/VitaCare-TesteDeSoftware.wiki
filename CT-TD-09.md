# CT-TD-09 — Validação da API — payload e ID na requisição

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-09 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | TF25 |
| **Requisito / MF** | F25 |
| **Responsável** | Rafael Chagas |
| **Estado** | A |

## Objetivo
Verificar o código HTTP retornado para todas as combinações entre validade do payload e existência do ID.

## Tabela de Decisão

| # | Payload válido | ID existe | Método | HTTP esperado |
|---|---|---|---|---|
| R1 | ✅ | — | POST | 201 |
| R2 | ❌ (vazio) | — | POST | 400 |
| R3 | ✅ | ✅ | PUT | 200 |
| R4 | ✅ | ❌ | PUT | 404 |
| R5 | ❌ (data inválida) | ✅ | PUT | 400 |
| R6 | — | ✅ | DELETE | 204 |
| R7 | — | ❌ | DELETE | 404 |

## Resultado Obtido

**R1 — POST válido:** `POST /api/remedios` com payload completo → **HTTP 201** com objeto salvo no body. ✅

**R2 — POST body vazio:** `POST /api/remedios` com `{}` → **HTTP 400** com `{"nome": "Nome é obrigatório", "dosagem": "Dosagem é obrigatória", "horario": "Horário é obrigatório"}`. Nenhum stack trace no body. ✅

**R3 — PUT id existente:** `PUT /api/remedios/1` com payload válido → **HTTP 200** com objeto atualizado. ✅

**R4 — PUT id inexistente:** `PUT /api/remedios/9999` com payload válido → **HTTP 404** com `{"mensagem": "Remédio não encontrado com id: 9999"}`. ✅

**R5 — PUT data inválida:** `PUT /api/consultas/1` com `"data": "invalido"` → **HTTP 400**. O Spring não conseguiu deserializar a string como `LocalDate` e o `GlobalExceptionHandler` retornou 400. ✅

**R6 — DELETE id existente:** `DELETE /api/remedios/1` → **HTTP 204 No Content** com body vazio. ✅

**R7 — DELETE id inexistente:** `DELETE /api/remedios/9999` → **HTTP 404** com mensagem descritiva. ✅

Em nenhum cenário foi retornado HTTP 500 nem stack trace Java exposto.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
