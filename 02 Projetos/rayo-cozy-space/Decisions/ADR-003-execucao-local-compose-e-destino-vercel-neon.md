---
type: adr
status: accepted
created: 2026-09-13
updated: 2026-09-13
tags:
  - rayo
  - infraestrutura
---

# ADR-003 — Compose local e destino Vercel + Neon

## Contexto

O desenvolvimento precisa ser reproduzível sem exigir uma conta Neon, enquanto o produto mantém um caminho de hospedagem gerenciada.

## Decisão

Usar Docker Compose para PostgreSQL, migração one-shot e aplicação local. Manter Vercel + Neon como destino de produção planejado, com migrações aplicadas antes da promoção da aplicação.

## Consequências

- O fluxo local completo pode ser iniciado sem banco externo.
- O volume nomeado preserva os dados entre reinícios do Compose.
- Segredos locais padrão são apenas de desenvolvimento e não podem ser promovidos.
- O deploy gerenciado continua pendente de implementação e validação operacional.

## Referências

- [[2026-09-13-infraestrutura-local-compose]]
- [[rayo-cozy-space/Tasks]]
