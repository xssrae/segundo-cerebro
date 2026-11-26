---
type: adr
status: accepted
created: 2026-09-13
updated: 2026-09-13
tags:
  - rayo
  - arquitetura
---

# ADR-001 — Aplicação full-stack com TanStack Start e PostgreSQL

## Contexto

O workspace local não atendia ao objetivo multiusuário nem oferecia persistência compartilhada, autenticação ou retomada confiável das sessões de foco.

## Decisão

Usar TanStack Start/Nitro para interface e funções de servidor, Drizzle para o modelo relacional e PostgreSQL como fonte de verdade. O armazenamento local anterior permanece somente como entrada de uma importação assistida.

## Consequências

- Dados privados passam a ser isolados pelo workspace autenticado.
- Mudanças no modelo exigem migrações versionadas.
- O produto ganha backend real, mas passa a depender de banco e configuração de servidor.
- A importação do formato `rayo-plan-workspace-v2` precisa continuar idempotente durante a transição.

## Referências

- [[rayo-cozy-space/Architecture]]
- [[2026-09-13-migracao-full-stack]]
