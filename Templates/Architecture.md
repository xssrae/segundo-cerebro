---
type: architecture
status: current
created: {{date}}
updated: {{date}}
---

# Architecture

## Resumo

Descreva a arquitetura do sistema

## Contexto de Sistema

O que o sistema faz?
O que interage com ele?

## Componentes

Frontend
Backend
Database
External Services
Infrastructure

## Fluxo de Dados

```mermaid
flowchart LR

User --> Frontend
Frontend --> API
API --> Database
API --> ExternalService
```