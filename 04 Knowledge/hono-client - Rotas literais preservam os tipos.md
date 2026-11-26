---
type: knowledge
status: evergreen
created: 2026-11-26
updated: 2026-11-26
tags:
  - hono
  - typescript
  - api
---

# hono/client - Rotas literais preservam os tipos

## Conceito

O `hono/client` (RPC) infere o cliente tipado a partir dos **tipos literais**
dos caminhos das rotas. Se um caminho é montado em tempo de execução, por
exemplo `` `/api/:entidade{${ENTIDADES.join('|')}}` ``, o TypeScript o vê como
`string` e os tipos de **todas** as rotas do app somem do cliente, sem erro de
compilação.

## Aplicação

- Escrever o caminho como literal no código.
- Adicionar um teste que confere o literal contra a lista da qual ele deveria
  derivar (`ENTIDADES`), para não divergirem.
- Desconfiar quando o cliente passa a aceitar qualquer coisa: é sinal de tipo
  alargado para `string`.

## Limites e cuidados

- Vale para qualquer API que infere tipos de template literals: concatenação
  dinâmica alarga o tipo.

## Projetos relacionados

- [[meu-pdi]] — [[2026-10-12-sqlite-e-mcp]]
