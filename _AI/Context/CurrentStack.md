---
type: ai-context
status: current
created: 2026-10-08
updated: 2026-11-26
tags:
  - stack
  - contexto-ia
---

# Stack atual — contexto compacto

Tecnologias efetivamente em uso nos projetos ativos, conforme o estado
registrado em [[ActiveProjects]]. Não é uma lista de interesses.

## Frontend

- React 19 com TypeScript, build por Vite 8 — [[raeccoon-dev]]
- React Router com `BrowserRouter`; exige fallback no provedor estático
- Tailwind CSS e Framer Motion
- Markdown com React Markdown, GFM e destaque de sintaxe, processado em build
- Fontes empacotadas por Fontsource, sem dependência de rede em runtime

## Full-stack

- TanStack Start sobre Nitro, React e TypeScript — [[rayo-cozy-space]]
- PostgreSQL acessado por Drizzle ORM, com migrações versionadas
- Better Auth para e-mail e senha
- Tiptap com documento persistido em JSONB, validado no servidor
- Radix para componentes acessíveis

## Apps locais

- SPA React 19 + API Hono em Node 24, com Zod e `hono/client` — [[meu-pdi]]
- SQLite via `node:sqlite` — [[node-sqlite - Banco local embutido no Node]]
- Servidor MCP por stdio para agentes — [[MCP - Servidor stdio iniciado pelo cliente]]
- Tailwind 4 com tokens como única paleta, Radix e TanStack Query

## Backend e dados

- Java 21, Maven e Spring Boot — [[noctus]]; o repositório não usa Gradle
- Python em AWS Lambda para a camada de curadoria
- Apache Kafka, em modo MSK ou self-managed
- Amazon S3 como camada Curated, com SQS de falhas

## IA e agentes

- LangChain e IARA GENAI — [[futureminds-byte]]
- Strands, MCP e A2A em estudo via [[Once Upon Agentic AI - AWS Workshop]]
- Biblioteca `diagrams` para geração de diagrama por tool codificada

## Infraestrutura e entrega

- Docker Compose e LocalStack para validação local
- Terraform para infraestrutura AWS
- GitHub Actions para lint, typecheck, build e testes
- Netlify como destino de hospedagem nos dois projetos web
- Neon como PostgreSQL de produção pretendido no [[rayo-cozy-space]]

## Testes

- Vitest e Playwright — [[rayo-cozy-space]]
- JUnit via Maven — [[noctus]]
- ESLint e `tsc` como portões de qualidade no frontend
