# CT-VB-09 — Busca com campo vazio — 0 caracteres (borda inferior)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-09 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | T24 / TF21 — Restauração da lista ao limpar busca |
| **Requisito / MF** | R10 / F21 |
| **Responsável** | Rafael Chagas |
| **Estado** | A |

## Objetivo
Verificar que ao esvaziar o campo de busca (0 caracteres), o sistema restaura a listagem completa de medicamentos.

## Análise de Valores de Borda

| Valor | Posição | Classe | Esperado |
|---|---|---|---|
| **_(vazio)_ — 0 chars** | **Borda inferior (testado)** | Especial | Todos os medicamentos |
| "a" — 1 char | Mínimo de filtro | Válida | Filtragem ativa |

## Pré-condições
- Medicamentos: "Losartana", "Atenolol", "Metformina"
- Campo de busca com valor "los" (apenas "Losartana" visível)

## Dados de Entrada

| Campo | Antes | Após |
|---|---|---|
| Termo de busca | los | _(vazio — 0 chars)_ |

## Passos de Execução
1. Digitar `los` → confirmar apenas "Losartana" visível
2. Clicar no botão **X** de limpar busca
3. Observar resultado

## Resultado Esperado
- Todos os 3 medicamentos restaurados
- Campo de busca vazio

## Resultado Obtido
Ao clicar no botão X (limpar busca), o valor de `termoBusca` voltou para string vazia, o método `limparBusca()` foi chamado (conforme implementado no componente), que por sua vez chama `carregar()` sem parâmetros. A requisição `GET /api/remedios` (sem `?nome=`) foi disparada e os 3 medicamentos voltaram a ser exibidos. O botão X desapareceu do campo (pois o `*ngIf="termoBusca"` voltou a ser falso). Comportamento completamente correto.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
