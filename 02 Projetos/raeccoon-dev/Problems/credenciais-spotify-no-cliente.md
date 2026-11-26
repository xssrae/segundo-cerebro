---
type: problem
status: open
created: 2026-09-13
updated: 2026-09-13
tags:
  - raeccoon-dev
  - security
  - spotify
---

# Credenciais Spotify no cliente

## Contexto e sintomas

`NowPlaying.tsx` lê client ID, client secret e refresh token por `import.meta.env.VITE_SPOTIFY_*` e faz a troca de token diretamente no navegador.

## Causa raiz confirmada

No Vite, valores `VITE_*` são substituídos no bundle cliente. Se essas variáveis forem configuradas, qualquer visitante poderá inspecionar os valores entregues ao navegador.

## Impacto

- Client secret e refresh token não permanecem secretos.
- Uma publicação que contenha valores reais exige rotação das credenciais afetadas.
- A chamada de token também fica sujeita a limitações de CORS e abuso pelo cliente.

## Mitigação proposta

- Realizar a troca de token e a consulta ao Spotify em backend ou função serverless.
- Expor ao navegador somente os campos públicos da música atual.
- Aplicar cache, timeout, tratamento de rate limit e resposta segura sem credenciais.
- Rotacionar credenciais se houver evidência de build publicado com valores reais.

## Validação esperada

- Procurar os valores sensíveis no bundle de produção e confirmar ausência.
- Validar o widget com o endpoint seguro e com credenciais ausentes.

## Relações

- [[Vite - Variáveis VITE são públicas no navegador]]
- [[raeccoon-dev/Tasks]]
