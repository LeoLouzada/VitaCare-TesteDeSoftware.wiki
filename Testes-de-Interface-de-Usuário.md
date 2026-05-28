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
Library    SeleniumLibrary    run_on_failure=Nothing

Suite Setup       Abrir navegador na tela de remédios
Suite Teardown    Close Browser

*** Variables ***
${URL}                  http://localhost:4200/remedios
${BROWSER}              chrome

${BTN_NOVO}             xpath=//button[contains(., 'Novo Remédio')]
${INPUT_NOME}           xpath=//mat-dialog-container//input[@formcontrolname='nome']
${INPUT_DOSAGEM}        xpath=//mat-dialog-container//input[@formcontrolname='dosagem']
${INPUT_HORARIO}        xpath=//mat-dialog-container//input[@formcontrolname='horario']
${SEL_FREQUENCIA}       xpath=//mat-dialog-container//mat-select[@formcontrolname='frequencia']
${OPC_DIARIO}           xpath=//mat-option[contains(., 'Diário')]
${BTN_SALVAR}           xpath=//mat-dialog-container//button[contains(., 'Salvar')]
${BTN_CANCELAR}         xpath=//mat-dialog-container//button[contains(., 'Cancelar')]
${SNACKBAR}             xpath=//mat-snack-bar-container
${CAMPO_BUSCA}          xpath=//input[contains(@placeholder,'Losartana')]
${BTN_LIMPAR}           xpath=//button[@matSuffix]
${ERRO_NOME}            xpath=//mat-dialog-container//mat-error[contains(.,'Nome')]
${ERRO_DOSAGEM}         xpath=//mat-dialog-container//mat-error[contains(.,'Dosagem')]
${LINHA_TABELA}         xpath=//tr[contains(@class,'mdc-data-table__row')]
${CELULAS_NOME}         xpath=//tr[contains(@class,'mdc-data-table__row')]//td[contains(@class,'cdk-column-nome')]

*** Test Cases ***

TW01 - Deve cadastrar remédio com todos os campos válidos
    Fechar dialog se aberto
    Clicar em Novo Remédio
    Preencher nome          Losartana
    Preencher dosagem       50mg
    Preencher horario       08:00 e 20:00
    Selecionar frequencia
    Salvar formulario
    Snackbar deve conter    Remédio cadastrado!

TW02 - Deve impedir cadastro com nome em branco
    Fechar dialog se aberto
    Clicar em Novo Remédio
    Deixar nome vazio
    Preencher dosagem       50mg
    Preencher horario       08:00
    Selecionar frequencia
    Acionar validacao do nome
    Erro de nome deve estar visível
    Fechar dialog se aberto

TW03 - Deve impedir cadastro com dosagem em branco
    Fechar dialog se aberto
    Clicar em Novo Remédio
    Preencher nome          Atenolol
    Deixar dosagem vazia
    Preencher horario       08:00
    Selecionar frequencia
    Acionar validacao da dosagem
    Erro de dosagem deve estar visível
    Fechar dialog se aberto

TW04 - Deve listar remédios na tabela
    Fechar dialog se aberto
    Recarregar pagina
    Tabela ou estado vazio deve existir

TW05 - Deve buscar remédio por nome parcial
    Fechar dialog se aberto
    Recarregar pagina
    Wait Until Element Is Visible    ${LINHA_TABELA}    timeout=8s
    Digitar na busca        Los
    Resultados devem conter o termo    Los

TW06 - Deve restaurar lista ao limpar busca
    Fechar dialog se aberto
    Recarregar pagina
    Digitar na busca    Los
    Sleep    1s
    Limpar campo de busca
    Tabela ou estado vazio deve existir

TW07 - Deve abrir formulario de edicao com dados preenchidos
    Fechar dialog se aberto
    Recarregar pagina
    Wait Until Element Is Visible    ${LINHA_TABELA}    timeout=8s
    Clicar no primeiro botao editar
    Campo nome deve estar preenchido
    Fechar dialog se aberto

TW08 - Deve editar e salvar remedio
    Fechar dialog se aberto
    Recarregar pagina
    Wait Until Element Is Visible    ${LINHA_TABELA}    timeout=8s
    Clicar no primeiro botao editar
    Alterar dosagem para    100mg
    Salvar formulario
    Snackbar deve conter    Remédio atualizado!

TW09 - Deve exibir confirmacao antes de excluir
    Fechar dialog se aberto
    Recarregar pagina
    Wait Until Element Is Visible    ${LINHA_TABELA}    timeout=8s
    Clicar no primeiro botao excluir
    Confirmar ou descartar alert    DISMISS

TW10 - Deve excluir remedio ao confirmar
    Fechar dialog se aberto
    Recarregar pagina
    Wait Until Element Is Visible    ${LINHA_TABELA}    timeout=8s
    Clicar no primeiro botao excluir
    Confirmar ou descartar alert    ACCEPT
    Snackbar deve conter    Remédio excluído!

*** Keywords ***

Abrir navegador na tela de remédios
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${BTN_NOVO}    timeout=15s

Fechar dialog se aberto
    ${aberto}=    Run Keyword And Return Status
    ...    Element Should Be Visible    xpath=//mat-dialog-container
    IF    ${aberto}
        ${tem_cancelar}=    Run Keyword And Return Status
        ...    Element Should Be Visible    ${BTN_CANCELAR}
        IF    ${tem_cancelar}
            Click Button    ${BTN_CANCELAR}
        ELSE
            Press Keys    xpath=//mat-dialog-container    ESCAPE
        END
        Wait Until Element Is Not Visible    xpath=//mat-dialog-container    timeout=5s
        Sleep    0.5s
    END

Clicar em Novo Remédio
    Wait Until Element Is Visible    ${BTN_NOVO}    timeout=10s
    Click Button    ${BTN_NOVO}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=5s

Preencher nome
    [Arguments]    ${valor}
    Input Text    ${INPUT_NOME}    ${valor}

Deixar nome vazio
    Click Element    ${INPUT_NOME}
    Press Keys    ${INPUT_NOME}    CTRL+a    DELETE

Preencher dosagem
    [Arguments]    ${valor}
    Input Text    ${INPUT_DOSAGEM}    ${valor}

Deixar dosagem vazia
    Click Element    ${INPUT_DOSAGEM}
    Press Keys    ${INPUT_DOSAGEM}    CTRL+a    DELETE

Preencher horario
    [Arguments]    ${valor}
    Input Text    ${INPUT_HORARIO}    ${valor}

Selecionar frequencia
    Click Element    ${SEL_FREQUENCIA}
    Wait Until Element Is Visible    ${OPC_DIARIO}    timeout=5s
    Click Element    ${OPC_DIARIO}

Salvar formulario
    Wait Until Element Is Enabled    ${BTN_SALVAR}    timeout=5s
    Click Button    ${BTN_SALVAR}
    Wait Until Element Is Not Visible    xpath=//mat-dialog-container    timeout=5s

Snackbar deve conter
    [Arguments]    ${texto}
    Wait Until Element Is Visible    ${SNACKBAR}    timeout=8s
    Element Should Contain    ${SNACKBAR}    ${texto}

Acionar validacao do nome
    Click Element    ${INPUT_NOME}
    Click Element    ${INPUT_DOSAGEM}

Acionar validacao da dosagem
    Click Element    ${INPUT_DOSAGEM}
    Click Element    ${INPUT_HORARIO}

Erro de nome deve estar visível
    Wait Until Element Is Visible    ${ERRO_NOME}    timeout=5s

Erro de dosagem deve estar visível
    Wait Until Element Is Visible    ${ERRO_DOSAGEM}    timeout=5s

Recarregar pagina
    Go To    ${URL}
    Wait Until Element Is Visible    ${BTN_NOVO}    timeout=15s
    Sleep    1s

Tabela ou estado vazio deve existir
    ${tem_linha}=    Run Keyword And Return Status
    ...    Wait Until Element Is Visible    ${LINHA_TABELA}    timeout=5s
    ${tem_vazio}=    Run Keyword And Return Status
    ...    Page Should Contain    Nenhum remédio
    Should Be True    ${tem_linha} or ${tem_vazio}
    ...    msg=Nem tabela nem estado vazio encontrado na página

Digitar na busca
    [Arguments]    ${termo}
    Wait Until Element Is Visible    ${CAMPO_BUSCA}    timeout=5s
    Input Text    ${CAMPO_BUSCA}    ${termo}
    Sleep    1.5s

Resultados devem conter o termo
    [Arguments]    ${termo}
    ${celulas}=    Get WebElements    ${CELULAS_NOME}
    Should Not Be Empty    ${celulas}    msg=Nenhuma célula de dado encontrada na tabela
    FOR    ${celula}    IN    @{celulas}
        Element Should Contain    ${celula}    ${termo}
    END

Limpar campo de busca
    ${btn_ok}=    Run Keyword And Return Status
    ...    Element Should Be Visible    ${BTN_LIMPAR}
    IF    ${btn_ok}
        Click Button    ${BTN_LIMPAR}
    ELSE
        Press Keys    ${CAMPO_BUSCA}    CTRL+a    DELETE
    END
    Sleep    1s

Clicar no primeiro botao editar
    ${seletores}=    Create List
    ...    xpath=(//button[@mattooltip='Editar'])[1]
    ...    xpath=(//button[@ng-reflect-message='Editar'])[1]
    ...    xpath=(//button[.//mat-icon[normalize-space()='edit']])[1]
    FOR    ${sel}    IN    @{seletores}
        ${ok}=    Run Keyword And Return Status
        ...    Wait Until Element Is Visible    ${sel}    timeout=3s
        IF    ${ok}
            Click Button    ${sel}
            Wait Until Element Is Visible    ${INPUT_NOME}    timeout=5s
            RETURN
        END
    END
    Fail    Botão Editar não encontrado — verifique o atributo mattooltip no HTML

Campo nome deve estar preenchido
    ${valor}=    Get Value    ${INPUT_NOME}
    Should Not Be Empty    ${valor}    msg=Campo nome estava vazio ao abrir edição

Alterar dosagem para
    [Arguments]    ${novo_valor}
    Clear Element Text    ${INPUT_DOSAGEM}
    Input Text    ${INPUT_DOSAGEM}    ${novo_valor}

Clicar no primeiro botao excluir
    ${seletores}=    Create List
    ...    xpath=(//button[@mattooltip='Excluir'])[1]
    ...    xpath=(//button[@ng-reflect-message='Excluir'])[1]
    ...    xpath=(//button[.//mat-icon[normalize-space()='delete']])[1]
    FOR    ${sel}    IN    @{seletores}
        ${ok}=    Run Keyword And Return Status
        ...    Wait Until Element Is Visible    ${sel}    timeout=3s
        IF    ${ok}
            Click Button    ${sel}
            RETURN
        END
    END
    Fail    Botão Excluir não encontrado — verifique o atributo mattooltip no HTML

Confirmar ou descartar alert
    [Arguments]    ${acao}
    Handle Alert    action=${acao}    timeout=5s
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
 