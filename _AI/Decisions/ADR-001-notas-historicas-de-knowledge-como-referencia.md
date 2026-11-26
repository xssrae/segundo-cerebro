---
type: adr
status: accepted
created: 2026-10-08
updated: 2026-10-08
tags:
  - vault
  - knowledge
---

# ADR-001 — Notas históricas de Knowledge classificadas como referência

## Contexto

`04 Knowledge` contém duas gerações de notas. Seis seguem o template atual:
frontmatter completo e estrutura Conceito / Aplicação / Limites e cuidados, com
um conceito reutilizável por nota. Outras onze são anteriores a esse padrão:
planos, walkthroughs, roadmaps e dumps de prompt, sem frontmatter e organizados
em torno de um momento do projeto, não de um conceito.

O AGENTS.md pede notas de Knowledge atômicas, mas também determina
comportamento conservador: não reescrever notas e não reorganizar grandes
seções sem permissão. Reescrever as onze notas no formato atômico destruiria o
registro do raciocínio original, que é justamente o que dá valor a um plano ou
a um walkthrough.

## Decisão

As onze notas antigas permanecem no local e com o conteúdo intactos. Elas
recebem frontmatter com `type: reference` e um `status` que declara sua
vigência: `active`, `concluido`, `historico`, `superado` ou `inativo`.

`type: knowledge` passa a identificar apenas as notas atômicas e evergreen que
seguem `Templates/Knowledge.md`.

Quando uma nota de referência contiver um conceito reutilizável ainda não
destilado, a extração cria uma nota `knowledge` nova e deixa a referência como
origem, em vez de converter a referência.

## Consequências

- Benefícios: o histórico de raciocínio é preservado; buscas por
  `type: knowledge` retornam apenas conceito reutilizável; o `status` torna
  explícito o que ainda vale.
- Custos e limitações: `04 Knowledge` passa a hospedar dois tipos de nota, o
  que exige que o leitor olhe o frontmatter antes de confiar no conteúdo. Notas
  `historico` e `superado` continuam aparecendo em buscas de texto.

## Alternativas consideradas

- Reescrever as onze notas no formato atômico — rejeitada por ser destrutiva e
  por exigir permissão explícita.
- Mover as notas antigas para `06 Arquivo` — rejeitada porque várias ainda são
  consultadas ativamente e estão linkadas pelos projetos.
- Deixá-las sem frontmatter — rejeitada porque impede qualquer consulta por
  metadados e deixa a vigência indeterminada.

## Referências

- [[2026-10-08-estado-do-vault]]
- `AGENTS.md`, seções Conhecimento, Comportamento do Agente e Metadados
