---
type: architecture
status: active
created: 2026-10-10
updated: 2026-10-12
tags:
  - react
  - vite
  - hono
  - sqlite
  - mcp
---

# Arquitetura do meu-pdi

> Estado em 2026-10-12: **Fases 0 a 4 implementadas** em
> `C:\Projetos\meu-pdi`. A Fase 4 (escrita) foi feita sobre o SQLite da
> [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]], que substituiu as
> notas Markdown da ADR-002. A integração com o Obsidian (Fase 5) continua
> como desenho; trechos não implementados estão marcados como *planejado*.
> Sessões: [[2026-10-11-mvp-fases-0-1-2]], [[2026-10-11-mvp-fase-3-telas]],
> [[2026-10-12-sqlite-e-mcp]].

## Resumo

Painel local para gerenciar o Plano de Desenvolvimento Individual com base em
[[Carreira em Engenharia de Software]]. É uma SPA React servida por um
processo Node local, que lê e grava os dados do PDI num **banco SQLite local**
(`data/pdi.db`, no repositório e fora do Git). Tudo é criado, editado e
excluído pelo painel. Agentes de IA acessam os mesmos dados pelo **servidor
MCP** `meu-pdi`, que usa as mesmas regras de gravação. Não há autenticação nem
nuvem.

Decisões: [[ADR-001-spa-local-com-api-node]],
[[ADR-002-dados-do-pdi-em-markdown-no-vault]] (substituída),
[[ADR-003-framework-de-competencias-versionado-no-codigo]],
[[ADR-004-imagens-de-projetos-como-anexos-no-vault]] (proposto),
[[ADR-005-design-system-em-tokens-css-e-componentes-proprios]] (proposto),
[[ADR-006-dados-do-pdi-em-sqlite-local]] (rejeitada; o desenho do banco foi
retomado pela ADR-007),
[[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]].

## 1. Requisitos

### Funcionais (design aprovado em 2026-10-10)

| # | Requisito | Origem no design |
|---|-----------|------------------|
| F1 | Quadro de ações com 4 status: Não iniciado, Em andamento, Em revisão, Concluído | aba Plano de ação |
| F2 | Avançar e voltar ação de status; criar ação | botões do card e "Nova ação" |
| F3 | Filtrar ações por pilar (comportamental, ferramentas, técnica) | chips "Pilar" |
| F4 | Marcos por ação, com progresso calculado | barra "Marcos 3/5" |
| F5 | Indicadores: total, em andamento, progresso do ciclo e competências abaixo da meta | 4 cards do topo |
| F6 | Mapa de 18 competências com nível atual (autoavaliação), meta e texto esperado no nível-alvo | aba Competências |
| F7 | Trilha Júnior → Pleno → Sênior com nível atual e próximo | aba Trilha de carreira |
| F8 | Evidências: vincular uma ação a notas do vault (projetos, sessões) | item Evidências (fase 3) |
| F9 | Check-ins com a liderança | item Check-ins (fase 3) |

**Design v2 (aprovado em 2026-10-11)**: 7 telas + design system v0.2.
Substitui o quadro na tela inicial e redefine "Trilha"; as abas Plano de
ação e Trilha de carreira do v1 deixam de existir como telas. Requisitos que
mudam o modelo:

| # | Requisito | Tela |
|---|-----------|------|
| F10 | Trilha = pasta temática (T1…T5) com quadro Kanban próprio; cada ação pertence a uma trilha | Trilhas |
| F11 | Competência ↔ Trilha N:N; toda competência em ≥ 1 trilha | Competências, Trilhas |
| F12 | Status editável por competência (Não iniciada, Em evolução, Na meta) além do nível | Competências |
| F13 | Meta criada numa 1:1, ligada a uma trilha, com prazo; estado No ritmo / Em risco / Atrasada / Concluída calculado por progresso × tempo | Planejamentos |
| F14 | Calendário mensal e linha do tempo com 1:1s, prazos de metas e de ações | Planejamentos |
| F15 | Reunião 1:1 com data, horário, pauta (checklist) e histórico | Reuniões 1:1 |
| F16 | Agenda semanal com 1:1s, prazos e blocos de estudo recorrentes | Reuniões 1:1 |
| F17 | Feedback ligado a uma 1:1 e a uma competência; pode virar meta | Feedbacks |
| F18 | Projeto em pastas, ligado a trilhas e a evidências do vault, com até 6 imagens (a 1ª é a capa) | Projetos |
| F19 | Resumo: KPIs, trilhas, status por trilha, próxima 1:1, prazos e feedbacks recentes | Visão geral |

### Não funcionais

- **Usuária única, uso local.** Volume: dezenas de ações por ciclo, 18
  competências, poucos check-ins. Escala não é um problema.
- **Dados acessíveis por agentes de IA sem passar pela interface**: pelo MCP
  `meu-pdi`, com a mesma validação do painel
  ([[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]). Até 2026-10-12 o
  requisito era "legíveis e editáveis no Obsidian", atendido por notas
  Markdown; a leitura no Obsidian foi trocada pela edição só pelo painel.
- **Nunca perder dado:** transação por gravação, detecção de conflito entre o
  painel e os agentes (`versao` + `If-Match`) e backup diário.
- **Custo zero e nenhuma infraestrutura** para manter.
- **Acessível e responsivo:** validação em 375, 768 e 1440 px, conforme
  [[CodingPreferences]].

### Restrições

- Uma pessoa desenvolvendo nas horas livres; usar a stack já dominada
  ([[CurrentStack]]): React 19, TypeScript, Vite, Tailwind, Radix, Vitest e
  Playwright.
- O vault não é repositório de código ([[AGENTS]]): o código fica em
  `C:\Projetos\meu-pdi` e o vault guarda apenas dados e contexto.
- O banco **não está versionado em Git** e fica fora de pastas sincronizadas
  (sincronizar um SQLite aberto corrompe o arquivo). A proteção contra perda
  de dado é o backup diário em `data/backups/`; ver a seção 8.

## 2. Visão geral

```mermaid
flowchart LR
    subgraph Browser
        UI[SPA React<br/>rotas · formulários]
        Q[TanStack Query<br/>cache · invalidação]
        D1[domain/<br/>regras puras]
    end
    subgraph Node local 127.0.0.1
        API[Hono API]
        SV[servicos.ts<br/>Zod · IDs · transação · versão]
        REPO[repositorio.ts<br/>linhas → domínio]
        D2[domain/<br/>mesmo código]
    end
    subgraph Processo MCP stdio
        MCP[mcp.ts<br/>5 ferramentas]
    end
    DB[(data/pdi.db<br/>SQLite WAL)]
    AG[Agentes IA] <--> MCP
    UI --> Q --> API --> SV --> DB
    API --> REPO --> DB
    MCP --> SV
    MCP --> REPO
    UI -. obsidian:// .-> OBS[Obsidian]
```

- **Um processo, uma porta.** Em produção, `npm start` sobe o Hono (via
  `tsx`), que serve o build estático do Vite e a rota `/api`. Em
  desenvolvimento, `npm run dev` sobe a API com `node --watch --import tsx`
  (porta 5174) e o Vite (5173), que faz proxy de `/api`. `npm run dev:e2e`
  usa um banco em memória com a semente do protótipo.
- **O MCP é um segundo processo** (`npm run mcp`, stdio), iniciado pelo
  cliente do agente. Abre o mesmo `pdi.db`; o WAL com `busy_timeout`
  serializa as gravações dos dois processos.
- **`domain/` é compartilhado** entre cliente e servidor: tipos, framework de
  competências e regras de cálculo, sem dependência de React nem de Node.
- **O framework de competências é estático e versionado no código**
  ([[ADR-003-framework-de-competencias-versionado-no-codigo]]). Só os dados da
  usuária ficam no banco.

## 3. Estrutura do repositório

Um único pacote, sem monorepo:

```
meu-pdi/
├─ src/
│  ├─ domain/                 # compartilhado, 100% testável com Vitest
│  │  ├─ types.ts             # enums e entidades: Ciclo, Trilha, Acao, Meta, Reuniao...
│  │  ├─ framework.ts         # 18 competências + 3 personas (do guia)
│  │  ├─ schemas.ts           # Zod: entrada das escritas e parâmetros da API
│  │  ├─ metrics.ts           # progresso, lacunas, estado da meta, próximo ID
│  │  ├─ datas.ts             # semana, mês, grade mensal, validação de datas
│  │  └─ aggregates.ts        # visões, /api/resumo e /api/agenda (puras)
│  ├─ server/
│  │  ├─ index.ts             # @hono/node-server, bind 127.0.0.1, estáticos, log
│  │  ├─ app.ts               # rotas /api encadeadas (AppType para hono/client)
│  │  ├─ config.ts            # ambiente (.env), banco, hosts e origens permitidos
│  │  ├─ seguranca.ts         # Host, Origin, JSON em escrita, nosniff
│  │  ├─ repositorio.ts       # leituras: linhas → entidades do domínio
│  │  ├─ servicos.ts          # escritas: Zod, IDs, transação, versão, backup
│  │  ├─ erros.ts             # erros esperados → 400/404/409 ou isError no MCP
│  │  ├─ mcp.ts · mcp-stdio.ts # servidor MCP e sua entrada por stdio
│  │  └─ db/                  # conexão node:sqlite, migrações, gravação, semente, backup
│  └─ web/
│     ├─ main.tsx · router.tsx
│     ├─ api/                 # cliente tipado (hono/client) + hooks Query
│     ├─ components/          # design system: Button, StatusPill, FolderCard...
│     │  ├─ tones.ts          # domínio → classes de token (único lugar)
│     │  └─ charts/           # Donut, SegmentBar, ProgressTime (SVG)
│     ├─ layout/              # AppShell, Layout, Sidebar, PageHeader
│     ├─ features/            # 7 telas: visao-geral, competencias, trilhas,
│     │                       #   planejamentos, reunioes, feedbacks, projetos
│     │  └─ edicao/           # diálogo genérico de entidade + formulários
│     ├─ useParametros.ts     # filtros e seleção na URL
│     ├─ dev/Fundamentos.tsx  # rota /_fundamentos, só em DEV
│     ├─ format.ts            # datas em pt-BR
│     └─ styles/              # tokens.css (ADR-005) + index.css (ponte Tailwind)
├─ tests/e2e/                 # Playwright + axe em 375/768/1440, baselines locais
├─ tests/fixtures/pdi.json    # semente: dados do protótipo aprovado, para dev e testes
└─ data/                      # pdi.db e backups/ (fora do Git)
```

## 4. Modelo de dados

### No SQLite (fonte da verdade)

Um arquivo, `data/pdi.db`, aberto com `journal_mode=WAL`, `foreign_keys=ON`,
`busy_timeout=5000` e `synchronous=NORMAL`. O esquema é o da
[[ADR-006-dados-do-pdi-em-sqlite-local]] (implementado na migração 1 de
`server/db/migracoes.ts`, aplicada conforme `PRAGMA user_version`): uma tabela
por entidade, e o que era lista na nota vira tabela filha com `ordem`
(marcos, evidências, pauta, `meta_acao`, `trilha_competencia`,
`projeto_trilha`, `projeto_imagem`, `projeto_evidencia`, autoavaliação).
`CHECK`, `NOT NULL` e chaves estrangeiras impedem que dado inválido entre.

| Entidade | Campos | Relações (FK) | Derivado (nunca gravado) |
|----------|--------|---------------|--------------------------|
| Ciclo | `id`, `inicio`, `fim`, `nivelAtual`, `nivelAlvo`, `autoavaliacao: {slug: {nivel, status}}` | — | competências na meta, lacunas |
| Trilha | `id` (T1…), `nome`, `descricao`, `cor` (1–5 → token `trilha-N`), `ordem`, `competencias: [slug]` | N:N com competência | % concluído, contagem por status |
| Ação | `id` (PDI-NN), `titulo`, `ciclo`, `trilha`, `competenciaId`, `status`, `prioridade`, `prazo?`, `marcos`, `evidencias` | ciclo e trilha (`RESTRICT`), 0..1 meta | progresso de marcos |
| Meta | `id` (M-NN), `titulo`, `trilha`, `reuniao` (data da 1:1 de origem), `feedback?`, `criada`, `prazo`, `acoes: [PDI-NN]`, `progressoManual?`, `concluidaEm?` | trilha e 1:1 (`RESTRICT`), feedback (`SET NULL`), ações (cascata) | progresso (ações ou manual), tempo decorrido, estado |
| Reunião 1:1 | `data` (é a chave), `inicio`, `fim`, `tema?`, `status` (agendada, realizada, cancelada), `pauta` | gera metas e feedbacks; remarcar leva tudo junto (`ON UPDATE CASCADE`) | "em N dias", contagens |
| Feedback | `id` (FB-NN), `reuniao`, `tipo` (reconhecimento, melhoria, insight), `competenciaId`, `meta?`, `texto` | 1:1 (`RESTRICT`), meta (`SET NULL`) | trilha (via competência) |
| Projeto | `id` (slug), `projeto` (nota em `02 Projetos/`), `pasta`, `descricao`, `trilhas`, `status` (ativo, design, andamento, plano), `imagens` (máx. 6), `evidencias` | N trilhas | sigla, contagem de evidências |
| Bloco de agenda | `id` (slug), `titulo`, `diaSemana`, `inicio`, `fim`, `de`, `ate?`, `meta?` | 0..1 meta (`SET NULL`) | ocorrências da semana |

Toda entidade tem `versao`, um inteiro incrementado a cada gravação, usado
para concorrência otimista. Quem muda junto por cascata ou `SET NULL` (a meta
que perde uma ação excluída, por exemplo) também ganha versão nova.

Regras:

- **IDs sequenciais** (`PDI-NN`, `M-NN`, `FB-NN`, `T<n>`) e slugs de projeto
  e bloco são gerados pelo servidor, dentro da transação, nunca pelo cliente.
  Ciclo e 1:1 têm chave escolhida pela usuária (`2026.2`, a data).
- **As competências ficam no código**
  ([[ADR-003-framework-de-competencias-versionado-no-codigo]]): o
  `competenciaId` é validado pelo Zod, não por FK.
- **Feedback ↔ meta** é gravado dos dois lados ("Transformar em meta"); ao
  ligar ou desligar um lado, o outro acompanha na mesma transação.
- **Evidências continuam como alvos de wikilink** do vault
  (`noctus/Architecture`), para abrir no Obsidian via `obsidian://` (Fase 5).
- **Progresso da meta**: `progressoManual`, se houver; senão a média do
  progresso das ações ligadas (ação concluída = 100%; senão marcos feitos /
  total), arredondada só no final.
- **Estado da meta é calculado**: concluída se progresso = 100; atrasada se
  hoje > prazo; em risco se progresso < tempo decorrido − 25 p.p.; senão, no
  ritmo. O limiar fica em `domain/metrics.ts`.
- **"Preparar pauta"** na agenda é derivado (17:00 do dia anterior a cada
  1:1), não é entidade.
- **Status da competência é manual** (F12), mas a UI sugere "Na meta" quando o
  nível atinge a meta.

### No código (`domain/types.ts`)

As entidades do domínio são as mesmas da tabela, em camelCase, com
`versao: number` (interface `Versionado`). O repositório converte as linhas
(snake_case) nelas; os schemas de entrada de `domain/schemas.ts` validam a
entidade inteira, sem `id` gerado nem `versao`, e recusam campos
desconhecidos.

## 5. API (Hono + Zod, tipada ponta a ponta via `hono/client`)

| Método | Rota | Uso |
|--------|------|-----|
| GET | `/api/ciclo` | ciclo atual + autoavaliação |
| GET | `/api/trilhas` · `/:id` | trilhas com resumo por status |
| GET | `/api/acoes?ciclo=&trilha=` · `/:id` | ações com `progresso` e a `meta` derivada |
| GET | `/api/metas` · `/:id` | metas com `progresso`, `tempoDecorrido` e `estado` |
| GET | `/api/reunioes` · `/:data` | 1:1s com pauta |
| GET | `/api/feedbacks?reuniao=&tipo=` | feedbacks |
| GET | `/api/projetos` | projetos |
| GET | `/api/agenda?de=&ate=` | agrega 1:1s, prazos de metas e ações, blocos e "preparar pauta" |
| GET | `/api/resumo` | KPIs da Visão geral e contadores da barra lateral |
| POST | `/api/<entidade>` | cria; responde 201 com a entidade e `ETag` |
| PATCH | `/api/<entidade>/:chave` | altera os campos enviados; exige `If-Match` |
| DELETE | `/api/<entidade>/:chave` | exclui; `If-Match` opcional |
| GET | `/api/evidencias/resolver?nome=` | *planejado* (Fase 5) |
| POST/DELETE | `/api/projetos/:id/imagens` | *planejado* ([[ADR-004-imagens-de-projetos-como-anexos-no-vault]]) |

`<entidade>` é `ciclos`, `trilhas`, `acoes`, `metas`, `reunioes`,
`feedbacks`, `projetos` ou `blocos`. As escritas são genéricas porque as
regras ficam em `servicos.ts`, compartilhado com o MCP.

`/api/agenda` e `/api/resumo` são **leituras agregadas**: o calendário, a
agenda e a tela inicial fazem uma requisição em vez de cinco, e as regras
de agregação ficam em `domain/aggregates.ts`, testadas uma vez.

Listas respondem `{ itens }`. A data de referência é a local; `PDI_HOJE` a
fixa em testes.

- **Concorrência:** `PATCH` sem `If-Match` responde **428**; com versão
  antiga, **409** com `versaoAtual`, e nada é gravado. O caso real é o painel
  aberto enquanto um agente grava pelo MCP.
- **Erros esperados** (`ErroServico`): dado inválido → 400 com todas as
  mensagens do Zod; inexistente → 404; chave repetida ou versão antiga → 409;
  exclusão que deixaria órfãos (trilha com ações, 1:1 com feedbacks, ciclo com
  ações) → 409 com o motivo.
- **Transação:** cada gravação roda em `BEGIN IMMEDIATE`; as FKs entre meta e
  feedback são conferidas no `COMMIT`.
- **Segurança local** (implementada em `server/seguranca.ts`, com testes):
  - bind só em `127.0.0.1`;
  - `Host` precisa ser `127.0.0.1`/`localhost` na porta do app, o que bloqueia
    DNS rebinding;
  - rejeita requisições cujo `Origin` não seja o próprio app, o que bloqueia
    sites tentando chamar `localhost`;
  - escrita exige `Origin` presente e `Content-Type: application/json`;
  - respostas com `X-Content-Type-Options: nosniff` e `Cache-Control: no-store`;
  - IDs validados por regex nas leituras, e chaves sempre como parâmetro do
    SQL, nunca concatenadas.
- **Configuração** só no servidor: `PDI_DB`, `PDI_SEMENTE`, `PDI_PORT` e
  `PDI_HOJE` em `.env` (lido com `process.loadEnvFile`), nunca como `VITE_*` ([[Vite - Variáveis VITE são públicas no navegador]]).

### 5.1 MCP (agentes de IA)

`server/mcp.ts`, transporte stdio (`@modelcontextprotocol/sdk`), registrado no
`.mcp.json` do vault. Ferramentas: `pdi_resumo`, `pdi_listar` (com filtro por
igualdade de campos), `pdi_obter`, `pdi_criar` e `pdi_atualizar` (exige a
`versao` lida). **Excluir só pelo painel.** Erros esperados voltam como
resultado com `isError`, para o agente corrigir e tentar de novo. A descrição
das ferramentas lista os campos de cada entidade e os IDs de competência.

## 6. Frontend

- **Rotas** (React Router, já usado em [[raeccoon-dev]]), conforme o design
  v2:
  - `/` (Visão geral)
  - `/competencias?pilar=&trilha=`
  - `/trilhas/:id` (pasta selecionada + Kanban)
  - `/planejamentos?mes=2026-10&dia=`
  - `/projetos?pasta=&projeto=`
  - `/feedbacks?reuniao=&tipo=`
  - `/reunioes?semana=2026-10-12`
  - `/_fundamentos` (catálogo do design system, só em desenvolvimento)

  Filtros e seleção ficam na URL: a visão é compartilhável e sobrevive ao
  reload.
- **Design system:** ver a seção 6.1.
- **Estado do servidor:** TanStack Query, com `refetchOnWindowFocus` ligado.
  Ao voltar para a janela, o painel mostra o que um agente gravou pelo MCP.
  Toda escrita invalida todas as consultas, porque as telas cruzam entidades.
- **Edição:** o botão primário de cada tela cria; o lápis abre o mesmo
  diálogo em modo edição, com "Excluir" (confirmação em duas etapas). O
  diálogo (`features/edicao/DialogoEntidade.tsx`) cuida do envio, do erro do
  servidor e do toast; cada formulário só declara campos e corpo.
- **Mover card de status:** PATCH com a versão do card → toast. Em erro ou
  409: toast de erro e os dados recarregados. Os botões Avançar e Voltar são
  acessíveis por teclado; atualização otimista e arrastar e soltar (dnd-kit)
  ficam para depois.
- **KPIs, lacunas e progresso** são derivados em `domain/metrics.ts` e nunca
  gravados. Não existe contador para dessincronizar.
- **Error Boundary** na raiz e por feature.
- **Nível atual:** o design v2 já mostra Júnior → Pleno, alinhado a
  [[Quem sou eu]]. O app lê o nível do ciclo, então a fonte é o banco.

### 6.1 Design system (v0.2, [[ADR-005-design-system-em-tokens-css-e-componentes-proprios]])

**Fonte da verdade:** o artboard Fundamentos, na página "Design system" do
Artifact "Meu PDI — Dashboard". As 7 telas são exemplos de uso. Quando uma
tela diverge de um token, vale o token.

**Implementação (2026-10-11):**

- `tokens.css` declara as cores em `:root` com os nomes do artboard; raio,
  sombra e fontes ficam em `@theme static`, e um `@theme` zera as paletas e
  escalas padrão do Tailwind (`--color-*: initial` etc.). Só existem as
  classes do design system.
- `index.css` expõe as cores com `@theme inline` em nomes curtos
  (`bg-shell`, `text-ink-2`, `bg-status-doing-bg`, `bg-trilha-3-tab`...),
  define a escala tipográfica como utilitários `type-display…type-mono`
  (mais `type-micro` 11/500 e `type-kpi` 28/600) e redefine `hover:` para
  `(hover: hover) and (pointer: fine)`. Alvo de toque usa `pointer-coarse:`.
- O ESLint recusa hex literal em `src/web/**` (`no-restricted-syntax`), e um
  teste de `tones.ts` confere que toda classe usada existe no tema.
- Componentes implementados: todos os da tabela abaixo, mais
  `competencia-status` no `StatusPill`, `ToastVisual` (para o catálogo) e
  `ErrorBoundary`. Ícones de `lucide-react`.

**Tokens** (`src/web/styles/tokens.css` → Tailwind v4):

| Grupo | Tokens | Uso |
|-------|--------|-----|
| Superfícies | `bg-ground` `#E9E7E1`, `bg-shell` `#F4F3EF`, `bg-panel` `#FBFAF8`, `bg-card` `#FFFFFF`; `border` `#E6E4DE`, `border-strong` `#DEDBD3` | Camadas quentes: fundo → shell → painel → card |
| Texto | `text-1` `#1A1A17`, `text-2` `#4A4842`, `text-3` `#6B6962` | Tinta, secundário, legenda |
| Acento e alerta | `accent` `#2F6B4F`, `accent-strong` `#1F4A36`, `alert` `#C2321F` | Sálvia para marca e progresso; vermelho só para "hoje" e atraso |
| Status de ação | pares `status-{todo,doing,review,done}-{bg,fg}`; séries `chart-{todo,doing,review,done}` | Pílula usa o par; gráfico usa a série (azul, laranja, roxo, verde, validados para daltonismo) |
| Estado de meta | `meta-{ritmo,risco,atrasada,concluida}-{bg,fg}` | Planejamentos, cards |
| Prioridade | `prio-{alta,media,baixa}-{bg,fg}` | Card de ação |
| Trilhas | `trilha-{1..5}-{bg,tab,fg}` | Identidade: pasta, chip, prazo de meta |
| Pilar | `pilar-{comp,ferr,tec}` | Ponto do pilar nas competências |
| Feedback | `fb-{reconhecimento,melhoria,insight}-{bg,fg}` | Tipo de feedback |
| Tipografia | `display` 40/700, `h1` 28/700, `h2` 18/600, `title` 15/600, `body` 14/400·1.5, `small` 13, `caption` 12, `mono` Geist Mono 12/500 | Geist via Fontsource |
| Raio | `xs` 6, `sm` 8, `md` 10, `lg` 12, `xl` 16, `2xl` 20 | Botão e input `md`, card `xl`, shell `2xl` |
| Elevação | `shadow-1` (card), `shadow-2` (toast), `ring` 2 px tinta (selecionado) | |
| Espaço | grade de 4 px do Tailwind (`space-1…7` = `1…7`) | Sem escala customizada |

**Tokens que faltam no artboard** e entram no código (auditoria de
2026-10-11):

- `trilha-N-tab`: o tom 2 da aba da pasta. As telas usam esse tom, mas o
  artboard só lista corpo e texto.
- `border-subtle` `#E3E0D9`: divisórias do shell, 16 usos em 8 telas.
- `divider` `#EEECE7`: linhas de tabela e lista.
- `text-on-ink-2` `#CFCCC4`: texto secundário sobre o card escuro da
  próxima 1:1.
- `micro` 11/500: badges, eventos de calendário e rótulos mono, 39 usos.
- `radius-2xs` 4 e `radius-full`: segmentos de barra e pílulas.

**Divergências resolvidas a favor do token:**

| Encontrado nas telas | Resolução |
|----------------------|-----------|
| Três vermelhos: `#C2321F`, `#AE2A1F` e `#B4281E` (Visão geral) | Preenchimento usa `alert`; texto usa `meta-atrasada-fg`. `#B4281E` sai. |
| `h2` de seção em 17 px | Passa a `h2` (18 px) |
| Subtítulo de página em `#5E5C55` | Passa a `text-2` |
| Datas passadas em `#8A877F` (3,4:1) e cinza `#A8A59D` (2,5:1) usados como texto | `text-3` para texto. Os tons claros ficam só em pontos e bordas. |
| Seis tons pastel nas pastas de Projetos, fora dos tokens | Tokens `pasta-*` próprios, sem reutilizar cores de trilha (regra "cor de trilha só identifica trilha") |
| FolderCard do artboard com azul `#DFEBF7`/`#CBDDF0` ≠ T3 | Usar `trilha-3` |
| Busca da sidebar: `text-3` sobre `#EAE8E2` (4,48:1) | Quando a busca voltar, o fundo do campo deve garantir 4,5:1 |

**Componentes** (`src/web/components/`, um arquivo por componente):

| Componente | Base | Variantes e regras | Telas |
|------------|------|--------------------|-------|
| `Button` | `<button>`/`<a>` | primário, secundário, suave, ícone. Estados: hover (só `(hover: hover) and (pointer: fine)`), foco `outline 2px`, desabilitado. Altura 40, ou 44 com `pointer: coarse`. **Um primário por tela, no topo à direita.** | todas |
| `StatusPill` | `<span>` | `acao-status`, `meta-estado`, `feedback-tipo`, `prioridade`; sempre ponto + texto | todas |
| `FilterChip` | `ToggleGroup` (Radix) | ativo em tinta, inativo com contorno; min 32 px | Planejamentos, Projetos, Feedbacks |
| `SegmentedTabs` | `Tabs` (Radix) | trilho `#EFEEE9`, aba ativa `bg-card` + sombra | Competências |
| `Toast` | `Toast` (Radix) | sucesso e erro; `role="status"`, `shadow-2` | ações de escrita |
| `LevelDots` | SVG ou spans | atual (cheio), meta (contorno), acima (cinza); clicável para autoavaliar, com `aria-label` | Competências |
| `SegmentBar` | flex | barra empilhada com 2 px entre segmentos; `title` e rótulo acessível por segmento | Visão geral, Trilhas |
| `ProgressTime` | div + marcador | progresso da meta com traço no tempo decorrido | Planejamentos |
| `Donut` | SVG | séries `chart-*`; `role="img"` com os valores no `aria-label` | Visão geral |
| `FolderCard` | `<a>`/`<button>` | aba (tom 2) + corpo (tom 1); selecionado = `ring` | Trilhas, Projetos, Visão geral |
| `ActionCard` | `<article>` | Avançar e Voltar como botões com `aria-label` "Mover PDI-NN para …" | Trilhas |
| `CalendarEvent` | `<span>`/`<button>` | 1:1 em tinta; prazo de meta na cor da trilha; prazo de ação com contorno | Planejamentos, Reuniões |
| `KpiCell` | `<a>` | número, rótulo, linha de apoio em mono; leva à tela de origem | Visão geral |
| `AppShell`, `Sidebar`, `PageHeader` | layout | Sidebar com item ativo `bg-card` + sombra e contadores (metas atrasadas, próxima 1:1) vindos de `/api/resumo`; breadcrumb no header | todas |

`tones.ts` é o único lugar que traduz enums do domínio em tokens. Nenhuma
tela escolhe cor diretamente.

**Regras do artboard (06), aplicadas em revisão de código:**

- cor de trilha só para identidade, e cor de status só para estado;
- cor nunca é o único sinal;
- números (KPIs, %, lacunas) são derivados, nunca gravados;
- sem gradientes decorativos;
- sem texto colorido com a cor da série do gráfico.

**Itens do protótipo sem fluxo na v1** ficam fora da navegação, conforme
[[CodingPreferences]]: "Superfície sem fluxo utilizável sai da navegação".

- Evidências ("em breve"), sino de Notificações, busca da sidebar com o
  atalho `/` e Configurações: ocultos até terem tela e comportamento.
- "Guia de carreira" ganha fluxo barato e fica: abre
  [[Carreira em Engenharia de Software]] via `obsidian://`.

**Tema:** a v1 tem só o tema claro. A estrutura de tokens aceita
`[data-theme="dark"]`, mas a paleta escura ainda precisa ser desenhada.

## 7. Fluxos principais

**Avançar uma ação**

```
Card "Avançar" → useEscrita.mutate({op: 'atualizar', entidade: 'acoes', chave, versao, patch: {status}})
  ├─ PATCH /api/acoes/PDI-01  If-Match: "versao"
  │    └─ servicos: backup do dia → BEGIN IMMEDIATE → lê → compara versao
  │                 → mescla e valida (Zod) → grava linha e filhos → COMMIT
  ├─ 200: toast "PDI-01 movida para Em revisão"; invalida as consultas
  └─ 409/erro: toast de erro; invalida as consultas
```

**Gravação feita por um agente:** o MCP chama os mesmos serviços. Nada é
empurrado para o painel; no próximo foco da janela, o Query refaz os GETs.

## 8. Escala e confiabilidade

- **Carga estimada:** dezenas a centenas de linhas. Ler tudo a cada GET leva
  milissegundos; não há cache nem índice além dos básicos.
- **Disponibilidade:** o app só existe enquanto o processo local roda. O MCP
  não depende do painel: abre o banco sozinho.
- **Backup:** na primeira gravação do dia, `VACUUM INTO` gera
  `data/backups/pdi-AAAA-MM-DD.db`, um snapshot consistente; ficam os 14 mais
  recentes. Restaurar = parar o servidor e copiar o snapshot sobre o
  `pdi.db`. A pasta de backups (não o banco aberto) pode ir para a nuvem.
- **Migrações:** um banco com `user_version` maior que o do código é recusado
  na abertura, em vez de ser lido errado.
- **Falhas tratadas:**
  - dado inválido: 400 com a mensagem de cada campo, exibida no formulário;
  - registro inexistente: 404;
  - conflito de versão ou exclusão bloqueada: 409 com o motivo;
  - erro inesperado: 500 sem stack para o cliente, com log no servidor.
- **Observabilidade:** log estruturado no console do servidor (método, rota,
  status, duração). Para app local, isso basta.

## 9. Trade-offs

| Alternativa | Por que não agora |
|-------------|-------------------|
| Full-stack como o [[rayo-cozy-space]] (TanStack Start + PostgreSQL + Better Auth) | Banco, migrações, auth e deploy para uma usuária só. Os dados ficariam presos fora do vault. |
| Módulo dentro do Rayo, que já tem Kanban e habilidades | Acopla o PDI ao ciclo de vida e ao modelo do Rayo; o PDI pede integração com o vault, que o Rayo não tem. |
| SPA pura com `localStorage`/IndexedDB | Mais simples de todas, mas os dados ficam presos a um navegador, sem backup nem acesso pelo Obsidian ou por agentes. |
| SPA com File System Access API gravando direto no vault | Sem servidor, porém só funciona em Chromium, pede permissão a cada sessão e torna a escrita atômica e os testes E2E mais difíceis. |
| Plugin do Obsidian | Integração máxima, mas exige aprender a API de plugins e prende o design aprovado dentro do Obsidian. Não vira projeto de portfólio independente. |
| Obsidian Bases sobre o frontmatter | Zero código, mas não reproduz o painel e dependia dos dados em notas; com o SQLite deixou de ser opção. |

| Notas Markdown no vault ([[ADR-002-dados-do-pdi-em-markdown-no-vault]]) | Implementado até a Fase 3 e substituído em 2026-10-12: criar dados exigia arquivos à mão, havia arquivos demais e a escrita em texto compartilhado com o Obsidian era o maior risco do projeto ([[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]). |
| Um único `pdi.yaml` no vault | Editável por qualquer agente sem configuração, mas sem integridade referencial nem transação; um erro de indentação quebra o PDI inteiro. |

**Custo da escolha:** o PDI deixa de ser legível no Obsidian, e agentes sem o
MCP registrado não o enxergam. Se a leitura no Obsidian fizer falta, um
export somente leitura resolve sem voltar a ler de lá (seção 11).

## 10. Testes

Em 2026-10-12: 80 testes Vitest e 87 Playwright.

- **Vitest, `domain/`:** próximo status, progresso, lacunas por nível, KPIs e
  agregados.
- **Vitest, `server/`**, cada teste com um banco `:memory:` novo e a semente:
  - leitura de todas as entidades e ordem numérica de IDs;
  - criação com IDs e padrões, referências inexistentes, campos
    desconhecidos, chave repetida;
  - atualização com mescla, conflito de versão sem gravar, remarcação de 1:1
    em cascata, autoavaliação por competência, vínculo feedback ↔ meta;
  - exclusão bloqueada com motivo, cascata e versão nova de quem mudou junto;
  - rollback de transação, migrações, banco de esquema mais novo, backup
    diário com rotação;
  - rotas: segurança, leituras, 201/400/404/409/428 e `If-Match`;
  - MCP com um cliente real (`InMemoryTransport`): ferramentas, filtros,
    gravação e erros como `isError`.
- **Playwright** contra `npm run dev:e2e` (banco em memória com a semente):
  cada tela e cada diálogo de edição com axe WCAG 2.1 AA e sem rolagem
  horizontal em 375, 768 e 1440 px, mais os fluxos de filtro. Os testes E2E
  não gravam, porque o servidor é compartilhado entre testes paralelos; as
  escritas são cobertas no Vitest e foram conferidas no navegador
  (criar, editar, mover, excluir, exclusão recusada, "Transformar em meta").
- **Design system:**
  - screenshots de `/_fundamentos` em 375, 768 e 1440 px como regressão
    visual (`toHaveScreenshot`);
  - teste unitário de `tones.ts` garantindo que todo valor dos enums de
    domínio tem token.
- **Baselines de screenshot** são geradas localmente (Windows) e puladas no
  CI, porque a renderização de fonte muda entre sistemas.
- **GitHub Actions** (`.github/workflows/ci.yml`): lint, `tsc --noEmit`,
  Vitest, build e Playwright. Ainda não executado: o repositório não tem
  remoto.

## 11. O que revisitar quando crescer

- **Acesso pelo celular ou fora do PC:** exigiria hospedar a API e o banco.
  Reabrir como novo ADR.
- **Export somente leitura** (`npm run exportar`) para uma nota gerada no
  vault, se a leitura no Obsidian fizer falta.
- **`pdi_excluir` no MCP**, se excluir só pelo painel atrapalhar.
- **Exclusão lógica** (`excluido_em`) com "Desfazer" no toast, se a exclusão
  definitiva com backup diário for pouco.
- **File watcher (chokidar) + SSE**, se o "atualiza ao focar" não bastar.
- **Histórico de evolução** das competências por ciclo: a autoavaliação de
  cada ciclo já guarda a série temporal; falta só o gráfico.
- **Parser do guia:** se o framework mudar com frequência, gerar
  `framework.ts` a partir de [[Carreira em Engenharia de Software]] num script
  de build ([[ADR-003-framework-de-competencias-versionado-no-codigo]]).
