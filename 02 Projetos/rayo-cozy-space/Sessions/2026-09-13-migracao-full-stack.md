---
type: session
status: completed
created: 2026-09-13
updated: 2026-09-13
tags:
  - rayo
  - full-stack
---

# Migração do Rayo para full-stack

## Objetivo

Transformar o workspace local em um produto multiusuário com persistência e autenticação reais.

## O que mudou

- Introdução de TanStack Start/Nitro, PostgreSQL, Drizzle e Better Auth.
- Modelagem de workspace, projetos, tarefas, skills, tags, foco, pausas, preferências e importações.
- Criação de server functions autenticadas, relatórios e importação assistida do formato legado.

## Decisões

- [[ADR-001-full-stack-tanstack-postgresql]]
- [[ADR-002-autenticacao-better-auth]]

## Validação histórica

Foram executados testes unitários, typecheck e build durante a implementação. As validações finais da experiência estão registradas em [[2026-09-13-ux-ptbr-tema-kanban]].
