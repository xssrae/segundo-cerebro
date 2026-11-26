---
type: tasks
status: active
created: 2026-10-10
updated: 2026-11-26
tags:
  - meu-pdi
---

# Tasks

Fases 0, 1 e 2 implementadas em 2026-10-11 ([[2026-10-11-mvp-fases-0-1-2]]).
Fase 3 (telas em modo leitura) implementada em 2026-10-11 ([[2026-10-11-mvp-fase-3-telas]]).
Fase 4 (escrita) implementada em 2026-10-12 sobre o SQLite da
[[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]], com o MCP para os
agentes ([[2026-10-12-sqlite-e-mcp]]).
Plano reorganizado em 2026-10-11 após a aprovação do design v2 e do design
system v0.2: as telas do v1 (abas Plano e Trilha) saíram, e o design system
virou fase própria, antes das telas. Detalhes em [[meu-pdi/Architecture]]
§6.1 e [[ADR-005-design-system-em-tokens-css-e-componentes-proprios]].

## Em andamento

- [ ] Revisar o ADR-004 (imagens de projetos como anexos no vault)
- [ ] Revisar o ADR-005 (design system em tokens CSS e componentes próprios)
- [x] Arquivar a pasta `03 Areas/Carreira/PDI/` em `06 Arquivo/PDI em Markdown/` (item 6 da ADR-007), para agentes não editarem a cópia antiga — feito em 2026-11-26, após conferir pelo MCP que ciclos e trilhas estão no banco
- [ ] Conferir o PDI real no painel (`npm run dev`)
- [ ] Testar o MCP `meu-pdi` numa sessão do Claude Code no vault (aprovar o servidor do `.mcp.json` na primeira vez)
- [ ] Decidir se os blocos de estudo recorrentes da agenda entram na v1 ou ficam para depois (a leitura de `PDI/Agenda/` já existe e é opcional; falta a decisão de interface)
- [ ] Confirmar a v1 só com tema claro (exceção a [[CodingPreferences]]) ou desenhar a paleta escura no artboard Fundamentos; a Fase 1 foi implementada só com o tema claro
- [ ] Revisar e fazer o commit inicial em `C:\Projetos\meu-pdi` (Fases 0–3 estão no working tree, sem commit)
- [ ] Decidir o `.gitignore`: hoje ignora `.env.example`, do qual o README depende (`/fixtures/` saiu: a semente `tests/fixtures/pdi.json` precisa ir para o Git)
- [ ] Criar o repositório remoto no GitHub e confirmar o primeiro run do workflow de CI

## Próximas ações

### Fase 0 — Fundação do repositório

- [x] Inicializar Git em `C:\Projetos\meu-pdi` e o scaffold Vite + React 19 + TS com ESLint
- [x] Configurar Vitest, Playwright e `@axe-core/playwright`
- [x] Criar o workflow do GitHub Actions: lint, `tsc --noEmit`, Vitest, build e Playwright (ainda não executado: o repositório não tem remoto)
- [x] Criar `fixtures/vault/` com um ciclo, as trilhas T1–T5 e algumas ações de exemplo

### Fase 1 — Design system v0.2

- [x] Escrever `src/web/styles/tokens.css` com todos os tokens do artboard Fundamentos (cores, tipografia, raio, elevação)
- [x] Acrescentar os tokens ausentes no artboard: `trilha-N-tab`, `border-subtle`, `divider`, `text-on-ink-2`, `micro`, `radius-2xs`, `radius-full` e `pasta-*`
- [x] Mapear os tokens no Tailwind v4 via `@theme inline` e proibir hex em componentes (regra de lint ou revisão)
- [x] Criar as variantes `hover` condicionada a `(hover: hover) and (pointer: fine)` e o alvo de 44 px com `pointer: coarse`
- [x] Instalar Geist (400/500/600/700) e Geist Mono (500) via Fontsource, conferindo o nome do pacote no npm
- [x] Implementar `Button` (primário, secundário, suave, ícone; hover, foco, desabilitado)
- [x] Implementar `StatusPill` com as variantes `acao-status`, `meta-estado`, `feedback-tipo`, `prioridade` e `competencia-status`
- [x] Implementar `FilterChip` (ToggleGroup), `SegmentedTabs` (Tabs) e `Toast` sobre Radix
- [x] Implementar `LevelDots`, `SegmentBar`, `ProgressTime` e `Donut` em SVG, com rótulos acessíveis
- [x] Implementar `FolderCard`, `ActionCard`, `CalendarEvent` e `KpiCell`
- [x] Implementar `AppShell`, `Sidebar` (item ativo e contadores) e `PageHeader` com breadcrumb
- [x] Escrever `tones.ts` (enums de domínio → tokens) com teste que cobre todos os valores dos enums
- [x] Montar a rota `/_fundamentos` (só em DEV) reproduzindo o artboard com os componentes reais
- [x] Adicionar screenshots do `/_fundamentos` em 375, 768 e 1440 px e a checagem axe ao Playwright

### Fase 2 — Domínio e leitura

- [x] Escrever `src/domain/framework.ts` com as 18 competências e as 3 personas do guia
- [x] Escrever os tipos e schemas Zod do v2: Ciclo, Trilha, Ação (com `trilha`), Meta, Reunião, Feedback, Projeto e Bloco de agenda
- [x] Implementar `domain/metrics.ts` (próximo status, progresso, lacunas, KPIs e estado da meta progresso × tempo) com testes Vitest
- [x] Implementar `vault-repository.ts` para leitura de todas as entidades (cache por mtime, YAML inválido tolerado)
- [x] Criar o servidor Hono em 127.0.0.1 com checagem de Origin e as rotas GET, incluindo `/api/resumo` e `/api/agenda`
- [x] Criar a pasta `03 Areas/Carreira/PDI/` com o ciclo 2026.2 (Júnior → Pleno) e as trilhas T1–T5
- [ ] Preencher a autoavaliação real do ciclo 2026.2 pelo painel (Competências, lápis de cada linha)
- [ ] Registrar as primeiras ações, metas, 1:1s e feedbacks reais pelo painel (os do protótipo ficam só na semente de testes)

### Fase 3 — Telas em modo leitura

- [x] Visão geral: KPIs, pastas de trilhas, status por trilha, rosca, próxima 1:1, prazos e últimos feedbacks
- [x] Competências: abas por pilar, filtro por trilha, busca e tabela com `LevelDots`
- [x] Trilhas: pastas T1–T5, status por trilha e quadro Kanban da trilha selecionada
- [x] Planejamentos: calendário mensal, painel do dia, metas com filtro por estado e linha do tempo
- [x] Reuniões 1:1: agenda semanal, minicalendário, pauta, metas para revisar e histórico
- [x] Feedbacks: lista agrupada por 1:1 com filtros por reunião e tipo
- [x] Projetos: pastas, lista e detalhe com evidências e imagens listadas pelo nome (sem upload nem exibição: ADR-004)
- [x] Validar cada tela em 375, 768 e 1440 px, com o axe sem violações

### Fase 4 — Escrita (sobre o SQLite, ADR-007)

- [x] Banco `data/pdi.db` com `node:sqlite`, migrações por `user_version`, FKs e backup diário por `VACUUM INTO`
- [x] Importar o PDI real (2 ciclos, 5 trilhas) e gerar a semente de testes a partir do fixture
- [x] Serviços de escrita compartilhados (Zod, IDs, transação, `versao` + If-Match) e `POST/PATCH/DELETE /api/<entidade>`
- [x] Servidor MCP `meu-pdi` (5 ferramentas, sem exclusão) registrado no `.mcp.json` do vault
- [x] Mover card (Avançar e Voltar) com toast; erro e 409 recarregam os dados
- [x] Criar, editar e excluir ação (próximo `PDI-NN`), com marcos e evidências
- [x] Editar a autoavaliação e o status da competência
- [x] Criar, editar e excluir meta, 1:1 (com pauta), feedback e projeto; "Transformar em meta"
- [x] Criar e editar trilhas
- [x] Axe em todos os diálogos de edição, em 375, 768 e 1440 px
- [ ] Atualização otimista com rollback ao mover card (hoje: desabilita os botões até gravar)
- [ ] Marcar itens da pauta e marcos direto na tela, sem abrir a edição
- [ ] Avisar ao salvar uma trilha que deixa competência sem trilha (hoje só a dica no formulário)
- [ ] E2E de escrita (criar → avançar → concluir, conflito 409) com um servidor isolado por teste; hoje coberto no Vitest
- [ ] Interface para blocos de estudo da agenda (já gravam pela API e pelo MCP)

### Fase 5 — Integração com o vault

- [ ] Painel lateral da ação com corpo, marcos e evidências
- [ ] Resolver wikilinks de evidência e abrir via `obsidian://`
- [ ] Ligar "Guia de carreira" da barra lateral à nota [[Carreira em Engenharia de Software]] via `obsidian://`
- [ ] Projetos: upload de imagens (depois de revisar o ADR-004, que ainda assume `_anexos/` no vault; com o SQLite, as imagens iriam para `data/anexos/`)

### Depois da v1

- [ ] Desenhar a tela de Evidências; até lá, o item fica fora da barra lateral
- [ ] Desenhar busca, Notificações e Configurações antes de expô-las na interface
- [ ] Tema escuro, se não entrar antes da Fase 1
- [ ] Arrastar e soltar no quadro (dnd-kit), como complemento aos botões

## Concluídas

- [x] Design inicial do painel aprovado (2026-10-10)
- [x] System design e ADRs propostos (2026-10-10)
- [x] ADR-001, ADR-002 e ADR-003 aceitos (2026-10-11)
- [x] Design v2: 7 telas + Fundamentos do design system (2026-10-11)
- [x] Design v2 e design system v0.2 aprovados (2026-10-11)
- [x] Auditoria das telas contra os tokens do artboard Fundamentos (2026-10-11)
- [x] Planejamento reorganizado pelo design aprovado e ADR-005 proposto (2026-10-11)
- [x] Fases 0, 1 e 2 implementadas e validadas localmente (2026-10-11)
- [x] Fase 3 (7 telas em modo leitura) implementada e validada localmente (2026-10-11)
- [x] ADR-007 aceito: dados em SQLite e agentes pelo MCP (2026-10-12)
- [x] Fase 4 (escrita) implementada sobre o SQLite e validada localmente (2026-10-12)
