---
type: project
status: planning
created: 2026-11-08
updated: 2026-11-08
tags:
  - concursos
  - estudos
  - carreira
  - planejamento
---

# estudo-concursos

## Visão geral

Aplicação local de apoio ao estudo para concursos públicos da área de TI, com
o objetivo de a Rae deixar o regime CLT por uma carreira pública (um dos dois
caminhos de [[Carreira]]). O app organiza o estudo em torno do **edital**:
transforma cada edital em tópicos rastreáveis, agenda revisões por repetição
espaçada, guarda questões e erros com a causa classificada e distribui as horas
semanais disponíveis conforme o peso do conteúdo. Notas de estudo continuam no
Obsidian; o app guarda o **estado** do estudo (progresso, revisões,
estatísticas).

Nome de trabalho; pode mudar antes da criação do repositório.

Origem: ideia "Assistente de Estudos" do [[Backlog de Projetos]], refinada na
conversa de 2026-11-08.

## Estado

**Em planejamento.** Só existe documentação. Nenhuma linha de código foi
escrita e o repositório ainda não foi criado.

## Repositório

- Caminho proposto: `C:\Projetos\estudo-concursos` (ainda não criado)
- Estado observado em: 2026-11-08 — inexistente
- Dados reais (quando houver): `data/estudo.db`, fora do Git e do vault,
  como no [[meu-pdi]]

## Stack (proposta, ver ADRs)

- Reaproveita a stack do [[meu-pdi]]: React 19, TypeScript, Vite, Tailwind,
  Hono em Node, Zod, TanStack Query, Vitest e Playwright
- SQLite local via `node:sqlite` — [[ADR-001-app-local-com-sqlite]]
- Servidor MCP para agentes — [[ADR-002-mcp-e-integracao-com-o-vault]]
- Revisão espaçada com FSRS — [[ADR-003-revisao-espacada-com-fsrs]]

## Documentação

- [[estudo-concursos/Requisitos|Requisitos]] — escopo, personas, requisitos e
  métricas
- [[estudo-concursos/Architecture|Arquitetura]] — desenho proposto, modelo de
  dados, fluxos, fases e riscos
- [[ADR-001-app-local-com-sqlite]]
- [[ADR-002-mcp-e-integracao-com-o-vault]]
- [[ADR-003-revisao-espacada-com-fsrs]]
- [[ADR-004-modelo-de-dados-centrado-no-edital]]
- [[ADR-005-conteudo-de-questoes-sem-scraping]]
- [[ADR-006-ia-opcional-via-agente-mcp]]
- [[estudo-concursos/Tasks|Tarefas]]
- [[estudo-concursos/Learnings|Aprendizados]]
- [[2026-11-08-planejamento-arquitetura]]

## Referências relacionadas

- [[Carreira]] e [[Quem sou eu]] — motivação e contexto profissional
- [[meu-pdi]] — projeto-modelo de stack, SQLite e MCP
- [[Repetição Espaçada e FSRS]] — conhecimento reutilizável
