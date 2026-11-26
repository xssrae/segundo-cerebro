---
type: project
status: active
created: 2026-09-13
updated: 2026-09-28
tags:
  - produtividade
  - react
  - postgresql
---
## Visão geral

Rayo Plan é um workspace de produtividade multiusuário individual para organizar projetos, tarefas, sessões de foco, habilidades, etiquetas e relatórios. A experiência visível é em PT-BR, com tema claro/escuro persistente, fluxo Kanban e editores dedicados para projetos e tarefas.

## Repositório

- Caminho: `C:\Projetos\rayo-cozy-space`
- Checkout observado em `dev`, commit `67f0549`; a alteração funcional mais recente está em `feat/projetos-tarefas-editor`, commit `d8b4318`.
- Estado arquitetural da branch de feature confirmado no código em: 2026-09-28

## Stack

- TanStack Start e Nitro sobre React e TypeScript
- PostgreSQL acessado por Drizzle ORM
- Better Auth para e-mail e senha
- Tiptap para conteúdo rico persistido como documento JSON validado
- Tailwind CSS e componentes Radix
- Docker Compose para banco, migração e aplicação local
- Vitest e Playwright para validação automatizada
- GitHub Actions e configuração de build para preparação da entrega no Netlify

## Documentação

- [[rayo-cozy-space/Architecture|Arquitetura atual]]
- [[rayo-cozy-space/Learnings|Aprendizados]]
- [[rayo-cozy-space/Tasks|Tarefas]]
- [[ADR-001-full-stack-tanstack-postgresql]]
- [[ADR-002-autenticacao-better-auth]]
- [[ADR-003-execucao-local-compose-e-destino-vercel-neon]]
- [[ADR-004-git-flow-e-entrega-netlify]]
- [[2026-09-19-debitos-ux-projetos-tarefas-habilidades]]

## Histórico relacionado

- [[Retomada das melhorias de experiência]] é um snapshot intermediário. Sua indicação de E2E incompleto foi superada pela sessão [[2026-09-13-ux-ptbr-tema-kanban]], que registra a validação final da rodada.
