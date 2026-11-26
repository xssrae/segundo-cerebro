---
type: reference
status: historico
created: 2026-09-13
updated: 2026-09-13
tags:
  - aws
  - serverless
  - kafka
  - finops
---


Planejar a migração e evolução do pipeline ETL Python local para uma infraestrutura serverless na AWS orientada a eventos, integrada com um tópico Kafka externo (aplicação Java) e orquestrada via Terraform (IaC), garantindo custo zero (\$0.00/mês) através do AWS Free Tier.

## User Review Required

> [!IMPORTANT]
> **Decisão Computacional: AWS Glue vs. AWS Lambda (FinOps)**
> - O **AWS Glue (Spark Jobs)** cobra por DPU-hora (mínimo de 2 DPUs, cobrado por segundo com mínimo de 1 minuto) e **não possui nível gratuito de longo prazo** (Always Free) para execução de jobs.
> - O **AWS Lambda** oferece **1 milhão de requisições gratuitas por mês** e até **400.000 GB-segundos de computação grátis por mês** no nível *Always Free* (eterno). Ele suporta execução de códigos Python de até 15 minutos com até 10GB de RAM.
> - **Recomendação FinOps:** Para manter o custo estritamente em **\$0.00/mês**, propomos utilizar **AWS Lambda com Python (usando Pandas, Polars ou DuckDB)** em vez do AWS Glue clássico. Se o uso do Spark for mandatório por volumetria ou conformidade, podemos estruturar o AWS Glue com DPUs mínimas e execuções rápidas, porém cientes de que haverá cobrança fora do Free Tier de 12 meses.

> [!WARNING]
> **Integração Kafka de Baixo Custo**
> - O Amazon MSK (Managed Streaming for Kafka) não possui nível gratuito e custa no mínimo \$15-\$30/mês.
> - **Proposta FinOps:** Configurar o trigger do AWS Lambda para se conectar a um **Self-Managed Apache Kafka** (que pode estar hospedado em um provedor externo com tier gratuito como Confluent Cloud ou Upstash Kafka, ou diretamente na infraestrutura da sua aplicação Java). O Lambda consome mensagens do tópico Kafka sem custo de infraestrutura de mensageria na AWS.

## Open Questions

> [!IMPORTANT]
> 1. **Spark é Mandatório?** O volume de dados exige processamento distribuído Spark (Glue) ou podemos otimizar o ETL em Python puro (Pandas/Polars/DuckDB) rodando dentro de um Lambda?
> 2. **Onde está o Kafka?** Onde o tópico Kafka da outra aplicação Java está hospedado atualmente? (Ex: Confluent Cloud, Upstash, servidor próprio on-premise, etc.)
> 3. **Volume de Mensagens:** Qual é o volume estimado de mensagens mensais vindas do Kafka? (Para garantir que fique abaixo do limite de 1M de invocações do Lambda).

## Proposed Changes

Abaixo está o design dos componentes de infraestrutura propostos a serem provisionados via Terraform.

---

### [Componente] Terraform IaC (Custo Zero Base)

Criaremos uma estrutura modularizada de infraestrutura usando Terraform para provisionar todos os recursos de forma automatizada e auditável.

#### main.tf
Arquivo principal do Terraform contendo as configurações globais do provider AWS.

#### s3.tf
Criação dos Buckets S3 com regras de ciclo de vida (LifeCycle Rules) para expirar ou mover para classes frias dados brutos após 30 dias, evitando ultrapassar o limite gratuito de 5 GB de armazenamento do S3.

#### lambda.tf
Definição da função Lambda em Python para o consumo das mensagens Kafka e execução do processo ETL. Inclui o mapeamento de triggers de eventos.

#### eventbridge.tf
Agendamento de gatilhos cronológicos (ex: para consolidações diárias/horárias) ou barramento de eventos para acionar etapas específicas da pipeline.

#### finops_budgets.tf
Provisionamento do **AWS Budgets** configurado com limite máximo de **\$0.01/mês** com envio de alerta por e-mail/SNS caso a projeção de gastos exceda o planejado, atuando como trava de custos FinOps.

---

### [Componente] ETL Engine (Python Serverless)

#### lambda_function.py
Código em Python adaptado para rodar em ambiente serverless. Substitui a dependência do PySpark local por bibliotecas eficientes e leves de processamento de dados (ex: Pandas ou Polars) para consumir mensagens do Kafka, enriquecê-las com dados demográficos salvos no S3 (equivalente ao join clientes + vendas) e gravar a saída particionada no S3.

---

## Diagrama da Arquitetura Proposta

```mermaid
graph TD
    subgraph "Sistemas Externos"
        JavaApp[App Java] -->|Produz Mensagens| Kafka[Apache Kafka Externo]
    end

    subgraph "AWS Cloud (FinOps Zero-Cost)"
        Kafka -->|Kafka Event Source Trigger| LambdaETL[AWS Lambda Python ETL]
        S3Bucket[Amazon S3 Buckets] <-->|Ler Clientes / Salvar Outputs| LambdaETL
        EventBridge[Amazon EventBridge] -->|Disparador Agendado| LambdaETL
        
        CloudWatch[AWS CloudWatch Logs] -->|Alertas de Erro| LambdaETL
        Budgets[AWS Budgets \$0.01 Limit] -->|Alerta de Custo| SNS[Amazon SNS / Email]
    end

    style LambdaETL fill:#f9f,stroke:#333,stroke-width:2px
    style S3Bucket fill:#bbf,stroke:#333,stroke-width:2px
    style Budgets fill:#ff9,stroke:#333,stroke-width:2px
```

---

## Verification Plan

### Automated Tests
- Executar `terraform validate` para validar a sintaxe dos arquivos do Terraform.
- Executar `terraform plan` para gerar o plano de execução e auditar que nenhum recurso pago (não-Free Tier) está sendo criado incorretamente.
- Testes unitários locais em Python usando `pytest` para a lógica de transformação do Lambda simulando payloads do Kafka.

### Manual Verification
- Deploy em ambiente de sandbox AWS e simular ingestão de mensagens através de um script produtor de mock Kafka.
- Verificar o particionamento automático dos arquivos gerados no Amazon S3.
- Monitorar a execução no AWS CloudWatch para analisar o consumo de memória e tempo de execução do Lambda (visando otimização do custo computacional).
