---
type: adr
status: accepted
created: 2026-09-13
updated: 2026-09-13
tags:
  - noctus
  - contrato
---

# ADR-002 — Contrato preservado, local-first e AWS-ready

## Contexto

Era necessário integrar Java, Kafka, Python e AWS sem esconder falhas atrás de dependências externas nem enriquecer o contrato durante a curadoria.

## Decisão

Preservar `FraudAssessment` entre produtor e Curated, validar primeiro com Docker/Kafka/LocalStack e manter Terraform pronto para AWS. A infraestrutura declarada não será chamada de operacional até ser implantada e observada em uma conta real.

## Consequências

- O mesmo handler atende worker local e envelope AWS.
- Payloads de teste cobrem APPROVED, REVIEW_REQUIRED e REJECTED.
- A evolução do contrato exige coordenação entre os dois repositórios.
- O teste local reduz o ciclo de feedback, mas não substitui a validação do ambiente AWS.

## Referências

- [[2026-09-10-integracao-kafka-lambda-s3]]
- [[noctus/Tasks]]
