---
type: adr
status: accepted
created: 2026-09-19
updated: 2026-09-19
tags:
  - rayo
  - git-flow
  - netlify
---

# ADR-004 — Git Flow e entrega preparada para Netlify

## Contexto

O projeto precisava separar desenvolvimento, integração e produção, executar a mesma bateria de qualidade antes de cada promoção e escolher um adaptador de hospedagem compatível com TanStack Start.

## Decisão

Adotar o fluxo `feat/* -> dev -> main`. Pull requests para `dev` só aceitam branches `feat/<kebab-case>` e promoções para `main` devem partir de `dev`. Preparar o build SSR para Netlify por meio do adaptador condicional ativado por `NETLIFY=true`, mantendo PostgreSQL gerenciado — atualmente Neon como destino pretendido — separado da aplicação.

Esta decisão substitui apenas o destino Vercel descrito em [[ADR-003-execucao-local-compose-e-destino-vercel-neon]]. A decisão de usar Compose no desenvolvimento local e PostgreSQL/Neon permanece válida.

## Consequências

- Benefícios: promoções rastreáveis, checks reproduzíveis e build compatível com Netlify sem alterar o runtime Docker local.
- Custos e limitações: regras de proteção, conexão do site, variáveis, banco e segredos ainda precisam ser configurados nas contas externas; os arquivos do repositório não comprovam que isso ocorreu.
- A produção executa migrações antes do build, portanto exige backup e estratégia de recuperação.
- Deploy previews autenticados não devem compartilhar banco ou segredos de produção.

## Alternativas consideradas

- Vercel como destino da aplicação, conforme decisão anterior.
- Push direto para branches estáveis sem promoção por pull request.

## Referências

- [[2026-09-19-editores-autosave-ci-netlify]]
- [[rayo-cozy-space/Architecture]]
- `C:\Projetos\rayo-cozy-space\GIT-FLOW.md`
- `C:\Projetos\rayo-cozy-space\.github\workflows\ci.yml`
- `C:\Projetos\rayo-cozy-space\netlify.toml`
