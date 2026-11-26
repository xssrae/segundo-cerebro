---
type: knowledge
status: evergreen
created: 2026-11-26
updated: 2026-11-26
tags:
  - sqlite
  - node
  - persistencia
---

# node:sqlite - Banco local embutido no Node

## Conceito

O módulo `node:sqlite` (`DatabaseSync`) traz SQLite no próprio Node, sem
dependência nativa para compilar. Serve bem a apps locais de um usuário em
que o painel e outros processos (como um servidor MCP) abrem o **mesmo
arquivo**.

## Aplicação

- PRAGMAs na abertura: `journal_mode = WAL` (leitores não bloqueiam o
  escritor), `foreign_keys = ON` (vem desligado por padrão),
  `busy_timeout = 5000` e `synchronous = NORMAL`.
- Escritas em `BEGIN IMMEDIATE`: a trava de escrita é tomada no início, e duas
  escritas concorrentes de processos diferentes esperam em vez de falhar no
  meio.
- Migrações versionadas executadas na abertura; recusar banco com esquema mais
  novo que o código.
- Controle de concorrência otimista com coluna `versao` inteira, conferida via
  `If-Match` na API.
- Backup com `VACUUM INTO 'arquivo.db'`: snapshot consistente de um arquivo
  só, sem parar o app. Não roda dentro de transação. Manter uma janela fixa
  (ex.: os 14 mais recentes).
- Testes com `:memory:`, um banco novo por teste.

## Limites e cuidados

- **Windows trava o arquivo** enquanto a conexão está aberta. Se algo falhar
  depois do `new DatabaseSync` (migração recusada, por exemplo), feche a
  conexão antes de relançar o erro.
- Exige Node recente (o [[meu-pdi]] fixou `engines.node >=24`); confira o
  estado de estabilidade do módulo na versão em uso.
- Arquivo de dados fica fora do Git e do vault.

## Projetos relacionados

- [[meu-pdi]] — [[ADR-006-dados-do-pdi-em-sqlite-local]],
  [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]
  (`src/server/db/conexao.ts`, `src/server/db/backup.ts`)
- [[estudo-concursos]] — proposta em [[ADR-001-app-local-com-sqlite]]
- Acesso por agentes: [[MCP - Servidor stdio iniciado pelo cliente]]
