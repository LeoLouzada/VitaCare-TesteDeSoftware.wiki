# Monitoramento: Rastreabilidade
 
Esta página apresenta a **Matriz de Rastreabilidade** do VitaCare, relacionando cada teste (de aceite e de controle de falha) aos requisitos funcionais (R#) e modos de falha (F#) correspondentes.
 
---
 
## Índice de Requisitos
 
| Código | Requisito |
|---|---|
| R1 | RF01 — Cadastrar medicamento |
| R2 | RF02 — Listar medicamentos |
| R3 | RF03 — Cadastrar consulta médica |
| R4 | RF04 — Listar consultas médicas |
| R5 | RF05 — Editar medicamento |
| R6 | RF06 — Editar consulta médica |
| R7 | RF07 — Excluir medicamento |
| R8 | RF08 — Excluir consulta médica |
| R9 | RF09 — Filtrar consultas por status |
| R10 | RF10 — Buscar medicamento por nome |
| R11 | RF11 — Exibir mensagens de feedback ao usuário |
 
---
 
## Índice de Modos de Falha
 
| Código | Modo de Falha |
|---|---|
| F1 | MF01 — Campo obrigatório aceito em branco |
| F2 | MF02 — Dosagem salva com formato inválido |
| F3 | MF03 — Observações truncadas silenciosamente |
| F4 | MF04 — Lista exibida vazia com registros no banco |
| F5 | MF05 — Registros desatualizados após operação |
| F6 | MF06 — Consulta salva com data no passado sem aviso |
| F7 | MF07 — Status padrão não aplicado automaticamente |
| F8 | MF08 — Data enviada em formato incompatível |
| F9 | MF09 — Badge de status com cor incorreta |
| F10 | MF10 — Anotações longas quebram layout |
| F11 | MF11 — Formulário de edição aberto com campos em branco |
| F12 | MF12 — Edição não persistida no banco |
| F13 | MF13 — Status não refletido após edição de consulta |
| F14 | MF14 — Data inválida aceita na edição |
| F15 | MF15 — Exclusão sem confirmação |
| F16 | MF16 — Sucesso exibido com falha real na exclusão |
| F17 | MF17 — Exclusão de consulta com ID errado |
| F18 | MF18 — Filtro de status não retorna registros esperados |
| F19 | MF19 — Filtro "Todas" não restaura lista |
| F20 | MF20 — Busca retorna resultados incorretos |
| F21 | MF21 — Busca não restaura lista ao limpar |
| F22 | MF22 — Sem mensagem após operação CRUD |
| F23 | MF23 — Mensagem de erro genérica |
| F24 | MF24 — Dados perdidos após reinicialização |
| F25 | MF25 — API retorna 500 para payload inválido |
 
---
 
## Índice de Testes de Aceite
 
| Código | Descrição | Requisito |
|---|---|---|
| T1 | Cadastro bem-sucedido de medicamento com todos os campos obrigatórios | R1 |
| T2 | Rejeição de cadastro de medicamento com nome em branco | R1 |
| T3 | Rejeição de cadastro de medicamento com dosagem em branco | R1 |
| T4 | Rejeição de cadastro de medicamento com horário em branco | R1 |
| T5 | Cadastro de medicamento com observações opcionais em branco | R1 |
| T6 | Listagem de medicamentos com registros cadastrados | R2 |
| T7 | Exibição de estado vazio na listagem sem medicamentos | R2 |
| T8 | Cadastro bem-sucedido de consulta com todos os campos obrigatórios | R3 |
| T9 | Rejeição de cadastro de consulta sem médico informado | R3 |
| T10 | Rejeição de cadastro de consulta sem data informada | R3 |
| T11 | Listagem de consultas com registros cadastrados | R4 |
| T12 | Exibição correta do status de cada consulta na listagem | R4 |
| T13 | Edição bem-sucedida de medicamento com novo valor de dosagem | R5 |
| T14 | Dados atuais preenchidos no formulário ao abrir edição de medicamento | R5 |
| T15 | Edição bem-sucedida de consulta com alteração de status | R6 |
| T16 | Registro de anotações pós-consulta na edição | R6 |
| T17 | Exibição de confirmação antes de excluir medicamento | R7 |
| T18 | Exclusão de medicamento confirmada pelo usuário | R7 |
| T19 | Cancelamento de exclusão mantém medicamento na lista | R7 |
| T20 | Exibição de confirmação antes de excluir consulta | R8 |
| T21 | Exclusão de consulta confirmada pelo usuário | R8 |
| T22 | Filtro "Agendadas" exibe apenas consultas com status AGENDADA | R9 |
| T23 | Filtro "Todas" restaura exibição de consultas de todos os status | R9 |
| T24 | Busca de medicamento por nome parcial e case-insensitive | R10 |
| T25 | Mensagem de sucesso exibida após cada operação CRUD | R11 |
 
---
 
## Índice de Testes de Controle de Falha
 
| Código | Descrição | Modo de Falha |
|---|---|---|
| TF1 | Validação de campos obrigatórios no cadastro de medicamento | F1 |
| TF2 | Validação de formato da dosagem | F2 |
| TF3 | Truncamento de observações com feedback ao usuário | F3 |
| TF4 | Listagem de medicamentos com verificação de dados no banco | F4 |
| TF5 | Atualização da lista após operação de cadastro ou edição | F5 |
| TF6 | Validação de data no passado para consultas | F6 |
| TF7 | Status padrão aplicado automaticamente em nova consulta | F7 |
| TF8 | Formato de data enviado ao backend | F8 |
| TF9 | Cores dos badges de status na listagem de consultas | F9 |
| TF10 | Truncamento de anotações longas na tabela | F10 |
| TF11 | Formulário de edição preenchido com dados atuais | F11 |
| TF12 | Persistência da edição no banco de dados | F12 |
| TF13 | Atualização do status na lista após edição de consulta | F13 |
| TF14 | Validação de data na edição de consulta | F14 |
| TF15 | Confirmação antes de excluir medicamento | F15 |
| TF16 | Feedback correto em falha de exclusão | F16 |
| TF17 | Exclusão da consulta correta por ID | F17 |
| TF18 | Filtro de status com valor correto enviado ao backend | F18 |
| TF19 | Filtro "Todas" restaura a lista completa | F19 |
| TF20 | Busca de medicamento por nome (parcial e case-insensitive) | F20 |
| TF21 | Restauração da lista ao limpar o campo de busca | F21 |
| TF22 | Exibição de mensagem de sucesso após operações CRUD | F22 |
| TF23 | Mensagem de erro informativa em falha de operação | F23 |
| TF24 | Persistência de dados entre reinicializações | F24 |
| TF25 | Tratamento correto de payload malformado pela API | F25 |
 
---
 
## Legenda de Estados
 
| Estado | Significado |
|---|---|
| **P** | Pendente — teste identificado, ainda não iniciado |
| **C** | Em construção — teste em elaboração ou parcialmente implementado |
| **I** | Implementado — teste implementado, aguardando execução |
| **A** | Aprovado — teste executado com resultado positivo |
| **R** | Reprovado — teste executado e falha confirmada |
| **-** | Não se aplica — teste não tem relação com o requisito ou modo de falha |
 
---
 
## Matriz de Rastreabilidade — Testes de Aceite × Requisitos
 
| Teste | Responsável | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T1  | Leonardo Louzada | A  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   |
| T2  | Leonardo Louzada | A  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   |
| T3  | Leonardo Louzada | A  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   |
| T4  | Leonardo Louzada | A  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   |
| T5  | Leonardo Louzada | A  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   |
| T6  | Mario Eduardo    | -  | A  | -  | -  | -  | -  | -  | -  | -  | -   | -   |
| T7  | Mario Eduardo    | -  | A  | -  | -  | -  | -  | -  | -  | -  | -   | -   |
| T8  | Mario Eduardo    | -  | -  | A  | -  | -  | -  | -  | -  | -  | -   | -   |
| T9  | Mario Eduardo    | -  | -  | A  | -  | -  | -  | -  | -  | -  | -   | -   |
| T10 | Mario Eduardo    | -  | -  | A  | -  | -  | -  | -  | -  | -  | -   | -   |
| T11 | Yves Wallace     | -  | -  | -  | A  | -  | -  | -  | -  | -  | -   | -   |
| T12 | Yves Wallace     | -  | -  | -  | A  | -  | -  | -  | -  | -  | -   | -   |
| T13 | Yves Wallace     | -  | -  | -  | -  | A  | -  | -  | -  | -  | -   | -   |
| T14 | Yves Wallace     | -  | -  | -  | -  | A  | -  | -  | -  | -  | -   | -   |
| T15 | Yves Wallace     | -  | -  | -  | -  | -  | A  | -  | -  | -  | -   | -   |
| T16 | Rafael Chagas    | -  | -  | -  | -  | -  | A  | -  | -  | -  | -   | -   |
| T17 | Rafael Chagas    | -  | -  | -  | -  | -  | -  | A  | -  | -  | -   | -   |
| T18 | Rafael Chagas    | -  | -  | -  | -  | -  | -  | A  | -  | -  | -   | A   |
| T19 | Rafael Chagas    | -  | -  | -  | -  | -  | -  | A  | -  | -  | -   | -   |
| T20 | Rafael Chagas    | -  | -  | -  | -  | -  | -  | -  | A  | -  | -   | -   |
| T21 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | A  | -  | -   | A   |
| T22 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | -  | A  | -   | -   |
| T23 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | -  | A  | -   | -   |
| T24 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | -  | -  | A   | -   |
| T25 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | A   |
 
---
 
## Matriz de Rastreabilidade — Testes de Controle × Modos de Falha
 
| Teste | Responsável | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 | F21 | F22 | F23 | F24 | F25 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TF1  | Leonardo Louzada | A  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF2  | Leonardo Louzada | -  | R  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF3  | Leonardo Louzada | -  | -  | R  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF4  | Leonardo Louzada | -  | -  | -  | A  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF5  | Leonardo Louzada | -  | -  | -  | -  | A  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF6  | Mario Eduardo    | -  | -  | -  | -  | -  | R  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF7  | Mario Eduardo    | -  | -  | -  | -  | -  | -  | A  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF8  | Mario Eduardo    | -  | -  | -  | -  | -  | -  | -  | A  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF9  | Mario Eduardo    | -  | -  | -  | -  | -  | -  | -  | -  | A  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF10 | Mario Eduardo    | -  | -  | -  | -  | -  | -  | -  | -  | -  | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF11 | Yves Wallace     | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF12 | Yves Wallace     | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF13 | Yves Wallace     | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF14 | Yves Wallace     | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF15 | Yves Wallace     | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF16 | Rafael Chagas    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF17 | Rafael Chagas    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF18 | Rafael Chagas    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   |
| TF19 | Rafael Chagas    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   |
| TF20 | Rafael Chagas    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   |
| TF21 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   |
| TF22 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   |
| TF23 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   |
| TF24 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   |
| TF25 | Kaua Evaristo    | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   |
 
---
 
## Resumo de Cobertura
 
| Tipo | Total | Aprovados | Reprovados | Pendentes |
|---|---|---|---|---|
| Testes de aceite (T1–T25) | 25 | 25 | 0 | 0 |
| Testes de controle (TF1–TF25) | 25 | 22 | 3 | 0 |
| **Total** | **50** | **47** | **3** | **0** |
 
**Testes reprovados:**
- **TF2** (F2 — MF02): Dosagem com formato inválido aceita pelo sistema
- **TF3** (F3 — MF03): Observações truncadas silenciosamente ao exceder 500 chars
- **TF6** (F6 — MF06): Consulta salva com data no passado sem aviso ao usuário