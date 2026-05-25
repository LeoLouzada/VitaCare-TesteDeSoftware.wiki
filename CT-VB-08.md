# CT-VB-08 — Busca com termo de 1 caractere (mínimo válido)

| Campo | Valor |
|---|---|
| **Identificador** | CT-VB-08 |
| **Técnica** | Análise de Valor de Borda |
| **Teste referenciado** | T24 — Busca de medicamento por nome |
| **Requisito / MF** | R10 |
| **Responsável** | Yves Wallace |
| **Estado** | A |

## Objetivo
Verificar que o sistema executa a busca corretamente com o valor mínimo de 1 caractere.

## Análise de Valores de Borda

| Valor | Posição | Classe | Esperado |
|---|---|---|---|
| _(vazio)_ — 0 chars | Abaixo do mínimo | Especial | Lista completa |
| **"a" — 1 char** | **✅ Mínimo válido (testado)** | Válida | Filtra por "a" |
| "lo" — 2 chars | Acima do mínimo | Válida | Filtra por "lo" |

## Pré-condições
- Medicamentos: "Losartana", "Atenolol", "Metformina"

## Dados de Entrada

| Campo | Valor | Borda |
|---|---|---|
| Termo de busca | a | ✅ Mínimo válido (1 char) |

## Passos de Execução
1. Acessar tela de Remédios
2. Digitar `a` no campo de busca
3. Observar resultados

## Resultado Esperado
- Exibidos apenas medicamentos cujo nome contém "a"
- HTTP 200

## Resultado Obtido
Ao digitar "a", a requisição `GET /api/remedios?nome=a` foi disparada automaticamente (via `ngModelChange`). Os três medicamentos foram exibidos: "Losartan**a**", "Atenolol" (contém "a" — "**a**tenolol") e "Metformin**a**". Apenas "Atenolol" é discutível — contém a letra "a" em sua grafia, portanto o retorno está correto para a busca `LIKE '%a%'`. O comportamento com 1 caractere funcionou identicamente ao comportamento com múltiplos caracteres.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
