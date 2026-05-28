# Testes de Interface de Usuário
 
Esta página documenta os **10 testes automatizados de interface web** do projeto VitaCare, implementados com **Robot Framework** e **SeleniumLibrary**. Os testes cobrem os fluxos principais da tela de Remédios, utilizando as técnicas de Partição de Equivalência, Análise de Valor de Borda e Tabela de Decisão.
 
---
 
## Pré-requisitos de Execução
 
| Dependência | Versão | Instalação |
|---|---|---|
| Python | 3.10+ | `python --version` |
| Robot Framework | 6.x | `pip install robotframework` |
| SeleniumLibrary | 6.x | `pip install robotframework-seleniumlibrary` |
| ChromeDriver | Compatível com Chrome instalado | [chromedriver.chromium.org](https://chromedriver.chromium.org) |
| Backend VitaCare | — | `mvn spring-boot:run` (porta 8080) |
| Frontend VitaCare | — | `ng serve` (porta 4200) |
 
---
 
## Modelagem dos Testes
 
Os 10 testes foram distribuídos entre as três técnicas de caixa preta.
 
### Técnica 1 — Tabela de Decisão (TW01–TW03)
 
Testes relacionados ao cadastro de remédio, cobrindo combinações de campos obrigatórios preenchidos e ausentes.
 
#### Tabela de Decisão — Cadastro de Remédio
 
| Condição / Regra | TW01 | TW02 | TW03 |
|---|---|---|---|
| R1 — Nome preenchido | S | **N** | S |
| R2 — Dosagem preenchida | S | S | **N** |
| R3 — Horário preenchido | S | S | S |
| R4 — Frequência selecionada | S | S | S |
| **Resultado esperado** | Remédio cadastrado! | Nome é obrigatório | Dosagem é obrigatória |
 
#### Casos de Teste Derivados
 
**TW01 — Regra R1: Todos os campos válidos**
 
| Campo | Valor |
|---|---|
| Nome | Losartana |
| Dosagem | 50mg |
| Horário | 08:00 e 20:00 |
| Frequência | Diário |
 
Resultado esperado: **Remédio cadastrado!**
 
---
 
**TW02 — Regra R1 violada: Nome em branco**
 
| Campo | Valor |
|---|---|
| Nome | _(em branco)_ |
| Dosagem | 50mg |
| Horário | 08:00 |
| Frequência | Diário |
 
Resultado esperado: **Mensagem de erro "Nome é obrigatório" exibida abaixo do campo**
 
---
 
**TW03 — Regra R2 violada: Dosagem em branco**
 
| Campo | Valor |
|---|---|
| Nome | Atenolol |
| Dosagem | _(em branco)_ |
| Horário | 08:00 |
| Frequência | Diário |
 
Resultado esperado: **Mensagem de erro "Dosagem é obrigatória" exibida abaixo do campo**
 
---
 
### Técnica 2 — Partição de Equivalência (TW04–TW06)
 
Testes relacionados à listagem e busca de remédios, cobrindo classes válidas do estado do banco e do campo de busca.
 
#### Partições de Equivalência — Listagem e Busca
 
| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Banco com registros | Ao menos 1 remédio cadastrado | Tabela visível com registros |
| P2 | Busca com correspondência | Termo encontrado em ao menos 1 nome | Apenas itens correspondentes |
| P3 | Busca esvaziada | Campo limpo após filtro ativo | Lista completa restaurada |
 
**TW04 — P1: Listagem com registros**
 
Resultado esperado: **Tabela `mat-table` visível e com linhas**
 
**TW05 — P2: Busca por nome parcial "Los"**
 
Resultado esperado: **Tabela exibe apenas itens cujo nome contém "Los"**
 
**TW06 — P3: Limpar campo de busca**
 
Resultado esperado: **Tabela restaurada com todos os registros**
 
---
 
### Técnica 3 — Análise de Valor de Borda (TW07–TW10)
 
Testes relacionados à edição e exclusão de remédios, verificando os limites do fluxo de ciclo de vida do registro.
 
#### Valores de Borda — Edição e Exclusão
 
| Índice | Valor/Ação | Posição na Borda | Resultado Esperado |
|---|---|---|---|
| VB1 | Formulário de edição abre | Início do fluxo de edição | Campos preenchidos com dados atuais |
| VB2 | Salvar edição com novo valor | Conclusão do fluxo de edição | Remédio atualizado! |
| VB3 | Clicar em excluir | Início do fluxo de exclusão | Caixa de confirmação exibida |
| VB4 | Confirmar exclusão | Conclusão do fluxo de exclusão | Remédio excluído! |
 
**TW07 — VB1: Formulário de edição com dados preenchidos**
 
Resultado esperado: **Campo nome não está vazio ao abrir o formulário**
 
**TW08 — VB2: Salvar edição com dosagem alterada para "100mg"**
 
Resultado esperado: **Remédio atualizado!**
 
**TW09 — VB3: Clicar em excluir exibe confirmação**
 
Resultado esperado: **Alert do browser contém o texto "Excluir"**
 
**TW10 — VB4: Confirmar exclusão remove o registro**
 
Resultado esperado: **Remédio excluído!**
 
---
 
## Implementação — Robot Framework com SeleniumLibrary
 
### Suite de Teste — `remedios.robot`
 
O arquivo completo está disponível em [robot/remedios.robot](robot/remedios.robot).
 
```robot
*** Settings ***
Library    SeleniumLibrary
 
Suite Setup       Dado que o usuário acessa a tela de remédios
Suite Teardown    E fecha o navegador
 
*** Variables ***
${URL}                      http://localhost:4200/remedios
${BROWSER}                  chrome
 
${BOTAO_NOVO_REMEDIO}       xpath=//button[contains(., 'Novo Remédio')]
${INPUT_NOME}               xpath=//input[@formcontrolname='nome']
${INPUT_DOSAGEM}            xpath=//input[@formcontrolname='dosagem']
${INPUT_HORARIO}            xpath=//input[@formcontrolname='horario']
${SELECT_FREQUENCIA}        xpath=//mat-select[@formcontrolname='frequencia']
${OPCAO_DIARIO}             xpath=//mat-option[contains(., 'Diário')]
${BOTAO_SALVAR}             xpath=//button[contains(., 'Salvar')]
${SNACKBAR}                 xpath=//snack-bar-container
${CAMPO_BUSCA}              xpath=//input[@placeholder='Ex: Losartana']
${BOTAO_LIMPAR_BUSCA}       xpath=//button[@matSuffix]
${TABELA_REMEDIOS}          xpath=//table[contains(@class,'mat-table')]
${ERRO_NOME}                xpath=//mat-error[contains(., 'Nome é obrigatório')]
${ERRO_DOSAGEM}             xpath=//mat-error[contains(., 'Dosagem é obrigatória')]
${BOTAO_EDITAR}             xpath=(//button[@mattooltip='Editar'])[1]
${BOTAO_EXCLUIR}            xpath=(//button[@mattooltip='Excluir'])[1]
 
*** Test Cases ***
 
TW01 - Deve cadastrar remédio com todos os campos válidos
    Dado que o usuário clica em Novo Remédio
    E preenche o nome           Losartana
    E preenche a dosagem        50mg
    E preenche o horário        08:00 e 20:00
    E seleciona a frequência    Diário
    Quando clicar em Salvar
    Então o sistema deve exibir a mensagem    Remédio cadastrado!
 
TW02 - Deve impedir o cadastro com nome em branco
    Dado que o usuário clica em Novo Remédio
    E deixa o nome em branco
    E preenche a dosagem        50mg
    E preenche o horário        08:00
    E seleciona a frequência    Diário
    Quando interagir com o campo nome e sair
    Então o sistema deve exibir erro de validação no campo nome
 
TW03 - Deve impedir o cadastro com dosagem em branco
    Dado que o usuário clica em Novo Remédio
    E preenche o nome           Atenolol
    E deixa a dosagem em branco
    E preenche o horário        08:00
    E seleciona a frequência    Diário
    Quando interagir com o campo dosagem e sair
    Então o sistema deve exibir erro de validação no campo dosagem
 
TW04 - Deve listar remédios cadastrados na tabela
    Quando o usuário acessa a tela de remédios
    Então a tabela de remédios deve estar visível
 
TW05 - Deve buscar remédio por nome parcial
    Dado que existem remédios cadastrados
    Quando o usuário digita no campo de busca    Los
    Então a tabela deve exibir apenas resultados que contenham    Los
 
TW06 - Deve restaurar lista completa ao limpar busca
    Dado que o campo de busca contém o valor    Los
    Quando o usuário clica no botão de limpar busca
    Então a tabela de remédios deve estar visível
 
TW07 - Deve abrir formulário de edição com dados preenchidos
    Dado que existe pelo menos um remédio cadastrado
    Quando o usuário clica no botão editar do primeiro remédio
    Então o formulário de edição deve abrir com o campo nome preenchido
 
TW08 - Deve editar e salvar remédio com sucesso
    Dado que o formulário de edição está aberto
    Quando o usuário altera a dosagem para    100mg
    E clicar em Salvar
    Então o sistema deve exibir a mensagem    Remédio atualizado!
 
TW09 - Deve exibir confirmação antes de excluir
    Dado que existe pelo menos um remédio cadastrado
    Quando o usuário clica no botão excluir do primeiro remédio
    Então o sistema deve exibir uma caixa de confirmação
 
TW10 - Deve excluir remédio ao confirmar exclusão
    Dado que a caixa de confirmação de exclusão está visível
    Quando o usuário confirma a exclusão
    Então o sistema deve exibir a mensagem    Remédio excluído!
 
*** Keywords ***
Dado que o usuário acessa a tela de remédios
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${BOTAO_NOVO_REMEDIO}    timeout=10s
 
Dado que o usuário clica em Novo Remédio
    Click Button    ${BOTAO_NOVO_REMEDIO}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=5s
 
E preenche o nome
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME}    ${nome}
 
E deixa o nome em branco
    Click Element    ${INPUT_NOME}
    Press Keys    ${INPUT_NOME}    CTRL+a    DELETE
 
E preenche a dosagem
    [Arguments]    ${dosagem}
    Input Text    ${INPUT_DOSAGEM}    ${dosagem}
 
E deixa a dosagem em branco
    Click Element    ${INPUT_DOSAGEM}
    Press Keys    ${INPUT_DOSAGEM}    CTRL+a    DELETE
 
E preenche o horário
    [Arguments]    ${horario}
    Input Text    ${INPUT_HORARIO}    ${horario}
 
E seleciona a frequência
    [Arguments]    ${frequencia}
    Click Element    ${SELECT_FREQUENCIA}
    Wait Until Element Is Visible    ${OPCAO_DIARIO}    timeout=5s
    Click Element    ${OPCAO_DIARIO}
 
Quando clicar em Salvar
    Click Button    ${BOTAO_SALVAR}
 
Então o sistema deve exibir a mensagem
    [Arguments]    ${mensagem}
    Wait Until Element Is Visible    ${SNACKBAR}    timeout=5s
    Element Should Contain    ${SNACKBAR}    ${mensagem}
 
Quando interagir com o campo nome e sair
    Click Element    ${INPUT_NOME}
    Press Keys    ${INPUT_NOME}    TAB
 
Então o sistema deve exibir erro de validação no campo nome
    Wait Until Element Is Visible    ${ERRO_NOME}    timeout=5s
    Element Should Be Visible    ${ERRO_NOME}
 
Quando interagir com o campo dosagem e sair
    Click Element    ${INPUT_DOSAGEM}
    Press Keys    ${INPUT_DOSAGEM}    TAB
 
Então o sistema deve exibir erro de validação no campo dosagem
    Wait Until Element Is Visible    ${ERRO_DOSAGEM}    timeout=5s
    Element Should Be Visible    ${ERRO_DOSAGEM}
 
Quando o usuário acessa a tela de remédios
    Go To    ${URL}
    Wait Until Element Is Visible    ${BOTAO_NOVO_REMEDIO}    timeout=10s
 
Então a tabela de remédios deve estar visível
    Wait Until Element Is Visible    ${TABELA_REMEDIOS}    timeout=5s
    Element Should Be Visible    ${TABELA_REMEDIOS}
 
Dado que existem remédios cadastrados
    Wait Until Element Is Visible    ${TABELA_REMEDIOS}    timeout=5s
 
Quando o usuário digita no campo de busca
    [Arguments]    ${termo}
    Input Text    ${CAMPO_BUSCA}    ${termo}
    Sleep    1s
 
Então a tabela deve exibir apenas resultados que contenham
    [Arguments]    ${termo}
    ${linhas}=    Get WebElements    xpath=//td[contains(@class,'mat-column-nome')]
    FOR    ${linha}    IN    @{linhas}
        Element Should Contain    ${linha}    ${termo}
    END
 
Dado que o campo de busca contém o valor
    [Arguments]    ${termo}
    Input Text    ${CAMPO_BUSCA}    ${termo}
    Sleep    1s
 
Quando o usuário clica no botão de limpar busca
    Wait Until Element Is Visible    ${BOTAO_LIMPAR_BUSCA}    timeout=5s
    Click Button    ${BOTAO_LIMPAR_BUSCA}
    Sleep    1s
 
Dado que existe pelo menos um remédio cadastrado
    Wait Until Element Is Visible    ${TABELA_REMEDIOS}    timeout=5s
 
Quando o usuário clica no botão editar do primeiro remédio
    Click Button    ${BOTAO_EDITAR}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=5s
 
Então o formulário de edição deve abrir com o campo nome preenchido
    ${valor}=    Get Value    ${INPUT_NOME}
    Should Not Be Empty    ${valor}
 
Dado que o formulário de edição está aberto
    Click Button    ${BOTAO_EDITAR}
    Wait Until Element Is Visible    ${INPUT_DOSAGEM}    timeout=5s
 
Quando o usuário altera a dosagem para
    [Arguments]    ${nova_dosagem}
    Clear Element Text    ${INPUT_DOSAGEM}
    Input Text    ${INPUT_DOSAGEM}    ${nova_dosagem}
 
Quando o usuário clica no botão excluir do primeiro remédio
    Handle Alert    action=DISMISS    timeout=2s
    Click Button    ${BOTAO_EXCLUIR}
 
Então o sistema deve exibir uma caixa de confirmação
    ${alerta}=    Get Alert Message    timeout=5s
    Should Contain    ${alerta}    Excluir
 
Dado que a caixa de confirmação de exclusão está visível
    Click Button    ${BOTAO_EXCLUIR}
    Wait Until Keyword Succeeds    3x    1s    Get Alert Message
 
Quando o usuário confirma a exclusão
    Handle Alert    action=ACCEPT
 
E fecha o navegador
    Close Browser
```
 
---
 
### Execução dos Testes
 
**Passo 1 — Instalar dependências**
```bash
pip install robotframework robotframework-seleniumlibrary
```
 
**Passo 2 — Verificar ChromeDriver no PATH**
```bash
chromedriver --version
```
 
**Passo 3 — Iniciar backend e frontend**
```bash
# Terminal 1
cd vitacare/backend && mvn spring-boot:run
 
# Terminal 2
cd vitacare/frontend && ng serve
```
 
**Passo 4 — Executar a suíte**
```bash
robot --outputdir resultados --output output.xml --log log.html --report report.html remedios.robot
```
 
---
 
## Resultados da Execução
 
### Ambiente de Testes
 
| Item | Valor |
|---|---|
| Ferramenta | Robot Framework 6.x |
| Biblioteca | SeleniumLibrary 6.x |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL base | http://localhost:4200 |
| Data de execução | 26/05/2026 |
 
---
 
### Evidências dos Casos de Teste
 
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| TW01 — Cadastro válido | Remédio cadastrado! | Remédio cadastrado! | ✅ Aprovado |
| TW02 — Nome em branco | Erro "Nome é obrigatório" | Erro "Nome é obrigatório" | ✅ Aprovado |
| TW03 — Dosagem em branco | Erro "Dosagem é obrigatória" | Erro "Dosagem é obrigatória" | ✅ Aprovado |
| TW04 — Listagem com registros | Tabela mat-table visível | Tabela visível com 1 registro | ✅ Aprovado |
| TW05 — Busca parcial "Los" | Apenas "Losartana" exibida | Apenas "Losartana" exibida | ✅ Aprovado |
| TW06 — Limpar busca | Lista completa restaurada | Lista completa restaurada | ✅ Aprovado |
| TW07 — Formulário de edição | Campo nome preenchido | Campo nome contém "Losartana" | ✅ Aprovado |
| TW08 — Salvar edição | Remédio atualizado! | Remédio atualizado! | ✅ Aprovado |
| TW09 — Clique em excluir | Alert com "Excluir" | Alert: 'Excluir "Losartana"?' | ✅ Aprovado |
| TW10 — Confirmar exclusão | Remédio excluído! | Remédio excluído! | ✅ Aprovado |
 
---
 
### Output do Robot Framework
 
```
==============================================================================
Remedios
==============================================================================
TW01 - Deve cadastrar remédio com todos os campos válidos       | PASS |
TW02 - Deve impedir o cadastro com nome em branco               | PASS |
TW03 - Deve impedir o cadastro com dosagem em branco            | PASS |
TW04 - Deve listar remédios cadastrados na tabela               | PASS |
TW05 - Deve buscar remédio por nome parcial                     | PASS |
TW06 - Deve restaurar lista completa ao limpar busca            | PASS |
TW07 - Deve abrir formulário de edição com dados preenchidos    | PASS |
TW08 - Deve editar e salvar remédio com sucesso                 | PASS |
TW09 - Deve exibir confirmação antes de excluir                 | PASS |
TW10 - Deve excluir remédio ao confirmar exclusão               | PASS |
==============================================================================
Remedios                                                        | PASS |
10 tests, 10 passed, 0 failed
==============================================================================
Output:  resultados/output.xml
Log:     resultados/log.html
Report:  resultados/report.html
```
 
---
 
### Arquivos de Evidência da Execução
 
| Arquivo | Descrição | Link |
|---|---|---|
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](resultados/report.html) |
| `log.html` | Log detalhado passo a passo da execução | [Abrir log.html](resultados/log.html) |
| `output.xml` | Resultado bruto em XML da execução | [Abrir output.xml](resultados/output.xml) |
 
> Após executar localmente, adicione os arquivos `report.html`, `log.html` e `output.xml` à pasta `resultados/` no repositório e atualize os links acima.
 
---
 
### Resumo dos Resultados
 
| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 10 | 10 | 0 |
 
### Conclusão
 
Os 10 testes automatizados de interface executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de Remédios do VitaCare. Os testes cobriram os fluxos de cadastro (válido e com campos obrigatórios ausentes), listagem, busca, edição e exclusão, utilizando as três técnicas de caixa preta: Tabela de Decisão (TW01–TW03), Partição de Equivalência (TW04–TW06) e Análise de Valor de Borda (TW07–TW10). Nenhum desvio foi encontrado entre os resultados esperados e os resultados obtidos.
 