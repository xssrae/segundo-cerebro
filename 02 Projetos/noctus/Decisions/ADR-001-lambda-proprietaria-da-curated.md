---
type: adr
status: accepted
created: 2026-09-13
updated: 2026-09-13
tags:
  - noctus
  - s3
---

# ADR-001 — Lambda como proprietária da camada Curated

## Contexto

O serviço Java já possuía capacidade de persistir no S3, mas manter dois escritores ativos para o mesmo resultado criaria duplicidade e responsabilidades concorrentes.

## Decisão

O `noctus-lambda` é o único proprietário padrão da Curated. O `noctus-service` publica `FraudAssessment` em Kafka e mantém sua persistência antiga apenas para compatibilidade, desabilitada por padrão.

## Consequências

- O fluxo padrão tem um único ponto de validação e persistência.
- `S3_PERSISTENCE_ENABLED` deve permanecer `false` salvo em um modo de compatibilidade deliberado.
- Falha da curadoria impede confirmação do offset no worker local.
- A Lambda precisa ser idempotente porque Kafka e AWS podem reenviar eventos.

## Referências

- [[noctus/Architecture]]
- [[Kafka - Confirmar offset após efeito persistente]]
