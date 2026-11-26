---
type: problem
status: resolved
created: 2026-09-10
updated: 2026-09-13
tags:
  - noctus
  - spring
---

# Seleção do construtor de injeção no Spring

## Contexto e sintomas

A criação do contexto falhava com `No default constructor found` quando a classe de aplicação possuía mais de um construtor.

## Causa raiz

Com múltiplos construtores, o Spring não conseguia inferir de forma inequívoca qual deveria receber `NoctusProperties`.

## Solução

Marcar explicitamente o construtor de aplicação com `@Autowired` ou manter apenas um construtor de injeção.

## Validação histórica

Foi mantido um teste com `AnnotationConfigApplicationContext` para detectar regressões na criação do contexto.

## Relações

- [[2026-09-10-servico-fraude-maven]]
- [[noctus/Learnings]]
