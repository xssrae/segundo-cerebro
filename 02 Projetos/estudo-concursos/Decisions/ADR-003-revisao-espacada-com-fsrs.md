---
type: adr
status: proposed
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
  - revisao-espacada
  - algoritmo
---

# ADR-003 — Revisão espaçada com FSRS

**Status:** Proposta em 2026-11-08
**Decisora:** Rae

## Contexto

Concurso exige reter grande volume de conteúdo por meses. A revisão espaçada é
o mecanismo de maior retorno do app. É preciso escolher o algoritmo de
agendamento, sabendo que ele define o modelo de dados de `estado_revisao` e
`log_revisao`. Conceito geral em [[Repetição Espaçada e FSRS]].

## Decisão

Adotar o **FSRS** (Free Spaced Repetition Scheduler) como algoritmo de
agendamento.

1. Cada card guarda estabilidade, dificuldade, estado, `due`, `reps` e
   `lapses` em `estado_revisao`; cada avaliação grava uma linha imutável em
   `log_revisao`.
2. Avaliação em 4 níveis (de novo, difícil, bom, fácil).
3. **Retenção-alvo configurável**, padrão 90%.
4. Implementação por **biblioteca open source** em TypeScript (candidata:
   `ts-fsrs`), isolada atrás de `src/server/dominio/revisao.ts`. Versão, API e
   licença devem ser conferidas na instalação (Fase 2); não assumir o que
   não foi verificado.
5. Começar com os parâmetros padrão. Otimização por usuária fica para quando
   houver volume de `log_revisao`.

## Consequências

- Benefícios: modelo atual de memória, retenção-alvo explícita, menos revisões
  para a mesma retenção que esquemas fixos, e `log_revisao` completo permite
  trocar de algoritmo ou otimizar depois.
- Custos e limitações: mais conceitos que SM-2; parâmetros padrão podem não se
  ajustar a Rae no início; depende de uma biblioteca de terceiros.
- Mitigação: o motor fica atrás de uma interface pequena
  (`proximoEstado(estado, nota, agora)`), com testes de casos-limite; trocar de
  algoritmo não muda o resto do app.

## Alternativas consideradas

- **SM-2:** simples e conhecido, mas modelo mais antigo e com agendamento
  menos preciso; seria aceitável como plano B.
- **Intervalos fixos (Leitner):** muito simples, porém ignora a dificuldade
  individual do card.
- **Delegar ao Anki:** ótimo para cards, mas isolado do edital, das questões e
  do planejamento.

## Referências

- [[Repetição Espaçada e FSRS]]
- [[estudo-concursos/Architecture|Arquitetura]]
