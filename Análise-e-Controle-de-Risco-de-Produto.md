# Análise e Controle de Risco de Produto
 
Esta página apresenta a análise **FMEA (Failure Mode and Effects Analysis)** do produto VitaCare, identificando os modos de falha associados aos comportamentos especificados nos requisitos funcionais, suas causas, efeitos, índices de risco e ações de controle propostas.
 
A análise considera exclusivamente **falhas de produto** (comportamento incorreto do software em relação à sua especificação), desconsiderando aspectos de processo, gestão ou operação.
 
---
 
## Legenda de Pontuação
 
### Severidade (S)
| Pontuação | Descrição |
|---|---|
| 1–2 | Efeito imperceptível ou cosmético |
| 3–4 | Efeito leve, não compromete funcionalidade principal |
| 5–6 | Efeito moderado, funcionalidade parcialmente comprometida |
| 7–8 | Efeito grave, funcionalidade crítica comprometida |
| 9–10 | Efeito catastrófico, perda ou corrupção de dados de saúde |
 
### Ocorrência (O)
| Pontuação | Descrição |
|---|---|
| 1–2 | Falha improvável, ocorre raramente |
| 3–4 | Falha ocasional, ocorre em condições específicas |
| 5–6 | Falha moderada, ocorre com alguma frequência |
| 7–8 | Falha frequente, ocorre regularmente |
| 9–10 | Falha quase certa, ocorre na maioria dos casos |
 
### Detecção (D)
| Pontuação | Descrição |
|---|---|
| 1–2 | Falha detectada automaticamente antes de afetar o usuário |
| 3–4 | Falha facilmente detectável por teste simples |
| 5–6 | Falha detectável com esforço moderado de teste |
| 7–8 | Falha difícil de detectar, exige testes específicos |
| 9–10 | Falha praticamente indetectável sem monitoramento avançado |
 
> **RPN = Severidade × Ocorrência × Detecção**
> RPN ≥ 200: Risco crítico — ação imediata
> RPN 100–199: Risco alto — ação prioritária
> RPN 50–99: Risco moderado — ação planejada
> RPN < 50: Risco baixo — monitorar
 
---
 
## Tabela FMEA
 
| ID | Função / RF | Modo de Falha | Efeito | Causa Raiz | S | O | D | RPN | Ação de Controle |
|---|---|---|---|---|---|---|---|---|---|
| MF01 *Leonardo Louzada*| RF01 — Cadastrar medicamento | Campo obrigatório aceito em branco | Medicamento salvo sem nome, tornando o registro inutilizável | Ausência de validação `@NotBlank` no backend ou desabilitação da validação do formulário Angular | 8 | 4 | 3 | **96** | CT01 |
| MF02 *Leonardo Louzada*| RF01 — Cadastrar medicamento | Dosagem salva com formato inválido (ex: texto livre sem unidade) | Cuidador não consegue interpretar a dosagem corretamente, risco de erro de administração | Ausência de validação de formato no campo dosagem | 9 | 5 | 4 | **180** | CT02 |
| MF03 *Leonardo Louzada*| RF01 — Cadastrar medicamento | Observações truncadas silenciosamente ao exceder o limite de 500 caracteres | Perda parcial de instruções clínicas relevantes sem aviso ao usuário | Limite de coluna no banco não refletido com validação e feedback no frontend | 7 | 3 | 6 | **126** | CT03 |
| MF04 *Leonardo Louzada*| RF02 — Listar medicamentos | Lista exibida vazia mesmo com registros no banco | Cuidador acredita não haver medicamentos cadastrados e realiza recadastro duplicado | Falha na chamada HTTP ao backend (CORS, URL errada) ou erro silencioso no serviço Angular | 8 | 4 | 5 | **160** | CT04 |
| MF05 *Leonardo Louzada*| RF02 — Listar medicamentos | Registros exibidos desatualizados após operação de cadastro ou edição | Cuidador visualiza dado antigo e toma decisão baseada em informação incorreta | Ausência de recarga da lista (`carregar()`) após operação bem-sucedida | 7 | 5 | 3 | **105** | CT05 |
| MF06 *Mario Eduardo*| RF03 — Cadastrar consulta | Consulta salva com data no passado sem aviso | Consulta "agendada" com data já vencida polui o histórico sem indicação visual | Ausência de validação de data mínima no formulário | 5 | 6 | 4 | **120** | CT06 |
| MF07 *Mario Eduardo*| RF03 — Cadastrar consulta | Status padrão não aplicado automaticamente | Consulta salva sem status, gerando erro de integridade no banco ou exibição incorreta | Valor padrão `AGENDADA` não inicializado na entidade ou no formulário Angular | 8 | 3 | 3 | **72** | CT07 |
| MF08 *Mario Eduardo*| RF03 — Cadastrar consulta | Data enviada ao backend em formato incompatível (ex: `dd/MM/yyyy` em vez de `yyyy-MM-dd`) | Erro HTTP 400 ou 500, consulta não salva; usuário recebe erro genérico sem orientação | Falta de formatação da data no método `salvar()` do componente Angular antes do envio | 7 | 6 | 3 | **126** | CT08 |
| MF09 *Mario Eduardo*| RF04 — Listar consultas | Badge de status exibido com cor incorreta | Cuidador confunde consulta agendada com realizada, podendo negligenciar um compromisso pendente | Mapeamento CSS incorreto entre valor do enum e classe de estilo | 6 | 4 | 4 | **96** | CT09 |
| MF10 *Mario Eduardo*| RF04 — Listar consultas | Anotações longas quebram o layout da tabela | Interface ilegível, dificultando o uso em dispositivos com tela menor | Ausência de truncamento de texto (`slice`) ou `overflow` não tratado no CSS | 4 | 5 | 3 | **60** | CT10 |
| MF11 *Yves Wallace*| RF05 — Editar medicamento | Formulário de edição aberto com campos em branco em vez dos dados atuais | Usuário precisa redigitar todos os dados, com risco de sobrescrever informações corretas com dados errados | `MAT_DIALOG_DATA` não injetado corretamente ou objeto passado como `null` | 8 | 4 | 3 | **96** | CT11 |
| MF12 *Yves Wallace*| RF05 — Editar medicamento | Edição salva no objeto local mas não persistida no banco | Dado alterado some após recarregar a página, causando inconsistência silenciosa | Chamada `PUT` não executada; apenas o estado local do componente foi atualizado | 9 | 3 | 4 | **108** | CT12 |
| MF13 *Yves Wallace*| RF06 — Editar consulta | Alteração de status não refletida imediatamente na lista | Cuidador não tem confirmação visual da mudança, podendo repetir a operação e gerar inconsistência | Ausência de recarga da lista após fechamento do dialog de edição | 6 | 5 | 3 | **90** | CT13 |
| MF14 *Yves Wallace*| RF06 — Editar consulta | Data da consulta alterada para valor inválido sem rejeição | Dado inválido salvo no banco, causando erros de formatação na listagem ou falha na ordenação | Validação de data ausente no formulário de edição ou deserialização incorreta no backend | 7 | 4 | 4 | **112** | CT14 |
| MF15 *Yves Wallace*| RF07 — Excluir medicamento | Exclusão executada sem exibir confirmação | Medicamento excluído acidentalmente sem possibilidade de recuperação, podendo interromper controle de medicação | `confirm()` não chamado ou retorno ignorado antes da chamada ao serviço | 9 | 3 | 2 | **54** | CT15 |
| MF16 *Rafael Chagas*| RF07 — Excluir medicamento | Mensagem de sucesso exibida mesmo quando a exclusão falhou no backend | Cuidador acredita que o registro foi removido, mas ele permanece no banco gerando confusão | Ausência de tratamento do bloco `error` no `subscribe` da chamada de exclusão | 8 | 4 | 4 | **128** | CT16 |
| MF17 *Rafael Chagas*| RF08 — Excluir consulta | Exclusão de consulta remove ID errado | Consulta errada excluída; dado clínico relevante perdido permanentemente | ID incorreto passado ao método `excluir()` por erro de referência no `*ngFor` | 9 | 2 | 3 | **54** | CT17 |
| MF18 *Rafael Chagas*| RF09 — Filtrar consultas | Filtro por status não retorna registros esperados | Cuidador não encontra consultas agendadas, podendo perder compromissos médicos | Valor do status enviado ao backend com capitalização errada (ex: `agendada` em vez de `AGENDADA`) | 7 | 5 | 4 | **140** | CT18 |
| MF19 *Rafael Chagas*| RF09 — Filtrar consultas | Filtro "Todas" não restaura a lista completa | Cuidador fica preso em uma visão filtrada sem conseguir ver todos os registros | Estado do filtro não limpo corretamente; parâmetro `status` enviado mesmo com valor vazio | 6 | 4 | 3 | **72** | CT19 |
| MF20 *Rafael Chagas*| RF10 — Buscar medicamento | Busca retorna resultados incorretos (falso positivo ou falso negativo) | Cuidador não encontra medicamento existente ou encontra um errado, comprometendo a gestão da medicação | `findByNomeContainingIgnoreCase` não implementado corretamente ou parâmetro não enviado na requisição | 7 | 3 | 4 | **84** | CT20 |
| MF21 *Kaua Evaristo*| RF10 — Buscar medicamento | Campo de busca não limpa a lista ao ser esvaziado | Usuário continua vendo resultados filtrados após remover o termo, confundindo o estado atual da lista | Evento `(ngModelChange)` não recarrega a lista quando o valor retorna para string vazia | 5 | 5 | 3 | **75** | CT21 |
| MF22 *Kaua Evaristo*| RF11 — Mensagens de feedback | Nenhuma mensagem exibida após operação bem-sucedida | Usuário sem confirmação visual repete a operação, gerando registros duplicados | `MatSnackBar` não injetado ou `snackBar.open()` não chamado no bloco `next` do subscribe | 6 | 4 | 3 | **72** | CT22 |
| MF23 *Kaua Evaristo*| RF11 — Mensagens de feedback | Mensagem de erro genérica exibida sem indicar o problema ao usuário | Usuário não sabe o que corrigir, ficando impedido de completar a operação | Erro da API capturado no `catch` mas mensagem não inclui detalhes do problema retornado | 5 | 5 | 4 | **100** | CT23 |
| MF24 *Kaua Evaristo*| Persistência — RN10 | Dados perdidos após reinicialização da aplicação | Todo o histórico de medicamentos e consultas do idoso é perdido, exigindo recadastro completo | Banco configurado como `h2:mem` (em memória) em vez de `h2:file` (em arquivo) | 10 | 2 | 2 | **40** | CT24 |
| MF25 *Kaua Evaristo*| Validação global — RN01/RN05 | API retorna HTTP 500 para payload malformado em vez de HTTP 400 | Mensagem de erro ininteligível exibida ao usuário; falha de segurança expõe stack trace | `GlobalExceptionHandler` não captura `MethodArgumentNotValidException` corretamente | 7 | 4 | 4 | **112** | CT25 |
 
---
 
## Matriz FMEA — Severidade × Ocorrência
 
A matriz abaixo posiciona cada modo de falha pelo cruzamento entre **Severidade** (eixo Y) e **Ocorrência** (eixo X), permitindo visualizar a concentração de riscos. O tamanho do rótulo reflete a magnitude do RPN.
 
```
Severidade
  10 |                              | MF24
   9 | MF15        | MF02           | MF12
   8 | MF16  MF17* | MF01 MF11      | MF04
   7 | MF25  MF14  | MF20           | MF08 MF18
   6 | MF09  MF19  | MF10 MF13 MF22 | MF06
   5 | MF03*       | MF21 MF23      |
   4 |             |                | MF10*
     |-------------|----------------|-----------> Ocorrência
           1–2          3–4              5–6
```
 
> *MF17 tem Ocorrência 2 (baixa) mas Severidade 9 (alta) — risco controlado pelo baixo índice de ocorrência.
 
### Zonas de Risco
 
| Zona | Critério | Modos de Falha |
|---|---|---|
| 🔴 **Crítico** (RPN ≥ 200) | S ≥ 7 e O ≥ 5 | MF02 (RPN 180 — próximo do limiar) |
| 🟠 **Alto** (RPN 100–199) | S ≥ 7 e O ≥ 4, ou S ≥ 6 e O ≥ 6 | MF02, MF03, MF04, MF05, MF06, MF08, MF12, MF14, MF16, MF18, MF25 |
| 🟡 **Moderado** (RPN 50–99) | Demais combinações intermediárias | MF01, MF07, MF09, MF10, MF11, MF13, MF15, MF17, MF19, MF20, MF21, MF22, MF23 |
| 🟢 **Baixo** (RPN < 50) | S ≤ 4 ou O ≤ 2 com D baixo | MF24 |
 
---
 
## Top 5 Riscos por RPN
 
| # | ID | Função | RPN | Zona |
|---|---|---|---|---|
| 1 | MF02 | Dosagem salva com formato inválido | **180** | 🟠 Alto |
| 2 | MF04 | Lista exibida vazia com registros no banco | **160** | 🟠 Alto |
| 3 | MF18 | Filtro de status não retorna registros esperados | **140** | 🟠 Alto |
| 4 | MF16 | Sucesso exibido mesmo com falha na exclusão | **128** | 🟠 Alto |
| 5 | MF03 | Observações truncadas silenciosamente | **126** | 🟠 Alto |