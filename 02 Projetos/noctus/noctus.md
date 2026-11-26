---
type: project
status: active
created: 2026-09-13
updated: 2026-09-13
tags:
  - java
  - kafka
  - aws
  - fraude
---
# noctus

## Visão geral

Noctus é um sistema assíncrono de avaliação e curadoria de fraudes. Ele combina um serviço Java/Spring que calcula risco com uma Lambda Python que valida o contrato e grava o resultado na camada S3 Curated.

## Repositórios

- Serviço: `C:\Projetos\noctus-service`
- Curadoria: `C:\Projetos\noctus-lambda`
- Branch observada em ambos: `main`
- Estado arquitetural confirmado no código em: 2026-09-13

## Stack

- Java 21, Maven e Spring Boot
- Apache Kafka
- Python e AWS Lambda
- Amazon S3, MSK ou Kafka self-managed e SQS de falhas
- Terraform para infraestrutura AWS
- Docker Compose e LocalStack para validação local

## Documentação

- [[noctus/Architecture|Arquitetura atual]]
- [[noctus/Learnings|Aprendizados]]
- [[noctus/Tasks|Tarefas]]
- [[ADR-001-lambda-proprietaria-da-curated]]
- [[ADR-002-contrato-preservado-local-first-aws-ready]]

## Antecedentes históricos

- [[Serviço Assíncrono em Java + Pipeline S3 com ECS]]
- [[Arquitetura Serverless Orientada a Eventos com Custo Zero]]

Essas notas representam planos e explorações anteriores. A fonte da verdade da arquitetura atual é [[noctus/Architecture]].
