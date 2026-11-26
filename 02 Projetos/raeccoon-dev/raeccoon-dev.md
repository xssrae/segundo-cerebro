---
type: project
status: active
created: 2026-09-13
updated: 2026-10-08
tags:
  - portfolio
  - react
  - vite
---

# raeccoon-dev

## Visão geral

Portfólio bilíngue em React que apresenta experiências, projetos e artigos. O conteúdo de projetos é dirigido por catálogos PT/EN; o blog transforma Markdown local em páginas durante o build.

## Repositório

- Caminho: `C:\Projetos\raeccoon-dev`
- Checkout observado: `feat/modern-layout`, commit `1e24268`, com alterações locais não commitadas de 2026-10-07.
- Referência remota local mais recente para desenvolvimento: `origin/dev`, commit de merge `8cf16c5`, incorporando `feat/modern-layout` pelo PR #18.
- Estado arquitetural e diferenças locais confirmados no código em: 2026-10-08

## Stack

- React 19, TypeScript 6 e Vite 8
- React Router com `BrowserRouter`
- Tailwind CSS e Framer Motion
- Markdown com React Markdown, GFM e destaque de sintaxe
- JetBrains Mono carregada pelo Google Fonts na branch observada
- Netlify como hospedagem indicada pelo projeto
- GitHub Actions para build e lint em Node 18/20/22, seguido de deploy Netlify preparado em `main`
- Integração opcional com Spotify

## Documentação

- [[raeccoon-dev/Architecture|Arquitetura atual]]
- [[raeccoon-dev/Learnings|Aprendizados]]
- [[raeccoon-dev/Tasks|Tarefas]]
- [[ADR-001-rotas-de-projeto-por-indice]]
- [[2026-09-18-refino-visual-markdown-e-entrega]]
- [[2026-09-27-modern-layout-e-cards-de-habilidades]]
- [[2026-10-08-merge-em-dev-e-ajustes-locais-da-home]]
- [[divergencia-entre-modern-layout-e-refinos-de-entrega]]

## Notas existentes relacionadas

- [[Documentação das Alterações — Sistema de Blog & Markdown]]
- [[Walkthrough - Capas de Posts e Filtro Busca por Tags no Blog]]
- [[Blog com Markdown MDX — Implementando leitura de arquivos reais com Antigravity]]
- [[Plano de Implementação - Capas de Posts e Filtro Busca por Tags no Blog]]
