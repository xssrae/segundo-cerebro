---
type: session
status: completed
created: 2026-09-13
updated: 2026-09-13
tags:
  - rayo
  - docker
---

# Infraestrutura local do Rayo com Compose

## Objetivo

Permitir execução local reproduzível do banco, das migrações e da aplicação.

## O que mudou

- Compose passou a orquestrar PostgreSQL, migração one-shot e aplicação.
- A documentação diferenciou desenvolvimento no host, execução completa em containers e uso opcional do Neon.
- O endpoint `/api/health` passou a representar a saúde da aplicação e do banco.

## Problemas encontrados

- Configuração ausente de `DATABASE_URL`.
- Origem de autenticação divergente da URL base.

## Relações

- [[ADR-003-execucao-local-compose-e-destino-vercel-neon]]
- [[database-url-e-origem-better-auth-local]]
