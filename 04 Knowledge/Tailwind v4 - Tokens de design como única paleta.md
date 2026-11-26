---
type: knowledge
status: evergreen
created: 2026-10-11
updated: 2026-10-11
tags:
  - tailwind
  - css
  - design-system
---

# Tailwind v4 - Tokens de design como única paleta

## Conceito

No Tailwind v4 a configuração é feita no CSS, com `@theme`. Dá para fazer
dos tokens do design system as únicas classes disponíveis: as paletas
padrão são zeradas, os tokens viram variáveis CSS e os componentes só
conhecem nomes semânticos. Trocar uma cor ou criar um tema passa a ser
editar variáveis, sem recompilar a configuração.

## Aplicação

- **Zerar o padrão** antes de declarar os tokens:
  `@theme { --color-*: initial; --radius-*: initial; --shadow-*: initial; --font-*: initial; --text-*: initial; }`.
  Reponha `--color-transparent` e `--color-current` se forem usados.
- **Cores com nomes do design** em `:root` (ex.: `--bg-shell`, `--text-2`)
  e ponte com `@theme inline { --color-shell: var(--bg-shell); }`. O
  `inline` faz o utilitário usar `var(--bg-shell)` diretamente, então um
  tema `[data-theme="dark"]` só redefine `:root`.
- **Escalas sem cor** (raio, sombra, fontes) direto em `@theme static { --radius-md: 10px; }`:
  vira utilitário e variável em `:root`, mesmo que não seja usada.
- **Tipografia composta** (tamanho, peso, entrelinha, tracking) como
  `@utility type-h1 { … }` em vez de várias classes por elemento.
- **Hover só com ponteiro fino:**
  `@custom-variant hover { @media (hover: hover) and (pointer: fine) { &:hover { @slot; } } }`.
  O alvo de toque usa a variante nativa `pointer-coarse:`.
- **Garantia mecânica:** ESLint com `no-restricted-syntax` recusando
  literais que casem com `#[0-9A-Fa-f]{3,8}` no código de interface, e um
  teste que confere se toda classe de um mapa domínio → token existe entre os
  `--color-*` do tema.

## Limites e cuidados

- Não use `@theme inline { --radius-xs: var(--radius-xs); }` com o mesmo
  nome: o Tailwind emite essa autorreferência em `@layer theme`. Só funciona
  porque a declaração fora de layer vence, e isso é frágil. Use nomes
  diferentes ou declare a escala direto em `@theme static`.
- Zerar `--text-*` remove `text-base`, `text-sm` etc.; valores arbitrários
  (`text-[15px]`) continuam possíveis e precisam de revisão.
- Classes montadas por concatenação não são encontradas pelo scanner; o mapa
  de tokens precisa ter as classes escritas por extenso.
- Utilitários `stroke-*`/`fill-*` também usam `--color-*`, o que permite
  colorir SVG de gráfico com os mesmos tokens.

## Projetos relacionados

- [[meu-pdi]]: [[ADR-005-design-system-em-tokens-css-e-componentes-proprios]]
- [[raeccoon-dev]]: também usa Tailwind com tokens e estados centralizados
