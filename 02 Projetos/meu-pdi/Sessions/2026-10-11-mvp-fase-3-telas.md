---
type: session
status: completed
created: 2026-10-11
updated: 2026-10-11
tags:
  - meu-pdi
  - react
  - design-system
---

# MVP: Fase 3, telas em modo leitura

## Objetivo

Implementar as 7 telas do design v2 sobre a API de leitura já existente,
conforme [[meu-pdi/Tasks]] (Fase 3), sem fluxos de escrita.

## O que mudou

- **Telas** em `src/web/features/`:
  - Visão geral completa: KPIs com link para a tela de origem, pastas das
    trilhas, status por trilha, rosca, próxima 1:1, prazos e últimos
    feedbacks;
  - Competências: abas por pilar, filtro por trilha, busca e tabela com
    `LevelDots` em modo leitura e status sugerido quando o ciclo não define;
  - Trilhas (`/trilhas/:id`): pastas, níveis Júnior → Pleno → Sênior,
    detalhe, status por trilha e quadro Kanban sem botões de mover;
  - Planejamentos: calendário mensal, painel do dia, metas com filtro por
    estado e linha do tempo;
  - Reuniões 1:1: minicalendário, agenda semanal (seg–sex, 8h–18h),
    pauta e metas da próxima 1:1, histórico;
  - Feedbacks: filtros por 1:1 e por tipo, agrupados por reunião;
  - Projetos: pastas, lista e detalhe (descrição, imagens listadas, evidências).
- **Barra lateral** com as 7 telas e os contadores de `/api/resumo` (metas
  atrasadas, data da próxima 1:1).
- **Filtros e seleção na URL** (`useParametros`), como pede a Architecture §6.
- **Domínio:** `domain/datas.ts` (semana, mês, grade mensal, validação de
  data vinda da URL), reaproveitado por `aggregates.ts`. Projeto ganhou
  `descricao`, lida do texto livre do corpo da nota.
- **Componentes:** `Secao`, `TrilhaChip`, `EstadoConsulta`/`Vazio`/
  `AvisoArquivos`, `Legenda`; contagem em `SegmentedTabs` e `FilterChips`;
  `LevelDots` aceita "sem autoavaliação"; `classesEvento`, `LEGENDA_STATUS`
  e `ROTULO_STATUS_PROJETO` em `tones.ts`.
- **Portas:** `PDI_WEB_PORT` configura a porta do Vite; o Playwright sobe a
  fixture em 5183/5184 e não reaproveita mais um `npm run dev` no vault real.

## Problemas e decisões

- **Sem escrita nesta fase:** botões "Nova ação", "Nova meta", "Salvar
  feedback", "Transformar em meta", marcar pauta, mover card e editar
  autoavaliação ficaram fora da interface ("superfície sem fluxo sai da
  navegação"). Voltam na Fase 4.
- **Imagens de projeto:** só listadas pelo nome; servir e enviar dependem do
  [[ADR-004-imagens-de-projetos-como-anexos-no-vault]]. Evidências aparecem
  como texto; abrir no Obsidian é Fase 5.
- **Agenda semanal no fim de semana** abre na semana seguinte (como no design).
- **Divergências do protótipo resolvidas a favor das regras do artboard:**
  linhas não selecionadas sem opacidade (reprovaria contraste), sem padrão
  pontilhado nas capas de projeto (gradiente decorativo), status de projeto
  neutro (não há token de cor para ele).
- **Acessibilidade:** `aria-label` em `span` (contadores da barra lateral)
  trocado por texto `sr-only`; data da próxima 1:1 repetida em `sr-only`,
  porque o bloco de data é decorativo; áreas com rolagem horizontal
  (tabela, calendário, agenda) são `region` focáveis.
- **Revisão visual em 1440 px** corrigiu: terceira coluna de Reuniões caindo
  para baixo (bases somavam mais que os 1080 px úteis), sexta-feira da agenda
  atrás da rolagem, título de eventos curtos sumindo e trilhas em 4+1.

## Validação

No repositório de código, em 2026-10-11:

- `npm run check`: lint e typecheck sem erros, 63 testes Vitest passando;
- `npm run test:e2e`: 75 testes Playwright passando em 375, 768 e 1440 px,
  com axe sem violações e sem rolagem horizontal em todas as telas;
- `npm run build` sem erros;
- as 7 telas abertas contra o vault real (quase vazio) sem erro de render
  nem no console.

Não validado: tema escuro, workflow do GitHub Actions (sem remoto) e
qualquer escrita.

## Pendências encontradas

- O `.gitignore` ignora `/fixtures/` e `.env.example`, mas os testes, o
  `npm run dev:fixture`, o Playwright e o CI dependem da fixture, e o README
  manda copiar o `.env.example`. Decidir antes do commit inicial.

## Próximos passos

- Fazer o commit inicial (Fases 0–3).
- Fase 4: escrita com If-Match, escrita atômica e backup, começando por
  mover card e status.
