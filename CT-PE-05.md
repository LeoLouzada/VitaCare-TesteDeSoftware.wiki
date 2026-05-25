# CT-PE-05 — Listagem de medicamentos com banco vazio (classe válida especial)

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-05 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T7 — Exibição de estado vazio na listagem |
| **Requisito / MF** | R2 |
| **Responsável** | Kaua Evarsito |
| **Estado** | A |

## Objetivo
Verificar que o sistema exibe a mensagem de estado vazio adequada quando o banco pertence à classe "sem registros".

## Classes de Equivalência

| Estado do banco | Classe | Comportamento esperado |
|---|---|---|
| Com registros | Válida | Tabela exibida |
| **Sem registros** | **✅ Válida especial (testada)** | Mensagem de estado vazio + botão de cadastro |
| Backend indisponível | Inválida | Mensagem de erro |

## Pré-condições
- Backend e frontend em execução
- Banco sem nenhum medicamento (executado `DELETE FROM REMEDIOS;` via console H2)

## Dados de Entrada

| Parâmetro | Valor | Classe |
|---|---|---|
| Estado do banco | 0 medicamentos | ✅ Válida especial |

## Passos de Execução
1. Acessar console H2 e executar `DELETE FROM REMEDIOS;`
2. Acessar `http://localhost:4200/remedios`
3. Observar o conteúdo da tela

## Resultado Esperado
- Mensagem **"Nenhum remédio cadastrado ainda."** exibida
- Botão para cadastrar o primeiro remédio visível
- Tabela **não** é exibida

## Resultado Obtido
Após limpar a tabela via console H2 e recarregar a tela, a tabela desapareceu e o estado vazio foi exibido corretamente com o ícone de medicamento, a mensagem **"Nenhum remédio cadastrado ainda."** e o botão **"Cadastrar primeiro remédio"**. A requisição `GET /api/remedios` retornou **HTTP 200** com array vazio `[]`. Nenhuma tabela ou linha vazia foi renderizada.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
