---
type: project
status: active
created: 2026-10-10
updated: 2026-10-12
tags:
  - carreira
  - react
  - vite
---

# meu-pdi

## Visão geral

Painel local para gerenciar o Plano de Desenvolvimento Individual a partir do
framework de [[Carreira em Engenharia de Software]]. Reúne trilhas temáticas
com quadro de ações próprio, o mapa de competências (autoavaliação comparada à
meta), metas e feedbacks das 1:1s, agenda e projetos como evidência, rumo ao
próximo nível (Júnior → Pleno). Os dados vivem num banco SQLite local, editado
pelo painel; agentes de IA acessam pelo MCP `meu-pdi`
([[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]).

## Repositório

- Caminho: `C:\Projetos\meu-pdi`
- Estado observado em: 2026-10-12. Branch `main` com um commit (`a0321bc`, Fases 0 a 3), sem remoto; a Fase 4 (SQLite, escrita pelo painel e MCP) está no working tree, sem commit.
- Dados reais: `C:\Projetos\meu-pdi\data\pdi.db` (ciclos 2026.1 e 2026.2, trilhas T1–T5), fora do Git, com backups diários em `data/backups/`. As notas antigas do PDI foram arquivadas em `06 Arquivo/PDI em Markdown/` em 2026-11-26. Dados do protótipo só em `tests/fixtures/pdi.json` no repositório.
- Design: Artifact "Meu PDI — Dashboard" (claude.ai). v1 aprovado em 2026-10-10; v2 (7 telas) e design system v0.2 (artboard Fundamentos) aprovados em 2026-10-11.

## Stack

- React 19, TypeScript 6 e Vite 8
- Tailwind CSS 4.3 com tokens em variáveis CSS, Radix, lucide-react e Geist via Fontsource
- Gráficos em SVG próprio, sem biblioteca
- React Router 7 e TanStack Query 5
- Hono em Node 24 local, com Zod 4 e `hono/client`
- SQLite via `node:sqlite` (sem dependência nativa)
- `@modelcontextprotocol/sdk` para o servidor MCP dos agentes
- Vitest 5, Playwright 1.64 e `@axe-core/playwright`

## Documentação

- [[meu-pdi/Architecture|Arquitetura]]
- [[ADR-001-spa-local-com-api-node]]
- [[ADR-002-dados-do-pdi-em-markdown-no-vault]] (substituída)
- [[ADR-003-framework-de-competencias-versionado-no-codigo]]
- [[ADR-004-imagens-de-projetos-como-anexos-no-vault]]
- [[ADR-005-design-system-em-tokens-css-e-componentes-proprios]]
- [[ADR-006-dados-do-pdi-em-sqlite-local]] (rejeitada, retomada pela ADR-007)
- [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]
- [[meu-pdi/Tasks|Tarefas]]
- [[meu-pdi/Learnings|Aprendizados]]
- [[2026-10-11-mvp-fases-0-1-2]]
- [[2026-10-11-mvp-fase-3-telas]]
- [[2026-10-12-sqlite-e-mcp]]

## Referências relacionadas

- [[Carreira]]
- [[Quem sou eu]]
