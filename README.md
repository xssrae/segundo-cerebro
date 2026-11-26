# Segundo Cérebro

Vault do [Obsidian](https://obsidian.md) usado como memória de longo prazo:
contexto de projetos, decisões de arquitetura, problemas resolvidos,
conhecimento técnico reutilizável, estudos e áreas de responsabilidade.

O vault **não guarda código-fonte**. O código fica no repositório Git de cada
projeto, e o vault guarda o contexto e as decisões sobre ele.

## Princípio central

| Camada | Fonte da verdade para |
| --- | --- |
| Repositórios Git dos projetos | Código e histórico de implementação |
| Este vault (Obsidian) | Conhecimento, contexto e decisões |
| Agentes de IA (Claude Code, Codex) | Ligação entre os dois: leem o repositório, registram no vault |

As regras completas para agentes estão em [`AGENTS.md`](AGENTS.md).

## Estrutura de pastas

A organização segue o método PARA (Projetos, Áreas, Recursos, Arquivo), com
uma camada de conhecimento atômico e outra de contexto para IA.

```
segundo-cerebro/
├── 00 Inbox/              Captura temporária, ainda não classificada
├── 01 Daily/              Notas diárias (YYYY-MM-DD.md)
├── 02 Projetos/           Um diretório por projeto + Backlog de Projetos.md
├── 03 Areas/              Responsabilidades contínuas (Carreira, Blog, Faculdade, Pessoal)
├── 04 Knowledge/          Conceitos reutilizáveis, uma ideia por nota
├── 05 Fontes e Recursos/  De onde a informação veio (cursos, docs, livros, vídeos)
├── 06 Arquivo/            Projetos concluídos, notas e materiais inativos
├── Templates/             Modelos de nota, um por tipo
├── _AI/                   Camada para agentes de IA
│   ├── Context/           Contexto compacto: projetos ativos, stack, preferências
│   ├── Summaries/         Resumos gerados, com links para as notas de origem
│   └── Decisions/         Decisões sobre o próprio sistema de conhecimento
├── AGENTS.md              Instruções para agentes
└── .mcp.json              Servidores MCP disponíveis aos agentes no vault
```

## Fluxo da informação

```mermaid
flowchart LR
    I[00 Inbox] --> P[02 Projetos]
    I --> A[03 Areas]
    I --> K[04 Knowledge]
    I --> F[05 Fontes e Recursos]
    D[01 Daily] -->|conhecimento reutilizável| K
    F -->|o que foi aprendido| K
    P -->|aprendizado útil fora do projeto| K
    K -->|Projetos relacionados| P
    P -->|concluído ou inativo| X[06 Arquivo]
    A --> X
```

- **Inbox** é temporário: todo item acaba classificado em outra pasta.
- **Fontes** dizem *de onde* veio a informação; **Knowledge** diz *o que* foi
  aprendido.
- **Projetos consomem conhecimento; o conhecimento sobrevive aos projetos.**
  Um aprendizado útil fora do projeto vira nota em `04 Knowledge` e é linkado
  de volta.
- Nada útil é apagado: o que perde vigência vai para `06 Arquivo`.

## Estrutura de um projeto

```
02 Projetos/<projeto>/
├── <projeto>.md      Visão geral, repositório, stack e índice (mesmo nome da pasta)
├── Architecture.md   Arquitetura atual
├── Decisions/        ADRs: ADR-XXX-descricao-curta.md
├── Problems/         Problemas com causa, solução e validação
├── Learnings.md      Lições específicas do projeto
├── Tasks.md          Backlog acionável
└── Sessions/         Sessões de trabalho: YYYY-MM-DD-descricao-curta.md
```

ADRs aceitos não são reescritos: uma decisão nova cria um ADR que substitui o
anterior. Ver [[ADR - Registro de decisão arquitetural]].

## Tipos de nota e templates

| Onde | Template | `type` |
| --- | --- | --- |
| `01 Daily/` | `Templates/Daily.md` | `daily` |
| `02 Projetos/<p>/<p>.md` | `Templates/Project.md` | `project` |
| `02 Projetos/<p>/Architecture.md` | `Templates/Architecture.md` | `architecture` |
| `02 Projetos/<p>/Decisions/` | `Templates/ADR.md` | `adr` |
| `02 Projetos/<p>/Problems/` | `Templates/Problem.md` | `problem` |
| `02 Projetos/<p>/Learnings.md` | `Templates/Learning.md` | `learning` |
| `02 Projetos/<p>/Tasks.md` | `Templates/Tasks.md` | `tasks` |
| `02 Projetos/<p>/Sessions/` | `Templates/Session.md` | `session` |
| `03 Areas/` | `Templates/Area.md` | `area` |
| `04 Knowledge/` | `Templates/Knowledge.md` | `knowledge` ou `reference` |
| `05 Fontes e Recursos/` | `Templates/Fontes.md` | `resource` |

Em `04 Knowledge`, `knowledge` marca notas atômicas no formato Conceito /
Aplicação / Limites e cuidados. `reference` marca as notas antigas (planos,
walkthroughs, roadmaps) mantidas como registro, conforme
`_AI/Decisions/ADR-001-notas-historicas-de-knowledge-como-referencia.md`.

## Convenções

- **Frontmatter YAML** em toda nota: `type`, `status`, `created`, `updated`,
  `tags`. Datas em ISO (`YYYY-MM-DD`); `updated` muda só com mudança material.
- **Wikilinks** (`[[Nota]]`) para relacionar conceitos; tags apenas para
  categorias amplas (`#java`, `#aws`).
- **Notas atômicas** em Knowledge: um conceito por nota. Antes de criar,
  procure uma existente e atualize-a.
- **Pouco código:** só trechos curtos que expliquem um conceito; prefira citar
  o arquivo no repositório.
- **Sem segredos:** nenhuma credencial, token ou dado sensível no vault.

## Integração com agentes de IA

- [`AGENTS.md`](AGENTS.md) define onde cada tipo de conteúdo vai, o roteiro
  antes e depois de trabalhar num projeto e os critérios de conclusão.
- `_AI/Context/` (`ActiveProjects.md`, `CurrentStack.md`,
  `CodingPreferences.md`) dá ao agente um ponto de partida curto, sem ler o
  vault inteiro. O estado do código sempre é confirmado no repositório Git.
- `.mcp.json` registra o servidor MCP do [[meu-pdi]]: os dados do PDI ficam
  no SQLite do app (`C:\Projetos\meu-pdi\data\pdi.db`) e são lidos e
  alterados pelas ferramentas `pdi_*`, não por notas.

## Projetos documentados

| Projeto | Estado |
| --- | --- |
| [[meu-pdi]] | Ativo: painel local do PDI com SQLite e MCP |
| [[estudo-concursos]] | Em planejamento, sem repositório |
| [[rayo-cozy-space]] | Full-stack TanStack Start + PostgreSQL |
| [[raeccoon-dev]] | Portfólio e blog (React + Vite) |
| [[noctus]] | Pipeline Kafka → Lambda → S3 |
| [[futureminds-byte]] | Planejamento de arquiteto de soluções multiagente |

O estado atualizado de cada um está em `_AI/Context/ActiveProjects.md` e na
nota principal do projeto.
