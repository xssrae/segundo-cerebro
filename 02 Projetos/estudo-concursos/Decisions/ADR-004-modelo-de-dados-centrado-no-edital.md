---
type: adr
status: proposed
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
  - modelo-de-dados
  - edital
---

# ADR-004 — Modelo de dados centrado no edital, com assuntos canônicos

**Status:** Proposta em 2026-11-08
**Decisora:** Rae

## Contexto

A organização natural do estudo para concurso é o **edital**: disciplinas e
tópicos que a banca vai cobrar. Mas Rae pode prestar mais de um concurso, e
editais de TI repetem muito conteúdo (banco de dados, redes, segurança,
engenharia de software, governança). Se cards e questões pertencerem a um
tópico de um edital, o trabalho é duplicado a cada novo concurso e o
desempenho em "Normalização" não é compartilhado.

## Decisão

Modelar em duas camadas:

1. **Camada do edital:** `concurso → disciplina → topico` (hierárquico), com
   pesos, ordem e status por tópico.
2. **Camada de conteúdo:** `assunto` canônico. Todo `topico` aponta para um
   `assunto`. `card`, `questao` e as estatísticas de desempenho pertencem ao
   **assunto**, não ao tópico.

Consequências do desenho:

- Cobertura de edital = estado dos `topico` daquele concurso.
- Desempenho e revisão = por `assunto`, valendo para todos os concursos que o
  contêm.
- Sobreposição entre concursos = interseção de assuntos (RF08).
- Criar assuntos exige cuidado: nome canônico único e busca antes de criar,
  para não duplicar conceitos (mesma regra de "conceitos atômicos" do vault).

## Consequências

- Benefícios: reaproveita material entre editais; estatísticas mais ricas;
  permite priorizar o que cai em vários concursos.
- Custos e limitações: o mapeamento tópico → assunto é um passo manual a cada
  importação de edital (risco de fricção); a granularidade do assunto é
  subjetiva. Mitigação: sugerir assunto por similaridade de nome na importação e
  aceitar "criar novo" com um clique; um agente pode sugerir mapeamentos via MCP.
- A revisitar: fusão e divisão de assuntos (precisa de operação que reponta
  cards e questões em transação).

## Alternativas consideradas

- **Cards e questões pertencem ao tópico do edital:** mais simples, mas
  duplica trabalho e fragmenta o desempenho entre concursos.
- **Tags livres no lugar de assunto:** flexíveis, porém sem identidade única e
  sem integridade; estatística por tag fica inconsistente.
- **Taxonomia fixa embutida no código:** estável, mas rígida para editais com
  tópicos fora do esperado.

## Referências

- [[estudo-concursos/Architecture|Arquitetura]], seção 3
- [[estudo-concursos/Requisitos|Requisitos]], RF04 e RF08
