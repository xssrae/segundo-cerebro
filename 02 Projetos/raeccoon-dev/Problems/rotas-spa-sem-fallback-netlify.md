---
type: problem
status: open
created: 2026-09-13
updated: 2026-10-08
tags:
  - raeccoon-dev
  - netlify
  - routing
---

# Rotas SPA sem fallback no Netlify

## Contexto e sintomas

O projeto usa `BrowserRouter` e possui rotas profundas. No estado observado em 2026-09-13, o checkout não continha a regra de fallback do provedor.

## Causa raiz

Em hospedagem estática, uma requisição direta como `/projects/0` procura um arquivo físico nesse caminho. Sem rewrite para `index.html`, o roteador React não chega a ser iniciado.

## Impacto

Links internos podem funcionar enquanto acesso direto, recarga ou compartilhamento de rotas profundas retorna 404.

## Solução aplicada

O commit `8f64bba` adicionou `public/_redirects` com a regra `/* /index.html 200`, permitindo que o Netlify entregue a entrada da SPA para rotas desconhecidas.

## Validação

A presença e o conteúdo da regra foram confirmados no checkout em 2026-09-19. A validação operacional por acesso direto e recarga no ambiente publicado continua pendente em [[raeccoon-dev/Tasks]].

## Regressão observada por branch

Em 2026-09-28, a branch `feat/modern-layout` no commit `1e24268` não continha `public/_redirects`. O merge `8cf16c5` incorporou essa branch a `origin/dev` sem trazer a correção que permanece na linha `feature/cards-home`. Na inspeção de 2026-10-08, o problema continua aberto para `dev` e deve ser resolvido antes da liberação em `main`.

## Relações

- [[SPA com BrowserRouter em hospedagem estática]]
- [[raeccoon-dev/Tasks]]
