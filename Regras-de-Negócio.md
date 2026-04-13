# Regras de Negócio

As regras de negócio descrevem as premissas, restrições e condições que regem o cuidado com a saúde do idoso e que o sistema deve respeitar.

---

## Medicamentos

**RN01 — Todo medicamento deve estar associado a uma posologia completa**
No cuidado ao idoso, a administração de medicamentos sem posologia definida representa risco à saúde. Por isso, todo medicamento cadastrado deve obrigatoriamente informar nome, dosagem, horário de administração e frequência de uso.

**RN02 — Medicamentos não podem ser duplicados sem distinção de dosagem**
É comum que o idoso faça uso de um mesmo princípio ativo em dosagens diferentes ao longo do tratamento. O sistema deve permitir o cadastro de medicamentos com o mesmo nome desde que a dosagem seja diferente, pois cada registro representa uma prescrição distinta.

**RN03 — Observações clínicas devem poder ser registradas livremente**
O cuidador ou familiar pode precisar registrar instruções específicas do médico, como restrições alimentares associadas ao medicamento ou cuidados na administração. O campo de observações é opcional, mas deve suportar texto livre de até 500 caracteres.

**RN04 — Um medicamento excluído não pode ser recuperado**
A exclusão de um medicamento representa a descontinuação do uso pelo idoso. Uma vez excluído, o registro não pode ser recuperado automaticamente pelo sistema, exigindo novo cadastro se necessário.

---

## Consultas Médicas

**RN05 — Toda consulta deve identificar o médico e a especialidade**
O acompanhamento da saúde do idoso frequentemente envolve múltiplos especialistas. Para garantir rastreabilidade, toda consulta deve registrar obrigatoriamente o nome do médico responsável e a especialidade médica correspondente.

**RN06 — Toda consulta possui um status que reflete sua situação atual**
O ciclo de vida de uma consulta no cuidado ao idoso passa por três estados possíveis: **Agendada** (marcada, aguardando realização), **Realizada** (ocorreu conforme previsto) e **Cancelada** (não ocorreu e não será reagendada neste registro). O status inicial de toda consulta é sempre **Agendada**.

**RN07 — Anotações pós-consulta devem poder ser registradas**
Após a realização de uma consulta, o cuidador pode precisar registrar orientações médicas, diagnósticos, solicitações de exames ou mudanças no tratamento. O campo de anotações é opcional no cadastro, mas deve ser editável a qualquer momento.

**RN08 — Consultas canceladas não são excluídas automaticamente**
O cancelamento de uma consulta é diferente de sua exclusão. Uma consulta cancelada permanece no histórico do idoso para fins de rastreabilidade, podendo ser consultada posteriormente. A exclusão é uma ação manual e deliberada do usuário.

**RN09 — A data da consulta é obrigatória**
O registro da data é essencial para ordenar o histórico clínico do idoso e para a identificação de consultas futuras. Não é permitido cadastrar uma consulta sem informar a data.

---

## Geral

**RN10 — Os dados do idoso devem persistir entre sessões**
As informações de saúde do idoso são acumuladas ao longo do tempo e não devem ser perdidas ao encerrar ou reiniciar o sistema. Todos os registros devem ser armazenados de forma persistente.

**RN11 — O sistema deve ser operado por um cuidador ou familiar responsável**
O VitaCare é destinado ao uso por um responsável pelo cuidado do idoso (familiar ou cuidador profissional). Não há distinção de perfis de acesso na versão atual do sistema.
