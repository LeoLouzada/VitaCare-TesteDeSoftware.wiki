# Plano de Qualidade

Este plano de qualidade é fundamentado no modelo de qualidade definido na **ISO/IEC 25010**, que estabelece um conjunto de características e subcaracterísticas para avaliação da qualidade de produtos de software. A seguir são identificados os atributos relevantes para o VitaCare, suas metas mensuráveis e a metodologia de validação adotada.

---

## 1. Índice de Atributos de Qualidade

### 1.1 Atributos Relevantes e Justificativas

O VitaCare é um sistema de gerenciamento de saúde voltado ao cuidado de idosos. Dado o perfil de seus usuários — cuidadores familiares e profissionais, muitas vezes sem perfil técnico avançado — e a natureza sensível dos dados manipulados (informações clínicas), os seguintes atributos da ISO 25010 foram considerados relevantes:

---

#### ✅ Adequação Funcional *(Functional Suitability)*

**Justificativa:** O sistema deve cumprir exatamente o que se propõe: registrar, listar, editar e excluir medicamentos e consultas. Qualquer falha funcional compromete diretamente o cuidado ao idoso, tornando este o atributo de maior criticidade.

**Subcaracterísticas consideradas:** Completude funcional, correção funcional.

| Meta | Critério mensurável |
|---|---|
| Todos os requisitos funcionais implementados | 100% dos RF (RF01–RF10) cobertos e funcionando |
| Ausência de comportamento incorreto | 0 bugs críticos em produção relacionados a CRUD |
| Validações funcionando corretamente | 100% dos campos obrigatórios validados conforme especificado |

---

#### 🔒 Confiabilidade *(Reliability)*

**Justificativa:** O sistema lida com informações de saúde que precisam estar sempre disponíveis e íntegras. Uma falha que cause perda de dados de medicação pode ter impacto direto na saúde do idoso.

**Subcaracterísticas consideradas:** Maturidade, disponibilidade, tolerância a falhas.

| Meta | Critério mensurável |
|---|---|
| Persistência de dados garantida | 0 perdas de dados entre reinicializações do sistema |
| Disponibilidade da API | Tempo de atividade ≥ 99% em ambiente de produção |
| Resiliência a entradas inválidas | Sistema não deve lançar exceção não tratada para nenhuma entrada de usuário |

---

#### 🖥️ Usabilidade *(Usability)*

**Justificativa:** O perfil do usuário inclui cuidadores que podem não ter familiaridade com sistemas digitais. A interface precisa ser intuitiva, com mensagens de erro claras e fluxos simples.

**Subcaracterísticas consideradas:** Capacidade de aprendizado, operabilidade, proteção contra erros do usuário, estética da interface.

| Meta | Critério mensurável |
|---|---|
| Completar cadastro de remédio sem ajuda | Usuário sem treinamento consegue cadastrar um remédio em até 2 minutos |
| Mensagens de erro compreensíveis | 100% dos campos obrigatórios exibem mensagem de erro específica e em português |
| Confirmação antes de exclusão | 100% das operações de exclusão exigem confirmação explícita |
| Feedback visual após operações | 100% das operações de CRUD exibem mensagem de sucesso ou erro (snackbar) |

---

#### ⚡ Eficiência de Desempenho *(Performance Efficiency)*

**Justificativa:** Embora o sistema não processe grandes volumes de dados, respostas lentas podem frustrar o cuidador durante o uso cotidiano, especialmente em dispositivos mais simples.

**Subcaracterísticas consideradas:** Comportamento temporal.

| Meta | Critério mensurável |
|---|---|
| Tempo de resposta das listagens | Listagem de até 100 registros carregada em ≤ 1 segundo |
| Tempo de resposta de operações CRUD | Cadastro, edição e exclusão concluídos em ≤ 500ms |
| Carregamento inicial do frontend | Aplicação Angular disponível no navegador em ≤ 3 segundos |

---

#### 🔧 Manutenibilidade *(Maintainability)*

**Justificativa:** O sistema foi desenvolvido em contexto acadêmico e pode ser evoluído por outros desenvolvedores. A adoção de arquitetura em camadas (Controller → Service → Repository) e separação entre frontend e backend favorece a manutenibilidade.

**Subcaracterísticas consideradas:** Modularidade, modificabilidade, testabilidade.

| Meta | Critério mensurável |
|---|---|
| Separação clara de responsabilidades | Cada classe deve ter uma única responsabilidade (princípio SRP) |
| Cobertura de testes no backend | ≥ 70% de cobertura de código pelos testes unitários |
| Ausência de duplicação de código | Nenhuma lógica de negócio duplicada entre Controller e Service |

---

#### 🔐 Segurança *(Security)*

**Justificativa:** O sistema armazena informações clínicas sensíveis de um idoso. Embora a versão atual não possua autenticação, é importante documentar os requisitos de segurança para uma evolução futura responsável.

**Subcaracterísticas consideradas:** Confidencialidade, integridade.

| Meta | Critério mensurável |
|---|---|
| Integridade dos dados | Nenhum dado deve ser alterado ou excluído sem ação explícita do usuário |
| Proteção contra entradas maliciosas | API deve rejeitar payloads malformados com HTTP 400 |
| CORS configurado corretamente | API deve aceitar requisições apenas da origem autorizada (localhost:4200 em dev) |

---

#### 🔄 Compatibilidade *(Compatibility)*

**Justificativa:** O frontend Angular deve funcionar nos principais navegadores modernos utilizados pelos cuidadores.

**Subcaracterísticas consideradas:** Interoperabilidade, coexistência.

| Meta | Critério mensurável |
|---|---|
| Suporte a navegadores modernos | Funcionar corretamente no Chrome, Firefox e Edge (versões dos últimos 2 anos) |
| Comunicação entre frontend e backend | 100% dos endpoints da API acessíveis via HTTP pelo Angular sem erros de CORS |

---

## 2. Metodologia para Validação do Índice

### 2.1 Adequação Funcional

**Métricas utilizadas:**
- Taxa de requisitos implementados: `RF implementados / RF totais × 100`
- Taxa de defeitos críticos em produção: número de bugs que impedem operação de um fluxo completo

**Ferramentas e procedimentos — viáveis no projeto:**
- Execução manual dos critérios de aceitação escritos em Gherkin (página de Requisitos Funcionais da Wiki)
- Checklist de validação: para cada RF, verificar se o critério de aceitação é satisfeito no ambiente local

**Métodos recomendáveis, mas não viáveis no escopo da disciplina:**
> Em um contexto profissional, seriam utilizados frameworks de testes de aceitação automatizados como **Cucumber** (integrado ao Spring Boot) e **Cypress** (para o Angular), executando os cenários Gherkin de forma automatizada a cada ciclo de entrega contínua (CI/CD). A cobertura de requisitos seria monitorada por ferramentas de gestão como **Jira** ou **Azure DevOps**, cruzando histórias de usuário com casos de teste.

---

### 2.2 Confiabilidade

**Métricas utilizadas:**
- Número de perdas de dados observadas após reinicializações
- Número de exceções não tratadas retornadas pela API (HTTP 500 inesperado)

**Ferramentas e procedimentos — viáveis no projeto:**
- Reinicializar a aplicação manualmente e verificar a integridade dos dados no banco H2
- Enviar requisições inválidas à API (campos nulos, IDs inexistentes) e verificar se as respostas são HTTP 400/404 com mensagem, e não HTTP 500
- Consultar o console H2 (`/h2-console`) para verificar a integridade das tabelas

**Métodos recomendáveis, mas não viáveis no escopo da disciplina:**
> Em produção, seriam utilizadas ferramentas de monitoramento de disponibilidade como **UptimeRobot** ou **Prometheus + Grafana** para acompanhar o uptime da API em tempo real. Testes de carga com **Apache JMeter** ou **k6** simulariam múltiplos usuários simultâneos para identificar pontos de falha sob pressão. Logs estruturados com **Logback + ELK Stack** permitiriam rastrear exceções em produção.

---

### 2.3 Usabilidade

**Métricas utilizadas:**
- Tempo médio para completar o cadastro de um medicamento (cronometrado)
- Taxa de erros cometidos por usuários sem treinamento durante tarefas-chave
- Presença de mensagens de erro em português para todos os campos obrigatórios

**Ferramentas e procedimentos — viáveis no projeto:**
- Teste de usabilidade informal com 2 a 3 pessoas que se encaixam no perfil de cuidador (familiar, sem formação técnica), observando a execução de tarefas definidas sem auxílio
- Checklist de interface: verificar se todas as validações, confirmações de exclusão e mensagens de feedback (snackbar) estão presentes e em português

**Métodos recomendáveis, mas não viáveis no escopo da disciplina:**
> Em um projeto profissional, seria conduzido um teste de usabilidade formal com metodologia **Think Aloud** e amostra mínima de 5 participantes, conforme recomendado por Nielsen. Os resultados alimentariam um **System Usability Scale (SUS)**, com meta de pontuação ≥ 70 (classificação "Bom"). Ferramentas como **Hotjar** ou **FullStory** registrariam o comportamento real dos usuários em produção.

---

### 2.4 Eficiência de Desempenho

**Métricas utilizadas:**
- Tempo de resposta dos endpoints medido em milissegundos
- Tempo de carregamento do frontend no navegador

**Ferramentas e procedimentos — viáveis no projeto:**
- Aba **Network** do DevTools do navegador (Chrome/Firefox) para medir o tempo de carregamento da aplicação e das requisições HTTP
- **Postman** ou **Insomnia** para medir o tempo de resposta de cada endpoint da API em ambiente local

**Métodos recomendáveis, mas não viáveis no escopo da disciplina:**
> Em produção, testes de performance automatizados com **Apache JMeter** ou **k6** executariam cenários de carga com dezenas de usuários simultâneos. Métricas como throughput (requisições/segundo), latência percentil 95 (P95) e taxa de erros sob carga seriam monitoradas continuamente via **Prometheus + Grafana**. O frontend seria auditado periodicamente com **Google Lighthouse** para métricas de Core Web Vitals (LCP, FID, CLS).

---

### 2.5 Manutenibilidade

**Métricas utilizadas:**
- Cobertura de testes unitários (percentual de linhas de código cobertas)
- Número de classes com mais de uma responsabilidade identificada por revisão de código

**Ferramentas e procedimentos — viáveis no projeto:**
- **JaCoCo** (plugin Maven) para medir a cobertura de testes no backend Spring Boot. Executar com:
  ```bash
  mvn test jacoco:report
  ```
  O relatório HTML é gerado em `target/site/jacoco/index.html`
- Revisão de código manual (code review) para verificar separação de responsabilidades entre camadas

**Métodos recomendáveis, mas não viáveis no escopo da disciplina:**
> Em um pipeline profissional, a cobertura seria verificada automaticamente a cada pull request via **SonarQube** ou **SonarCloud**, com gate de qualidade que bloqueia merges abaixo de 70% de cobertura. Métricas de complexidade ciclomática e débito técnico seriam monitoradas continuamente, com alertas para degradações.

---

### 2.6 Segurança

**Métricas utilizadas:**
- Número de endpoints que aceitam payloads malformados sem retornar HTTP 400
- Verificação da configuração de CORS

**Ferramentas e procedimentos — viáveis no projeto:**
- Testes manuais com **Postman**: enviar requisições com campos ausentes, tipos incorretos e IDs inexistentes, verificando se a API responde com os códigos HTTP corretos (400, 404) e nunca com 500 inesperado
- Verificar no código-fonte que a configuração de CORS (`CorsConfig.java`) restringe as origens permitidas

**Métodos recomendáveis, mas não viáveis no escopo da disciplina:**
> Em produção, seria realizado um **teste de penetração (pentest)** por profissional especializado, cobrindo vulnerabilidades do OWASP Top 10, como SQL Injection, exposição de dados sensíveis e quebra de controle de acesso. Ferramentas como **OWASP ZAP** ou **Burp Suite** automatizariam parte da varredura. A autenticação seria implementada com **Spring Security + JWT**, e os dados em trânsito protegidos por **HTTPS/TLS**.

---

### 2.7 Compatibilidade

**Métricas utilizadas:**
- Número de navegadores testados sem erros de renderização ou funcionalidade

**Ferramentas e procedimentos — viáveis no projeto:**
- Testes manuais executados no **Google Chrome**, **Mozilla Firefox** e **Microsoft Edge**, verificando as funcionalidades principais (listar, cadastrar, editar, excluir) em cada navegador

**Métodos recomendáveis, mas não viáveis no escopo da disciplina:**
> Em um projeto profissional, a compatibilidade entre navegadores seria validada automaticamente com **Selenium WebDriver** ou **Playwright**, executando os mesmos cenários de teste em múltiplos navegadores e versões de forma paralela via **BrowserStack** ou **Sauce Labs**, cobrindo também dispositivos móveis.

---

## Resumo do Plano

| Atributo ISO 25010 | Prioridade | Meta principal | Ferramenta viável no projeto |
|---|---|---|---|
| Adequação Funcional | Alta | 100% dos RF implementados e validados | Checklist Gherkin manual |
| Confiabilidade | Alta | 0 perdas de dados; 0 exceções não tratadas | Console H2 + Postman |
| Usabilidade | Alta | Cadastro concluído em ≤ 2min sem treinamento | Teste informal com usuários |
| Eficiência de Desempenho | Média | Respostas ≤ 1s para listagens | DevTools + Postman |
| Manutenibilidade | Média | ≥ 70% cobertura de testes | JaCoCo (Maven) |
| Segurança | Média | API rejeita entradas inválidas corretamente | Postman + revisão de código |
| Compatibilidade | Baixa | Funcionar em Chrome, Firefox e Edge | Testes manuais nos browsers |
