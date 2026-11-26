---
type: reference
status: concluido
created: 2026-09-19
updated: 2026-09-19
tags:
  - blog
  - markdown
  - raeccoon-dev
---



Adicionar suporte a imagens de capa nos posts do blog (tanto links externos da internet quanto imagens locais) e implementar a funcionalidade de busca por texto e filtragem por tags na listagem de posts e detalhes do post.

## User Review Required

> [!NOTE]
> As imagens de capa poderão ser informadas no frontmatter Markdown usando `image_path: 'https://...'` (URL da internet), `/caminho.png` (pasta `public/`) ou imagens locais em `src/data/posts/`. Também haverá suporte para aliases como `cover:` ou `image:`.

> [!NOTE]
> As tags poderão ser informadas no frontmatter como lista YAML (`tags: [React, TypeScript]`), lista multilinha ou string separada por vírgulas (`tags: React, TypeScript`).

## Proposed Changes

### Dados dos Posts (`src/data/posts/`)

#### [MODIFY] [index.ts](file:///c:/Projetos/raeccoon-dev/src/data/posts/index.ts)
- Adicionar campo `tags: string[]` à interface `Post`.
- Suportar carregamento de imagens locais em `src/data/posts/` via `import.meta.glob` (`./*.{png,jpg,jpeg,webp,svg,gif,avif}`).
- Atualizar `parseFrontmatter` para suportar arrays de tags (formatos `[tag1, tag2]`, multilinha `- tag1`, ou texto separado por vírgula).
- Atualizar `parsePost` para resolver URLs da internet (`http://`, `https://`), caminhos absolutos (`/img.png`) e imagens relativas da pasta de posts.

#### [MODIFY] [exemplo-post.md](file:///c:/Projetos/raeccoon-dev/src/data/posts/exemplo-post.md)
- Adicionar imagem de capa via URL da internet e tags de exemplo (`[Markdown, Tutorial, Dev]`).

#### [MODIFY] [em-breve.md](file:///c:/Projetos/raeccoon-dev/src/data/posts/em-breve.md)
- Adicionar tags de exemplo (`[Novidades, Blog]`).

---

### Componentes e Páginas (`src/pages/`)

#### [MODIFY] [Blog.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/Blog.tsx)
- Adicionar barra de busca por texto (filtra por título, resumo e tags) com ícone de pesquisa e botão de limpar.
- Adicionar barra de filtros por tag com chips interativos ("Todos" + tags extraídas dinamicamente dos posts).
- Exibir tags nos cards dos posts com clique interativo para filtrar.
- Exibir imagens de capa nos cards com efeitos de hover e transição suaves.
- Adicionar estado visual quando nenhum resultado for encontrado com botão "Limpar Busca / Filtros".
- Suporte a i18n (PT / EN) para todos os novos textos da interface.

#### [MODIFY] [BlogPost.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/BlogPost.tsx)
- Exibir a imagem de capa em destaque no topo do post.
- Exibir as tags do post no cabeçalho/metadados com ícones correspondentes.
- Suporte a i18n (PT / EN).

## Verification Plan

### Automated Tests / Build
- Executar `npm run build` para garantir que o bundle do Vite compila perfeitamente sem erros de TypeScript ou importação.
- Executar `npm run lint` para garantir aderência às regras de estilo do projeto.

### Manual Verification
- Testar a busca por texto de posts.
- Testar a filtragem por cliques nas tags (tanto na barra de filtros quanto nos cards).
- Testar a exibição de capas com URLs externas da internet e locais.
- Testar alternância de idioma (PT / EN) e modo escuro/claro.
