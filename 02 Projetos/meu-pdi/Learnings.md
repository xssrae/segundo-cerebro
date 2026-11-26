---
type: learning
status: active
created: 2026-10-11
updated: 2026-11-26
tags:
  - meu-pdi
---

# Aprendizados do meu-pdi

- O artboard Fundamentos é normativo e as telas do protótipo são exemplos: a auditoria encontrou ~25 cores avulsas e contrastes reprovados que não devem chegar ao código. Ver [[ADR-005-design-system-em-tokens-css-e-componentes-proprios]].
- Paletas padrão removidas, hex proibido pelo ESLint e um teste que confere as classes de `tones.ts` contra o tema mantêm o design system como única fonte de cor. Ver [[Tailwind v4 - Tokens de design como única paleta]].
- Progresso agregado (meta = média das ações) deve ser calculado com frações exatas e arredondado uma vez no final.
- Arquivo inválido no vault vira item de `erros` na resposta, nunca exceção: uma nota quebrada no Obsidian não pode derrubar o painel.
- Em dev, `tsx watch` não subiu a API dentro do `concurrently` no Windows; `node --watch --import tsx` funcionou. Causa não confirmada.
- Caracteres invisíveis (BOM) digitados como literal no código podem ser gravados como byte bruto; usar `0xfeff`/`charCodeAt` em vez do literal.
- O axe pega `aria-controls` órfão quando abas do Radix são usadas sem painéis; toda aba precisa de `Tabs.Content`. Ver [[Acessibilidade - Erros comuns apontados pelo axe]].
- Rolagem horizontal em 375 px aparece em layouts de duas colunas com texto grande; checar `scrollWidth` no Playwright encontra o elemento. Ver [[Playwright - Isolamento do servidor nos testes E2E]].
- Dados do protótipo ficam em `fixtures/`; o vault real só recebe estrutura aprovada ou dados informados pela usuária.
- A verificação visual no painel do navegador é limitada pelo tamanho do painel; screenshots do Playwright nas três larguras são a validação confiável.
- Em layout flex com `flex-basis`, a soma das bases mais os `gap`s precisa caber na largura útil real (1080 px no painel em 1440), ou a última coluna cai para baixo; o protótipo não acusa isso porque não mede.
- `aria-label` em `span` sem papel é proibido pelo ARIA: contadores e rótulos curtos usam texto `sr-only` ao lado do valor visível.
- Com portas fixas e `reuseExistingServer`, o Playwright testa contra qualquer `npm run dev` aberto, inclusive no vault real; o e2e precisa de portas próprias. Ver [[Playwright - Isolamento do servidor nos testes E2E]].
- No `hono/client`, um caminho de rota montado em tempo de execução (`ENTIDADES.join('|')`) vira `string` e apaga os tipos de todas as rotas; o caminho precisa ser literal, e um teste o confere contra a lista. Ver [[hono-client - Rotas literais preservam os tipos]].
- No Windows, uma conexão `node:sqlite` aberta trava o arquivo: se a abertura falhar depois do `new DatabaseSync` (migração recusada), feche antes de relançar o erro. Ver [[node-sqlite - Banco local embutido no Node]].
- Um servidor MCP por stdio é iniciado pelo cliente na pasta dele (o vault), não na do repositório: resolva `.env` e caminhos a partir de `import.meta.url`, e nunca escreva no stdout fora do protocolo. Ver [[MCP - Servidor stdio iniciado pelo cliente]].
- Testes E2E paralelos contra um servidor compartilhado não podem gravar; as escritas ficam em testes com um banco `:memory:` novo por teste.
