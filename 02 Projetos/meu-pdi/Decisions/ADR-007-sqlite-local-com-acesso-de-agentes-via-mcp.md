---
type: adr
status: accepted
created: 2026-10-12
updated: 2026-10-12
tags:
  - meu-pdi
  - dados
  - arquitetura
  - agentes
---

# ADR-007 — Dados do PDI em SQLite local, com acesso de agentes via MCP

**Status:** Aceita em 2026-10-12 e implementada no mesmo dia
([[2026-10-12-sqlite-e-mcp]]).
**Decisora:** Rae
**Substitui:** [[ADR-002-dados-do-pdi-em-markdown-no-vault]]
**Retoma:** [[ADR-006-dados-do-pdi-em-sqlite-local]], rejeitada em 2026-10-11

## Contexto

O pedido de 2026-10-12 repete os dois problemas que motivaram a ADR-006:

1. **Inserir e remover dados direto no painel**, sem criar `.md` à mão.
2. **Menos arquivos para gerenciar.** O fixture tem 45 notas em 8 pastas
   para um ciclo; cada ação, meta, feedback e 1:1 é um arquivo.

A ADR-006 resolvia os dois com SQLite, mas foi rejeitada por um motivo só:
**o PDI deixaria de ser lido e editado pelos agentes de IA**, um requisito
da [[meu-pdi/Architecture]] ("Obsidian e agentes de IA precisam ler e alterar
o PDI sem passar pela interface") e o principal benefício da ADR-002.

Esta ADR não refaz a análise de armazenamento: o esquema, as migrações, a
concorrência, a exclusão e o backup da ADR-006 continuam valendo como estão.
Ela acrescenta o que faltava, **um canal de acesso para os agentes** que não
dependa de arquivos Markdown, e pede uma nova decisão com essa lacuna
fechada.

O que não mudou desde a ADR-006:

- a Fase 4 (escrita) não começou, então nenhum código de escrita em
  Markdown é jogado fora;
- o PDI real tem 6 notas (1 ciclo e 5 trilhas), e a importação é trivial;
- Node 24.18 tem `node:sqlite` sem flag.

## Decisão

1. **Armazenamento: o desenho da ADR-006, sem alteração.** Um arquivo
   `data/pdi.db` (`PDI_DB`), fora do vault e de pastas sincronizadas, com
   `node:sqlite`, WAL, FKs, migrações por `user_version`, `versao` inteira
   com `If-Match`, `VACUUM INTO` diário e imagens em `data/anexos/`.

2. **Uma camada de serviços compartilhada.** Toda regra de escrita (validação
   Zod, geração de `PDI-NN`/`M-NN`/`FB-NN`, transação, checagem de versão)
   fica em `src/server/servicos/`, não nos handlers do Hono. A API HTTP e o
   servidor MCP são duas bordas finas sobre os mesmos serviços, então um
   agente não consegue gravar nada que o painel recusaria.

3. **Servidor MCP local para agentes** (`src/server/mcp.ts`, transporte
   stdio, `@modelcontextprotocol/sdk`). Ele abre o mesmo `pdi.db` e não
   depende de o painel estar rodando. As ferramentas são:

   | Ferramenta | Faz |
   |------------|-----|
   | `pdi_resumo` | KPIs do ciclo, próxima 1:1, prazos (o mesmo de `/api/resumo`) |
   | `pdi_listar` | Lista uma entidade com os filtros da API (`acoes`, `metas`, `feedbacks`…) |
   | `pdi_obter` | Uma entidade por ID, com `versao` |
   | `pdi_criar` | Cria ação, meta, feedback, 1:1, projeto ou bloco de agenda |
   | `pdi_atualizar` | Altera campos enviados; exige `versao` e devolve conflito se mudou |

   **Exclusão fica fora do MCP** na v1: só o painel exclui, com confirmação.
   O registro é feito no `.mcp.json` do vault (escopo de projeto), apontando
   para o caminho absoluto do repositório, para que os agentes que trabalham
   no segundo cérebro enxerguem o PDI.

4. **Dois processos, um banco.** O painel e o MCP podem estar abertos ao
   mesmo tempo. O WAL com `busy_timeout=5000` serializa as escritas, e o
   `If-Match` detecta a edição concorrente. O painel vê mudanças feitas por
   agentes no próximo refetch do React Query (foco da janela).

## Opções consideradas

### Opção A: SQLite + servidor MCP sobre serviços compartilhados (recomendada)

| Dimensão | Avaliação |
|----------|-----------|
| Complexidade | Média: a ADR-006 mais uma borda MCP de ~5 ferramentas |
| Custo | Uma dependência nova (`@modelcontextprotocol/sdk`), sem binário nativo |
| Escala | Muito acima do necessário |
| Familiaridade | Média: MCP já é usado no dia a dia com o Claude Code |

**Prós:**

- resolve os dois problemas do pedido e o motivo da rejeição da ADR-006;
- agentes passam pela mesma validação do painel: não há mais YAML inválido
  aparecendo como `ArquivoComErro`;
- as ferramentas têm schema, então o agente não precisa conhecer o formato
  das notas nem as convenções de nome de arquivo;
- funciona com o painel desligado.

**Contras:**

- o agente precisa ter o MCP registrado; um agente sem ele (ou outra
  ferramenta) não vê o PDI;
- edição em lote por agente fica mais lenta que editar arquivos;
- mais uma superfície para manter quando a API mudar (mitigado pelos
  serviços compartilhados).

### Opção B: SQLite + agentes chamando a API HTTP

| Dimensão | Avaliação |
|----------|-----------|
| Complexidade | Baixa: nenhum código novo além da ADR-006 |
| Custo | Zero |
| Escala | Igual à da A |
| Familiaridade | Alta |

**Prós:** nenhuma dependência nova; a validação é a mesma do painel.

**Contras:**

- o agente só acessa o PDI com `npm start` rodando;
- a proteção de Host/Origin (`seguranca.ts`) foi pensada para o navegador;
  liberar `curl` exige afrouxá-la ou criar exceção;
- o agente precisa descobrir as rotas sozinho, sem schema de ferramenta.

### Opção C: um único arquivo `pdi.yaml` no vault

| Dimensão | Avaliação |
|----------|-----------|
| Complexidade | Média: leitura e gravação do documento inteiro, validação de referências no Zod |
| Custo | Zero |
| Escala | Suficiente |
| Familiaridade | Alta |

**Prós:**

- um arquivo só, legível no Obsidian e editável por qualquer agente sem
  configuração;
- o painel cria e exclui reescrevendo o documento.

**Contras:**

- não há integridade referencial nem transação: excluir uma ação exige
  limpar `metas.acoes` em código, e um agente pode quebrar o arquivo inteiro
  com um erro de indentação;
- cada escrita regrava tudo, e uma edição no Obsidian durante uma gravação
  do painel invalida a outra (409 em qualquer mudança);
- não é o "banco de dados local" pedido; é a Opção C da ADR-006 com o
  mesmo problema de integridade.

### Opção D: manter Markdown e fazer a Fase 4 (status quo)

Já avaliada na ADR-006: não resolve o item 2 e concentra o maior risco de
bugs do projeto (escrever em texto que outras ferramentas também editam).

## Análise de trade-offs

- **Onde o agente edita.** Hoje, o agente edita o arquivo e o app se vira
  com o que encontrar. Com a A, o agente pede ao app (via MCP) e o app
  garante a consistência. Isso troca "qualquer agente, sem configuração" por
  "agentes configurados, sem dado quebrado". Para um PDI de uma pessoa, com
  agentes que já usam MCP, a troca compensa.
- **A contra B.** A diferença real é o painel precisar estar rodando e a
  proteção de Origin. O custo extra da A é uma dependência e um arquivo de
  ~100 linhas, desde que os serviços sejam extraídos primeiro.
- **A contra C.** A C preserva a edição livre de arquivos, mas é exatamente
  essa liberdade que produz os erros que o pedido quer eliminar. Se a leitura
  no Obsidian fizer falta, um export somente leitura resolve sem abrir mão
  da integridade (ver "A revisitar").
- **Leitura humana no Obsidian.** Continua perdida, como na ADR-006. O
  painel passa a ser a única interface de edição humana.

## Consequências

**Fica mais fácil:**

- tudo o que a ADR-006 lista: CRUD pelo painel com transação, IDs sem
  corrida, testes com `:memory:`, remover `markdown.ts`, o cache por mtime,
  `ArquivoComErro` e o campo `arquivo`;
- gerenciar arquivos: o PDI passa de dezenas de notas em 8 pastas para um
  `pdi.db` e uma pasta de backups;
- agentes atualizarem status, marcos e evidências sem conhecer o formato do
  frontmatter.

**Fica mais difícil ou se perde:**

- ler o PDI no Obsidian, usar Obsidian Bases e ter diff legível;
- acesso para agentes sem o MCP registrado;
- garantir backup: o `pdi.db` sai do vault, então depende do
  `VACUUM INTO` (cópia em `data/backups/` pode ir para a nuvem; o banco vivo
  não).

**A revisitar:**

- **Export somente leitura** (`npm run exportar`): uma nota gerada no vault
  (`PDI (gerado).md`, com aviso de que edições são ignoradas) para leitura
  e busca no Obsidian. Só se a falta fizer diferença no uso.
- `pdi_excluir` no MCP, se a exclusão só pelo painel atrapalhar.
- A [[ADR-004-imagens-de-projetos-como-anexos-no-vault]], que ainda está
  proposta e assume `_anexos/` no vault.
- A Fase 5 de [[meu-pdi/Tasks]]: a nota-ponte para `02 Projetos/` perde o
  sentido; evidências continuam como alvos de wikilink abertos por
  `obsidian://`.
- `node:sqlite` ainda pode emitir `ExperimentalWarning` no Node 24; se a API
  mudar numa versão futura, o impacto fica contido em `src/server/db/`.

## Itens de ação

1. [x] Aceitar esta ADR; marcar a ADR-002 como `superseded` e anotar na
   ADR-006 que ela foi retomada pela ADR-007.
2. [x] Executar os itens 2 a 8 da ADR-006 (interface `PdiRepository`,
   `src/server/db/`, migração 001, `SqliteRepository`, `npm run importar`,
   seed de testes, `PDI_DB` na config, remoção do código de vault). O
   fixture agora está em `tests/fixtures/vault/`, e é dele que sai o seed.
3. [x] Extrair `src/server/servicos/` com as escritas da Fase 4 (Zod,
   geração de ID, transação, `If-Match`) e fazer `app.ts` chamar os
   serviços.
4. [x] Criar `src/server/mcp.ts` com as 5 ferramentas sobre os serviços,
   `npm run mcp` e testes que chamam as ferramentas contra `:memory:`.
5. [x] Registrar o servidor no `.mcp.json` do vault e documentar no README
   e no [[AGENTS]] que o PDI é lido e alterado pelo MCP `meu-pdi`, não por
   arquivos em `03 Areas/Carreira/PDI/`.
6. [ ] Depois de importar e conferir no painel, arquivar a pasta
   `03 Areas/Carreira/PDI/` (não excluir) para evitar que agentes editem a
   cópia antiga.
7. [x] Atualizar [[meu-pdi/Architecture]] (requisito de dados fora do app,
   diagrama `AG <--> MD` → `AG <--> MCP`, seções 4, 8 e 9) e a Fase 4 de
   [[meu-pdi/Tasks]].

### Notas da implementação (2026-10-12)

Onde o código diverge do plano acima:

- **Sem interface `PdiRepository` separada:** com uma implementação só, a
  classe de leitura (`server/repositorio.ts`) já se chama `PdiRepository`.
- **Sem `npm run importar`:** a importação rodou uma vez, com um script
  avulso sobre o leitor de Markdown, antes de ele ser removido. O PDI real
  (2 ciclos e 5 trilhas) foi para `data/pdi.db`, e o fixture virou a semente
  `tests/fixtures/pdi.json`. As oito entidades foram conferidas campo a
  campo contra o leitor antigo. O leitor continua no histórico do Git
  (commit `a0321bc`), se for preciso importar de novo.
- **`servicos.ts` é um arquivo**, não uma pasta, e as escritas da API são
  genéricas: `POST/PATCH/DELETE /api/<entidade>`.
- **O fixture Markdown** (`tests/fixtures/vault/`, nunca commitado) foi
  guardado em `data/legado/fixture-vault/`, fora do Git.
- **`PDI_VAULT_NOME`** não foi criado: entra com a Fase 5, quando os links
  `obsidian://` existirem.

## Referências

- [[ADR-006-dados-do-pdi-em-sqlite-local]] (esquema e detalhes de
  armazenamento)
- [[ADR-002-dados-do-pdi-em-markdown-no-vault]]
- [[ADR-004-imagens-de-projetos-como-anexos-no-vault]]
- [[meu-pdi/Architecture]]
- [[meu-pdi/Tasks]]
