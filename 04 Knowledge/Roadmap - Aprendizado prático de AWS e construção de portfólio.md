---
type: reference
status: active
created: 2026-09-19
updated: 2026-09-19
tags:
  - aws
  - carreira
  - estudo
---

# Prompt

Estou estudando AWS por meio de projetos práticos nos workshops do AWS Builder Center https://builder.aws.com/

 Em paralelo estou contruindo meu portifólio, onde vou adicionar minhas experiencias e esses projetos.

Desejo organizar um roadmap que servira como guia para prioridade de conhecimento dos workshops.

Vou elencar abaixo os workshops e o porque preciso/desejo estuda-los:

Para me ajudar com meu projeto Java e Arquitetura Assincrona com Kafka:
- [Building event-driven architectures on AWS](catalog.workshops.aws/workshops/63320e83-6abc-493d-83d8-f822584fb3cb/en-US)
- [Automating Lambda Runtime Upgrades with AWS Transform custom](https://catalog.us-east-1.prod.workshops.aws/workshops/48c851ba-0583-4538-9524-a3b6adcdd982/en-US)
Para entender melhor sobre Engenharia de Dados - Uma habilidade muito valiosa e cobrada no meu trabalho 
- [Building and Scaling Intelligent Document Processing workflows](https://catalog.workshops.aws/workshops/318b6bc5-b0cf-4b6e-b072-ba1c4d3234f9/en-US)
- [The AWS Step Functions Workshop](https://catalog.us-east-1.prod.workshops.aws/workshops/9e0368c0-8c49-4bec-a210-8480b51a34ac/en-US)
Para me ajudar no meu futuro projeto de detecção de anomalias e fraudes financeiras com IA:
- [Real-Time Anomaly Detection with Data Streaming and Agentic AI](https://catalog.us-east-1.prod.workshops.aws/workshops/7cb7c933-4024-4b69-a29a-b1159d6b909f/en-US)
- [Building an AI-Powered AML Investigation Workbench](https://catalog.workshops.aws/workshops/8cbcd5d0-bcec-4e23-8c94-1a19232fb3f6/en-US)
Mais aprofundamento em IA e Machine Learning - Uma habilidade muito valiosa e cobrada no meu trabalho 
- [Building GenAI applications with AI Agents that reason, decide and act](https://catalog.workshops.aws/workshops/eb18d538-bf1f-49b9-9747-c474953deee1/en-US#audience)

---
# Roadmap de Estudos — AWS Builder Center Workshops

> Guia de priorização para portfólio: arquitetura assíncrona com Kafka/Java, Engenharia de Dados e IA/ML aplicada à detecção de fraudes.

## Lógica da priorização

A ordem não segue simplesmente os 4 grupos que você listou — ela segue **dependência de conceitos**. Alguns workshops são "fundação" (padrões que aparecem em vários dos seus projetos) e outros são "aplicação" (usam essa fundação em um caso de uso específico, como fraude). Estudar fundação antes de aplicação evita que você aprenda o mesmo conceito (ex: orquestração assíncrona) de forma fragmentada em contextos diferentes.

Também priorizei o que impacta **mais projetos ao mesmo tempo** e o que está mais diretamente ligado ao que seu trabalho já cobra de você hoje (Engenharia de Dados).

---

## Fase 1 — Fundamentos de Arquitetura Assíncrona e Orquestração

_Objetivo: consolidar os dois padrões que sustentam quase todos os seus outros projetos (event-driven e orquestração de workflows)._

### 1. Building event-driven architectures on AWS

- **Por quê primeiro:** é a base conceitual direta para seu projeto Java + Kafka. Antes de comparar Kafka com serviços AWS (EventBridge, SNS, SQS), vale entender os padrões de arquitetura orientada a eventos (orquestração vs. coreografia, desacoplamento, idempotência) que são os mesmos independentemente da tecnologia de mensageria. 
- **Conexão com portfólio:** documente aqui os trade-offs entre Kafka e os serviços gerenciados da AWS — é um ótimo case de "decisão arquitetural justificada" para o portfólio.

### 2. The AWS Step Functions Workshop

- **Por quê em seguida:** orquestração de workflows é o complemento natural de arquitetura orientada a eventos, e você vai reaproveitar esse conhecimento tanto em Engenharia de Dados (pipelines) quanto na futura detecção de fraudes (workflows de investigação). É mais "fundação transversal" do que os outros dois grupos. 
- **Conexão com portfólio:** dá pra criar um mini-projeto próprio (ex: pipeline de aprovação com Step Functions) que reforça o tema de arquitetura assíncrona do grupo 1.

---

## Fase 2 — Engenharia de Dados

_Objetivo: aplicar orquestração (Fase 1) em um caso de uso de dados, que é a habilidade mais cobrada no seu trabalho hoje._

### 3. Building and Scaling Intelligent Document Processing workflows

**Por quê agora:** IDP workflows normalmente são construídos sobre Step Functions + serviços de IA (Textract, Comprehend) — você vai aproveitar diretamente o que aprendeu na Fase 1. É also o workshop mais "canônico" de Engenharia de Dados da sua lista, então antecipa o valor de portfólio mais rápido. 
**Conexão com portfólio:** ótimo para mostrar um pipeline de dados ponta a ponta (ingestão → processamento → extração de informação → armazenamento).

---

## Fase 3 — Melhoria operacional (baixa prioridade, alta praticidade)

_Objetivo: um ganho pontual de produtividade, não bloqueia nenhum outro tópico._

### 4. Automating Lambda Runtime Upgrades with AWS Transform custom

**Por quê aqui e não antes:** é um workshop mais operacional/DevOps (manutenção de runtime) do que arquitetural. Não é pré-requisito de nada, então fica bem posicionado como um "quick win" entre os blocos mais densos de conteúdo, sem tirar o embalo dos temas centrais. 
**Conexão com portfólio:** menos vistoso como "projeto", mas ótimo tópico para um post técnico curto (ex: "como automatizar upgrades de runtime Lambda") — mostra maturidade operacional.

---

## Fase 4 — Fundamentos de IA/ML e Agentes

_Objetivo: construir a base de "agentic AI" antes de aplicá-la em algo tão sensível quanto detecção de fraude._

### 5. Building GenAI applications with AI Agents that reason, decide and act

**Por quê antes da fraude:** os dois workshops de fraude (Fase 5) já pressupõem entendimento de agentes de IA (reasoning, tool use, decisão autônoma). Aprender isso isoladamente primeiro evita que você tente absorver "conceito de agente" + "domínio de fraude" ao mesmo tempo. 
**Conexão com portfólio:** é o seu workshop mais alinhado com a demanda de mercado por IA aplicada — vale destacar bem no portfólio, mesmo sem ligação direta com fraude ainda.

---

## Fase 5 — Projeto de Detecção de Fraudes e Anomalias

_Objetivo: aplicar tudo (streaming/eventos da Fase 1, agentes da Fase 4) no seu projeto futuro mais ambicioso._

### 6. Real-Time Anomaly Detection with Data Streaming and Agentic AI

**Por quê antes do AML:** combina streaming de dados (Fase 1) com IA agêntica (Fase 4) num caso de detecção de anomalias mais genérico. É o "meio de campo" antes do caso mais específico de AML.

### 7. Building an AI-Powered AML Investigation Workbench

**Por quê por último:** é o mais específico e vertical (compliance/AML), e devido a essa especificidade só rende bem se você já tiver os fundamentos de detecção de anomalias e agentes consolidados. É o workshop mais próximo do seu projeto final de fraude — o "topo" do roadmap. 
**Conexão com portfólio:** case mais forte para "IA aplicada a um problema de negócio real" — reserve destaque especial aqui.

---

## Resumo visual da ordem sugerida

| Ordem | Status ✅🟨 | Workshop                                             | Grupo original | Papel no roadmap         |
| ----- | ---------- | ---------------------------------------------------- | -------------- | ------------------------ |
| 1     | 🟨         | Building event-driven architectures on AWS           | Kafka/Java     | Fundação (eventos)       |
| 2     | 🟨         | The AWS Step Functions Workshop                      | Eng. de Dados  | Fundação (orquestração)  |
| 3     | 🩶         | Intelligent Document Processing workflows            | Eng. de Dados  | Aplicação de dados       |
| 4     | 🩶         | Lambda Runtime Upgrades com AWS Transform            | Kafka/Java     | Operacional / quick win  |
| 5     | 🩶         | GenAI apps com AI Agents                             | IA/ML          | Fundação (agentes)       |
| 6     | 🩶         | Real-Time Anomaly Detection (Streaming + Agentic AI) | Fraude         | Aplicação intermediária  |
| 7     | 🩶         | AI-Powered AML Investigation Workbench               | Fraude         | Aplicação final/vertical |

## Dica para o portfólio

Como os workshops seguem essa progressão de fundação → aplicação, considere estruturar as seções do portfólio da mesma forma, em vez de por "workshop isolado": (1) Arquitetura orientada a eventos e orquestração, (2) Engenharia de Dados, (3) IA Agêntica, (4) Projeto aplicado — Detecção de Fraudes. 

Isso conta uma história de evolução de conhecimento, não só uma lista de certificados/labs concluídos.