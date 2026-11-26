---
type: adr
status: superseded
created: 2026-10-10
updated: 2026-10-12
tags:
  - meu-pdi
  - dados
  - obsidian
---

# ADR-002 — Dados do PDI como notas Markdown no vault

> **Substituída em 2026-10-12** pela
> [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]: os dados passaram
> para um SQLite local, e os agentes de IA, para o MCP `meu-pdi`.

## Contexto

O vault é a fonte da verdade para contexto e conhecimento ([[AGENTS]]). A
área [[Carreira]] pede converter entregas em evidências, que já existem como
notas de projetos e sessões. O volume é pequeno (dezenas de ações por
ciclo), e é desejável que o Obsidian e os agentes de IA leiam e editem o PDI
sem depender do app.

## Decisão

Cada ação é um arquivo `03 Areas/Carreira/PDI/Acoes/PDI-NN <título>.md`, com
frontmatter (`id`, `ciclo`, `competencia`, `status`, `prioridade`, `prazo`),
marcos como checklist em `## Marcos` e evidências como wikilinks em
`## Evidências`. Cada ciclo é um arquivo em `Ciclos/` com o nível atual, o
nível-alvo e a autoavaliação.

A escrita:

- altera somente as chaves enviadas, via `yaml` Document, preservando as
  propriedades desconhecidas;
- usa concorrência otimista por hash (`If-Match` → 409);
- é atômica (tmp + rename), com backup rotativo em `.pdi-backup/`, já que o
  vault não está em Git.

## Consequências

- Benefícios:
  - o PDI é legível no Obsidian mesmo sem o app;
  - agentes de IA podem atualizar status e evidências;
  - wikilinks ligam ações a projetos reais;
  - o mesmo frontmatter permite uma view do Obsidian Bases sem código.
- Custos e limitações:
  - não há consultas relacionais nem transações entre arquivos;
  - o parser precisa ser tolerante a YAML inválido e a edições manuais;
  - os conflitos com o Obsidian são detectados, mas não mesclados.

## Alternativas consideradas

- PostgreSQL ou SQLite: dados fora do vault, com migrações para um volume
  trivial.
- Um único `pdi.json`: mais simples de gravar, mas ruim de ler e editar no
  Obsidian, e qualquer edição concorrente afeta o PDI inteiro.
- `localStorage`: dados presos ao navegador e sem backup.

## Referências

- [[meu-pdi/Architecture]]
- [[Carreira em Engenharia de Software]]
