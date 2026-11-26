---
type: adr
status: proposed
created: 2026-10-11
updated: 2026-10-11
tags:
  - meu-pdi
  - dados
  - seguranca
---

# ADR-004 — Imagens de projetos como anexos no vault

## Contexto

O design v2 da tela Projetos permite adicionar até 6 imagens por projeto, e
a primeira vira a capa. Imagens são binárias e não cabem no frontmatter. O
restante dos dados do PDI já vive no vault
([[ADR-002-dados-do-pdi-em-markdown-no-vault]]).

## Decisão

Guardar as imagens em `03 Areas/Carreira/PDI/_anexos/<projeto>/`, com nomes
gerados pelo servidor, e listá-las em ordem no campo `imagens` da nota do
projeto. O upload é `multipart/form-data` para `POST /api/projetos/:id/imagens`
e passa por estas validações:

- aceita só PNG, JPEG e WebP, verificados pelos *magic bytes* e não pela
  extensão;
- tamanho máximo de 5 MB;
- até 6 imagens por projeto.

O servidor gera uma miniatura WebP de 640 px para os cards. As imagens são
servidas por `GET /api/anexos/...` com `Content-Type` fixo e
`X-Content-Type-Options: nosniff`.

## Consequências

- Benefícios:
  - as imagens aparecem no Obsidian como anexos comuns;
  - continua sem banco e sem armazenamento externo;
  - o backup é o mesmo do vault.
- Custos e limitações:
  - o vault cresce com imagens, o que vale considerar se ele passar a
    sincronizar;
  - é preciso uma lib de imagem no servidor (por exemplo, `sharp`) para a
    miniatura;
  - SVG fica fora, para evitar script embutido.

## Alternativas consideradas

- Base64 no frontmatter: notas gigantes e ilegíveis.
- Pasta fora do vault: separa o dado do restante do PDI e fica sem backup.
- Serviço de storage (S3 ou similar): infraestrutura e custo para uso local.

## Referências

- [[meu-pdi/Architecture]]
