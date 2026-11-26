---
type: adr
status: proposed
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
  - ia
  - mcp
---

# ADR-006 — IA opcional, via agente externo e MCP, com verificação humana

**Status:** Proposta em 2026-11-08
**Decisora:** Rae

## Contexto

IA pode acelerar a criação de cards e questões a partir das notas de estudo e
explicar erros. Mas o app precisa funcionar sem ela, conteúdo gerado pode estar
errado (e errar conteúdo de prova é pior que não ter conteúdo), e chamar um
provedor de dentro do app exigiria chave de API e controle de custo.

## Decisão

1. **O app funciona integralmente sem IA.** Nenhum requisito do MVP depende dela.
2. **Sem chamada de provedor de IA dentro do app na v1.** A IA opera como
   **agente externo** (por exemplo, o Claude Code que Rae já usa), que acessa o
   app pelo MCP ([[ADR-002-mcp-e-integracao-com-o-vault]]). Assim não há chave
   de API no projeto.
3. Tudo que o agente cria entra com `origem=ia` e `verificado=false`. Itens não
   verificados **não** entram na fila de revisão nem nas estatísticas.
4. O painel tem uma fila **"Para verificar"**: Rae aprova, edita ou descarta.
5. Casos de uso previstos: gerar cards de uma nota, propor questões no estilo da
   banca, sugerir mapeamento tópico → assunto, explicar a causa de um erro.
6. Conteúdo gerado deve citar a nota de origem quando houver.

## Consequências

- Benefícios: sem segredos nem custo no app; controle humano sobre a qualidade;
  aproveita o fluxo MCP existente; IA pode ser trocada sem mudar o app.
- Custos e limitações: a geração só ocorre quando Rae aciona um agente (não é
  automática); a verificação consome tempo de estudo, o que é parcialmente
  desejável (revisar já é estudar).
- A revisitar: integração direta com provedor (com chave só no servidor,
  nunca no cliente), se o fluxo via agente se mostrar trabalhoso.

## Alternativas consideradas

- **Chamar a API de um provedor a partir do servidor do app:** mais conveniente,
  mas traz chave, custo variável e superfície de segurança desde o início.
- **Aceitar conteúdo da IA sem verificação:** rápido e arriscado; rejeitada.
- **Sem IA:** viável, mas abre mão do maior ganho de produtividade na criação de
  material.

## Referências

- [[estudo-concursos/Requisitos|Requisitos]], regra de negócio 2
- [[estudo-concursos/Architecture|Arquitetura]], seção 4.4 e risco R4
