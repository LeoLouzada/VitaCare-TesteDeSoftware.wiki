# CT-PE-09 — Busca de medicamento com termo parcial válido

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-09 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T24 — Busca por nome parcial e case-insensitive |
| **Requisito / MF** | R10 |
| **Responsável** | Rafael Chagas |
| **Estado** | A |

## Objetivo
Verificar que o sistema retorna corretamente os medicamentos cujo nome contém o termo buscado, com comparação parcial e insensível a maiúsculas.

## Classes de Equivalência

| Termo buscado | Classe | Comportamento esperado |
|---|---|---|
| Substring do nome (ex: "los") | ✅ Válida (testada) | Retorna medicamentos correspondentes |
| Sem correspondência | Inválida semântica | Lista vazia |
| Vazio | Especial | Retorna todos |

## Pré-condições
- Medicamentos cadastrados: "Losartana", "Atenolol", "Metformina"

## Dados de Entrada

| Campo | Valor | Classe |
|---|---|---|
| Termo de busca | los | ✅ Válida (substring) |

## Passos de Execução
1. Acessar `http://localhost:4200/remedios`
2. Digitar `los` no campo de busca
3. Aguardar resultado

## Resultado Esperado
- Apenas **"Losartana"** exibida
- HTTP 200 com array de 1 objeto

## Resultado Obtido
Ao digitar "los" no campo de busca, a lista foi filtrada em tempo real exibindo apenas **"Losartana"**. Os medicamentos "Atenolol" e "Metformina" foram ocultados. A requisição `GET /api/remedios?nome=los` retornou **HTTP 200** com array de 1 elemento. Em seguida foi testada também a busca com "LOS" (maiúsculas) que retornou o mesmo resultado, confirmando o comportamento case-insensitive implementado pelo `findByNomeContainingIgnoreCase` do Spring Data.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
