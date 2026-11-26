---
type: reference
status: historico
created: 2026-09-13
updated: 2026-09-13
tags:
  - aws
  - java
  - ecs
---



Planejar a evolução do projeto `eda-study` com: (1) refatoração completa do `producer-service` e `costumer-service` de Kotlin para **Java**, (2) criação de um **novo serviço assíncrono** orientado a um propósito específico de negócio, (3) criação de um **novo tópico Kafka** que alimenta os buckets S3 existentes (`zero-cost-etl-dev-raw-data` → `zero-cost-etl-dev-curated-data`), integrando com o job ETL Python da conversa [AWS Zero Cost Architecture Design](conversation://f601d59d-9015-45a0-8843-277ee161d8d7), e (4) avaliação do uso do **Amazon ECS** dentro dos limites do Free Tier.

---

## User Review Required

> [!IMPORTANT]
> **Definição do Propósito de Negócio do Novo Serviço**
> O usuário mencionou querer criar um novo serviço assíncrono com um "propósito mais específico de negócio", mas não detalhou qual domínio/caso de uso.

# Propósito mais específico de negócio:
`fraud-detection-service` — análise de eventos de pedido para detecção de fraude


> [!WARNING]
> **ECS no Free Tier — Análise de Custo**
> - O **Amazon ECS em si (control plane) é Always Free** — não há custo pelo serviço de orquestração.
> - O custo vem da **infraestrutura subjacente**:
>   - **ECS + EC2 (t2.micro/t3.micro):** `t2.micro` é **Always Free** (750h/mês no primeiro ano). Custo zero possível no primeiro ano, porém com limitação de RAM (1 GB) — suficiente para um serviço Spring Boot leve.
>   - **ECS + Fargate:** **Não possui Free Tier permanente**. Cobrado por vCPU e memória por segundo. **Recomendação: evitar Fargate para manter custo $0.00.**
> - **Decisão recomendada:** ECS com launch type **EC2 (t2.micro)** para o novo serviço Java, ou manter no Docker local + Lambda para o processamento S3.

---

## Open Questions

> [!IMPORTANT]
> 1. **Qual é o domínio do novo serviço assíncrono?** (ver seção User Review Required acima)
> 2. **Qual é o modelo de dados que o novo tópico Kafka irá transportar?** Será um subtipo de `OrderEvent` ou um evento totalmente novo (ex: `PaymentEvent`, `StockEvent`)?
> 3. **O novo tópico Kafka vai substituir o `orders-topic` existente ou será um tópico adicional/paralelo?**
> 4. **Para o ECS:** a intenção é rodar o novo serviço em produção na AWS ou apenas em desenvolvimento local com Docker?

---

## Contexto do Projeto Atual

O projeto `eda-study` hoje possui:

| Componente | Linguagem | Porta | Responsabilidade |
|---|---|---|---|
| `producer-service` | Kotlin + Coroutines | `:8081` | REST `POST /orders` → publica no `orders-topic` |
| `costumer-service` | Kotlin | `:8082` | Consome `orders-topic` → (S3 desabilitado) |
| Kafka (Docker) | — | `:9092` | Broker com `orders-topic` |
| LocalStack (Docker) | — | `:4566` | Emulação S3 local |

O ETL Python da conversa anterior está no projeto `etl-pyspark` com buckets AWS reais:
- **Raw**: `zero-cost-etl-dev-raw-data`
- **Curated**: `zero-cost-etl-dev-curated-data`

---

## Proposed Changes

### Componente 1 — Java (`producer-service`)

| Arquivo Java (proposto)            | Observações                                                 |
| ---------------------------------- | ----------------------------------------------------------- |
| `ProducerServiceApplication.java`  | `@SpringBootApplication` + `main()`                         |
| `domain/OrderEvent.java`           | `data class` → `record OrderEvent(...)` (Java 16+)          |
| `domain/OrderItem.java`            | `data class` → `record OrderItem(...)`                      |
| `domain/OrderStatus.java`          | `sealed class` → `enum OrderStatus` ou `sealed interface`   |
| `config/KafkaConfig.java`          | `@Bean KafkaTemplate<String, OrderEvent>`                   |
| `config/KafkaTopicConfig.java`     | `TopicBuilder.name("orders-topic")`                         |
| `producer/OrderEventProducer.java` | `suspend fun` → `CompletableFuture` ou bloqueio com `get()` |
| `controller/OrderController.java`  | `@PostMapping` REST controller                              |

---

### Componente 2 — Java (`costumer-service`)

Mesma estratégia do `producer-service`.

| Observações                                           |
| ----------------------------------------------------- |
| Entry point                                           |
| `record` Java                                         |
| `enum` Java                                           |
| Configurações de beans                                |
| `@KafkaListener` em Java                              |
| **Ativar** o serviço e adaptar para Java + AWS SDK v2 |

#### Ativação do `S3StorageService`
O `S3StorageService` está desabilitado/inexistente (`//@Service`). Na versão Java, ele será **ativado e configurado** para gravar no bucket real `zero-cost-etl-dev-raw-data` usando a AWS SDK v2 com `S3AsyncClient`.

---

### Componente 3 — Serviço Assíncrono em Java

> [!NOTE]
> O nome e domínio do serviço serão definidos após confirmação do usuário.

Estrutura proposta (módulo novo no monorepo ou projeto separado):

```
<novo-service>/
├── build.gradle.kts (ou build.gradle)
├── src/main/java/com/xssrae/<service>/
│   ├── <Domain>Application.java
│   ├── config/
│   │   ├── KafkaConfig.java          # Producer config para o novo tópico
│   │   └── KafkaTopicConfig.java     # Criação do novo tópico
│   ├── domain/
│   │   └── <DomainEvent>.java    # Record Java com os campos do evento
│   ├── service/
│   │   └── <DomainService>.java  # Lógica de negócio
│   ├── producer/
│   │   └── <EventProducer>.java  # Publica no novo tópico Kafka
│   └── s3/
│       └── S3IngestService.java      # Grava eventos no S3 raw bucket
└── src/test/java/...
```

#### Novo Tópico Kafka
O novo serviço publicará em um novo tópico dedicado ( `fraud-detection-service`) que será consumido e persistido no S3.

#### Integração com o Bucket S3 Raw
Após consumir do Kafka, os eventos são serializados como JSON e gravados em `zero-cost-etl-dev-raw-data` com path particionado:
```
s3://zero-cost-etl-dev-raw-data/<dominio>/year=YYYY/month=MM/day=DD/<eventId>.json
```

A Lambda ETL Python da conversa anterior então processa esses arquivos e grava o resultado curado em `zero-cost-etl-dev-curated-data`.

---

### Componente 4 — Pipeline S3 Curated (Event-Driven)

Atualizar o Terraform do projeto `noctus-lambda` para adicionar:

#### [MODIFY] `eventbridge.tf`
Adicionar uma **S3 Event Notification** + **EventBridge rule** para disparar a Lambda ETL automaticamente quando novos arquivos chegarem no `zero-cost-etl-dev-raw-data`.

```
Novo arquivo S3 raw → S3 Event Notification → EventBridge → Lambda ETL → S3 curated
```

#### [MODIFY] `lambda.tf`
Atualizar o trigger da Lambda para escutar eventos `s3:ObjectCreated:*` no bucket raw com prefix do novo domínio.

---

### Componente 5 — Avaliação ECS

#### Cenário A: Desenvolvimento Local (Recomendado agora)
Manter o Docker Compose atual com todos os serviços. Sem custo, sem ECS.

#### Cenário B: ECS + EC2 t2.micro (Free Tier 12 meses)
Para deploy na AWS com custo $0.00 durante o primeiro ano:
- **ECS Cluster** com launch type **EC2**
- **1x t2.micro** (750h/mês grátis no primeiro ano)
- Task definition com 512 MB RAM / 0.5 vCPU para os serviços Java
- **Não usar Fargate** (sem Free Tier)

#### [NEW] `ecs.tf` (opcional, apenas se Cenário B for aprovado)
Provisionar via Terraform:
- `aws_ecs_cluster`
- `aws_ecs_task_definition` para cada serviço Java
- `aws_ecs_service`
- `aws_instance` t2.micro com ECS-optimized AMI

---

## Arquitetura Proposta (End-to-End)

```mermaid
flowchart TD
    subgraph "eda-study (Java — Refatorado)"
        Client([Cliente HTTP]) -->|POST /orders| PC[producer-service :8081\nJava + Spring Boot]
        PC -->|KafkaTemplate.send| OT[(orders-topic)]
        OT -->|@KafkaListener| CC[costumer-service :8082\nJava + Spring Boot]
        CC -->|PutObject| RAW[S3 Raw Bucket\nzero-cost-etl-dev-raw-data]
    end

    subgraph "Novo Serviço Assíncrono (Java)"
        NS[novo-service :8083\nJava + Spring Boot] -->|publica| NT[(novo-topic)]
        NT -->|@KafkaListener| NSC[novo-consumer]
        NSC -->|PutObject - particionado| RAW
    end

    subgraph "Pipeline ETL AWS (Python Lambda)"
        RAW -->|S3 Event Notification| EB[EventBridge]
        EB -->|trigger| LambdaETL[Lambda ETL Python\netl-pyspark]
        LambdaETL -->|dados tratados| CUR[S3 Curated\nzero-cost-etl-dev-curated-data]
    end

    subgraph "Infra Local (Docker)"
        ZK[Zookeeper :2181]
        KUI[Kafka UI :8080]
        LS[LocalStack S3 :4566]
    end

    style RAW fill:#bbf,stroke:#333,stroke-width:2px
    style CUR fill:#bfb,stroke:#333,stroke-width:2px
    style LambdaETL fill:#f9f,stroke:#333,stroke-width:2px
    style NS fill:#ffd,stroke:#333,stroke-width:2px
```

---

## 1. Visão Geral da Arquitetura $0.00/mês

| Serviço | Free Tier | Uso Estimado |
|---|---|---|
| AWS Lambda | 1M req/mês + 400k GB-s (Always Free) | ETL acionado por evento S3 |
| Amazon S3 | 5 GB / 20k GET / 2k PUT (12 meses) | Raw + Curated — dados leves de eventos |
| Amazon EventBridge | 1M eventos customizados/mês (Always Free) | Trigger S3 → Lambda |
| ECS (control plane) | Always Free | Orquestração sem custo |
| EC2 t2.micro | 750h/mês (12 meses) | Host ECS opcional |
| MSK / Kafka | ❌ sem Free Tier | Kafka local (Docker) ou Confluent Free |
| AWS Budgets | 2 budgets gratuitos (Always Free) | Kill switch $0.01 |

---

## Roadmap de Implementação

### Fase 1 — Java
- [ ] Criar `producer-service`  Java (Records, CompletableFuture, Spring Boot)
- [ ] Criar `costumer-service`  Java e **ativar** `S3StorageService`
- [ ] Validar que os testes unitários passam em Java
- [ ] Testar pipeline local: REST → Kafka → S3 (LocalStack)

### Fase 2 — Novo Serviço Assíncrono
- [ ] Definir domínio/evento do novo serviço (aguardando confirmação)
- [ ] Criar módulo Java com novo tópico Kafka
- [ ] Implementar publicação e consumo do novo tópico
- [ ] Integrar com `zero-cost-etl-dev-raw-data` real na AWS
- [ ] Criar novo tópico no `docker-compose.yml`

### Fase 3 — Pipeline Event-Driven S3
- [ ] Configurar S3 Event Notification no Terraform (`eventbridge.tf`)
- [ ] Atualizar trigger da Lambda ETL para novo prefix
- [ ] Testar fluxo end-to-end: Kafka → S3 raw → Lambda → S3 curated
- [ ] Verificar particionamento Hive nos buckets

### Fase 4 — ECS (Opcional)
- [ ] Decisão: ECS EC2 ou manter Docker local
- [ ] Criar `ecs.tf` com t2.micro se aprovado
- [ ] Deploy dos serviços Java no ECS

---

## Verification Plan

```
### Manual Verification
1. Subir `docker-compose up -d` e verificar Kafka UI em `localhost:8080`
2. Fazer `POST /orders` e confirmar mensagem no `orders-topic`
3. Verificar arquivo JSON gerado em LocalStack (`s3://localhost:4566/...`)
4. Verificar que a Lambda ETL é acionada automaticamente após upload no S3 raw real
5. Confirmar arquivo curado em `zero-cost-etl-dev-curated-data`
