# Modelo de Caso de Teste

Esta página define o **template padrão** e as **instruções** para a criação de casos de teste do projeto VitaCare. Todo caso de teste documentado nas páginas de modelagem deve seguir este modelo.

---

## Template

```
## CT-[CÓDIGO] — [Título descritivo]

| Campo             | Valor                                              |
|-------------------|----------------------------------------------------|
| **Identificador** | CT-[CÓDIGO]                                        |
| **Técnica**       | [Partição de Equivalência / Análise de Valor de Borda / Tabela de Decisão] |
| **Teste referenciado** | [T## ou TF##] — [Nome do teste]             |
| **Requisito / MF**| [R## ou F##]                                       |
| **Responsável**   | [Nome do responsável]                              |
| **Estado**        | [P / C / I / A / R]                                |

### Objetivo
[Descreva em uma ou duas frases o que este caso de teste verifica.]

### Pré-condições
- [Liste as condições que devem ser verdadeiras antes da execução]
- [Ex: sistema em execução, banco populado com dados específicos, etc.]

### Dados de Entrada

| Campo     | Valor              | Classe / Partição       |
|-----------|--------------------|-------------------------|
| [campo1]  | [valor1]           | [válida / inválida / borda] |
| [campo2]  | [valor2]           | [válida / inválida / borda] |

### Passos de Execução
1. [Passo 1]
2. [Passo 2]
3. [Passo 3]

### Resultado Esperado
[Descreva com precisão o comportamento esperado do sistema após a execução dos passos.]

### Resultado Obtido
[A preencher após execução — deixar em branco até a execução do teste.]

### Status Final
[ ] Aprovado  [ ] Reprovado  [ ] Bloqueado
```

---

## Instruções de Preenchimento

### Identificador
Use o padrão `CT-[TÉCNICA]-[NÚMERO]`, onde:
- `PE` = Partição de Equivalência → ex: `CT-PE-01`
- `VB` = Análise de Valor de Borda → ex: `CT-VB-01`
- `TD` = Tabela de Decisão → ex: `CT-TD-01`

### Técnica

**Partição de Equivalência (PE)**
Divida os dados de entrada em classes que o sistema deve tratar de forma equivalente. Para cada campo, identifique ao menos uma classe válida e uma inválida. Documente a qual classe pertence cada dado de entrada na coluna "Classe / Partição" da tabela de dados.

**Análise de Valor de Borda (VB)**
Concentre os dados de teste nos limites das classes de equivalência: valor mínimo, máximo, imediatamente abaixo do mínimo e imediatamente acima do máximo. Esta técnica complementa a partição de equivalência testando os pontos mais propensos a falhas.

**Tabela de Decisão (TD)**
Identifique as condições (entradas/estados) e as ações (saídas/comportamentos) do sistema. Monte uma tabela onde cada coluna representa uma combinação de condições e documente a ação esperada para cada combinação. Use `V` para verdadeiro, `F` para falso e `-` quando a condição não se aplica.

### Estado do Teste
| Sigla | Significado |
|---|---|
| P | Pendente — ainda não executado |
| C | Em construção — sendo elaborado |
| I | Implementado — pronto para execução |
| A | Aprovado — executado com sucesso |
| R | Reprovado — falha encontrada |

### Resultado Obtido
Preencher somente após a execução. Descrever o comportamento real do sistema, incluindo mensagens exibidas, status HTTP retornado e qualquer desvio do resultado esperado.

---

## Exemplo Preenchido

```
## CT-PE-01 — Cadastro de medicamento com nome válido

| Campo             | Valor                        |
|-------------------|------------------------------|
| Identificador     | CT-PE-01                     |
| Técnica           | Partição de Equivalência     |
| Teste referenciado| T1 — Cadastro bem-sucedido   |
| Requisito / MF    | R1                           |
| Responsável       | Leonardo Louzada             |
| Estado            | P                            |

### Objetivo
Verificar que o sistema aceita e persiste corretamente o cadastro de um medicamento quando todos os campos obrigatórios são preenchidos com valores pertencentes às classes válidas.

### Pré-condições
- Backend rodando na porta 8080
- Frontend rodando na porta 4200
- Banco de dados vazio ou com registros preexistentes

### Dados de Entrada

| Campo      | Valor     | Classe / Partição    |
|------------|-----------|----------------------|
| nome       | Losartana | Válida (não vazio)   |
| dosagem    | 50mg      | Válida (não vazio)   |
| horario    | 08:00     | Válida (não vazio)   |
| frequencia | Diário    | Válida (selecionado) |

### Passos de Execução
1. Acessar http://localhost:4200/remedios
2. Clicar em "+ Novo Remédio"
3. Preencher os campos conforme a tabela de dados de entrada
4. Clicar em "Salvar"

### Resultado Esperado
O sistema exibe a mensagem "Remédio cadastrado!" e o medicamento "Losartana 50mg" aparece na lista imediatamente.

### Resultado Obtido
[A preencher após execução]

### Status Final
[ ] Aprovado  [ ] Reprovado  [ ] Bloqueado
```
