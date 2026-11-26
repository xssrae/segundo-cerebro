---
type: summary
status: current
created: 2026-10-08
updated: 2026-10-08
tags:
  - vault
  - contexto-ia
---

# Estado do vault — 2026-10-08

Resumo gerado a partir da leitura completa do vault. Links apontam para as
notas de origem; este resumo não é fonte da verdade.

## Projetos ativos

Quatro projetos, detalhados em [[ActiveProjects]].

- [[raeccoon-dev]] — o mais quente. Portfólio React 19/Vite 8 bilíngue. Merge
  do PR #18 em `origin/dev`, trabalho local não commitado de 2026-10-07.
- [[rayo-cozy-space]] — TanStack Start, PostgreSQL/Drizzle, Better Auth,
  Tiptap. Código pronto; toda a entrega externa pendente.
- [[noctus]] — Java/Spring mais Lambda Python sobre Kafka e S3. `main` limpa,
  nada implantado em AWS real.
- [[futureminds-byte]] — arquiteto de soluções multiagente, em planejamento,
  sem implementação.

## Áreas

- [[Carreira]] — evolução de senioridade; framework em
  [[Carreira em Engenharia de Software]].
- [[Pessoal]] — identidade e objetivos em [[Quem sou eu]].
- [[Blog]] — conteúdo escrito entregue pelo [[raeccoon-dev]].

## Conhecimento reutilizável consolidado

Seis notas atômicas, os ativos mais transferíveis entre projetos:

- [[Vite - Variáveis VITE são públicas no navegador]]
- [[SPA com BrowserRouter em hospedagem estática]]
- [[Kafka - Confirmar offset após efeito persistente]]
- [[Autosave confiável em editores de entidades]]
- [[Autenticação local - Alinhamento entre origem e URL base]]

As demais notas de `04 Knowledge` são referência histórica, conforme
[[ADR-001-notas-historicas-de-knowledge-como-referencia]].

## Padrões transversais

Destilados em [[CodingPreferences]]. Três recorrem de forma independente em
projetos diferentes:

1. Configuração versionada não comprova sistema funcionando.
2. Catálogos bilíngues precisam de paridade de conteúdo, não só de chaves.
3. Validação local antecede qualquer afirmação sobre a nuvem.

## Riscos abertos

- Credenciais Spotify em `VITE_SPOTIFY_*` no [[raeccoon-dev]]; revogação e
  migração para backend seguem pendentes.
- O merge em `origin/dev` do [[raeccoon-dev]] não incorporou os reforços de
  `feature/cards-home`: fallback SPA, fonte local, Error Boundary e pipeline
  Node 22.
- Entrega do [[rayo-cozy-space]] depende inteiramente de configuração em contas
  externas: Netlify, Neon, Resend, proteções de branch.
- [[noctus]] sem observabilidade, reprocessamento e rollback definidos.

## Manutenção do vault nesta data

Lacunas estruturais fechadas em 2026-10-08: ver
[[2026-10-08|nota diária]] e [[ADR-001-notas-historicas-de-knowledge-como-referencia]].
