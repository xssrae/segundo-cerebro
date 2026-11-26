---
type: problem
status: resolved
created: 2026-09-10
updated: 2026-09-13
tags:
  - noctus
  - localstack
  - kafka
---

# Bucket LocalStack ausente e commit seguro do offset

## Contexto e sintomas

O primeiro E2E falhou com `NoSuchBucket` porque o LocalStack já estava em execução e seu script de inicialização não foi reaplicado.

## Causa raiz

O ciclo de vida do container persistente diferia do pressuposto de ambiente recém-criado. Confirmar o offset apesar dessa falha perderia a mensagem antes da persistência.

## Solução

- Verificar ou criar explicitamente o bucket Curated antes do teste.
- Manter commit manual no grupo `noctus-curation-v1` somente depois que `lambda_handler` termina com sucesso.
- Em erro, não confirmar o offset para permitir retry.

## Validação histórica

Após a criação do bucket, o retry persistiu os objetos esperados sem perder a mensagem. O E2E produziu scores 0, 60 e 100 nas três partições de decisão.

## Relações

- [[Kafka - Confirmar offset após efeito persistente]]
- [[2026-09-10-integracao-kafka-lambda-s3]]
