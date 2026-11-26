---
type: session
status: completed
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
  - planejamento
---

# Planejamento da arquitetura e documentação

## Objetivo

- Transformar a ideia "Assistente de Estudos" em projeto no vault, com
  arquitetura e documentação completas e **sem escrever código**.

## O que mudou

- Criada a pasta `02 Projetos/estudo-concursos/` com a nota principal
  [[estudo-concursos]], [[estudo-concursos/Requisitos|Requisitos]],
  [[estudo-concursos/Architecture|Arquitetura]], [[estudo-concursos/Tasks|Tarefas]]
  e [[estudo-concursos/Learnings|Aprendizados]].
- Criadas seis ADRs propostas: [[ADR-001-app-local-com-sqlite]],
  [[ADR-002-mcp-e-integracao-com-o-vault]], [[ADR-003-revisao-espacada-com-fsrs]],
  [[ADR-004-modelo-de-dados-centrado-no-edital]],
  [[ADR-005-conteudo-de-questoes-sem-scraping]] e
  [[ADR-006-ia-opcional-via-agente-mcp]].
- Criada a nota de conhecimento [[Repetição Espaçada e FSRS]].
- Projeto registrado no [[Backlog de Projetos]] e em [[Carreira]].

## Problemas e decisões

- **Decisão (proposta):** reaproveitar o desenho do [[meu-pdi]] (SPA + Hono +
  SQLite + MCP) para reduzir risco e tempo de construção.
- **Decisão (proposta):** modelar `assunto` canônico separado do tópico de
  edital, para compartilhar cards e desempenho entre concursos.
- **Hipótese:** fórmula de prioridade e percentuais do planejador não foram
  validados; ficam para calibrar após 4 semanas de uso.
- **Pendente:** as perguntas sobre concurso-alvo, celular e IA central foram
  feitas mas não respondidas; o planejamento assumiu defaults e os registrou como
  questões em aberto.
- Convenção: o arquivo `Requisitos.md` não consta da estrutura padrão de projeto
  do [[AGENTS]]; foi adicionado por ser o lugar natural do escopo funcional.

## Validação

- Notas conferidas contra os templates de `Templates/` e o padrão do meu-pdi.
- Nada foi executado nem validado em código: não há repositório.
- Referências a bibliotecas (FSRS/`ts-fsrs`, `node:sqlite`) não foram verificadas
  online nesta sessão; a verificação está nas tarefas da Fase 2.

## Próximos passos

- Rae revisar as ADRs e responder as questões em aberto.
- Definir concurso-alvo e nome final; só então criar o repositório (Fase 0).
