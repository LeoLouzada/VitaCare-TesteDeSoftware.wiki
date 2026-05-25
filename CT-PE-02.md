# CT-PE-02 — Cadastro de medicamento com nome em branco (classe inválida)

| Campo | Valor |
|---|---|
| **Identificador** | CT-PE-02 |
| **Técnica** | Partição de Equivalência |
| **Teste referenciado** | T2 — Rejeição de cadastro com nome em branco |
| **Requisito / MF** | R1 / F1 |
| **Responsável** | Leonardo Louzada |
| **Estado** | A |

## Objetivo
Verificar que o sistema rejeita o cadastro quando o campo "nome" pertence à classe inválida (string vazia), exibindo mensagem de erro e impedindo o envio ao backend.

## Classes de Equivalência

| Campo | Classe Válida | Classe Inválida (testada) |
|---|---|---|
| nome | String não vazia | **String vazia ← testado** |
| dosagem | String não vazia | String vazia |
| horario | String não vazia | String vazia |
| frequencia | Valor da lista | Não selecionado |

## Pré-condições
- Backend rodando na porta 8080
- Frontend rodando na porta 4200

## Dados de Entrada

| Campo | Valor | Classe |
|---|---|---|
| nome | _(em branco)_ | ❌ Inválida |
| dosagem | 50mg | ✅ Válida |
| horario | 08:00 | ✅ Válida |
| frequencia | Diário | ✅ Válida |

## Passos de Execução
1. Acessar `http://localhost:4200/remedios`
2. Clicar em **+ Novo Remédio**
3. Deixar o campo **Nome** em branco
4. Preencher os demais campos normalmente
5. Clicar no campo Nome e em seguida clicar fora dele (para ativar a validação)
6. Tentar clicar em **Salvar**

## Resultado Esperado
- Mensagem de erro **"Nome é obrigatório"** exibida abaixo do campo
- Botão **"Salvar"** permanece desabilitado
- Nenhuma requisição HTTP é enviada ao backend

## Resultado Obtido
Ao clicar no campo Nome e sair sem digitar nada, a mensagem de erro **"Nome é obrigatório"** foi exibida imediatamente abaixo do campo em vermelho. O botão "Salvar" permaneceu desabilitado (cinza, não clicável) enquanto o campo esteve vazio. Nenhuma requisição `POST` foi detectada na aba Network do DevTools. Ao preencher o campo com ao menos 1 caractere, o erro desapareceu e o botão voltou a ficar habilitado — confirmando que a validação é reativa.

## Status Final
[x] Aprovado  [ ] Reprovado  [ ] Bloqueado

