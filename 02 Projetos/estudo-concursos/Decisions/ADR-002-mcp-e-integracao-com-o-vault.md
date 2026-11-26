---
type: adr
status: proposed
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
  - mcp
  - obsidian
  - agentes
---

# ADR-002 — Servidor MCP e integração com o vault

**Status:** Proposta em 2026-11-08
**Decisora:** Rae

## Contexto

O vault é a fonte de verdade de conhecimento ([[AGENTS]]): notas de estudo de
TI ficam em `04 Knowledge`. O app precisa ligar tópicos de edital a essas
notas e permitir que agentes consultem o estado de estudo ("o que revisar
hoje?") e criem material a partir das notas. Duplicar o conteúdo das notas no
banco criaria duas fontes de verdade.

## Decisão

1. **Notas ficam no Obsidian; o app guarda o estado.** O banco armazena apenas
   o texto do wikilink (`topico.nota_vault`) e abre a nota pelo esquema
   `obsidian://`. O app **não lê nem grava** arquivos do vault.
2. **Servidor MCP local** (`src/server/mcp.ts`, stdio,
   `@modelcontextprotocol/sdk`) sobre a mesma camada de serviços da API, com as
   ferramentas `estudo_resumo`, `estudo_listar`, `estudo_obter`, `estudo_criar`
   e `estudo_atualizar`. Exclusão fica só no painel.
3. **Quem lê as notas é o agente**, que já tem acesso ao vault: ele lê a nota e
   chama `estudo_criar` para propor cards ou questões
   ([[ADR-006-ia-opcional-via-agente-mcp]]).
4. Registro no `.mcp.json` do vault, com o caminho absoluto do repositório,
   como foi feito para o `meu-pdi`.
5. Dados do estudo **não** ficam em notas do vault; AGENTS.md ganhará uma seção
   equivalente à do PDI quando o MCP existir.

## Consequências

- Benefícios: uma única fonte de verdade para conteúdo (vault) e uma para estado
  (banco); validação idêntica para painel e agente; o app continua simples, sem
  parser de Markdown; funciona com o painel desligado.
- Custos e limitações: agente sem o MCP registrado não enxerga o estudo; edição
  em lote por agente é mais lenta; mais uma superfície a manter quando a API
  mudar (mitigado pelos serviços compartilhados).
- A revisitar: export somente leitura para o vault (ex.: resumo semanal gerado),
  se enxergar o progresso no Obsidian fizer falta.

## Alternativas consideradas

- **App lendo o vault diretamente:** exige parser de Markdown, observação de
  arquivos e tratamento de erros de YAML; foi o que o meu-pdi abandonou.
- **Copiar notas para o banco:** duplica conteúdo, contra a regra "link, não
  duplique" do vault.
- **API HTTP para agentes:** exige o painel rodando e afrouxar a proteção de
  Origin (mesma análise da Opção B da ADR-007 do meu-pdi).

## Referências

- [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]
- [[estudo-concursos/Architecture|Arquitetura]]
- [[AGENTS]]
