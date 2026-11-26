---
type: knowledge
status: evergreen
created: 2026-11-26
updated: 2026-11-26
tags:
  - testes
  - playwright
  - e2e
---

# Playwright - Isolamento do servidor nos testes E2E

## Conceito

O `webServer` do Playwright com `reuseExistingServer: true` reaproveita
**qualquer** processo já escutando na URL configurada. Se a porta do E2E é a
mesma do `npm run dev`, os testes rodam contra o servidor de desenvolvimento,
inclusive com dados reais.

## Aplicação

- Dar ao E2E **portas próprias** e um script próprio (`npm run dev:e2e`)
  apontando para dados de teste.
- Fixar data, locale e fuso (`PDI_HOJE`, `locale`, `timezoneId`) para que
  telas e screenshots sejam determinísticos.
- Com `fullyParallel`, o servidor é **compartilhado**: testes E2E só leem.
  Escritas ficam em testes de integração (ex.: Vitest) com um banco
  `:memory:` novo por teste.
- Um projeto por largura (375, 768, 1440 px) e o nome do projeto no caminho
  do screenshot.
- `@axe-core/playwright` em cada tela e diálogo.
- Rolagem horizontal: comparar `scrollWidth` com `clientWidth` acha o
  elemento que estoura em 375 px.
- Screenshots do Playwright nas três larguras são validação mais confiável que
  um painel de navegador com tamanho limitado.

## Limites e cuidados

- Baselines de screenshot dependem do sistema operacional e das fontes.
- `reuseExistingServer` continua útil localmente; o risco está só em
  compartilhar a porta.

## Projetos relacionados

- [[meu-pdi]] — `playwright.config.ts`, [[2026-10-12-sqlite-e-mcp]]
- [[rayo-cozy-space]] — também usa Playwright no CI
