# CT-PE-08 — Filtro de consultas com status REALIZADA (classe válida)

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-08 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T22 — Filtro por status |
| **Requisito / MF** | R9 |
| **Responsável** | Yves Wallace |
| **Estado** | A |

## Objetivo
Verificar que o filtro de status retorna corretamente apenas as consultas pertencentes à classe selecionada.

## Classes de Equivalência

| Valor do filtro | Classe | Comportamento esperado |
|---|---|---|
| "Todas" | Válida (sem filtro) | Exibe todos os registros |
| **"REALIZADA"** | **✅ Válida (testada)** | Exibe apenas consultas realizadas |
| "AGENDADA" | Válida | Exibe apenas agendadas |
| "CANCELADA" | Válida | Exibe apenas canceladas |

## Pré-condições
- Ao menos 1 consulta de cada status cadastrada

## Dados de Entrada

| Parâmetro | Valor | Classe |
|---|---|---|
| Filtro selecionado | Realizadas | ✅ Válida |

## Passos de Execução
1. Acessar `http://localhost:4200/consultas`
2. Abrir DevTools → Network
3. Clicar em **"Realizadas"**
4. Verificar a URL da requisição e a lista

## Resultado Esperado
- Apenas consultas com badge verde exibidas
- URL contém `?status=REALIZADA`

## Resultado Obtido
Ao clicar no botão "Realizadas", a lista foi atualizada imediatamente exibindo apenas as consultas com badge verde "Realizada". As consultas com status Agendada e Cancelada desapareceram da listagem. Na aba Network foi registrada a requisição `GET /api/consultas?status=REALIZADA` com retorno **HTTP 200** e array contendo somente os registros realizados. O parâmetro foi enviado em maiúsculas conforme o enum do backend (`REALIZADA`).

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
