---
type: adr
status: accepted
created: 2026-10-10
updated: 2026-10-11
tags:
  - meu-pdi
  - arquitetura
---

# ADR-001 — SPA React local servida por uma API Node mínima (Hono)

## Contexto

O painel do PDI é de uso individual e local. O design aprovado exige
interações (mover ações, criar ações, autoavaliação), e os dados precisam ser
gravados no vault ([[ADR-002-dados-do-pdi-em-markdown-no-vault]]). Um
navegador não grava arquivos arbitrários no disco de forma portátil, e a
stack dominada é React, TypeScript e Vite ([[CurrentStack]]).

## Decisão

Construir uma SPA com React 19, TypeScript, Vite, Tailwind, Radix, React
Router e TanStack Query. Um único processo Node com Hono serve o build
estático e uma API `/api` ligada a `127.0.0.1`. Tipos, framework e regras
ficam em `src/domain`, compartilhados entre cliente e servidor. O contrato
da API é tipado ponta a ponta via `hono/client` e validado com Zod.

## Consequências

- Benefícios:
  - zero infraestrutura e zero custo;
  - a stack já é conhecida;
  - um comando sobe tudo;
  - tipos compartilhados sem geração de código.
- Custos e limitações:
  - o app só funciona com o processo local rodando;
  - não há acesso pelo celular;
  - a segurança local (Origin, bind e path traversal) precisa ser implementada.

## Alternativas consideradas

- TanStack Start + PostgreSQL, como no [[rayo-cozy-space]]: infraestrutura
  excessiva para uma usuária só.
- File System Access API sem servidor: só Chromium, com permissão a cada
  sessão.
- Plugin do Obsidian: prende o design no Obsidian e exige aprender a API de
  plugins.
- Fastify ou Express no lugar do Hono: equivalentes, mas sem o cliente RPC
  tipado.

## Referências

- [[meu-pdi/Architecture]]
