---
type: architecture
status: proposed
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
  - arquitetura
  - sqlite
  - mcp
  - react
---

# Arquitetura do estudo-concursos

> Estado em 2026-11-08: **desenho proposto, nada implementado.** O repositório
> `C:\Projetos\estudo-concursos` ainda não existe. Tudo abaixo é plano e deve
> ser reconfirmado contra o código quando houver código. Decisões:
> [[ADR-001-app-local-com-sqlite]], [[ADR-002-mcp-e-integracao-com-o-vault]],
> [[ADR-003-revisao-espacada-com-fsrs]],
> [[ADR-004-modelo-de-dados-centrado-no-edital]],
> [[ADR-005-conteudo-de-questoes-sem-scraping]],
> [[ADR-006-ia-opcional-via-agente-mcp]]. Escopo em
> [[estudo-concursos/Requisitos|Requisitos]].

## Resumo

App local de uma única usuária. Uma SPA React é servida por um processo Node
(Hono) que lê e grava num banco SQLite (`data/estudo.db`). Toda regra de
negócio fica numa camada de **serviços** compartilhada por duas bordas: a API
HTTP do painel e um servidor **MCP** para agentes de IA. O Obsidian guarda as
notas de estudo; o app guarda o estado (progresso, revisões, tentativas) e
aponta para as notas por wikilink. Não há autenticação nem nuvem na v1.

O desenho segue de propósito o [[meu-pdi]] ([[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]),
para reaproveitar padrões já conhecidos e reduzir risco.

## 1. Contexto de sistema

```mermaid
flowchart LR
  U["Rae (navegador)"] --> SPA["SPA React"]
  SPA -->|"HTTP /api"| API["API Hono"]
  AG["Agente de IA (Claude Code)"] -->|"stdio"| MCP["Servidor MCP"]
  API --> SRV["Camada de servicos"]
  MCP --> SRV
  SRV --> DB[("SQLite estudo.db")]
  SRV --> FSRS["Motor de revisao FSRS"]
  SRV --> PLAN["Planejador"]
  SRV --> EST["Estatisticas"]
  DB --> BK["Backups diarios"]
  SPA -. "obsidian://" .-> OBS["Vault Obsidian"]
  AG -. "le notas" .-> OBS
```

Atores e fronteiras:

| Ator / sistema | Interação |
|----------------|-----------|
| Rae | Usa o painel no navegador local |
| Agente de IA | Lê o estado e cria cards/questões **não verificados** via MCP |
| Vault Obsidian | Fonte das notas de estudo; o app só referencia (wikilink, `obsidian://`) |
| Plataformas de questões, editais online | **Nenhuma integração automática** ([[ADR-005-conteudo-de-questoes-sem-scraping]]) |

## 2. Componentes

| Componente | Responsabilidade | Local (proposto) |
|------------|------------------|------------------|
| SPA | Telas, filtros, fila de revisão, sessão cronometrada | `src/web/` |
| API HTTP | Rotas finas: valida entrada, chama serviço, devolve JSON | `src/server/app.ts` |
| Serviços | Regras de escrita: Zod, transação, geração de IDs, checagem de `versao` | `src/server/servicos/` |
| Motor FSRS | Calcula o próximo agendamento a partir da avaliação | `src/server/dominio/revisao.ts` |
| Planejador | Calcula prioridade de tópicos e monta a semana | `src/server/dominio/planejador.ts` |
| Estatísticas | Constância, acerto, retenção, projeção de cobertura | `src/server/dominio/estatisticas.ts` |
| Importadores | Lista de tópicos (Markdown/CSV), questões em JSON | `src/server/importacao/` |
| Servidor MCP | Ferramentas para agentes sobre os mesmos serviços | `src/server/mcp.ts` |
| Banco | Esquema, migrações por `user_version`, backup | `src/server/db/` |
| Contratos | Tipos e schemas Zod compartilhados entre web e server | `src/compartilhado/` |

Regra de dependência: `web → API → serviços → domínio/db`. O domínio (FSRS,
planejador, estatísticas) é **puro**: recebe dados e devolve resultado, sem
acessar o banco, para ser testado sem infraestrutura.

## 3. Modelo de dados

```mermaid
erDiagram
  CONCURSO ||--o{ DISCIPLINA : possui
  DISCIPLINA ||--o{ TOPICO : possui
  TOPICO }o--|| ASSUNTO : "mapeia para"
  ASSUNTO ||--o{ CARD : tem
  ASSUNTO ||--o{ QUESTAO : tem
  CARD ||--|| ESTADO_REVISAO : agenda
  CARD ||--o{ LOG_REVISAO : registra
  QUESTAO ||--o{ TENTATIVA : recebe
  SIMULADO ||--o{ TENTATIVA : agrupa
  CONCURSO ||--o{ SIMULADO : tem
  TOPICO ||--o{ SESSAO_ESTUDO : recebe
```

Entidades principais (campos de domínio; todas têm `id`, `criado_em`,
`atualizado_em` e `versao` inteira para `If-Match`, como no meu-pdi):

| Tabela | Campos relevantes |
|--------|-------------------|
| `concurso` | órgão, cargo, banca, ano, `data_prova`, `edital_url`, status (monitorado, estudando, encerrado) |
| `disciplina` | `concurso_id`, nome, `peso`, `n_questoes` |
| `topico` | `disciplina_id`, `parent_id`, título, ordem, `assunto_id`, status, `nota_vault` (wikilink) |
| `assunto` | nome canônico único, área (BD, redes, SO, ES, segurança, governança…) |
| `card` | `assunto_id`, tipo (basico, cloze), frente, verso, origem (manual, ia), `verificado`, `arquivado` |
| `estado_revisao` | `card_id`, `due`, `stability`, `difficulty`, estado, `reps`, `lapses`, `ultima_revisao` |
| `log_revisao` | `card_id`, nota (1–4), `revisado_em`, estado antes/depois — base para otimizar parâmetros |
| `questao` | `assunto_id`, banca, ano, órgão, tipo (me, ce), enunciado, alternativas (JSON), gabarito, comentário, fonte, origem, `verificado` |
| `tentativa` | `questao_id`, resposta, `correta`, `tempo_s`, confiança, `causa_erro`, `simulado_id?` |
| `simulado` | `concurso_id?`, filtro (JSON), duração, início, fim |
| `sessao_estudo` | `topico_id`, início, fim, minutos líquidos, tipo (conteudo, revisao, questoes) |
| `disponibilidade` | dia da semana, minutos |
| `config` | retenção-alvo, limite de cards novos por dia |

Pontos de desenho:

- **`assunto` desacopla edital de conteúdo.** Dois editais que cobram
  "Normalização" apontam para o mesmo assunto, então cards, questões e
  desempenho valem para ambos ([[ADR-004-modelo-de-dados-centrado-no-edital]]).
- **`estado_revisao` separado de `card`** isola o dado volátil e mantém o
  `log_revisao` como histórico imutável.
- **Tópico → nota do vault** guarda o texto do wikilink (`[[Nota]]`), não o
  conteúdo da nota.
- Enums como texto com `CHECK`; chaves estrangeiras ligadas; exclusão lógica
  (`arquivado`) para cards e questões.

## 4. Fluxos principais

### 4.1 Revisão diária

```mermaid
sequenceDiagram
  participant R as Rae
  participant W as SPA
  participant A as API
  participant S as Servicos
  participant F as Motor FSRS
  participant D as SQLite
  R->>W: abre "Revisar hoje"
  W->>A: GET /api/revisao/fila
  A->>S: filaDoDia()
  S->>D: cards com due <= agora, limite de novos
  D-->>S: cards
  S-->>W: fila ordenada
  R->>W: avalia card (1 a 4)
  W->>A: POST /api/revisao/avaliar
  A->>S: avaliar(cardId, nota, versao)
  S->>F: proximoEstado(estado, nota, agora)
  F-->>S: novo estado + due
  S->>D: transacao: atualiza estado e grava log
  S-->>W: proximo card
```

### 4.2 Questão errada vira revisão

1. Rae responde a questão; o app grava `tentativa` com tempo e confiança.
2. Ao errar, o app exige a **causa do erro** (lista fechada).
3. O serviço oferece duas saídas: criar um card a partir do erro ou agendar
   nova tentativa da questão. A escolha é gravada junto da tentativa.
4. A questão entra no caderno de erros; filtros por causa e assunto alimentam o
   planejador.

### 4.3 Planejamento semanal

1. Entrada: `disponibilidade`, concursos ativos, estado dos tópicos, cards
   vencidos, tentativas recentes.
2. O planejador calcula a **prioridade** de cada tópico (seção 5.2) e reserva
   primeiro o tempo de revisão; o restante vai para conteúdo novo e questões.
3. Saída: lista de blocos por dia (`tópico`, tipo, minutos). Não é persistida
   como verdade: é recalculada, e só as `sessao_estudo` realizadas são gravadas.
4. Dia falho: o próximo cálculo parte do estado real, então não há dívida
   acumulada a pagar.

### 4.4 Agente cria conteúdo

1. O agente lê uma nota do vault e chama `estudo_criar` (card ou questão) via MCP.
2. O serviço valida com o mesmo Zod do painel e grava com `origem=ia` e
   `verificado=false`.
3. O painel mostra uma fila "Para verificar". Só após aprovar, o item entra na
   revisão e nas estatísticas ([[ADR-006-ia-opcional-via-agente-mcp]]).

## 5. Algoritmos

### 5.1 Revisão espaçada

FSRS por card: estabilidade, dificuldade e recuperabilidade, com agendamento
para a retenção-alvo ([[Repetição Espaçada e FSRS]]). Começa com os parâmetros
padrão da biblioteca; com `log_revisao` suficiente, otimizar parâmetros é
trabalho posterior. Detalhes e alternativas em
[[ADR-003-revisao-espacada-com-fsrs]].

### 5.2 Prioridade de estudo (hipótese a calibrar)

```
prioridade(t) = peso_disciplina × incidência(t) × (1 − domínio(t)) × fator_prazo
```

- `incidência(t)`: frequência com que o assunto aparece nas questões
  cadastradas da banca-alvo; sem dados, vale 1.
- `domínio(t)`: combinação de acerto recente, retenção dos cards do assunto e
  status do tópico, de 0 a 1.
- `fator_prazo`: cresce conforme a prova se aproxima e o tópico segue pouco
  coberto.
- Divisão do tempo (ponto de partida): cards vencidos primeiro; do restante,
  cerca de 60% a conteúdo novo e 40% a questões. **Percentuais são hipóteses**
  e devem ser recalibrados após 4 semanas de uso.

Como os pesos e a fórmula são hipóteses, o planejador deve **explicar** cada
bloco ("Normalização: peso alto, domínio 35%") para que Rae possa discordar.

### 5.3 Incidência por banca

Contagem de questões cadastradas por banca/assunto. Só é confiável com volume;
o app deve mostrar o tamanho da amostra junto do número.

## 6. API e MCP (contratos propostos)

API REST sob `/api`, mesmo estilo do meu-pdi: `GET/POST/PATCH /api/<entidade>`,
`If-Match` com `versao`, exclusão apenas pelo painel com confirmação.

Rotas específicas:

| Rota | Função |
|------|--------|
| `GET /api/resumo` | Cobertura, constância, cards vencidos, próxima prova |
| `GET /api/revisao/fila` | Fila do dia |
| `POST /api/revisao/avaliar` | Avalia um card |
| `POST /api/questoes/:id/responder` | Registra tentativa |
| `GET /api/plano/semana` | Plano calculado |
| `POST /api/importar/topicos` | Importa lista de tópicos |

Ferramentas MCP (stdio, sobre os mesmos serviços):

| Ferramenta | Faz |
|------------|-----|
| `estudo_resumo` | Cobertura, vencidos hoje, pontos fracos |
| `estudo_listar` | Lista entidades com filtros |
| `estudo_obter` | Uma entidade por ID, com `versao` |
| `estudo_criar` | Cria card, questão ou tópico (sempre `origem=ia`, não verificado) |
| `estudo_atualizar` | Altera campos; exige `versao` |

Sem `estudo_excluir` na v1.

## 7. Segurança e privacidade

- Servidor escuta somente em `127.0.0.1`; verificação de Host/Origin como no
  meu-pdi.
- Nenhum segredo no bundle: a v1 não usa chave de API; a IA entra como agente
  externo via MCP ([[ADR-006-ia-opcional-via-agente-mcp]]).
- Entrada validada com Zod na camada de serviços, inclusive para texto de
  questões e cards vindos de agente.
- Dados de estudo ficam em `data/`, fora do Git. O banco não deve ficar em
  pasta sincronizada em tempo real (risco de corrupção do WAL).
- Questões de terceiros: uso pessoal, sempre com fonte citada
  ([[ADR-005-conteudo-de-questoes-sem-scraping]]).

## 8. Backup e recuperação

- `VACUUM INTO` diário em `data/backups/`, retenção de 30 dias; cópia dos
  backups pode ir para a nuvem, o banco vivo não.
- Restauração: parar o app, substituir `estudo.db` pelo backup, subir de novo.
  Documentar e **testar** o procedimento antes de dar o MVP por pronto
  (RF52).
- Migrações por `user_version`, aplicadas ao subir, com backup prévio.

## 9. Testes e qualidade

| Camada | Estratégia |
|--------|------------|
| Domínio (FSRS, planejador, estatísticas) | Vitest, funções puras, casos-limite (card novo, atrasado, lapso) |
| Serviços | Vitest contra SQLite `:memory:`, incluindo conflito de `versao` |
| API e MCP | Chamadas contra `:memory:`; mesma suíte de regras para as duas bordas |
| Interface | Playwright nos fluxos de revisão, erro de questão e plano; axe |
| Visual | 375, 768 e 1440 px, claro e escuro |
| Portões | `tsc`, ESLint e testes no CI |

## 10. Estrutura de pastas proposta

```
estudo-concursos/
  src/
    web/            # SPA React
    server/
      app.ts        # Hono
      mcp.ts        # servidor MCP
      servicos/     # regras de escrita
      dominio/      # FSRS, planejador, estatisticas (puro)
      db/           # esquema, migracoes, backup
      importacao/
    compartilhado/  # schemas Zod e tipos
  data/             # estudo.db, backups/ (fora do Git)
  tests/
```

## 11. Plano de implementação em fases

| Fase | Entrega | Critério de pronto |
|------|---------|--------------------|
| 0 | Repositório, scaffolding, CI, banco com migração inicial | `npm test` e `tsc` passam; banco sobe vazio |
| 1 | Concurso, disciplinas, tópicos, importação, cobertura | RF01–RF07 |
| 2 | Cards e revisão FSRS | RF10–RF13, RF16; fila diária funcional |
| 3 | Questões, tentativas e caderno de erros | RF20–RF25, RF27 |
| 4 | Disponibilidade, planejador, sessões de estudo | RF30–RF34 |
| 5 | Estatísticas e backup/restauração | RF40–RF41, RF52 (**MVP completo**) |
| 6 | Servidor MCP e fila "Para verificar" | RF51 |
| 7 | Simulados, Certo/Errado líquido, sobreposição de editais, radar manual | RF08, RF26, RF43–RF44, RF50 |

O ciclo útil (edital → revisão → erros → plano) fecha na Fase 5. Cada fase
termina com validação em uso real antes da próxima.

## 12. Riscos

| # | Risco | Impacto | Mitigação |
|---|-------|---------|-----------|
| R1 | Sem acesso pelo celular, a revisão diária perde força | Alto | Avaliar PWA com sincronização como decisão futura; a camada de serviços não depende da SPA |
| R2 | Escopo cresce e o MVP nunca fica pronto | Alto | Congelar o MVP em RF "M"; fases curtas com uso real |
| R3 | Fórmula do planejador não reflete a realidade | Médio | Tratar como hipótese, explicar cada bloco, recalibrar após 4 semanas |
| R4 | IA gera card/questão incorreto | Alto | Nasce não verificado; revisão humana obrigatória |
| R5 | Direitos autorais de questões | Médio | Sem scraping; uso pessoal com fonte citada |
| R6 | Perda do banco local | Alto | Backup diário, restauração testada |
| R7 | Tempo de construir ocupa o tempo de estudar | Alto | Limitar horas por semana de desenvolvimento; MVP enxuto |
| R8 | `node:sqlite` ainda experimental em algumas versões | Baixo | Isolado em `src/server/db/` (mesma mitigação do meu-pdi) |

## 13. Questões em aberto

1. Quais concursos/cargos são o alvo inicial? Define a primeira importação de edital.
2. Revisão no celular é requisito? Decide R1 e pode alterar a [[ADR-001-app-local-com-sqlite]].
3. Em quanto tempo por semana o projeto de desenvolvimento deve caber (R7)?
4. Reaproveitar código do [[meu-pdi]] (componentes, design system) ou começar do zero?
5. Qual versão/biblioteca de FSRS adotar e sob qual licença? Verificar na Fase 2.

## Referências

- [[estudo-concursos]]
- [[estudo-concursos/Requisitos|Requisitos]]
- [[meu-pdi/Architecture]] (arquitetura-modelo)
- [[Repetição Espaçada e FSRS]]
