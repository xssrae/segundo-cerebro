---
type: knowledge
status: evergreen
created: 2026-11-26
updated: 2026-11-26
tags:
  - acessibilidade
  - aria
  - frontend
---

# Acessibilidade - Erros comuns apontados pelo axe

## Conceito

O axe acusa padrões ARIA que parecem inofensivos no visual mas quebram leitores
de tela. Os casos abaixo apareceram em componentes reais e têm correção
simples.

## Aplicação

- **`aria-label` em `span`/`div` sem papel** é proibido pelo ARIA e ignorado
  por leitores. Para contadores e rótulos curtos, coloque texto `sr-only` ao
  lado do valor visível.
- **`aria-controls` órfão em abas:** usar `Tabs` do Radix só como seletor, sem
  `Tabs.Content`, deixa cada aba apontando para um painel inexistente. Toda aba
  precisa do seu `Tabs.Content`; se não há painel, o componente certo é outro
  (grupo de botões, toggle group).
- **Foco após inserir item:** ao adicionar um campo dinâmico (marco, item de
  pauta), mova o foco para o campo novo; se o foco fica no botão, o texto
  digitado vai para o lugar errado.
- Rodar axe em **todas as telas e diálogos**, nas larguras de validação — ver
  [[Playwright - Isolamento do servidor nos testes E2E]].

## Limites e cuidados

- O axe cobre só parte dos critérios WCAG; navegação por teclado e leitura
  real com leitor de tela continuam necessárias.

## Projetos relacionados

- [[meu-pdi]] — [[2026-10-11-mvp-fase-3-telas]], [[2026-10-12-sqlite-e-mcp]]
