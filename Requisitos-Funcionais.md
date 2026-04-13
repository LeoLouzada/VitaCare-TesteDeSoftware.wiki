# Requisitos Funcionais

Os requisitos estão ordenados por **prioridade** (Alta → Média → Baixa). Cada requisito é escrito com ênfase no comportamento esperado do sistema.

---

## Prioridade Alta

---

### RF01 — Cadastrar medicamento

| Campo | Descrição |
|---|---|
| **Identificador** | RF01 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN01, RN03, HU01 |

**Descrição:**
O sistema deve permitir o cadastro de um medicamento com os campos: nome (obrigatório), dosagem (obrigatório), horário (obrigatório), frequência (obrigatório) e observações (opcional). O sistema deve rejeitar o cadastro quando qualquer campo obrigatório estiver ausente, exibindo mensagem de erro específica por campo.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Cadastro de medicamento

  Scenario: Cadastro bem-sucedido com todos os campos obrigatórios preenchidos
    Given o cuidador está na tela de cadastro de medicamento
    When ele preenche o nome com "Losartana"
    And preenche a dosagem com "50mg"
    And preenche o horário com "08:00 e 20:00"
    And seleciona a frequência "A cada 12 horas"
    And clica em "Salvar"
    Then o sistema deve exibir a mensagem "Remédio cadastrado!"
    And o medicamento "Losartana" deve aparecer na lista de medicamentos

  Scenario: Tentativa de cadastro sem nome
    Given o cuidador está na tela de cadastro de medicamento
    When ele deixa o campo nome em branco
    And clica em "Salvar"
    Then o sistema deve exibir a mensagem de erro "Nome é obrigatório"
    And o medicamento não deve ser salvo
```

---

### RF02 — Listar medicamentos

| Campo | Descrição |
|---|---|
| **Identificador** | RF02 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN01, HU02 |

**Descrição:**
O sistema deve exibir todos os medicamentos cadastrados em formato de tabela, apresentando os campos: nome, dosagem, horário, frequência e observações. A listagem deve ser carregada automaticamente ao acessar a tela de medicamentos.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Listagem de medicamentos

  Scenario: Exibição da lista com medicamentos cadastrados
    Given existem medicamentos cadastrados no sistema
    When o cuidador acessa a tela de medicamentos
    Then o sistema deve exibir uma tabela com todos os medicamentos
    And cada linha deve conter nome, dosagem, horário e frequência

  Scenario: Exibição de estado vazio
    Given não há medicamentos cadastrados no sistema
    When o cuidador acessa a tela de medicamentos
    Then o sistema deve exibir a mensagem "Nenhum remédio cadastrado ainda"
    And deve exibir um botão para cadastrar o primeiro remédio
```

---

### RF03 — Cadastrar consulta médica

| Campo | Descrição |
|---|---|
| **Identificador** | RF03 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN05, RN06, RN09, HU07 |

**Descrição:**
O sistema deve permitir o cadastro de uma consulta médica com os campos: médico (obrigatório), especialidade (obrigatório), data (obrigatório), local (opcional), anotações (opcional) e status (obrigatório, padrão: Agendada). O sistema deve rejeitar o cadastro quando qualquer campo obrigatório estiver ausente.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Cadastro de consulta médica

  Scenario: Cadastro bem-sucedido com campos obrigatórios preenchidos
    Given o cuidador está na tela de cadastro de consulta
    When ele preenche o médico com "Dr. João Silva"
    And seleciona a especialidade "Cardiologista"
    And seleciona a data "15/06/2025"
    And clica em "Salvar"
    Then o sistema deve exibir a mensagem "Consulta cadastrada!"
    And a consulta deve aparecer na lista com status "Agendada"

  Scenario: Tentativa de cadastro sem data
    Given o cuidador está na tela de cadastro de consulta
    When ele preenche médico e especialidade mas deixa a data em branco
    And clica em "Salvar"
    Then o sistema deve exibir a mensagem de erro "Obrigatório"
    And a consulta não deve ser salva
```

---

### RF04 — Listar consultas médicas

| Campo | Descrição |
|---|---|
| **Identificador** | RF04 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN05, RN06, HU08 |

**Descrição:**
O sistema deve exibir todas as consultas cadastradas em formato de tabela, apresentando os campos: data, médico, especialidade, local, status e anotações. A listagem deve ser carregada automaticamente ao acessar a tela de consultas.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Listagem de consultas médicas

  Scenario: Exibição da lista com consultas cadastradas
    Given existem consultas cadastradas no sistema
    When o cuidador acessa a tela de consultas
    Then o sistema deve exibir uma tabela com todas as consultas
    And cada linha deve exibir data, médico, especialidade e status

  Scenario: Status exibido com destaque visual
    Given existe uma consulta com status "Agendada"
    When o cuidador visualiza a lista de consultas
    Then o status "Agendada" deve ser exibido com badge azul
    And o status "Realizada" deve ser exibido com badge verde
    And o status "Cancelada" deve ser exibido com badge vermelho
```

---

### RF05 — Editar medicamento

| Campo | Descrição |
|---|---|
| **Identificador** | RF05 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN01, RN02, HU04 |

**Descrição:**
O sistema deve permitir a edição de um medicamento previamente cadastrado. Ao abrir o formulário de edição, os campos devem ser preenchidos automaticamente com os dados atuais do medicamento. As mesmas validações do cadastro devem ser aplicadas na edição.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Edição de medicamento

  Scenario: Edição bem-sucedida da dosagem
    Given existe o medicamento "Losartana 50mg" cadastrado
    When o cuidador clica no botão de editar do medicamento
    Then o formulário deve abrir com os dados atuais preenchidos
    When ele altera a dosagem para "100mg"
    And clica em "Salvar"
    Then o sistema deve exibir a mensagem "Remédio atualizado!"
    And a dosagem exibida na lista deve ser "100mg"
```

---

### RF06 — Editar consulta médica

| Campo | Descrição |
|---|---|
| **Identificador** | RF06 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN06, RN07, HU10, HU11, HU13 |

**Descrição:**
O sistema deve permitir a edição de uma consulta previamente cadastrada, incluindo a atualização do status. Ao abrir o formulário de edição, os campos devem ser preenchidos com os dados atuais. As mesmas validações do cadastro devem ser aplicadas.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Edição de consulta médica

  Scenario: Atualização de status para Realizada
    Given existe uma consulta com status "Agendada"
    When o cuidador clica no botão de editar da consulta
    And altera o status para "Realizada"
    And adiciona a anotação "Médico solicitou exame de sangue"
    And clica em "Salvar"
    Then o sistema deve exibir a mensagem "Consulta atualizada!"
    And o status na lista deve ser "Realizada"
    And as anotações devem estar salvas
```

---

## Prioridade Média

---

### RF07 — Excluir medicamento

| Campo | Descrição |
|---|---|
| **Identificador** | RF07 |
| **Classificação** | Funcional |
| **Prioridade** | Média |
| **Referências** | RN04, HU05 |

**Descrição:**
O sistema deve permitir a exclusão de um medicamento cadastrado. Antes de excluir, o sistema deve solicitar confirmação do usuário. Após a exclusão, o medicamento não deve mais aparecer na listagem.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Exclusão de medicamento

  Scenario: Exclusão confirmada pelo usuário
    Given existe o medicamento "Atenolol" cadastrado
    When o cuidador clica no botão de excluir do medicamento
    Then o sistema deve exibir uma mensagem de confirmação 'Excluir "Atenolol"?'
    When o cuidador confirma a exclusão
    Then o sistema deve exibir a mensagem "Remédio excluído!"
    And "Atenolol" não deve mais aparecer na lista

  Scenario: Exclusão cancelada pelo usuário
    Given existe o medicamento "Atenolol" cadastrado
    When o cuidador clica no botão de excluir
    And cancela a confirmação
    Then o medicamento "Atenolol" deve continuar na lista
```

---

### RF08 — Excluir consulta médica

| Campo | Descrição |
|---|---|
| **Identificador** | RF08 |
| **Classificação** | Funcional |
| **Prioridade** | Média |
| **Referências** | RN08, HU12 |

**Descrição:**
O sistema deve permitir a exclusão de uma consulta cadastrada. Antes de excluir, o sistema deve solicitar confirmação do usuário. Consultas canceladas não são excluídas automaticamente — a exclusão é sempre uma ação manual.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Exclusão de consulta médica

  Scenario: Exclusão confirmada pelo usuário
    Given existe uma consulta com o médico "Dr. João Silva"
    When o cuidador clica no botão de excluir da consulta
    Then o sistema deve exibir a confirmação 'Excluir consulta com Dr. João Silva?'
    When o cuidador confirma
    Then o sistema deve exibir a mensagem "Consulta excluída!"
    And a consulta não deve mais aparecer na lista
```

---

### RF09 — Filtrar consultas por status

| Campo | Descrição |
|---|---|
| **Identificador** | RF09 |
| **Classificação** | Funcional |
| **Prioridade** | Média |
| **Referências** | RN06, HU09 |

**Descrição:**
O sistema deve permitir filtrar a listagem de consultas pelos status: Todas, Agendada, Realizada e Cancelada. O filtro deve ser aplicado imediatamente após a seleção, sem necessidade de recarregar a página.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Filtro de consultas por status

  Scenario: Filtrar apenas consultas agendadas
    Given existem consultas com status "Agendada", "Realizada" e "Cancelada"
    When o cuidador seleciona o filtro "Agendadas"
    Then a lista deve exibir apenas as consultas com status "Agendada"
    And consultas com outros status não devem ser exibidas

  Scenario: Remover filtro e exibir todas as consultas
    Given o filtro "Agendadas" está aplicado
    When o cuidador seleciona o filtro "Todas"
    Then todas as consultas devem ser exibidas independentemente do status
```

---

## Prioridade Baixa

---

### RF10 — Buscar medicamento por nome

| Campo | Descrição |
|---|---|
| **Identificador** | RF10 |
| **Classificação** | Funcional |
| **Prioridade** | Baixa |
| **Referências** | HU03 |

**Descrição:**
O sistema deve permitir a busca de medicamentos pelo nome por meio de um campo de texto. A busca deve ser parcial e insensível a maiúsculas/minúsculas. Ao limpar o campo de busca, a lista completa deve ser restaurada.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Busca de medicamento por nome

  Scenario: Busca com resultado encontrado
    Given existem os medicamentos "Losartana", "Atenolol" e "Metformina" cadastrados
    When o cuidador digita "los" no campo de busca
    Then a lista deve exibir apenas o medicamento "Losartana"

  Scenario: Busca sem resultado
    Given existem medicamentos cadastrados
    When o cuidador digita "xyz" no campo de busca
    Then a lista deve ficar vazia

  Scenario: Limpar campo de busca
    Given o cuidador realizou uma busca por "los"
    When ele clica no botão de limpar busca
    Then todos os medicamentos devem ser exibidos novamente
```

---

### RF11 — Exibir mensagens de feedback ao usuário

| Campo | Descrição |
|---|---|
| **Identificador** | RF11 |
| **Classificação** | Não Funcional |
| **Prioridade** | Baixa |
| **Referências** | RN01, RN05, HU01, HU07 |

**Descrição:**
O sistema deve exibir mensagens de feedback (snackbar/toast) após operações de cadastro, edição e exclusão, informando ao usuário se a operação foi bem-sucedida ou se ocorreu um erro. As mensagens devem desaparecer automaticamente após 3 segundos.

**Critério de Aceitação (Gherkin):**

```gherkin
Feature: Mensagens de feedback

  Scenario: Mensagem após cadastro bem-sucedido
    Given o cuidador acabou de salvar um novo medicamento
    Then o sistema deve exibir a mensagem "Remédio cadastrado!"
    And a mensagem deve desaparecer automaticamente após 3 segundos

  Scenario: Mensagem de erro em caso de falha na comunicação
    Given o servidor backend está indisponível
    When o cuidador tenta salvar um medicamento
    Then o sistema deve exibir a mensagem "Erro ao salvar remédio"
```
