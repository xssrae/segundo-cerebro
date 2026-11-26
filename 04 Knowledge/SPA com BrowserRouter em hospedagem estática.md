---
type: knowledge
status: evergreen
created: 2026-09-13
updated: 2026-09-13
tags:
  - spa
  - routing
  - hosting
---

# SPA com BrowserRouter em hospedagem estática

## Conceito

`BrowserRouter` usa URLs reais do histórico do navegador. Em hospedagem estática, o servidor precisa devolver `index.html` para rotas da aplicação que não correspondem a arquivos físicos.

## Aplicação

- Configurar um rewrite de fallback para `index.html` com status 200.
- Garantir que arquivos e assets existentes continuem sendo servidos normalmente.
- Validar acesso direto, recarga e compartilhamento em pelo menos uma rota profunda de cada família.

## Limites e cuidados

- Redirecionar com status 301/302 não é equivalente ao rewrite interno esperado pela SPA.
- APIs e arquivos reais não devem ser capturados indevidamente pelo fallback.
- O formato da regra varia entre Netlify, Vercel, Cloudflare Pages e outros provedores.

## Projetos relacionados

- [[raeccoon-dev]]
- [[rotas-spa-sem-fallback-netlify]]
