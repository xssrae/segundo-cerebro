---
type: session
status: completed
created: 2026-09-10
updated: 2026-09-13
tags:
  - noctus
  - java
---

# Serviço de fraude Java com Maven

## Objetivo

Criar e estabilizar um serviço Spring Boot assíncrono para calcular risco de fraude.

## O que mudou

- Estrutura Maven em Java 21 com API, domínio, regras de risco, Kafka, testes, Docker e README.
- Publicação do resultado `FraudAssessment` em `fraud-detection-topic`.
- Correção da seleção do construtor de injeção Spring.

## Validação histórica

A suíte Maven e o teste de criação do contexto passaram ao final da rodada.

## Relações

- [[selecao-do-construtor-spring]]
- [[2026-09-10-integracao-kafka-lambda-s3]]
