---
type: session
status: completed
created: 2026-09-10
updated: 2026-09-13
tags:
  - noctus
  - integracao
---

# Integração Kafka, Lambda e S3 Curated

## Objetivo

Integrar os dois repositórios com execução local completa e infraestrutura AWS declarada.

## O que mudou

- O serviço passou a publicar `FraudAssessment` em `fraud-detection-topic`.
- O worker Python passou a consumir com commit manual e reutilizar `lambda_handler`.
- A Lambda passou a validar o envelope e persistir por decisão e data na Curated.
- Compose integrou Kafka, LocalStack, serviço e worker.
- Terraform ganhou modos condicionais MSK/self-managed e SQS de falhas.

## Problemas e decisões

- [[ADR-001-lambda-proprietaria-da-curated]]
- [[ADR-002-contrato-preservado-local-first-aws-ready]]
- [[bucket-localstack-e-commit-de-offset]]

## Validação histórica

Foram registrados 7 testes Maven, 8 testes Python executados em Docker, `terraform validate`, planos válidos nos três modos e E2E com objetos APPROVED, REVIEW_REQUIRED e REJECTED.
