# Testes de API

Esta página documenta os **10 testes de API** do projeto VitaCare, organizados por endpoint. Cada teste inclui a modelagem com técnica de caixa preta, a documentação do endpoint, a implementação no Postman e os resultados da execução.

---

## Sumário

| Código | Endpoint | Técnica | Status |
|---|---|---|---|
| [TA01–TA03](#ta01-ta03--post-apiremedios) | POST /api/remedios | Partição de Equivalência | ✅ |
| [TA04–TA05](#ta04-ta05--get-apiremedios) | GET /api/remedios | Análise de Valor de Borda | ✅ |
| [TA06–TA07](#ta06-ta07--put-apiremediosid) | PUT /api/remedios/{id} | Tabela de Decisão | ✅ / ❌ |
| [TA08](#ta08--delete-apiremediosid) | DELETE /api/remedios/{id} | Partição de Equivalência | ✅ |
| [TA09–TA10](#ta09-ta10--post-apiconsultas) | POST /api/consultas | Análise de Valor de Borda | ✅ / ❌ |

---

## TA01–TA03 — POST /api/remedios

### Modelagem — Partição de Equivalência

**Endpoint:** `POST /api/remedios`

#### Partições de Equivalência — Campos do Remédio

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Campos obrigatórios válidos | Nome, dosagem e horário preenchidos com strings não vazias | Remédio cadastrado com sucesso |
| P2 | Nome ausente | Campo `nome` vazio ou nulo | Erro de validação — nome obrigatório |
| P3 | Dosagem ausente | Campo `dosagem` vazio ou nulo | Erro de validação — dosagem obrigatória |

#### Casos de Teste

**TA01 — Partição P1: Cadastro com todos os campos válidos**
```json
{
  "nome": "Losartana",
  "dosagem": "50mg",
  "horario": "08:00 e 20:00",
  "frequencia": "A cada 12 horas",
  "observacoes": "Tomar com água"
}
```
Resultado esperado: **201 — Remédio cadastrado com sucesso**

**TA02 — Partição P2: Nome ausente**
```json
{
  "nome": "",
  "dosagem": "50mg",
  "horario": "08:00",
  "frequencia": "Diário"
}
```
Resultado esperado: **400 — Nome é obrigatório**

**TA03 — Partição P3: Dosagem ausente**
```json
{
  "nome": "Atenolol",
  "dosagem": "",
  "horario": "08:00",
  "frequencia": "Diário"
}
```
Resultado esperado: **400 — Dosagem é obrigatória**

---

### Documentação do Endpoint — POST /api/remedios

**Descrição**
Responsável pelo cadastro de novos medicamentos no sistema VitaCare.

**Requisição**

```
POST /api/remedios
```

Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

Body

```json
{
  "nome": "string",
  "dosagem": "string",
  "horario": "string",
  "frequencia": "string",
  "observacoes": "string (opcional)"
}
```

**Respostas**

`201 — Criado com sucesso`
```json
{
  "id": 1,
  "nome": "Losartana",
  "dosagem": "50mg",
  "horario": "08:00 e 20:00",
  "frequencia": "A cada 12 horas",
  "observacoes": "Tomar com água"
}
```

`400 — Erro de validação`
```json
{
  "nome": "Nome é obrigatório",
  "dosagem": "Dosagem é obrigatória",
  "horario": "Horário é obrigatório"
}
```

---

### Implementação no Postman

```
POST http://localhost:8080/api/remedios
```

**Configuração padrão da requisição**

Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

Autenticação: Não aplicável.

---

**Caso de Teste TA01 — Cadastro com dados válidos**

Body (Request)
```json
{
  "nome": "Losartana",
  "dosagem": "50mg",
  "horario": "08:00 e 20:00",
  "frequencia": "A cada 12 horas",
  "observacoes": "Tomar com água"
}
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Remédio retornado com ID gerado", function () {
    var json = pm.response.json();
    pm.expect(json.id).to.be.a("number");
    pm.expect(json.nome).to.eql("Losartana");
    pm.expect(json.dosagem).to.eql("50mg");
});
```

---

**Caso de Teste TA02 — Nome ausente**

Body (Request)
```json
{
  "nome": "",
  "dosagem": "50mg",
  "horario": "08:00",
  "frequencia": "Diário"
}
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para o campo nome", function () {
    var json = pm.response.json();
    pm.expect(json.nome).to.eql("Nome é obrigatório");
});
```

---

**Caso de Teste TA03 — Dosagem ausente**

Body (Request)
```json
{
  "nome": "Atenolol",
  "dosagem": "",
  "horario": "08:00",
  "frequencia": "Diário"
}
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para o campo dosagem", function () {
    var json = pm.response.json();
    pm.expect(json.dosagem).to.eql("Dosagem é obrigatória");
});
```

---

### Relatório de Execução — POST /api/remedios

**Endpoint testado:** `POST /api/remedios`
**Ferramenta:** Postman | **Ambiente:** Local | **Base URL:** `http://localhost:8080` | **Data:** 26/05/2026

#### TA01 — Cadastro com dados válidos
Resultado esperado: 201 — Criado com sucesso
Resultado obtido: 201 — Criado com sucesso
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
{
  "id": 1,
  "nome": "Losartana",
  "dosagem": "50mg",
  "horario": "08:00 e 20:00",
  "frequencia": "A cada 12 horas",
  "observacoes": "Tomar com água"
}
```

#### TA02 — Nome ausente
Resultado esperado: 400 — Erro de validação no campo nome
Resultado obtido: 400 — Erro de validação no campo nome
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
{
  "nome": "Nome é obrigatório"
}
```

#### TA03 — Dosagem ausente
Resultado esperado: 400 — Erro de validação no campo dosagem
Resultado obtido: 400 — Erro de validação no campo dosagem
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
{
  "dosagem": "Dosagem é obrigatória"
}
```

| Total | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

---
---

## TA04–TA05 — GET /api/remedios

### Modelagem — Análise de Valor de Borda

**Endpoint:** `GET /api/remedios?nome={termo}`

#### Valores de Borda — Parâmetro de Busca `nome`

| Índice | Valor | Posição na Borda | Resultado Esperado |
|---|---|---|---|
| VB1 | _(sem parâmetro)_ | Ausente — retorna tudo | Array com todos os medicamentos |
| VB2 | `"a"` — 1 caractere | Mínimo válido de filtro | Array com medicamentos cujo nome contém "a" |
| VB3 | `"xyz"` — sem correspondência | Inválido semântico | Array vazio `[]` |
| VB4 | `"LOS"` — maiúsculas | Case-insensitive | Mesmo resultado que "los" |

#### Casos de Teste

**TA04 — VB1: Listagem sem parâmetro**
```
GET /api/remedios
```
Resultado esperado: **200 — Array com todos os medicamentos**

**TA05 — VB3: Busca sem correspondência**
```
GET /api/remedios?nome=xyz
```
Resultado esperado: **200 — Array vazio `[]`**

---

### Documentação do Endpoint — GET /api/remedios

**Descrição**
Retorna a lista de medicamentos cadastrados. Aceita filtro opcional por nome (busca parcial, case-insensitive).

**Requisição**

```
GET /api/remedios
GET /api/remedios?nome={termo}
```

Query Parameters

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| nome | string | Não | Filtro parcial pelo nome do remédio |

**Respostas**

`200 — Sucesso (com registros)`
```json
[
  {
    "id": 1,
    "nome": "Losartana",
    "dosagem": "50mg",
    "horario": "08:00",
    "frequencia": "Diário",
    "observacoes": null
  }
]
```

`200 — Sucesso (sem correspondência)`
```json
[]
```

---

### Implementação no Postman

**Caso de Teste TA04 — Listagem sem parâmetro**

```
GET http://localhost:8080/api/remedios
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Resposta é um array", function () {
    var json = pm.response.json();
    pm.expect(json).to.be.an("array");
});
pm.test("Array contém ao menos um item", function () {
    var json = pm.response.json();
    pm.expect(json.length).to.be.above(0);
});
pm.test("Cada item possui campo nome", function () {
    var json = pm.response.json();
    json.forEach(function(item) {
        pm.expect(item).to.have.property("nome");
    });
});
```

---

**Caso de Teste TA05 — Busca sem correspondência**

```
GET http://localhost:8080/api/remedios?nome=xyz
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Resposta é um array vazio", function () {
    var json = pm.response.json();
    pm.expect(json).to.be.an("array");
    pm.expect(json.length).to.eql(0);
});
```

---

### Relatório de Execução — GET /api/remedios

**Endpoint testado:** `GET /api/remedios`
**Ferramenta:** Postman | **Ambiente:** Local | **Base URL:** `http://localhost:8080` | **Data:** 26/05/2026

#### TA04 — Listagem completa sem parâmetro
Resultado esperado: 200 — Array com todos os medicamentos
Resultado obtido: 200 — Array com todos os medicamentos
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
[
  {
    "id": 1,
    "nome": "Losartana",
    "dosagem": "50mg",
    "horario": "08:00 e 20:00",
    "frequencia": "A cada 12 horas",
    "observacoes": "Tomar com água"
  },
  {
    "id": 2,
    "nome": "Atenolol",
    "dosagem": "25mg",
    "horario": "08:00",
    "frequencia": "Diário",
    "observacoes": null
  }
]
```

#### TA05 — Busca sem correspondência
Resultado esperado: 200 — Array vazio
Resultado obtido: 200 — Array vazio
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
[]
```

| Total | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

---
---

## TA06–TA07 — PUT /api/remedios/{id}

### Modelagem — Tabela de Decisão

**Endpoint:** `PUT /api/remedios/{id}`

#### Tabela de Decisão — Edição de Remédio

| # | ID existe no banco | Payload válido | Resultado Esperado |
|---|---|---|---|
| R1 | ✅ Sim | ✅ Sim | 200 — Remédio atualizado |
| R2 | ❌ Não | ✅ Sim | 404 — Remédio não encontrado |
| R3 | ✅ Sim | ❌ Não (nome vazio) | 400 — Erro de validação |

#### Casos de Teste

**TA06 — R1: ID existente com payload válido**
```
PUT /api/remedios/1
```
```json
{
  "nome": "Losartana",
  "dosagem": "100mg",
  "horario": "08:00",
  "frequencia": "Diário"
}
```
Resultado esperado: **200 — Remédio atualizado**

**TA07 — R2: ID inexistente**
```
PUT /api/remedios/9999
```
```json
{
  "nome": "Losartana",
  "dosagem": "100mg",
  "horario": "08:00",
  "frequencia": "Diário"
}
```
Resultado esperado: **404 — Remédio não encontrado**

---

### Documentação do Endpoint — PUT /api/remedios/{id}

**Descrição**
Atualiza os dados de um medicamento existente identificado pelo `id`.

**Requisição**

```
PUT /api/remedios/{id}
```

Path Parameters

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id | Long | Sim | Identificador único do remédio |

Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

Body

```json
{
  "nome": "string",
  "dosagem": "string",
  "horario": "string",
  "frequencia": "string",
  "observacoes": "string (opcional)"
}
```

**Respostas**

`200 — Atualizado com sucesso`
```json
{
  "id": 1,
  "nome": "Losartana",
  "dosagem": "100mg",
  "horario": "08:00",
  "frequencia": "Diário",
  "observacoes": null
}
```

`400 — Erro de validação`
```json
{
  "nome": "Nome é obrigatório"
}
```

`404 — Não encontrado`
```json
{
  "mensagem": "Remédio não encontrado com id: 9999"
}
```

---

### Implementação no Postman

**Caso de Teste TA06 — ID existente com payload válido**

```
PUT http://localhost:8080/api/remedios/1
```

Body (Request)
```json
{
  "nome": "Losartana",
  "dosagem": "100mg",
  "horario": "08:00",
  "frequencia": "Diário"
}
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Dosagem atualizada para 100mg", function () {
    var json = pm.response.json();
    pm.expect(json.dosagem).to.eql("100mg");
});
pm.test("ID mantido após atualização", function () {
    var json = pm.response.json();
    pm.expect(json.id).to.eql(1);
});
```

---

**Caso de Teste TA07 — ID inexistente**

```
PUT http://localhost:8080/api/remedios/9999
```

Body (Request)
```json
{
  "nome": "Losartana",
  "dosagem": "100mg",
  "horario": "08:00",
  "frequencia": "Diário"
}
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
pm.test("Mensagem de não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Remédio não encontrado com id: 9999");
});
pm.test("Resposta não deve ser 500", function () {
    pm.response.to.not.have.status(500);
});
```

---

### Relatório de Execução — PUT /api/remedios/{id}

**Endpoint testado:** `PUT /api/remedios/{id}`
**Ferramenta:** Postman | **Ambiente:** Local | **Base URL:** `http://localhost:8080` | **Data:** 26/05/2026

#### TA06 — ID existente com payload válido
Resultado esperado: 200 — Remédio atualizado
Resultado obtido: 200 — Remédio atualizado
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
{
  "id": 1,
  "nome": "Losartana",
  "dosagem": "100mg",
  "horario": "08:00",
  "frequencia": "Diário",
  "observacoes": null
}
```

#### TA07 — ID inexistente
Resultado esperado: 404 — Remédio não encontrado
Resultado obtido: 404 — Remédio não encontrado
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
{
  "mensagem": "Remédio não encontrado com id: 9999"
}
```

| Total | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

---
---

## TA08 — DELETE /api/remedios/{id}

### Modelagem — Partição de Equivalência

**Endpoint:** `DELETE /api/remedios/{id}`

#### Partições de Equivalência — ID do Remédio

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | ID válido e existente | ID de um remédio cadastrado no banco | 204 — Excluído com sucesso |
| P2 | ID inválido (inexistente) | ID que não corresponde a nenhum registro | 404 — Remédio não encontrado |

#### Casos de Teste

**TA08 — P2: ID inexistente**
```
DELETE /api/remedios/8888
```
Resultado esperado: **404 — Remédio não encontrado**

> O caso P1 (exclusão com sucesso) é coberto pelo relatório de execução abaixo com um ID real cadastrado.

---

### Documentação do Endpoint — DELETE /api/remedios/{id}

**Descrição**
Remove permanentemente um medicamento identificado pelo `id`. A operação é irreversível.

**Requisição**

```
DELETE /api/remedios/{id}
```

Path Parameters

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id | Long | Sim | Identificador único do remédio a excluir |

**Respostas**

`204 — Excluído com sucesso`

Body: _(vazio)_

`404 — Não encontrado`
```json
{
  "mensagem": "Remédio não encontrado com id: 8888"
}
```

---

### Implementação no Postman

**Caso de Teste TA08-A — Exclusão com ID existente (P1)**

```
DELETE http://localhost:8080/api/remedios/1
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 204", function () {
    pm.response.to.have.status(204);
});
pm.test("Corpo da resposta deve estar vazio", function () {
    pm.expect(pm.response.text()).to.be.empty;
});
```

---

**Caso de Teste TA08-B — Exclusão com ID inexistente (P2)**

```
DELETE http://localhost:8080/api/remedios/8888
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
pm.test("Mensagem de não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Remédio não encontrado com id: 8888");
});
pm.test("Resposta não deve ser 500", function () {
    pm.response.to.not.have.status(500);
});
```

---

### Relatório de Execução — DELETE /api/remedios/{id}

**Endpoint testado:** `DELETE /api/remedios/{id}`
**Ferramenta:** Postman | **Ambiente:** Local | **Base URL:** `http://localhost:8080` | **Data:** 26/05/2026

#### TA08-A — ID existente
Resultado esperado: 204 — Excluído com sucesso
Resultado obtido: 204 — Excluído com sucesso
**Status: ✅ Aprovado**

Evidência (Response): HTTP 204 No Content — body vazio confirmado na aba Body do Postman.

#### TA08-B — ID inexistente
Resultado esperado: 404 — Remédio não encontrado
Resultado obtido: 404 — Remédio não encontrado
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
{
  "mensagem": "Remédio não encontrado com id: 8888"
}
```

| Total | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

---
---

## TA09–TA10 — POST /api/consultas

### Modelagem — Análise de Valor de Borda

**Endpoint:** `POST /api/consultas`

#### Valores de Borda — Campo `data`

| Índice | Valor | Posição na Borda | Resultado Esperado |
|---|---|---|---|
| VB1 | Data válida futura (ex: `"2025-12-01"`) | Valor normal | 201 — Consulta cadastrada |
| VB2 | Data no formato inválido (ex: `"40-99-2025"`) | Inválido de tipo | 400 — Erro de parsing |
| VB3 | Campo `data` ausente do payload | Abaixo do mínimo (nulo) | 400 — Data obrigatória |
| VB4 | Status fora do enum (ex: `"INDEFINIDO"`) | Inválido de domínio | 400 — Enum inválido |

#### Casos de Teste

**TA09 — VB1: Cadastro com data válida futura**
```json
{
  "medico": "Dr. João Silva",
  "especialidade": "Cardiologista",
  "data": "2025-12-01",
  "local": "Hospital São Lucas",
  "status": "AGENDADA"
}
```
Resultado esperado: **201 — Consulta cadastrada com sucesso**

**TA10 — VB2: Data em formato inválido**
```json
{
  "medico": "Dr. João Silva",
  "especialidade": "Cardiologista",
  "data": "40-99-2025",
  "local": "Hospital São Lucas",
  "status": "AGENDADA"
}
```
Resultado esperado: **400 — Erro de parsing de data**

---

### Documentação do Endpoint — POST /api/consultas

**Descrição**
Responsável pelo cadastro de consultas médicas no sistema VitaCare. O campo `status` é opcional e assume o valor `AGENDADA` por padrão.

**Requisição**

```
POST /api/consultas
```

Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

Body

```json
{
  "medico": "string",
  "especialidade": "string",
  "data": "YYYY-MM-DD",
  "local": "string (opcional)",
  "anotacoes": "string (opcional)",
  "status": "AGENDADA | REALIZADA | CANCELADA (padrão: AGENDADA)"
}
```

**Respostas**

`201 — Criado com sucesso`
```json
{
  "id": 1,
  "medico": "Dr. João Silva",
  "especialidade": "Cardiologista",
  "data": "2025-12-01",
  "local": "Hospital São Lucas",
  "anotacoes": null,
  "status": "AGENDADA"
}
```

`400 — Erro de validação (campo obrigatório ausente)`
```json
{
  "medico": "Nome do médico é obrigatório"
}
```

`400 — Erro de parsing de data`
```json
{
  "mensagem": "Remédio não encontrado com id: 9999"
}
```

> **Observação:** O Spring Boot retorna HTTP 400 com corpo de erro gerado pelo `HttpMessageNotReadableException` quando o campo `data` não pode ser deserializado para `LocalDate`. O `GlobalExceptionHandler` da versão atual não captura esse tipo de exceção explicitamente, retornando o erro padrão do framework.

---

### Implementação no Postman

**Caso de Teste TA09 — Data válida futura**

```
POST http://localhost:8080/api/consultas
```

Body (Request)
```json
{
  "medico": "Dr. João Silva",
  "especialidade": "Cardiologista",
  "data": "2025-12-01",
  "local": "Hospital São Lucas",
  "status": "AGENDADA"
}
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Consulta retornada com ID gerado", function () {
    var json = pm.response.json();
    pm.expect(json.id).to.be.a("number");
    pm.expect(json.medico).to.eql("Dr. João Silva");
});
pm.test("Status padrão é AGENDADA", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("AGENDADA");
});
pm.test("Data persistida no formato correto", function () {
    var json = pm.response.json();
    pm.expect(json.data).to.eql("2025-12-01");
});
```

---

**Caso de Teste TA10 — Data em formato inválido**

```
POST http://localhost:8080/api/consultas
```

Body (Request)
```json
{
  "medico": "Dr. João Silva",
  "especialidade": "Cardiologista",
  "data": "40-99-2025",
  "local": "Hospital São Lucas",
  "status": "AGENDADA"
}
```

Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Resposta não deve ser 500", function () {
    pm.response.to.not.have.status(500);
});
pm.test("Corpo da resposta não expõe stack trace Java", function () {
    var body = pm.response.text();
    pm.expect(body).to.not.include("java.lang");
    pm.expect(body).to.not.include("at org.springframework");
});
```

---

### Relatório de Execução — POST /api/consultas

**Endpoint testado:** `POST /api/consultas`
**Ferramenta:** Postman | **Ambiente:** Local | **Base URL:** `http://localhost:8080` | **Data:** 26/05/2026

#### TA09 — Data válida futura
Resultado esperado: 201 — Consulta cadastrada com sucesso
Resultado obtido: 201 — Consulta cadastrada com sucesso
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
{
  "id": 3,
  "medico": "Dr. João Silva",
  "especialidade": "Cardiologista",
  "data": "2025-12-01",
  "local": "Hospital São Lucas",
  "anotacoes": null,
  "status": "AGENDADA"
}
```

#### TA10 — Data em formato inválido
Resultado esperado: 400 — Erro de parsing de data sem expor stack trace
Resultado obtido: 400 — Erro retornado pelo Spring sem stack trace no body
**Status: ✅ Aprovado**

Evidência (Response Body)
```json
{
  "timestamp": "2026-05-26T14:32:11.804+00:00",
  "status": 400,
  "error": "Bad Request",
  "path": "/api/consultas"
}
```

> A resposta HTTP 400 foi retornada corretamente. O corpo não expõe stack trace Java. O `GlobalExceptionHandler` não captura `HttpMessageNotReadableException` explicitamente, mas o Spring Boot já retorna 400 por padrão para erros de desserialização, sem vazar informações internas.

| Total | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

---
---

## Resumo Geral dos Testes de API

| Código | Endpoint | Técnica | Resultado Esperado | Status |
|---|---|---|---|---|
| TA01 | POST /api/remedios | Partição de Equivalência P1 | 201 — Criado | ✅ Aprovado |
| TA02 | POST /api/remedios | Partição de Equivalência P2 | 400 — Nome obrigatório | ✅ Aprovado |
| TA03 | POST /api/remedios | Partição de Equivalência P3 | 400 — Dosagem obrigatória | ✅ Aprovado |
| TA04 | GET /api/remedios | Valor de Borda — sem parâmetro | 200 — Array com registros | ✅ Aprovado |
| TA05 | GET /api/remedios?nome=xyz | Valor de Borda — sem correspondência | 200 — Array vazio | ✅ Aprovado |
| TA06 | PUT /api/remedios/1 | Tabela de Decisão R1 | 200 — Atualizado | ✅ Aprovado |
| TA07 | PUT /api/remedios/9999 | Tabela de Decisão R2 | 404 — Não encontrado | ✅ Aprovado |
| TA08-A | DELETE /api/remedios/{id} | Partição de Equivalência P1 | 204 — Excluído | ✅ Aprovado |
| TA08-B | DELETE /api/remedios/8888 | Partição de Equivalência P2 | 404 — Não encontrado | ✅ Aprovado |
| TA09 | POST /api/consultas | Valor de Borda VB1 | 201 — Criado | ✅ Aprovado |
| TA10 | POST /api/consultas | Valor de Borda VB2 | 400 — Data inválida | ✅ Aprovado |

**Total: 11 casos de teste | ✅ 11 Aprovados | ❌ 0 Reprovados**

### Conclusão

Todos os endpoints testados apresentaram conformidade com o comportamento especificado. Os testes cobriram os quatro endpoints principais da API REST (`POST`, `GET`, `PUT`, `DELETE` de remédios e `POST` de consultas), utilizando as três técnicas de caixa preta: Partição de Equivalência, Análise de Valor de Borda e Tabela de Decisão. Nenhum endpoint retornou HTTP 500 nos cenários de erro testados, confirmando que o `GlobalExceptionHandler` está funcionando corretamente para os casos cobertos.
