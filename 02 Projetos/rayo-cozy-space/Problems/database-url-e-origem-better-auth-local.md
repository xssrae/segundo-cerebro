---
type: problem
status: resolved
created: 2026-09-13
updated: 2026-09-13
tags:
  - rayo
  - desenvolvimento-local
---

# DATABASE_URL e origem do Better Auth no ambiente local

## Contexto e sintomas

- A migração falhava quando `DATABASE_URL` não existia.
- A autenticação retornava `INVALID_ORIGIN` quando o navegador usava uma origem diferente da configurada em `BETTER_AUTH_URL`.

## Causa raiz

O ambiente local não possuía `.env` válido ou misturava `127.0.0.1` e `localhost` enquanto a aplicação esperava uma origem fixa na porta 3000.

## Solução

- Criar `.env` a partir de `.env.example` e usar a conexão do PostgreSQL local ou uma URL Neon válida.
- Alinhar `BETTER_AUTH_URL`, URL do navegador e `baseURL` do Playwright em `http://localhost:3000`.
- Manter o servidor de desenvolvimento em porta fixa durante os testes de autenticação.

## Validação histórica

Após o ajuste, a migração Drizzle e os cenários autenticados passaram. A rodada final registrou 6 testes Playwright em desktop, tablet e mobile, além de testes unitários, typecheck e build.

## Relações

- [[Autenticação local - Alinhamento entre origem e URL base]]
- [[2026-09-13-infraestrutura-local-compose]]
- [[2026-09-13-ux-ptbr-tema-kanban]]
