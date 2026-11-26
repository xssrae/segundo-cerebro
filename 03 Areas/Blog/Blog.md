---
type: area
status: active
created: 2026-10-08
updated: 2026-10-08
tags:
  - blog
  - conteudo
---

# Blog

## Responsabilidade

Produção e manutenção do conteúdo escrito publicado no portfólio. Inclui o
pipeline técnico que transforma Markdown local em páginas e as decisões
editoriais sobre o que é publicado.

## Estado atual

- O blog é entregue pelo projeto [[raeccoon-dev]]: Markdown local processado em
  build time, com frontmatter, capas opcionais e filtro de busca por tags.
- Confirmado no código em 2026-10-08 conforme [[raeccoon-dev]]; a renderização
  Markdown depende de Error Boundary, pendente de reconciliação entre branches.

## Padrão de manutenção

- Frontmatter e imagens são resolvidos em build; validar um post novo com build
  local antes de publicar.
- Mudanças no pipeline de Markdown pertencem ao projeto; decisões editoriais e
  backlog de pauta pertencem a esta área.

## Projetos relacionados

- [[raeccoon-dev]]

## Conhecimento relacionado

- [[Documentação das Alterações — Sistema de Blog & Markdown]]
- [[Walkthrough - Capas de Posts e Filtro Busca por Tags no Blog]]
- [[Blog com Markdown MDX — Implementando leitura de arquivos reais com Antigravity]]
- [[Plano de Implementação - Capas de Posts e Filtro Busca por Tags no Blog]]
