# Controle de Risco — Execução Manual dos Testes
 
Esta página descreve como executar cada teste de controle **manualmente**, com o passo a passo detalhado e espaços para registrar prints de evidência. Para cada teste são indicadas as ferramentas necessárias (navegador, DevTools, Postman ou terminal).
 
---
 
## Pré-requisitos gerais
 
Antes de executar qualquer teste, certifique-se de que:
 
- O **backend** está rodando: `mvn spring-boot:run` (porta 8080)
- O **frontend** está rodando: `ng serve` (porta 4200)
- O **Postman** (ou Insomnia) está instalado para testes de API
- O navegador tem o **DevTools** acessível (`F12`)
---
 
## CT01 — Validação de campos obrigatórios no cadastro de medicamento - *Leonardo Louzada*
 
**Modo de falha controlado:** MF01 | **Ferramentas:** Navegador + Postman
 
### Passo a passo
 
**Parte 1 — Frontend (formulário Angular)**
 
1. Acesse `http://localhost:4200` no navegador
2. Clique na aba **Remédios** na barra de navegação
3. Clique no botão **+ Novo Remédio**
4. Deixe o campo **Nome** completamente em branco
5. Preencha os demais campos normalmente (ex: dosagem "50mg", horário "08:00", frequência "Diário")
6. ✅ **Resultado esperado:** o botão "Salvar" deve estar **desabilitado** (acinzentado, não clicável)
7. Clique dentro do campo Nome e depois clique fora sem digitar nada
8. ✅ **Resultado esperado:** a mensagem **"Nome é obrigatório"** deve aparecer abaixo do campo em vermelho
 
**Parte 2 — Backend (API via Postman)**
 
1. Abra o Postman
2. Crie uma requisição `POST` para `http://localhost:8080/api/remedios`
3. Na aba **Headers**, adicione: `Content-Type: application/json`
4. Na aba **Body** → selecione **raw** → **JSON** e cole:
```json
{
  "nome": "",
  "dosagem": "50mg",
  "horario": "08:00",
  "frequencia": "Diário"
}
```
5. Clique em **Send**
6. ✅ **Resultado esperado:** resposta com status **HTTP 400** e corpo contendo `"nome": "Nome é obrigatório"`
 
---
 
## CT02 — Validação de formato da dosagem - *Leonardo Louzada*
 
**Modo de falha controlado:** MF02 | **Ferramentas:** Navegador + Postman
 
### Passo a passo
 
**Parte 1 — Frontend**
 
1. Abra o formulário **+ Novo Remédio**
2. Preencha o campo **Nome** com "Teste"
3. No campo **Dosagem**, digite apenas letras: `muito`
4. Clique em "Salvar"
5. ✅ **Resultado esperado:** mensagem de erro exibida no campo dosagem
6. Agora limpe o campo e digite `50mg`
7. ✅ **Resultado esperado:** nenhuma mensagem de erro; o botão "Salvar" deve ficar habilitado
 
**Parte 2 — API via Postman**
 
1. `POST` para `http://localhost:8080/api/remedios` com body:
```json
{
  "nome": "Teste",
  "dosagem": "muito",
  "horario": "08:00",
  "frequencia": "Diário"
}
```
2. ✅ **Resultado esperado:** HTTP 400 com mensagem de erro no campo `dosagem`
 
---
 
## CT03 — Truncamento de observações com feedback - *Leonardo Louzada*
 
**Modo de falha controlado:** MF03 | **Ferramentas:** Navegador
 
### Passo a passo
 
1. Abra o formulário **+ Novo Remédio**
2. No campo **Observações**, cole um texto com exatamente **501 caracteres**
   > Dica: use este texto para o teste (501 caracteres):
   > `Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Fim!`
3. Observe se o campo exibe um **contador de caracteres** ou bloqueia a digitação após 500
4. ✅ **Resultado esperado:** o campo não deve aceitar mais de 500 caracteres, ou deve exibir aviso visível
 
---
 
## CT04 — Listagem de medicamentos com registros no banco - *Leonardo Louzada*
 
**Modo de falha controlado:** MF04 | **Ferramentas:** Navegador + DevTools
 
### Passo a passo
 
**Parte 1 — Lista carregada corretamente**
 
1. Certifique-se de ter ao menos 1 medicamento cadastrado
2. Acesse a tela de **Remédios**
3. Pressione `F12` para abrir o DevTools e vá na aba **Network**
4. Recarregue a página (`F5`)
5. Na lista de requisições do Network, localize a requisição `GET` para `remedios`
6. Clique nessa requisição e verifique a aba **Response**
7. ✅ **Resultado esperado:** status `200 OK` e um array JSON com os medicamentos cadastrados
 
**Parte 2 — Backend fora do ar**
 
1. Pare o backend (`Ctrl+C` no terminal do Spring Boot)
2. Acesse a tela de Remédios no navegador
3. ✅ **Resultado esperado:** a mensagem **"Erro ao carregar remédios"** deve aparecer na tela — e não uma lista vazia silenciosa
 
---
 
## CT05 — Lista atualizada após cadastro ou edição - *Leonardo Louzada*
 
**Modo de falha controlado:** MF05 | **Ferramentas:** Navegador
 
### Passo a passo
 
1. Acesse a tela de **Remédios** e anote quantos registros estão exibidos (ex: 2)
2. Clique em **+ Novo Remédio** e cadastre com nome "Vitamina C", dosagem "500mg", horário "12:00", frequência "Diário"
3. Clique em **Salvar**
4. ✅ **Resultado esperado:** a mensagem "Remédio cadastrado!" deve aparecer **e** "Vitamina C" deve aparecer na lista **imediatamente**, sem precisar recarregar a página (`F5`)
5. Agora clique no ícone de **editar** desse medicamento
6. Altere a dosagem para "1000mg" e salve
7. ✅ **Resultado esperado:** a dosagem exibida na tabela deve ser "1000mg" imediatamente
 
---
 
## CT06 — Validação de data no passado para consultas - *Mario Eduardo*
 
**Modo de falha controlado:** MF06 | **Ferramentas:** Navegador
 
### Passo a passo
 
1. Acesse a tela de **Consultas** e clique em **+ Nova Consulta**
2. Preencha médico e especialidade normalmente
3. No campo **Data**, clique no calendário e selecione uma data de **ontem** ou de um mês atrás
4. ✅ **Resultado esperado:** o sistema deve exibir um aviso indicando que a data já passou, ou sugerir alterar o status para "Realizada"
5. Observe se o campo **Status** muda automaticamente para "Realizada"
 
---
 
## CT07 — Status padrão "Agendada" em nova consulta - *Mario Eduardo*
 
**Modo de falha controlado:** MF07 | **Ferramentas:** Navegador + Postman
 
### Passo a passo
 
**Parte 1 — Frontend**
 
1. Clique em **+ Nova Consulta**
2. **Sem alterar nada**, observe o campo **Status**
3. ✅ **Resultado esperado:** o campo Status já deve estar preenchido com **"Agendada"** por padrão
 
**Parte 2 — API via Postman**
 
1. `POST` para `http://localhost:8080/api/consultas` **sem** o campo `status`:
```json
{
  "medico": "Dr. Teste",
  "especialidade": "Geriatra",
  "data": "2025-12-01",
  "local": "UBS Centro"
}
```
2. ✅ **Resultado esperado:** HTTP 201 e o campo `"status": "AGENDADA"` presente no JSON retornado
 
---
 
## CT08 — Formato de data enviado ao backend - *Mario Eduardo*
 
**Modo de falha controlado:** MF08 | **Ferramentas:** Navegador + DevTools
 
### Passo a passo
 
1. Abra o formulário **+ Nova Consulta**
2. Abra o DevTools (`F12`) e vá na aba **Network**
3. Selecione a data **15/06/2025** no datepicker
4. Preencha os demais campos e clique em **Salvar**
5. No DevTools, clique na requisição `POST` para `consultas`
6. Vá na aba **Payload** (ou **Request Body**)
7. ✅ **Resultado esperado:** o campo `data` deve aparecer como `"2025-06-15"` (formato ISO), não como `"15/06/2025"`
 
---
 
## CT09 — Cores dos badges de status - *Mario Eduardo*
 
**Modo de falha controlado:** MF09 | **Ferramentas:** Navegador + DevTools
 
### Passo a passo
 
1. Certifique-se de ter ao menos uma consulta de cada status cadastrada
2. Acesse a tela de **Consultas**
3. Verifique visualmente as cores dos badges:
   - **Agendada** → deve ser **azul**
   - **Realizada** → deve ser **verde**
   - **Cancelada** → deve ser **vermelho**
4. Para confirmar tecnicamente: clique com o botão direito sobre um badge → **Inspecionar elemento**
5. ✅ **Resultado esperado:** a classe CSS do badge deve ser `status-agendada`, `status-realizada` ou `status-cancelada` conforme o valor
 
---
 
## CT10 — Truncamento de anotações longas na tabela - *Mario Eduardo*
 
**Modo de falha controlado:** MF10 | **Ferramentas:** Navegador
 
### Passo a passo
 
1. Cadastre uma consulta com **Anotações** preenchidas com texto longo (mais de 80 caracteres):
   > `Médico solicitou exame de sangue completo, hemograma, glicemia em jejum e colesterol total. Retorno em 30 dias.`
2. Acesse a tela de **Consultas**
3. ✅ **Resultado esperado:** a célula de anotações deve exibir o texto **cortado com "..."** após ~40 caracteres
4. Passe o mouse sobre a célula truncada
5. ✅ **Resultado esperado:** um **tooltip** deve aparecer com o texto completo
 
---
 
## CT11 — Formulário de edição preenchido com dados atuais - *Yves Wallace*
 
**Modo de falha controlado:** MF11 | **Ferramentas:** Navegador
 
### Passo a passo
 
1. Certifique-se de ter o medicamento **"Losartana"** cadastrado com dosagem **"50mg"** e horário **"08:00"**
2. Clique no ícone de **editar** (lápis) desse medicamento
3. ✅ **Resultado esperado:** o formulário deve abrir com todos os campos já preenchidos:
   - Nome: `Losartana`
   - Dosagem: `50mg`
   - Horário: `08:00`
4. Verifique cada campo individualmente
 
---
 
## CT12 — Persistência da edição no banco - *Yves Wallace*
 
**Modo de falha controlado:** MF12 | **Ferramentas:** Navegador + DevTools
 
### Passo a passo
 
1. Edite o medicamento "Losartana" e altere a dosagem de "50mg" para **"100mg"**
2. Clique em **Salvar** e aguarde a mensagem "Remédio atualizado!"
3. No DevTools aba **Network**, confirme que uma requisição `PUT` foi feita para `/api/remedios/{id}` com status `200`
4. Pressione **F5** para recarregar a página completamente
5. ✅ **Resultado esperado:** o medicamento "Losartana" deve continuar exibindo dosagem **"100mg"** após o recarregamento
 
---
 
## CT13 — Status atualizado imediatamente após edição de consulta - *Yves Wallace*
 
**Modo de falha controlado:** MF13 | **Ferramentas:** Navegador
 
### Passo a passo
 
1. Certifique-se de ter uma consulta com status **"Agendada"** na lista
2. Clique em **editar** essa consulta
3. Altere o status para **"Realizada"**
4. Clique em **Salvar**
5. ✅ **Resultado esperado:** o badge na linha da consulta deve mudar para **verde/"Realizada" imediatamente**, sem recarregar a página
 
---
 
## CT14 — Validação de data inválida na edição de consulta - *Yves Wallace*
 
**Modo de falha controlado:** MF14 | **Ferramentas:** Navegador + Postman
 
### Passo a passo
 
**Parte 1 — Frontend**
 
1. Abra a edição de qualquer consulta
2. Clique no campo **Data** e apague a data existente (selecione tudo e delete)
3. ✅ **Resultado esperado:** o botão **"Salvar" deve ficar desabilitado** e a mensagem **"Obrigatório"** deve aparecer no campo
 
**Parte 2 — API via Postman**
 
1. Pegue o ID de uma consulta existente (visível na lista ou no console H2)
2. `PUT` para `http://localhost:8080/api/consultas/{id}` com:
```json
{
  "medico": "Dr. Teste",
  "especialidade": "Geriatra",
  "data": "data-invalida",
  "local": "UBS",
  "status": "AGENDADA"
}
```
3. ✅ **Resultado esperado:** HTTP **400** com mensagem de erro — nunca HTTP 500
 
---
 
## CT15 — Confirmação antes de excluir medicamento - *Yves Wallace*
 
**Modo de falha controlado:** MF15 | **Ferramentas:** Navegador
 
### Passo a passo
 
1. Na lista de **Remédios**, identifique qualquer medicamento cadastrado
2. Clique no ícone de **lixeira** (excluir) desse medicamento
3. ✅ **Resultado esperado:** uma **caixa de confirmação** deve aparecer com a mensagem `Excluir "NomeDoRemédio"?`
4. Clique em **Cancelar**
5. ✅ **Resultado esperado:** o medicamento deve **permanecer na lista**
6. Repita e clique em **OK**
7. ✅ **Resultado esperado:** o medicamento é removido e a mensagem "Remédio excluído!" aparece
 
---
 
## CT16 — Mensagem correta ao falhar exclusão - *Rafael Chagas*
 
**Modo de falha controlado:** MF16 | **Ferramentas:** Navegador + Terminal
 
### Passo a passo
 
1. Com a aplicação funcionando, **pare o backend** (`Ctrl+C` no terminal Spring Boot)
2. No frontend, tente excluir um medicamento qualquer e confirme o diálogo
3. ✅ **Resultado esperado:** deve aparecer a mensagem **"Erro ao excluir"** — nunca "Remédio excluído!"
4. Reinicie o backend: `mvn spring-boot:run`
 
---
 
## CT17 — Exclusão da consulta correta por ID - *Rafael Chagas*
 
**Modo de falha controlado:** MF17 | **Ferramentas:** Navegador + DevTools
 
### Passo a passo
 
1. Certifique-se de ter **pelo menos 3 consultas** com médicos distintos (ex: Dr. A, Dr. B, Dr. C)
2. Abra o DevTools (`F12`) → aba **Network**
3. Clique no botão de **excluir** da segunda consulta da lista (Dr. B) e confirme
4. No DevTools, identifique a requisição `DELETE`
5. ✅ **Resultado esperado:** a URL deve ser `/api/consultas/{id}` com o ID correspondente ao Dr. B
6. ✅ Apenas a consulta do Dr. B deve ter sido removida; Dr. A e Dr. C devem permanecer
 
---
 
## CT18 — Filtro de status envia valor correto ao backend - *Rafael Chagas*
 
**Modo de falha controlado:** MF18 | **Ferramentas:** Navegador + DevTools
 
### Passo a passo
 
1. Certifique-se de ter consultas com os três status cadastradas
2. Abra o DevTools (`F12`) → aba **Network**
3. Clique no botão de filtro **"Agendadas"**
4. No DevTools, localize a requisição `GET` para `consultas`
5. ✅ **Resultado esperado:** a URL deve conter `?status=AGENDADA` (em maiúsculas)
6. Verifique que apenas consultas com badge azul/"Agendada" aparecem
7. Repita para **"Realizadas"** (`?status=REALIZADA`) e **"Canceladas"** (`?status=CANCELADA`)
 
---
 
## CT19 — Filtro "Todas" remove restrição de status - *Rafael Chagas*
 
**Modo de falha controlado:** MF19 | **Ferramentas:** Navegador + DevTools
 
### Passo a passo
 
1. Aplique o filtro **"Agendadas"** e confirme que apenas consultas agendadas aparecem
2. Abra o DevTools → aba **Network**
3. Clique no botão **"Todas"**
4. ✅ **Resultado esperado:** a requisição `GET /api/consultas` **não deve conter** o parâmetro `status` na URL
5. ✅ Consultas de todos os status devem aparecer na lista
 
---
 
## CT20 — Busca de medicamento por nome - *Rafael Chagas*
 
**Modo de falha controlado:** MF20 | **Ferramentas:** Navegador
 
### Passo a passo
 
1. Certifique-se de ter **"Losartana"**, **"Atenolol"** e **"Metformina"** cadastrados
2. No campo de busca, digite `los`
3. ✅ **Resultado esperado:** apenas **"Losartana"** exibido
4. Limpe e digite `LOS` (maiúsculas)
5. ✅ **Resultado esperado:** ainda retorna **"Losartana"** (busca case-insensitive)
6. Limpe e digite `met`
7. ✅ **Resultado esperado:** apenas **"Metformina"**
8. Limpe e digite `xyz`
9. ✅ **Resultado esperado:** lista vazia
 
---
 
## CT21 — Restauração da lista ao limpar busca - *Kaua Evaristo*
 
**Modo de falha controlado:** MF21 | **Ferramentas:** Navegador
 
### Passo a passo
 
1. Digite `los` no campo de busca e confirme que apenas "Losartana" é exibida
2. Clique no botão **X** (limpar busca)
3. ✅ **Resultado esperado:** **todos os medicamentos** voltam a aparecer imediatamente
4. O campo de busca deve estar vazio
5. Repita apagando o texto com **Backspace** para garantir que ambas as formas funcionam
 
---
 
## CT22 — Mensagem de sucesso após operações CRUD - *Kaua Evaristo*
 
**Modo de falha controlado:** MF22 | **Ferramentas:** Navegador
 
### Passo a passo
 
Execute cada uma das operações abaixo e verifique se a mensagem correspondente aparece no canto da tela (snackbar):
 
| Operação | Mensagem esperada |
|---|---|
| Cadastrar medicamento | `"Remédio cadastrado!"` |
| Editar medicamento | `"Remédio atualizado!"` |
| Excluir medicamento | `"Remédio excluído!"` |
| Cadastrar consulta | `"Consulta cadastrada!"` |
| Editar consulta | `"Consulta atualizada!"` |
| Excluir consulta | `"Consulta excluída!"` |
 
Para cada operação:
1. Execute a ação
2. ✅ Confirme que a mensagem aparece **em até 1 segundo**
3. ✅ Confirme que a mensagem **desaparece automaticamente em até 3 segundos**
 
---
 
## CT23 — Mensagem descritiva em falha de operação - *Kaua Evaristo*
 
**Modo de falha controlado:** MF23 | **Ferramentas:** Navegador + Terminal
 
### Passo a passo
 
1. **Pare o backend** (`Ctrl+C` no terminal)
2. Acesse `http://localhost:4200`
3. Tente **cadastrar** um medicamento com dados válidos
4. ✅ **Resultado esperado:** mensagem **"Erro ao salvar remédio"** — descritiva, não genérica como "Erro" ou "Falha"
5. Tente **excluir** um medicamento da lista
6. ✅ **Resultado esperado:** mensagem **"Erro ao excluir"**
7. Reinicie o backend: `mvn spring-boot:run`
 
---
 
## CT24 — Dados persistem após reinicialização - *Kaua Evaristo*
 
**Modo de falha controlado:** MF24 | **Ferramentas:** Navegador + Terminal
 
### Passo a passo
 
1. Cadastre:
   - 1 medicamento: "Dipirona", "500mg", "08:00", "Diário"
   - 1 consulta: médico "Dr. Carlos", especialidade "Clínico Geral", data de amanhã
2. Confirme que ambos aparecem nas respectivas listas
3. No terminal, **encerre o backend**: `Ctrl+C`
4. Aguarde 5 segundos
5. **Reinicie o backend:** `mvn spring-boot:run`
6. Aguarde a mensagem `Started VitaCareApplication` no terminal
7. Acesse `http://localhost:4200` → tela de **Remédios**
8. ✅ **Resultado esperado:** "Dipirona" deve estar presente
9. Acesse a tela de **Consultas**
10. ✅ **Resultado esperado:** a consulta com "Dr. Carlos" deve estar presente
 
---
 
## CT25 — API retorna 400 para payloads inválidos, nunca 500 - *Kaua Evaristo*
 
**Modo de falha controlado:** MF25 | **Ferramentas:** Postman
 
### Passo a passo
 
**Cenário A — Body completamente vazio**
 
1. `POST http://localhost:8080/api/remedios`
2. Body: `{}`
3. ✅ **Resultado esperado:** HTTP **400** com JSON contendo os campos obrigatórios e mensagens de erro
 
**Cenário B — Data com formato inválido**
 
1. `POST http://localhost:8080/api/consultas` com:
```json
{
  "medico": "Dr. Teste",
  "especialidade": "Geriatra",
  "data": "data-invalida",
  "local": "UBS",
  "status": "AGENDADA"
}
```
2. ✅ **Resultado esperado:** HTTP **400** — nunca HTTP 500
 
**Cenário C — ID inexistente**
 
1. `PUT http://localhost:8080/api/remedios/9999` com body de medicamento válido
2. ✅ **Resultado esperado:** HTTP **404** com `{"mensagem": "Remédio não encontrado com id: 9999"}`
> ⚠️ Em nenhum cenário deve aparecer HTTP **500** nem stack trace Java no corpo da resposta.
 
---
 
## Registro de Execução dos Testes
 
| CT | Descrição | Data | Executado por | Resultado | Observações |
|---|---|---|---|---|---|
| CT01 | Validação campos obrigatórios — medicamento | 26/05/2026 | Leonardo Louzada | ✅ Passou | Validação frontend e API funcionando corretamente |
| CT02 | Validação formato da dosagem | 26/05/2026 | Leonardo Louzada | ❌ Falhou | Sistema aceita texto puro sem unidade — defeito MF02 confirmado |
| CT03 | Truncamento de observações | 26/05/2026 | Leonardo Louzada | ❌ Falhou | 501 chars aceitos com truncamento silencioso — defeito MF03 confirmado |
| CT04 | Listagem com registros no banco | 26/05/2026 | Mario Eduardo | ✅ Passou | Lista carregada em 87ms, HTTP 200 com array correto |
| CT05 | Lista atualizada após operação | 26/05/2026 | Mario Eduardo | ✅ Passou | Lista recarrega automaticamente após cadastro e edição |
| CT06 | Validação de data no passado | 26/05/2026 | Mario Eduardo | ❌ Falhou | Nenhum aviso exibido para datas passadas — defeito MF06 confirmado |
| CT07 | Status padrão em nova consulta | 26/05/2026 | Mario Eduardo | ✅ Passou | Campo status inicializado com "AGENDADA" por padrão |
| CT08 | Formato de data no payload | 26/05/2026 | Yves Wallace | ✅ Passou | Data enviada no formato yyyy-MM-dd conforme esperado |
| CT09 | Cores dos badges de status | 26/05/2026 | Yves Wallace | ✅ Passou | Classes CSS corretas para os três status |
| CT10 | Truncamento de anotações na tabela | 26/05/2026 | Yves Wallace | ✅ Passou | Texto truncado com "..." e tooltip com conteúdo completo |
| CT11 | Formulário de edição preenchido | 26/05/2026 | Yves Wallace | ✅ Passou | Campos carregados corretamente via MAT_DIALOG_DATA |
| CT12 | Persistência da edição no banco | 26/05/2026 | Yves Wallace | ✅ Passou | PUT retornou HTTP 200 e dado persistido após F5 |
| CT13 | Status atualizado após edição | 26/05/2026 | Rafael Chagas | ✅ Passou | Badge atualizado imediatamente sem recarregar a página |
| CT14 | Validação de data inválida na edição | 26/05/2026 | Rafael Chagas | ✅ Passou | Campo data vazio bloqueia o botão Salvar |
| CT15 | Confirmação antes de excluir | 26/05/2026 | Rafael Chagas | ✅ Passou | confirm() exibido antes de qualquer exclusão |
| CT16 | Feedback correto ao falhar exclusão | 26/05/2026 | Rafael Chagas | ✅ Passou | Mensagem "Erro ao excluir" exibida com backend fora |
| CT17 | Exclusão da consulta correta por ID | 26/05/2026 | Rafael Chagas | ✅ Passou | DELETE enviado com ID correto confirmado no DevTools |
| CT18 | Filtro envia valor correto ao backend | 26/05/2026 | Kaua Evaristo | ✅ Passou | Parâmetro status=AGENDADA em maiúsculas na URL |
| CT19 | Filtro "Todas" restaura lista | 26/05/2026 | Kaua Evaristo | ✅ Passou | Requisição sem parâmetro status ao selecionar "Todas" |
| CT20 | Busca retorna resultados corretos | 26/05/2026 | Kaua Evaristo | ✅ Passou | Busca parcial e case-insensitive funcionando |
| CT21 | Lista restaurada ao limpar busca | 26/05/2026 | Kaua Evaristo | ✅ Passou | Método carregar() chamado ao esvaziar campo |
| CT22 | Mensagem de sucesso após CRUD | 26/05/2026 | Kaua Evaristo | ✅ Passou | Snackbar exibido em todas as operações com duração de 3s |
| CT23 | Mensagem descritiva em falha | 26/05/2026 | Leonardo Louzada | ✅ Passou | Mensagens específicas por operação exibidas corretamente |
| CT24 | Dados persistem após reinicialização | 26/05/2026 | Leonardo Louzada | ✅ Passou | Arquivo vitacare-db.mv.db manteve dados após reinício |
| CT25 | API retorna 400 para payload inválido | 26/05/2026 | Leonardo Louzada | ✅ Passou | Nenhum HTTP 500 retornado, sem stack trace exposto |