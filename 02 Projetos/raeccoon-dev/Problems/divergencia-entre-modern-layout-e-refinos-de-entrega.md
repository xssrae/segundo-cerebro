---
type: problem
status: open
created: 2026-09-28
updated: 2026-10-08
tags:
  - raeccoon-dev
  - git
  - netlify
  - qualidade
---

# Divergência entre o modern layout e os refinos de entrega

## Contexto e sintomas

A branch `feat/modern-layout` chegou ao commit `1e24268` a partir de `dev`/`5c2e579`, enquanto os refinos registrados em `8f64bba` e `ac803a5` permaneceram em `feature/cards-home`.

Em 2026-09-28, o PR #18 incorporou `feat/modern-layout` à referência local de `origin/dev` pelo merge `8cf16c5`. Isso promoveu o layout moderno para `dev`, mas não integrou os commits posteriores da linha `feature/cards-home`.

O layout moderno contém a nova Home, `SkillsStack`, catálogos enriquecidos e cards de projeto, mas não contém algumas melhorias já documentadas na outra linha:

- fonte JetBrains Mono empacotada por Fontsource;
- Error Boundary para falhas durante a renderização de Markdown;
- `public/_redirects` para rotas profundas da SPA;
- workflow fixado em Node 22 com `npm ci`, typecheck e artefato explícito de `dist`.

## Causa raiz confirmada

As branches divergiram depois do commit `5c2e579` e receberam conjuntos diferentes de mudanças. O merge `8cf16c5` tem como pais `5c2e579` e `1e24268`; portanto, não inclui `8f64bba` nem `ac803a5`. Não há evidência, nas referências locais inspecionadas em 2026-10-08, de merge ou cherry-pick desses reforços para `dev`.

## Mitigação proposta

- Comparar `origin/dev` e `feature/cards-home` antes de liberar `dev` em `main`.
- Reaplicar os reforços de entrega e robustez sem descartar a nova composição visual.
- Resolver conflitos preservando o modelo de projetos e os estados de interação atuais.

## Validação esperada

- Lint, TypeScript e build com Node 22.
- Ausência de chamadas para Google Fonts no bundle entregue.
- Error Boundary cobrindo falhas reais de renderização Markdown.
- Acesso direto e recarga nas rotas profundas do ambiente publicado.
- Revisão visual responsiva em temas claro e escuro.

## Relações

- [[2026-09-18-refino-visual-markdown-e-entrega]]
- [[2026-09-27-modern-layout-e-cards-de-habilidades]]
- [[rotas-spa-sem-fallback-netlify]]
- [[raeccoon-dev/Tasks]]
