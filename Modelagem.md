# Modelagem de Casos de Teste

Esta página reúne todos os casos de teste modelados para o projeto VitaCare, organizados por técnica de caixa preta. Cada link leva à página individual do caso de teste.

> Para consultar o template e as instruções de preenchimento, acesse a página **[Modelo de Caso de Teste](10-Modelo-de-Caso-de-Teste)**.

---

## Partição de Equivalência (PE)

10 casos de teste cobrindo classes válidas e inválidas das entradas do sistema.

| Código | Título | Teste Ref. | Requisito/MF | Responsável |
|---|---|---|---|---|
| [CT-PE-01](Modelagem-CT-PE-01) | Cadastro de medicamento com todos os campos válidos | T1 | R1 | Leonardo Louzada |
| [CT-PE-02](Modelagem-CT-PE-02) | Cadastro de medicamento com nome em branco (classe inválida) | T2 | R1 / F1 | Leonardo Louzada |
| [CT-PE-03](Modelagem-CT-PE-03) | Cadastro de medicamento com dosagem textual sem unidade (classe inválida) | T3 | R1 / F2 | Leonardo Louzada |
| [CT-PE-04](Modelagem-CT-PE-04) | Listagem de medicamentos com banco populado (classe válida) | T6 | R2 | Mario Eduardo |
| [CT-PE-05](Modelagem-CT-PE-05) | Listagem de medicamentos com banco vazio (classe válida especial) | T7 | R2 | Mario Eduardo |
| [CT-PE-06](Modelagem-CT-PE-06) | Cadastro de consulta com status válido AGENDADA | T8 | R3 | Mario Eduardo |
| [CT-PE-07](Modelagem-CT-PE-07) | Cadastro de consulta com especialidade inválida (fora da lista) | T9 | R3 | Mario Eduardo |
| [CT-PE-08](Modelagem-CT-PE-08) | Filtro de consultas com status REALIZADA (classe válida) | T22 | R9 | Yves Wallace |
| [CT-PE-09](Modelagem-CT-PE-09) | Busca de medicamento com termo parcial válido | T24 | R10 | Yves Wallace |
| [CT-PE-10](Modelagem-CT-PE-10) | Busca de medicamento com termo sem correspondência (classe inválida) | T24 | R10 / F20 | Yves Wallace |

---

## Análise de Valor de Borda (VB)

10 casos de teste cobrindo os limites das classes de equivalência.

| Código | Título | Teste Ref. | Requisito/MF | Responsável |
|---|---|---|---|---|
| [CT-VB-01](Modelagem-CT-VB-01) | Cadastro de medicamento com nome de 1 caractere (mínimo válido) | T1 | R1 | Rafael Chagas |
| [CT-VB-02](Modelagem-CT-VB-02) | Cadastro de medicamento com nome vazio — 0 caracteres (abaixo do mínimo) | T2 | R1 / F1 | Rafael Chagas |
| [CT-VB-03](Modelagem-CT-VB-03) | Observações com exatamente 500 caracteres (máximo válido) | TF3 | F3 | Rafael Chagas |
| [CT-VB-04](Modelagem-CT-VB-04) | Observações com 501 caracteres (acima do máximo) | TF3 | F3 | Rafael Chagas |
| [CT-VB-05](Modelagem-CT-VB-05) | Observações com 0 caracteres — campo vazio (mínimo válido) | T5 | R1 | Kaua Evaristo |
| [CT-VB-06](Modelagem-CT-VB-06) | Cadastro de consulta com data de hoje (borda inferior futura) | T8 | R3 | Kaua Evaristo |
| [CT-VB-07](Modelagem-CT-VB-07) | Cadastro de consulta com data de ontem (abaixo da borda) | TF6 | F6 | Kaua Evaristo |
| [CT-VB-08](Modelagem-CT-VB-08) | Busca com termo de 1 caractere (mínimo válido) | T24 | R10 | Kaua Evaristo |
| [CT-VB-09](Modelagem-CT-VB-09) | Busca com campo vazio — 0 caracteres (abaixo do mínimo) | T24 | R10 / F21 | Kaua Evaristo |
| [CT-VB-10](Modelagem-CT-VB-10) | API com payload contendo ID no limite máximo do tipo Long | TF25 | F25 | Leonardo Louzada |

---

## Tabela de Decisão (TD)

10 casos de teste cobrindo combinações de condições e ações do sistema.

| Código | Título | Teste Ref. | Requisito/MF | Responsável |
|---|---|---|---|---|
| [CT-TD-01](Modelagem-CT-TD-01) | Cadastro de medicamento — combinações de campos obrigatórios | T1, T2, T3, T4 | R1 / F1 | Mario Eduardo |
| [CT-TD-02](Modelagem-CT-TD-02) | Exclusão de medicamento — confirmação e disponibilidade do backend | T17, T18, T19 | R7 / F15, F16 | Mario Eduardo |
| [CT-TD-03](Modelagem-CT-TD-03) | Cadastro de consulta — combinações de campos obrigatórios | T8, T9, T10 | R3 | Yves Wallace |
| [CT-TD-04](Modelagem-CT-TD-04) | Edição de medicamento — formulário preenchido e backend disponível | T13, T14 | R5 / F11, F12 | Yves Wallace |
| [CT-TD-05](Modelagem-CT-TD-05) | Filtro de consultas — combinações de status e existência de registros | T22, T23 | R9 / F18, F19 | Yves Wallace |
| [CT-TD-06](Modelagem-CT-TD-06) | Feedback de operação — backend disponível e operação executada | T25 | R11 / F22, F23 | Rafael Chagas |
| [CT-TD-07](Modelagem-CT-TD-07) | Edição de consulta — status, data e backend disponível | T15, T16 | R6 / F13, F14 | Rafael Chagas |
| [CT-TD-08](Modelagem-CT-TD-08) | Persistência de dados — configuração do banco e reinicialização | TF24 | F24 | Rafael Chagas |
| [CT-TD-09](Modelagem-CT-TD-09) | Validação da API — payload e ID na requisição | TF25 | F25 | Kaua Evaristo |
| [CT-TD-10](Modelagem-CT-TD-10) | Listagem de consultas — filtro ativo e seleção de "Todas" | T11, T12 | R4 / F4, F5 | Kaua Evaristo |
