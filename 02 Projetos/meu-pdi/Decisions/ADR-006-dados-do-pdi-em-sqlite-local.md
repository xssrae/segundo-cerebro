---
type: adr
status: rejected
created: 2026-10-11
updated: 2026-10-12
tags:
  - meu-pdi
  - dados
  - arquitetura
---

# ADR-006 — Dados do PDI em SQLite local (`node:sqlite`)

**Status:** Rejeitada em 2026-10-11: o Markdown no vault fica, para manter a
leitura e a edição pelos agentes de IA ([[ADR-002-dados-do-pdi-em-markdown-no-vault]]).
**Decisora:** Rae

> **Retomada em 2026-10-12** pela
> [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]], que aceitou este
> desenho de armazenamento e acrescentou o acesso dos agentes pelo MCP. O
> esquema, as migrações e o backup descritos aqui são os implementados.

## Contexto

A [[ADR-002-dados-do-pdi-em-markdown-no-vault]] guarda cada entidade como uma
nota com frontmatter: `Ciclos/`, `Trilhas/`, `Acoes/`, `Metas/`, `Reunioes/`,
`Feedbacks/`, `Projetos/` e `Agenda/`. As Fases 0–3 entregaram a leitura
(`VaultRepository`, `markdown.ts`, cache por mtime). A escrita (Fase 4) ainda
não começou.

O uso mostrou dois problemas:

1. **Inserir e remover dados só pelo painel.** Hoje, criar uma ação, meta,
   feedback ou 1:1 exige criar um `.md` com frontmatter válido à mão. Um erro
   de YAML só aparece como `ArquivoComErro` na tela.
2. **Arquivos demais para gerenciar.** O fixture tem 46 notas em 8 pastas,
   para um único ciclo. Nomes de arquivo carregam ID e título
   (`PDI-01 Estudar padrões….md`), e renomear um título significa renomear o
   arquivo.

A Fase 4 resolveria o item 1 sem mudar o armazenamento, mas o custo de
escrever em Markdown é alto. É preciso:

- editar YAML preservando chaves desconhecidas;
- reescrever seções (`## Marcos`, `## Pauta`) sem estragar o resto da nota;
- fazer escrita atômica (tmp + rename) com backup rotativo;
- gerar o próximo `PDI-NN` varrendo a pasta;
- usar `If-Match` por sha1;
- lidar com operações que tocam vários arquivos sem transação, como
  "Transformar feedback em meta" (feedback + meta) ou excluir uma ação citada
  em `metas.acoes`.

O item 2 não melhora com a Fase 4.

O momento é bom para mudar: o PDI real tem só 6 notas (1 ciclo e 5 trilhas),
e nenhum código de escrita precisa ser jogado fora.

## Decisão

Guardar os dados do PDI em **um arquivo SQLite local**, acessado pelo módulo
nativo **`node:sqlite`** (`DatabaseSync`). Ele não usa dependência nem
binário nativo e já está disponível sem flag no Node 24.18, com SQLite 3.53.

- **Onde fica.** O arquivo é `PDI_DB`, com padrão `data/pdi.db` no repositório
  e `data/` no `.gitignore`. Ele fica fora de pastas sincronizadas (OneDrive,
  Obsidian Sync), porque sincronizar um SQLite aberto em WAL corrompe o
  banco.
- **Conexão.** Abre com `journal_mode=WAL`, `foreign_keys=ON`,
  `busy_timeout=5000` e `synchronous=NORMAL`.
- **Migrações.** Ficam em `src/server/db/migracoes.ts`, como uma lista
  ordenada de SQL aplicada na subida conforme `PRAGMA user_version`, cada uma
  dentro de uma transação. Não há ferramenta externa.
- **Repositório.** Uma interface `PdiRepository` é extraída dos métodos
  públicos do `VaultRepository` atual (`ciclos()`, `trilhas()`, …,
  `cicloAtual()`, `dados()`). O novo `SqliteRepository` implementa a interface
  e ganha as escritas. `app.ts` passa a depender da interface. `domain/`
  (agregados, métricas, framework) não muda.
- **Modelo.** As tabelas são normalizadas, com chaves estrangeiras.
  - IDs legíveis (`PDI-NN`, `M-NN`, `FB-NN`, `T1`) continuam como colunas
    `UNIQUE` e são gerados no servidor dentro da transação.
  - O que era lista na nota vira tabela filha com `ordem`: marcos, pauta,
    evidências, `meta_acao`, `trilha_competencia`, `projeto_trilha`,
    `projeto_imagem` e autoavaliação.
  - As competências continuam no código
    ([[ADR-003-framework-de-competencias-versionado-no-codigo]]). O
    `competencia_id` é validado por Zod na borda da API, não por FK.
- **Validação.** Os schemas Zod de `domain/schemas.ts` deixam de validar
  frontmatter e passam a validar os corpos de `POST` e `PATCH`. Com
  `CHECK`/`NOT NULL`/FK no banco, dado inválido não entra.
- **Concorrência.** `versao` vira um inteiro incrementado a cada `UPDATE`. O
  `If-Match` → 409 continua para duas abas abertas.
- **Exclusão.** É definitiva, com confirmação no painel. As FKs recusam
  exclusões que deixariam órfãos (`RESTRICT` para trilha com ações) e apagam
  em cascata os filhos (marcos, pauta).
- **Backup.** Um `VACUUM INTO` gera um snapshot consistente de um arquivo só
  em `data/backups/pdi-AAAA-MM-DD.db` na primeira escrita do dia, com rotação
  dos últimos 14. Se a Rae quiser backup na nuvem, essa pasta (e não o
  `pdi.db` vivo) pode ir para o OneDrive ou para o vault.
- **Imagens (ADR-004).** Continuam como arquivos, não BLOBs, em
  `data/anexos/<projeto>/`. A tabela `projeto_imagem` guarda nome e ordem. As
  validações da ADR-004 (magic bytes, 5 MB, 6 imagens) não mudam.

### Esboço do esquema

```sql
ciclo(id TEXT PK, inicio, fim, nivel_atual, nivel_alvo, versao)
autoavaliacao(ciclo_id FK, competencia_id, nivel CHECK 1..4, status, PK(ciclo_id, competencia_id))
trilha(id TEXT PK, nome, descricao, cor CHECK 1..5, ordem, versao)
trilha_competencia(trilha_id FK, competencia_id, PK(...))
acao(id TEXT PK, titulo, ciclo_id FK, trilha_id FK RESTRICT, competencia_id,
     status CHECK, prioridade CHECK, prazo, versao)
acao_marco(acao_id FK CASCADE, ordem, texto, feito)
acao_evidencia(acao_id FK CASCADE, ordem, alvo)        -- alvo de wikilink do vault
meta(id TEXT PK, titulo, trilha_id FK, reuniao_data FK, feedback_id FK NULL,
     criada, prazo, progresso_manual, concluida_em, versao)
meta_acao(meta_id FK CASCADE, acao_id FK CASCADE, PK(...))
reuniao(data TEXT PK, inicio, fim, tema, status CHECK, versao)
pauta_item(reuniao_data FK CASCADE, ordem, texto, feito)
feedback(id TEXT PK, reuniao_data FK, tipo CHECK, competencia_id, meta_id FK NULL, texto, versao)
projeto(id TEXT PK, projeto, pasta, descricao, status CHECK, versao)
projeto_trilha / projeto_imagem / projeto_evidencia
bloco_agenda(id TEXT PK, titulo, dia_semana CHECK 0..6, inicio, fim, de, ate, meta_id FK NULL, versao)
```

## Opções consideradas

### Opção A: SQLite via `node:sqlite` com SQL escrito à mão (recomendada)

| Dimensão | Avaliação |
|----------|-----------|
| Complexidade | Baixa a média: SQL e mapeadores linha → entidade escritos à mão |
| Custo | Zero, sem dependência nova |
| Escala | Muito acima do necessário (dezenas a centenas de linhas) |
| Familiaridade | Média: SQL é conhecido; a API do `node:sqlite` é pequena |

**Prós:**

- é um arquivo só;
- tem transações, FKs e `CHECK`;
- não precisa compilar nada nativo no Windows;
- tem backup trivial (`VACUUM INTO`);
- os testes usam `:memory:` e ficam rápidos e isolados.

**Contras:**

- as linhas vêm como `Record<string, SQLOutputValue>`, então a tipagem é
  manual (mapeadores testados);
- o módulo ainda é recente no Node;
- as migrações são feitas em casa.

### Opção B: SQLite com Drizzle ORM (`better-sqlite3`)

| Dimensão | Avaliação |
|----------|-----------|
| Complexidade | Média: schema em TS e `drizzle-kit` para migrações |
| Custo | Duas dependências, uma delas nativa |
| Escala | Igual à da A |
| Familiaridade | Média: mais um DSL para aprender |

**Prós:**

- as consultas são tipadas a partir do schema;
- as migrações são geradas automaticamente.

**Contras:**

- `better-sqlite3` é binário nativo, que quebra em upgrade de Node ou em
  Windows sem prebuild;
- traz camada e ferramenta extras para cerca de 12 tabelas e consultas
  triviais.

### Opção C: um arquivo JSON (`pdi.json`, estilo lowdb)

| Dimensão | Avaliação |
|----------|-----------|
| Complexidade | Baixa |
| Custo | Zero |
| Escala | Suficiente |
| Familiaridade | Alta |

**Prós:**

- é o mais simples de gravar;
- é legível e diffável;
- o Zod valida o documento inteiro.

**Contras:**

- não há integridade referencial: excluir uma ação deixa IDs órfãos em
  `metas.acoes`, e o código tem que limpar;
- cada escrita regrava o arquivo todo (tmp + rename continua necessário);
- não há consultas;
- a evolução do schema fica ad hoc.

### Opção D: manter Markdown e implementar a Fase 4 como planejada

| Dimensão | Avaliação |
|----------|-----------|
| Complexidade | Alta: YAML Document, seções, escrita atômica, backup, IDs por varredura |
| Custo | Zero |
| Escala | Suficiente |
| Familiaridade | Alta, porque o parser já existe |

**Prós:**

- o PDI continua legível e editável no Obsidian e por agentes de IA;
- os wikilinks são nativos.

**Contras:**

- não resolve o item 2 (arquivos demais);
- operações que tocam vários arquivos ficam sem transação;
- concentra o maior risco de bugs do projeto (escrever texto que outra
  ferramenta também edita).

### Opção E: PostgreSQL ou PGlite

Descartada, como já tinha sido na ADR-001 e na ADR-002: é infraestrutura
excessiva para uma usuária e um volume trivial.

## Análise de trade-offs

- **Legibilidade no Obsidian contra simplicidade de escrita.** Este é o
  trade-off central. A ADR-002 escolheu o Obsidian como interface secundária.
  O pedido agora é o oposto: o painel vira a única interface de edição. Com
  isso, o maior benefício do Markdown deixa de valer e o maior custo dele (a
  Fase 4) continua. SQLite troca "editável em qualquer lugar" por "editável
  em um lugar, de forma correta".
- **A contra C.** O JSON ganha em simplicidade no primeiro dia, mas o domínio
  é relacional: ação ↔ meta ↔ feedback ↔ reunião ↔ trilha. As FKs do SQLite
  substituem código de limpeza que, no JSON, teria que ser escrito e testado
  à mão.
- **A contra B.** Com cerca de 12 tabelas e consultas do tipo
  `SELECT * FROM acao`, um ORM não se paga. Se o SQL escrito à mão incomodar,
  dá para adotar o Drizzle depois sem mudar o esquema.
- **Wikilinks e evidências.** Continuam como texto (o alvo do wikilink).
  Abrir pelo `obsidian://` (Fase 5) funciona igual, porque nunca dependeu de o
  PDI estar no vault.

## Consequências

**Fica mais fácil:**

- criar, editar e excluir qualquer entidade pelo painel, com transação
  (ex.: feedback → meta de forma atômica);
- gerar IDs sem condição de corrida;
- testar: banco `:memory:` por teste, sem pasta temporária nem mtime;
- remover código: `markdown.ts`, o cache por mtime, `ArquivoComErro` e o
  campo `arquivo` das entidades;
- fazer backup (um arquivo) e restaurar (copiar o snapshot).

**Fica mais difícil ou se perde:**

- ler e editar o PDI no Obsidian, e agentes de IA editarem o PDI direto no
  vault (benefício citado na ADR-002);
- usar Obsidian Bases sobre o frontmatter;
- ver um diff legível das mudanças: o `.db` é binário;
- garantir backup: o `pdi.db` sai do vault, então depende da rotina de
  `VACUUM INTO`.

**A revisitar:**

- se a falta de leitura no Obsidian incomodar, criar um **export somente
  leitura** para Markdown ou JSON (`npm run exportar`), sem voltar a ler de
  lá;
- se agentes de IA precisarem escrever no PDI, expor a API local (ou um MCP)
  em vez de arquivos;
- a ADR-004 (imagens em `data/anexos/` em vez de `_anexos/` no vault);
- a Fase 5 de [[meu-pdi/Tasks]]: "nota-ponte para `02 Projetos/`" perde o
  sentido, e as evidências continuam como alvos de wikilink;
- se exclusão definitiva com backup diário for pouco, usar exclusão lógica
  (`excluido_em`) com "Desfazer" no toast.

## Itens de ação

1. [ ] Aceitar esta ADR e marcar a ADR-002 como `superseded` (e revisar a
   ADR-004).
2. [ ] Extrair a interface `PdiRepository` do `VaultRepository` e fazer
   `app.ts` depender dela, sem mudança de comportamento.
3. [ ] Criar `src/server/db/` com `abrirBanco()` (pragmas), migrações por
   `user_version` e helper de transação; definir `engines.node: ">=24"`.
4. [ ] Escrever a migração 001 com o esquema acima e o `SqliteRepository`
   (leituras), com mapeadores linha → entidade e testes em `:memory:`.
5. [ ] Escrever o script `npm run importar -- <pasta-do-pdi>`, que usa o
   `VaultRepository` atual para ler as notas e grava no banco em uma
   transação. Rodar no PDI real (6 notas) e no fixture.
6. [ ] Gerar `fixtures/seed.ts` a partir do fixture importado. Testes e E2E
   passam a usar `PDI_DB=:memory:` com seed, e o Playwright sobe o servidor
   com o seed.
7. [ ] Trocar `PDI_VAULT_DIR`/`PDI_DIR` por `PDI_DB` em `config.ts`,
   `.env.example` e no README. Manter um `PDI_VAULT_NOME` opcional para os
   links `obsidian://` da Fase 5.
8. [ ] Remover `vault-repository.ts`, `markdown.ts`, `fixtures/vault/` e os
   tipos `Arquivo`/`ArquivoComErro`, junto com o campo `erros` das respostas e
   da UI.
9. [ ] Reescrever a Fase 4 de [[meu-pdi/Tasks]] sobre o banco: `POST`,
   `PATCH` e `DELETE` por entidade com Zod e `If-Match`, backup diário por
   `VACUUM INTO` e confirmação de exclusão na UI.
10. [ ] Atualizar [[meu-pdi/Architecture]], seções 4 (modelo de dados), 8
    (confiabilidade) e 9 (trade-offs).

## Referências

- [[ADR-002-dados-do-pdi-em-markdown-no-vault]]
- [[ADR-004-imagens-de-projetos-como-anexos-no-vault]]
- [[meu-pdi/Architecture]]
- [[meu-pdi/Tasks]]
