---
type: session
status: completed
created: 2026-10-12
updated: 2026-10-12
tags:
  - meu-pdi
  - sqlite
  - mcp
---

# Dados em SQLite, escrita pelo painel e MCP para agentes

## Objetivo

Aplicar a [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]: trocar as
notas Markdown por um banco SQLite local, permitir criar e excluir dados
direto no painel e dar aos agentes de IA um canal (MCP) no lugar dos
arquivos.

## O que mudou

- **Banco** (`src/server/db/`): `node:sqlite` com WAL e FKs, migração 1 com o
  esquema da [[ADR-006-dados-do-pdi-em-sqlite-local]], gravação por entidade,
  semente e backup diário por `VACUUM INTO` (14 mais recentes).
- **Leitura** (`repositorio.ts`) e **escrita** (`servicos.ts`): validação Zod
  com os schemas de entrada de `domain/schemas.ts`, IDs gerados na
  transação, `versao` inteira com `If-Match`, exclusão bloqueada com motivo
  quando deixaria órfãos, vínculo feedback ↔ meta sincronizado.
- **API:** leituras sem `erros`; `POST/PATCH/DELETE /api/<entidade>`.
- **MCP** (`mcp.ts`, `mcp-stdio.ts`, `npm run mcp`): `pdi_resumo`,
  `pdi_listar`, `pdi_obter`, `pdi_criar`, `pdi_atualizar`. Registrado no
  `.mcp.json` do vault; [[AGENTS]] aponta para ele.
- **Interface:** `Dialogo`, `Campos` e a variante `perigo` do `Button`;
  diálogo genérico de entidade com confirmação de exclusão
  (`features/edicao/`). Cada tela ganhou o botão primário de criar e o lápis
  de editar; o quadro de Trilhas move cards; Competências edita a
  autoavaliação; Feedbacks tem "Transformar em meta"; Visão geral cria o
  primeiro ciclo.
- **Dados:** o PDI real (2 ciclos, 5 trilhas) foi importado para
  `data/pdi.db`; o fixture virou `tests/fixtures/pdi.json`. Saíram
  `vault-repository.ts`, `markdown.ts`, o pacote `yaml`, `ArquivoComErro` e
  o campo `arquivo`. Entrou `@modelcontextprotocol/sdk` 1.31.0;
  `engines.node` passou a `>=24`.

## Problemas e decisões

- **Rota genérica e `hono/client`:** montar o caminho com
  `ENTIDADES.join('|')` virou `string` e apagou os tipos do cliente. O
  caminho ficou literal, com um teste que o confere contra `ENTIDADES`.
- **Arquivo travado no Windows:** quando a migração recusava um banco de
  esquema mais novo, a conexão ficava aberta. `abrirBanco` agora fecha antes
  de relançar o erro.
- **MCP iniciado em outra pasta:** o cliente roda no vault, então
  `mcp-stdio.ts` muda para a raiz do repositório antes de ler `.env` e o
  caminho do banco.
- **E2E não grava:** o servidor do Playwright é compartilhado por testes
  paralelos. As escritas ficaram no Vitest (serviços, API e MCP com cliente
  real), e o E2E passou a cobrir os diálogos com axe.
- **Foco ao adicionar marco ou item de pauta:** o foco ficava no botão e o
  texto ia para o campo errado. O campo novo agora recebe o foco.
- **Versão do SDK MCP:** fixada na 1.31.0, publicada havia duas semanas, em
  vez da 1.32.1, de uma semana antes.

## Validação

- `npm run check`: lint, typecheck e 80 testes Vitest passando.
- `npx playwright test`: 87 testes passando, com axe nas 7 telas e nos 8
  diálogos em 375, 768 e 1440 px.
- No navegador, com o banco de teste: criar, editar, mover e excluir uma
  ação; exclusão de trilha com ações recusada com o motivo; "Transformar em
  meta" ligando meta e feedback.
- MCP por stdio, iniciado a partir do vault: lista as 5 ferramentas e lê o
  banco real (2 ciclos, 5 trilhas), sem gravar.
- Importação: as 8 entidades lidas do banco são iguais, campo a campo, às do
  leitor de Markdown, no fixture e no PDI real.

## Próximos passos

- Conferir o PDI real no painel e arquivar `03 Areas/Carreira/PDI/`.
- Testar o MCP numa sessão do Claude Code no vault.
- Itens restantes da Fase 4 em [[meu-pdi/Tasks]].
