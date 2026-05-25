# CT-VB-10 — API com ID no limite máximo do tipo Long (borda superior)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-10 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | TF25 — Tratamento de payload malformado |
| **Requisito / MF** | F25 |
| **Responsável** | Rafael Chagas |
| **Estado** | A |

## Objetivo
Verificar que a API trata corretamente requisições com ID no limite máximo do tipo `Long`, retornando HTTP 404 sem HTTP 500.

## Análise de Valores de Borda

| Valor | Posição | Classe | Esperado |
|---|---|---|---|
| ID = 1 | Normal | Válida (se existir) | 200 ou 404 |
| **ID = 9223372036854775807** | **Borda superior Long.MAX_VALUE (testado)** | Inválida semântica | HTTP 404 |

## Pré-condições
- Backend rodando na porta 8080
- Postman disponível

## Dados de Entrada

| Parâmetro | Valor | Borda |
|---|---|---|
| Método | GET | — |
| Endpoint | `/api/remedios/9223372036854775807` | ✅ Long.MAX_VALUE |

## Passos de Execução
1. Abrir Postman
2. `GET http://localhost:8080/api/remedios/9223372036854775807`
3. Verificar status e corpo da resposta

## Resultado Esperado
- HTTP **404** com mensagem descritiva
- Nunca HTTP **500**

## Resultado Obtido
A requisição `GET /api/remedios/9223372036854775807` retornou **HTTP 404** com corpo `{"mensagem": "Remédio não encontrado com id: 9223372036854775807"}`. O Spring Boot tratou o valor `Long.MAX_VALUE` como um `Long` válido e passou para o `RemedioService.buscarPorId()`, que lançou `RuntimeException("Remédio não encontrado...")`, corretamente capturada pelo `GlobalExceptionHandler` e retornada como 404. Nenhum stack trace foi exposto. O sistema comportou-se identicamente a qualquer outro ID inexistente.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
