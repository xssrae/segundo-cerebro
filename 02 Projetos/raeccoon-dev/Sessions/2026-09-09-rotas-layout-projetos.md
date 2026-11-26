---
type: session
status: completed
created: 2026-09-09
updated: 2026-09-13
tags:
  - raeccoon-dev
  - projects
---

# Rotas e apresentação de projetos

## Objetivo

Fazer `/projects/0` abrir o projeto correto e alinhar listagem e detalhe ao modelo visual solicitado.

## O que mudou

- Registro da rota plural `/projects/:id` e correção dos links da listagem.
- Resolução por `Project.index` com fallback posicional.
- Detalhe clean com resumo, tecnologias, impacto, desafios e funcionalidades reais.
- `githubUrl` transformado em ação externa condicional com `GitFork` e `ExternalLink`.

## Problemas e aprendizados

- O npm global estava quebrado; a validação usou binários locais.
- O ícone `Github` não existia na versão instalada de Lucide e foi substituído após inspeção dos exports.

## Validação histórica

O build Vite e o ESLint específico de `ProjectsDetail.tsx` passaram ao fim da rodada.

## Decisão

- [[ADR-001-rotas-de-projeto-por-indice]]
