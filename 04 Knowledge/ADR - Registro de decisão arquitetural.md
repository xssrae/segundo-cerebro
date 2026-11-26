---
type: knowledge
status: evergreen
created: 2026-11-26
updated: 2026-11-26
tags:
  - adr
  - arquitetura
---

# ADR - Registro de decisão arquitetural

## Conceito

Um **ADR (Architecture Decision Record)** documenta uma escolha significativa
de arquitetura: o contexto que a motivou, a decisão e as consequências. O
conjunto de ADRs forma o **log de decisões** do projeto: os títulos dão a visão
geral, e cada registro explica o porquê de uma parte do design.

Ciclo de vida:

1. A decisão é identificada e alguém assume o rascunho.
2. O ADR nasce **proposto** e é revisado pela equipe.
3. Se aceito, vira **aceito** e passa a ser **imutável**.
4. Se rejeitado, registra o motivo e fica **rejeitado**.
5. Se nem um nem outro, a equipe define ajustes, alguém os aplica e o ADR volta
   à revisão.
6. Uma decisão nova não edita o ADR antigo: cria um novo, que **substitui** o
   anterior.

## Aplicação

Escreva um ADR quando a decisão afetar:

- **Estrutura** (ex.: microsserviços, monólito modular)
- **Requisitos não funcionais** (segurança, disponibilidade, tolerância a falhas)
- **Dependências** e acoplamento entre componentes
- **Interfaces** (APIs e contratos publicados)
- **Técnicas de construção** (bibliotecas, frameworks, ferramentas, processos)

Requisitos funcionais e não funcionais são as entradas mais comuns. No vault,
o padrão está em `Templates/ADR.md` e a convenção `ADR-XXX-descricao-curta.md`.

## Limites e cuidados

- Não registre decisões triviais ou facilmente reversíveis.
- Imutável não quer dizer eterno: marque o ADR antigo como substituído e
  aponte para o novo.
- Um ADR rejeitado também tem valor: evita reabrir a mesma discussão.

## Projetos relacionados

- [[meu-pdi]] — exemplo de substituição: [[ADR-002-dados-do-pdi-em-markdown-no-vault]]
  substituída por [[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]]
- [[estudo-concursos]] — seis ADRs no estado proposto
- Fonte: [[AWS Prescriptive Guidance - Processo de ADR]]
