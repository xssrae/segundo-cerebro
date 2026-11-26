---
type: ai-context
status: current
created: 2026-09-19
updated: 2026-11-26
tags:
  - projetos
  - contexto-ia
---

# Projetos ativos — contexto compacto

## Última verificação

- Checkouts e diretórios recentes inspecionados em `C:\Projetos` em 2026-10-08.
- O Git foi usado como fonte do estado do código; o vault registra contexto e decisões.
- Desde a verificação de 2026-09-28, somente `raeccoon-dev` apresentou mudança material: um merge registrado na referência local de `origin/dev` e trabalho local ainda não commitado. Rayo, Noctus, Futureminds Byte e o workshop não ganharam commits novos no inventário local.

## Rayo

- Repositório: `C:\Projetos\rayo-cozy-space`
- Checkout atual observado em `dev`, commit `67f0549`, com `.netlify/` não versionado. A alteração funcional mais recente está em `feat/projetos-tarefas-editor`, commit `d8b4318`.
- Estado atual: TanStack Start + PostgreSQL/Drizzle + Better Auth; editores dedicados de projeto e tarefa; conteúdo Tiptap em JSONB; links estruturados; autosave com estado e retry; Kanban com atualização estreita de status.
- Entrega preparada: `feat/* -> dev -> main`, CI com PostgreSQL e E2E, adaptador/configuração Netlify. Proteções, site, banco e segredos externos não foram confirmados.
- UX mais recente: etiquetas saíram da navegação, importação/exportação saíram da página de projetos, tarefas ganharam arquivamento persistente com confirmação e habilidades ganharam formulário responsivo.
- Fonte detalhada: [[rayo-cozy-space]], [[2026-09-19-editores-autosave-ci-netlify]] e [[2026-09-19-debitos-ux-projetos-tarefas-habilidades]].

## raeccoon-dev

- Repositório: `C:\Projetos\raeccoon-dev`
- Checkout local observado: `feat/modern-layout`, commit `1e24268`, com alterações não commitadas de 2026-10-07 em foto de perfil, Home, tokens de cor do blog e texto profissional em português.
- A referência local de `origin/dev` está em `8cf16c5`, merge do PR #18 que incorporou `feat/modern-layout`; o checkout local está um commit atrás dessa referência por conter o commit anterior ao merge.
- Estado consolidado nessa linha: SPA React 19/Vite 8 bilíngue; Home moderna; `SkillsStack` em cinco grupos; projetos com capa opcional, impacto, desafios e funcionalidades; rotas por índice numérico.
- Atenção: o merge em `dev` não incorporou os commits posteriores de `feature/cards-home`. Fonte local, Error Boundary, fallback SPA e pipeline Node 22 reforçado continuam pendentes antes da liberação em `main`.
- O trabalho local troca `profile.jpg` por um `profile.png` ainda não versionado e altera somente o catálogo PT de experiências; o catálogo EN ainda não acompanha as mesmas revisões. Há também whitespace final detectado em `src/data/jobs/pt.ts`.
- Risco aberto: credenciais Spotify não devem permanecer em variáveis `VITE_*`.
- Fonte detalhada: [[raeccoon-dev]], [[2026-10-08-merge-em-dev-e-ajustes-locais-da-home]] e [[divergencia-entre-modern-layout-e-refinos-de-entrega]].

## meu-pdi

- Repositório: `C:\Projetos\meu-pdi`
- Verificado em 2026-11-26: branch `main`, commit `ba3d87c` (Fase 4: SQLite, escrita pelo painel e MCP), sem remoto; só `README.md` modificado no working tree.
- Estado: SPA React 19/Vite 8 + API Hono em Node 24; dados em `data/pdi.db` via `node:sqlite`, fora do Git; agentes leem e gravam pelo MCP `meu-pdi` registrado no `.mcp.json` do vault.
- Fonte detalhada: [[meu-pdi]] e [[2026-10-12-sqlite-e-mcp]].

## estudo-concursos

- Em planejamento desde 2026-11-08; só documentação, sem repositório.
- Proposta: reaproveitar a stack do meu-pdi (SQLite + MCP) com revisão por FSRS; seis ADRs propostas aguardando revisão da Rae.
- Fonte detalhada: [[estudo-concursos]].

## Futureminds Byte

- Fonte: `C:\Projetos\futureminds\desafio_byte.md`; o diretório não é um repositório Git e não contém implementação do MVP.
- Estado: planejamento de um arquiteto de soluções multiagente com LangChain, IARA GENAI, especialistas AWS/segurança/IaC e tool de diagrama.
- Golden path recomendado, ainda não confirmado pelo grupo: e-commerce em campanha relâmpago.
- Fonte detalhada: [[futureminds-byte]] e [[2026-09-22-analise-do-desafio-e-selecao-de-case]].

## Fonte de estudo recente

- `C:\Projetos\aws-builders-workshops\sample-once-upon-agentic-ai`, branch `main`, commit `92467f6`, foi clonado em 2026-09-28.
- É um workshop progressivo de Strands, tools, MCP e A2A. O primeiro exercício está em andamento, com logging `DEBUG` adicionado localmente e ainda não commitado; criação e invocação do agente continuam pendentes.
- Fonte detalhada: [[Once Upon Agentic AI - AWS Workshop]].

## Noctus

- Repositórios: `C:\Projetos\noctus-service` e `C:\Projetos\noctus-lambda`.
- Branches observadas: `main`, limpas; commits `d05f64a` e `a97d35f`.
- Não houve commit posterior à documentação consolidada. Permanece válido o fluxo `orders-topic -> noctus-service -> fraud-detection-topic -> noctus-lambda-worker -> S3 Curated`, com persistência Curated pertencendo à Lambda e commit de offset somente após sucesso.
- Fonte detalhada: [[noctus]] e [[noctus/Architecture]].

## Limite do inventário

Outros repositórios Git foram encontrados em `C:\Projetos` (`awesome-codex-skills`, `cicd-workshop`, `eda-study`, `etl-pyspark`, `my-garden` e `raecoon-garden`), mas não possuem commits recentes que alterem o contexto dos projetos ativos. Alterações locais preexistentes nesses checkouts não foram modificadas nem promovidas a conhecimento arquitetural sem uma revisão específica.
