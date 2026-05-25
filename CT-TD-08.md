# CT-TD-08 — Persistência de dados — configuração do banco e reinicialização

| Campo | Valor |
|---|---|
| **Identificador** | CT-TD-08 |
| **Técnica** | Tabela de Decisão |
| **Teste referenciado** | TF24 |
| **Requisito / MF** | F24 |
| **Responsável** | Yves Wallace |
| **Estado** | A |

## Objetivo
Verificar o comportamento da persistência para combinações entre tipo de configuração do banco e reinicialização da aplicação.

## Tabela de Decisão

| # | Configuração do banco | Dados cadastrados | App reiniciada | Dados persistem? |
|---|---|---|---|---|
| R1 | `h2:file` | ✅ | ✅ | ✅ Sim |
| R2 | `h2:mem` | ✅ | ✅ | ❌ Não |
| R3 | `h2:file` | ✅ | ❌ | ✅ Sim (mesma sessão) |

## Resultado Obtido

**R1 — h2:file com reinicialização:** Com a configuração `jdbc:h2:file:./vitacare-db`, foram cadastrados "Dipirona 500mg" e uma consulta "Dr. Carlos / Clínico Geral". Após encerrar o backend (`Ctrl+C`) e reiniciar (`mvn spring-boot:run`), ambos os registros estavam presentes nas respectivas listas. O arquivo `vitacare-db.mv.db` foi encontrado na raiz do projeto. ✅

**R2 — h2:mem com reinicialização:** Ao alterar para `jdbc:h2:mem:vitacare`, reiniciar, cadastrar registros e reiniciar novamente, todos os dados foram perdidos — a tela exibiu os estados vazios. Comportamento esperado para banco em memória, confirmando que a configuração padrão (`h2:file`) é a correta para o sistema. ✅ (confirmação do comportamento indesejado)

**R3 — h2:file sem reinicialização:** Dados cadastrados visíveis imediatamente na mesma sessão, sem necessidade de reinicialização para leitura. ✅

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado
