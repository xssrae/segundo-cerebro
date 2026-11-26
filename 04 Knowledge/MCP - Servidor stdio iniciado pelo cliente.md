---
type: knowledge
status: evergreen
created: 2026-11-26
updated: 2026-11-26
tags:
  - mcp
  - agentes
  - node
---

# MCP - Servidor stdio iniciado pelo cliente

## Conceito

Um servidor MCP com transporte **stdio** não é iniciado por você: o cliente
(Claude Code, Codex etc.) o lança como subprocesso e conversa pelo
stdin/stdout. Duas consequências:

- A **pasta de trabalho** é a do cliente (por exemplo, o vault onde está o
  `.mcp.json`), não a do repositório do servidor.
- O **stdout pertence ao protocolo**. Qualquer `console.log` corrompe as
  mensagens JSON-RPC.

## Aplicação

- Resolver caminhos a partir do próprio arquivo, não de `process.cwd()`:
  `process.chdir(fileURLToPath(new URL('../..', import.meta.url)))` antes de
  ler `.env` e o caminho do banco.
- Logs e avisos vão para o **stderr** (`console.error`).
- Recusar configuração que faria o agente ler outro estado que o app, como um
  banco `:memory:`: o servidor MCP precisa abrir o mesmo arquivo do painel.
- Fechar recursos quando o cliente encerra (`process.stdin.once('close', …)`).
- Testar com um cliente MCP real iniciado **a partir da pasta do cliente**,
  não só da raiz do repositório.
- Expor poucas ferramentas de alto nível (resumo, listar, obter, criar,
  atualizar) e deixar operações destrutivas só na interface humana.

## Limites e cuidados

- Se o app e o MCP gravam no mesmo SQLite, as escritas precisam de transação
  com trava de escrita — ver [[node-sqlite - Banco local embutido no Node]].
- O SDK `@modelcontextprotocol/sdk` muda rápido; fixe a versão e confira a API
  da versão instalada.

## Projetos relacionados

- [[meu-pdi]] — [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]] e
  [[2026-10-12-sqlite-e-mcp]] (`src/server/mcp-stdio.ts`)
- [[estudo-concursos]] — proposta em [[ADR-002-mcp-e-integracao-com-o-vault]]
- Estudo: [[Once Upon Agentic AI - AWS Workshop]]
