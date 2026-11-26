---
type: adr
status: accepted
created: 2026-10-10
updated: 2026-10-11
tags:
  - meu-pdi
  - dados
---

# ADR-003 — Framework de competências versionado no código

## Contexto

As 18 competências, os textos esperados por nível e as 3 personas vêm de
[[Carreira em Engenharia de Software]], que guarda essas informações em
tabelas Markdown transcritas de uma apresentação. Esse conteúdo muda raramente,
enquanto a autoavaliação e as ações mudam toda semana.

## Decisão

Transcrever o framework para `src/domain/framework.ts`, com slugs estáveis
como IDs (por exemplo, `system-design`) e um comentário apontando para a nota
de origem. Os dados da usuária referenciam competências apenas pelo slug.

## Consequências

- Benefícios:
  - o framework fica tipado e testável;
  - não há parser frágil de tabelas Markdown;
  - os IDs estáveis desacoplam os dados do texto exibido.
- Custos e limitações:
  - uma mudança no guia exige atualizar o código manualmente;
  - o slug de uma competência não pode ser renomeado sem migrar as notas.

## Alternativas consideradas

- Ler e parsear a nota do guia em runtime: as tabelas já trazem observações
  ambíguas (por exemplo, a leitura aproximada das barras técnicas), e uma
  quebra de formatação derrubaria o app.
- Gerar `framework.ts` por script de build a partir da nota: reavaliar se o
  guia passar a mudar com frequência.

## Referências

- [[meu-pdi/Architecture]]
