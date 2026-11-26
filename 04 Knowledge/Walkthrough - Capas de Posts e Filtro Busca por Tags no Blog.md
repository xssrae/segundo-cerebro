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



Foram implementadas com sucesso as 2 novas funcionalidades no blog: suporte a imagens de capa (externas ou locais) e o sistema de tags com busca textual e filtros interativos.

## Alterações Realizadas

### 1. Suporte a Imagens de Capa (Internet e Local)
- **URLs da Internet:** No frontmatter de qualquer arquivo Markdown (`.md`), é possível usar `image_path: 'https://...'` (ou aliases como `cover:`, `image:`).
- **Imagens Locais:** Suporte para imagens armazenadas na própria pasta [src/data/posts/](file:///c:/Projetos/raeccoon-dev/src/data/posts/) (ex: `image_path: './minha-imagem.png'` ou `image_path: 'minha-imagem.png'`) via `import.meta.glob` do Vite, ou caminhos da pasta `public/` (ex: `image_path: '/icon.png'`).
- **Exibição:** Renderizadas com animação de hover e gradiente nos cards do Blog ([Blog.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/Blog.tsx)), no topo do artigo ([BlogPost.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/BlogPost.tsx)) e no post em destaque da página principal ([Home.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/Home.tsx)).

### 2. Tags e Sistema de Busca/Filtragem
- **Frontmatter com Tags:** Suporta múltiplos formatos nos arquivos `.md`:
  ```yaml
  tags:
    - Markdown
    - Tutorial
    - Dev
  # Ou em linha:
  tags: [Markdown, Tutorial, Dev]
  # Ou separados por vírgula:
  tags: Markdown, Tutorial, Dev
  ```
- **Barra de Busca Textual:** Pesquisa dinâmica em tempo real por título, resumo, conteúdo e tags do post.
- **Chips de Filtro por Tag:** Lista interativa com "Todos" e cada tag única com sua respectiva contagem de posts associados.
- **Tags nos Cards e Artigos:** Tags exibidas como mini-pills clicáveis nos cards para filtragem rápida, e exibidas no cabeçalho do artigo individual.
- **Tratamento de Busca Vazia:** Exibição amigável de estado vazio com botão "LIMPAR FILTROS" para restaurar a listagem.
- **Suporte a Idiomas:** Totalmente traduzido para Português e Inglês de acordo com a seleção de idioma do site.

## Arquivos Modificados
- [src/data/posts/index.ts](file:///c:/Projetos/raeccoon-dev/src/data/posts/index.ts)
- [src/pages/Blog.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/Blog.tsx)
- [src/pages/BlogPost.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/BlogPost.tsx)
- [src/pages/Home.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/Home.tsx)
- [src/data/posts/exemplo-post.md](file:///c:/Projetos/raeccoon-dev/src/data/posts/exemplo-post.md)
- [src/data/posts/em-breve.md](file:///c:/Projetos/raeccoon-dev/src/data/posts/em-breve.md)

## Validação e Testes
- **Build (`npm run build`):** Compilação TypeScript e Vite concluída com sucesso sem erros.
- **Lint (`npm run lint`):** ESLint executado com 0 avisos e 0 erros.
