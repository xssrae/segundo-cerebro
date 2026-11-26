---
type: adr
status: proposed
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
  - arquitetura
  - dados
---

# ADR-001 — App local com SPA, API Node e SQLite

**Status:** Proposta em 2026-11-08
**Decisora:** Rae

## Contexto

O [[estudo-concursos]] é usado por uma pessoa, em um computador, com dados
pessoais de estudo (erros, constância, notas de prova). Precisa de CRUD, regras
de revisão e estatísticas com consistência, e de leitura/escrita por agentes.
Já existe um precedente validado no [[meu-pdi]]: SPA React + Hono + SQLite
local ([[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]).

## Decisão

1. **SPA React 19 + TypeScript + Vite**, servida por um processo **Node 24 com
   Hono**, escutando só em `127.0.0.1`.
2. **SQLite via `node:sqlite`** em `data/estudo.db`, fora do Git e de pastas
   sincronizadas, com WAL, chaves estrangeiras, migrações por `user_version`,
   `versao` inteira com `If-Match` e `VACUUM INTO` diário.
3. **Camada de serviços** única para as regras de escrita, usada pela API e
   pelo MCP ([[ADR-002-mcp-e-integracao-com-o-vault]]).
4. Sem autenticação, sem nuvem e sem telemetria na v1.

## Consequências

- Benefícios: reaproveita padrões e aprendizados do meu-pdi; zero custo de
  infraestrutura; transações e integridade referencial; testes com `:memory:`;
  privacidade por construção.
- Custos e limitações: **sem acesso pelo celular** (a revisão diária é o
  caso de uso que mais sofre; ver risco R1 na arquitetura); `node:sqlite` pode
  mudar de API; backup depende de rotina própria.
- A revisitar: PWA com sincronização, caso o uso no celular se mostre
  necessário. A separação em serviços torna essa evolução possível sem reescrever
  regras.

## Alternativas consideradas

- **Notas Markdown no vault como banco:** descartada pelos mesmos motivos da
  ADR-006/007 do meu-pdi: sem integridade, escrita concorrente frágil e
  estatísticas ruins.
- **Anki + planilha:** Anki cobre cards muito bem, mas não conecta edital,
  erros de questão e planejamento. Pode coexistir via exportação futura.
- **Aplicação web hospedada (ex.: TanStack Start + PostgreSQL):** resolve o
  celular, mas introduz conta, hospedagem, autenticação e custo, e expõe dados
  pessoais. Excessivo para o MVP.
- **Mobile nativo/React Native:** custo alto para uma usuária só.
- **Dexie/IndexedDB no navegador:** simples, mas amarra os dados a um perfil de
  navegador e dificulta acesso de agentes.

## Referências

- [[estudo-concursos/Architecture|Arquitetura]]
- [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]
- [[ADR-001-spa-local-com-api-node]]
