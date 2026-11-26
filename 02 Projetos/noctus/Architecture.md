---
type: architecture
status: current
created: 2026-09-13
updated: 2026-09-13
tags:
  - noctus
  - event-driven
  - kafka
---
# Arquitetura do Noctus

## Visão geral

O sistema separa avaliação e curadoria. O `noctus-service` recebe ou consome pedidos, aplica regras determinísticas de risco e publica `FraudAssessment`. O `noctus-lambda` valida esse contrato e é o proprietário padrão da escrita na camada Curated.

## Componentes

- **API e produtor:** `POST /api/v1/fraud-assessments` publica o evento de pedido em `orders-topic`.
- **Avaliação:** serviço Spring Boot consome pedidos, calcula score e decisão e publica em `fraud-detection-topic`.
- **Compatibilidade:** o listener Java de persistência S3 existe, mas fica desabilitado por padrão com `S3_PERSISTENCE_ENABLED=false`.
- **Curadoria local:** worker Python do grupo `noctus-curation-v1` consome Kafka e chama o mesmo `lambda_handler` usado pelo runtime AWS.
- **Curadoria AWS:** Lambda recebe envelopes Base64 de MSK ou Kafka self-managed.
- **Persistência:** objetos ficam em `fraud-assessments/decision=<DECISION>/year=YYYY/month=MM/day=DD/<assessmentId>.json`.
- **Infraestrutura:** Docker Compose executa Kafka, LocalStack, serviço e worker; Terraform descreve S3, Lambda, mapeamento Kafka condicional e SQS de falhas.

## Fluxo de dados

```mermaid
flowchart LR
    Client[Cliente] --> API[API Noctus]
    API --> Orders[orders-topic]
    Orders --> Service[noctus-service Java]
    Service --> Assessment[fraud-detection-topic]
    Assessment --> Worker[worker local ou Lambda]
    Worker --> Validate[Validar FraudAssessment]
    Validate --> Curated[(S3 Curated)]
    Worker -. falha AWS .-> DLT[SQS de falhas]
```

## Contrato e consistência

- `FraudAssessment` preserva os identificadores, valor, moeda, score, decisão, razões, instante avaliado e versão do modelo.
- O handler rejeita Base64 ou JSON inválido, campos ausentes, UUIDs inválidos, score fora de 0–100, decisão desconhecida e timestamp sem timezone.
- A chave determinística por `assessmentId` torna a repetição da escrita idempotente.
- No worker local, o offset só é confirmado depois que o handler persiste com sucesso. Ver [[Kafka - Confirmar offset após efeito persistente]].
- A propriedade da Curated pertence à Lambda para impedir duplicidade entre os dois repositórios.

## Modos de execução

- **Atual e validado:** Docker, Kafka e LocalStack em ambiente local.
- **Preparado no código:** Terraform para MSK ou Kafka self-managed com configurações mutuamente exclusivas.
- **Ainda não confirmado como operacional:** implantação e observabilidade na AWS real.

## Fontes nos repositórios

- `noctus-service/docker-compose.yml`
- `noctus-service/src/main/`
- `noctus-lambda/src/lambda_function.py`
- `noctus-lambda/src/local_kafka_consumer.py`
- `noctus-lambda/terraform/`
