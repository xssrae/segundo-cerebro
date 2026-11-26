---
type: adr
status: accepted
created: 2026-09-09
updated: 2026-09-13
tags:
  - raeccoon-dev
  - routing
---

# ADR-001 — Rotas de projeto por índice numérico

## Contexto

Os catálogos expõem `Project.index`, e a URL esperada `/projects/0` precisava abrir o detalhe correspondente. Uma estratégia anterior baseada em slug não refletia o contrato aprovado para o catálogo atual.

## Decisão

Registrar `/projects/:id`, gerar links com `project.index ?? projectIndex` e resolver o detalhe primeiro por `Project.index`, mantendo fallback posicional para compatibilidade.

## Consequências

- URLs numéricas existentes permanecem válidas.
- Catálogos PT/EN precisam manter índices coerentes.
- Se os índices deixarem de ser estáveis, uma nova decisão e migração de URLs serão necessárias.
- O detalhe exibe apenas campos definidos por `Project`; `githubUrl` aparece somente quando preenchido.

## Referências

- [[2026-09-09-rotas-layout-projetos]]
- [[raeccoon-dev/Architecture]]
