---
type: adr
status: proposed
created: 2026-10-11
updated: 2026-10-11
tags:
  - meu-pdi
  - frontend
  - design-system
---

# ADR-005 — Design system em tokens CSS e componentes próprios sobre Radix

## Contexto

O design v2 foi aprovado em 2026-10-11 com 7 telas e o artboard
"Fundamentos do design system" (v0.2) no Artifact "Meu PDI — Dashboard". O
artboard define:

- tokens de cor (superfícies, texto, acento, status de ação, séries de
  gráfico, estado de meta, prioridade, trilhas, pilares e tipos de feedback);
- escala tipográfica Geist e Geist Mono;
- espaço, raio e elevação;
- 11 componentes e as regras de uso de cor.

O próprio artboard indica o destino no código: cada valor vira variável CSS
em `styles/tokens.css` e cada componente vira um arquivo em
`web/components`. A stack já prevê Tailwind, Radix e `lucide-react`
([[ADR-001-spa-local-com-api-node]]).

Uma auditoria das telas contra o artboard (2026-10-11) encontrou valores
fora dos tokens:

- cerca de 25 cores avulsas;
- três vermelhos diferentes para atraso;
- `h2` em 17 px nas telas e 18 px no token;
- tamanho 11 px usado 39 vezes sem token;
- dois cinzas de texto com contraste abaixo de 4,5:1.

Sem uma regra de precedência, cada tela implementada copiaria esses desvios.

Restrições de [[CodingPreferences]] que o design não cobre por completo:

- validação visual em 375, 768 e 1440 px, nos temas claro e escuro, mas o
  design só define o tema claro;
- hover condicionado a `(hover: hover) and (pointer: fine)`;
- estados de interação centralizados em tokens;
- superfície sem fluxo utilizável sai da navegação.

## Decisão

1. **O artboard Fundamentos é normativo; as telas são exemplos.** Quando uma
   tela diverge de um token, vale o token. Um valor que a tela usa e o
   artboard não define vira token novo no código e é registrado na seção
   Design system de [[meu-pdi/Architecture]]. Nunca vira valor avulso.
2. **Tokens em duas camadas no CSS.**
   - `src/web/styles/tokens.css` declara variáveis com os nomes do artboard
     (`--bg-ground`, `--text-1`, `--status-doing-bg`, `--trilha-3-fg`...).
   - O Tailwind v4 expõe as cores via `@theme inline`, sem
     `tailwind.config.js`. Raio, sombra e fontes ficam em `@theme static`
     no próprio `tokens.css`, porque um `@theme inline` com o mesmo nome da
     variável gera autorreferência. As paletas padrão do Tailwind são
     removidas. Componentes usam só classes semânticas, nunca hex.
   - O tema claro fica em `:root`. A estrutura aceita `[data-theme="dark"]`
     sem renomear tokens.
3. **Espaço segue a grade de 4 px do Tailwind.**
   - `space-1…7` do artboard coincide com `1…7` do Tailwind.
   - Os passos de 2, 6, 10 e 14 px usados nas telas são os meios-passos
     nativos (`0.5`, `1.5`, `2.5`, `3.5`).
   - Não há escala de espaço customizada.
4. **Componentes próprios**, um arquivo por componente em
   `src/web/components/`, com variantes tipadas.
   - Radix entra só onde há comportamento: Tabs, ToggleGroup, Dialog,
     DropdownMenu e Toast.
   - `select` nativo onde o design usa `select`.
5. **Gráficos em SVG próprio**: rosca, barra empilhada, progresso × tempo e
   linha do tempo, com cores das variáveis `--chart-*`. Nenhuma biblioteca
   de gráficos.
6. **Mapa único de domínio para token.** Um módulo, `web/components/tones.ts`,
   traduz `Status`, `EstadoMeta`, `Prioridade`, `TipoFeedback`, `Pilar` e
   `TrilhaId` em classes de token. As telas não escolhem cor.
   - Cor de trilha só identifica.
   - Cor de status só indica estado.
   - Status sempre aparece com ponto ou ícone e rótulo.
7. **Catálogo vivo** na rota `/_fundamentos`, carregada só em
   desenvolvimento (`import.meta.env.DEV`). Ela reproduz o artboard com os
   componentes reais e é o alvo dos testes visuais e de acessibilidade do
   Playwright.
8. **Ícones de `lucide-react`.** Os glifos de texto do design (`●` e `✓`)
   viram ícones com `aria-hidden` e rótulo.
9. **Geist e Geist Mono empacotadas via Fontsource**, nos pesos 400, 500, 600
   e 700, e 500 para a mono. Não há requisição ao Google Fonts como no
   protótipo. O nome exato do pacote é confirmado no npm na instalação.
10. **Tema claro na v1.** O tema escuro fica pendente de uma paleta
    desenhada. Até lá, a validação visual da v1 cobre só o tema claro, como
    exceção registrada a [[CodingPreferences]].

## Consequências

- Benefícios:
  - mudar uma cor ou um raio é editar uma linha de `tokens.css`;
  - o catálogo `/_fundamentos` detecta regressão visual antes das telas;
  - zero dependência de UI kit e de biblioteca de gráficos, com o bundle sob
    controle;
  - a regra de precedência resolve as divergências do protótipo sem
    reabrir o design.
- Custos e limitações:
  - os componentes precisam ser escritos e testados por conta própria, sem
    o pronto de um kit;
  - os gráficos SVG exigem cuidado com rótulos acessíveis (`role="img"`,
    `aria-label` com os valores);
  - o tema escuro não existe na v1, o que diverge da preferência registrada
    até ser desenhado;
  - algumas telas vão ficar levemente diferentes do protótipo, por exemplo
    o `h2` passa de 17 para 18 px.

## Alternativas consideradas

| Alternativa | Por que não |
|-------------|-------------|
| shadcn/ui | Traz tokens e visual próprios (`--primary`, `--muted`...) que precisariam ser reescritos para o vocabulário do artboard; o ganho sobre Radix direto é pequeno para 11 componentes. |
| Kit completo (MUI, Mantine) | Tema próprio difícil de alinhar aos tokens, bundle maior, e a stack dominada é Tailwind + Radix ([[CurrentStack]]). |
| Tokens só no `tailwind.config` (v3) | Valores presos ao build do Tailwind; SVG de gráfico e estilos inline não leem; troca de tema exige recompilar. |
| Recharts ou Chart.js | Quatro gráficos simples; a biblioteca pesaria mais que o código e dificultaria seguir os tokens. |
| Storybook ou Ladle para o catálogo | Segunda configuração de build para manter; uma rota de dev reaproveita o app real, o roteador e o Playwright existentes. |
| Seguir as telas pixel a pixel | Replicaria ~25 cores avulsas e contrastes reprovados; o artboard foi aprovado como fonte do sistema. |

## Referências

- [[meu-pdi/Architecture]]
- [[ADR-001-spa-local-com-api-node]]
- [[CodingPreferences]]
- Artifact "Meu PDI — Dashboard", página "Design system", artboards
  Fundamentos e Sidebar
