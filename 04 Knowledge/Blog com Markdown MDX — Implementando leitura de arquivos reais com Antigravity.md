---
type: reference
status: historico
created: 2026-09-19
updated: 2026-09-19
tags:
  - blog
  - markdown
  - raeccoon-dev
---

Este post descrever como foi feito todo o processo de implementação da feature de Posts utilizando **arquivos markdown reais** alocados no projeto, além das correções e melhorias implementadas no carregamento de arquivos (`.md`), na apresentação em layout de cards e na experiência de leitura no projeto **raeccoon.dev**.

Como desenvolvedora - majoritariamente - Backend e que não atua no dia dia com Front-end, fazer a manutenção do blog com posts hard-coded em arquivos TypeScript foi desafiador, mas eu queria de algum modo melhorar facilitar minha vida, escrevendo diretamente no Markdown.

Para resolver isso sem me afundar em configurações complexas, decidi usar inteligência artificial ao meu favor. O resultado foi a transformação completa da engenharia de conteúdo do meu site — tudo de forma limpa, dinâmica e modular.

# Primeira Ideia: Substituindo Bundlers Rígidos por Parsing Dinâmico

O desafio inicial parecia pedir integrações tradicionais como plugins de Rollup/MDX para transformar arquivos Markdown em módulos React individuais. No entanto, essa abordagem traz uma complexidade desnecessária de configuração e dificulta o carregamento dinâmico.

## Contexto e Problema Identificado

* **Problema:** Os arquivos `.md` criados em `src/data/posts/` (como `em-breve.md` e `exemplo-post.md`) não apareciam na página do Blog (`/blog`).
* **Causa Raiz:** O arquivo [index.ts](file:///c:/Projetos/raeccoon-dev/src/data/posts/index.ts) tentava importar arquivos via `import.meta.glob('./posts/*.md')` em vez de referenciar a pasta atual `./*.md`. Além disso, o parsing de frontmatter dependia de biblioteca externa que exigia compatibilidade com Node `Buffer`.

## Abordagem escolhida

A solução mais inteligente foi combinar o `import.meta.glob` nativo do Vite com as bibliotecas **`gray-matter` + `react-markdown`**. 

> [!NOTE]  
> Optei por **não usar `@mdx-js/rollup`** como plugin de bundler principal, pois ele exige transformar cada `.md` individualmente como módulo React (`.mdx`), o que complica o `import.meta.glob` e o carregamento dinâmico. 
> A combinação `gray-matter` (parse do frontmatter) + `react-markdown` (renderização) é igualmente poderosa, mais simples de configurar, e permite componentes React customizados via a prop `components` do `react-markdown`.

## Dependencias necessárias

| Pacote | Versão | Função |
|---|---|---|
| `gray-matter` | `^4.0.3` | Parseia o frontmatter YAML dos arquivos `.md` |
| `react-markdown` | `^9.x` | Renderiza Markdown como JSX com suporte a componentes customizados |
| `remark-gfm` | `^4.x` | GitHub Flavored Markdown (tabelas, checkboxes, strikethrough) |
| `rehype-highlight` | `^7.x` | Syntax highlighting de blocos de código |
| `highlight.js` | `^11.x` | Engine de highlight (peer dep do rehype-highlight) |
| `@types/gray-matter` | dev | Tipos TypeScript para gray-matter |

## Arquitetura

```
src/
├── data/
│   └── posts/
│       ├── index.ts          ← MODIFY: usa import.meta.glob para carregar .md
│       ├── em-breve.md       ← NEW: post placeholder em formato .md
│       └── exemplo.md        ← NEW: post de exemplo demonstrando recursos
├── components/
│   └── blog/
│       └── MarkdownRenderer.tsx  ← NEW: componente reutilizável para renderizar MD
└── pages/
    └── BlogPost.tsx          ← MODIFY: usa MarkdownRenderer ao invés de whitespace-pre
```

## Mudanças realizadas no código

### Camada de dados

####  index.ts
- Manteve a interface `Post` idêntica (compatibilidade total)
- Adicionei a função `loadPosts()` que usa `import.meta.glob` para importar todos os `*.md` como strings raw
- Usei o `gray-matter` para parsear cada arquivo: extrai frontmatter como metadados e o resto como `content`
- Calculei `readTime` automaticamente baseado na contagem de palavras (se não fornecido no frontmatter)
- Exportei `posts` como array já processado (mesmo contrato de antes)

```ts
// Leitura dos arquivos .md em build time
const modules = import.meta.glob('./posts/*.md', { as: 'raw', eager: true })

// Para cada arquivo: gray-matter(rawContent) → { data: frontmatter, content: markdown }
// content é armazenado como string markdown e passado para MarkdownRenderer no BlogPost
```

---
### Componentes

#### MarkdownRenderer.tsx
- Componente que recebe `content: string` (markdown) e renderiza via `react-markdown`
- Configura `remarkPlugins: [remarkGfm]` e `rehypePlugins: [rehypeHighlight]`
- Define mapa de componentes customizados para estilizar `h1`, `h2`, `p`, `code`, `blockquote`, etc. com as classes Tailwind do projeto
- Importa tema de highlight (`highlight.js/styles/github-dark.css`)

---

### Páginas

#### BlogPost.tsx
-  Passou a importar e usar `<MarkdownRenderer content={post.content} />` no lugar do `<div>` com `whitespace-pre-line`
- Adicionado o suporte à exibição da imagem do post (`image_path`) no topo do artigo
- Adicionado o botão "Voltar ao blog" no topo para melhor navegação

---

## Segunda Ideia: Capas de Posts e Filtro Busca por Tags no Blog

Gerenciar mídias em aplicações estáticas costuma exigir indexar as midias nos diretórios dentro do projeto. Mas eu amo deixar as coisas bonitinhas, então não poderia deixar isso passar.

Como a nova feature de importar arquivos .md no Blog já passará a exigir uma adição grande de novos arquivos ao projeto a partir de agora, pensei em uma alternativa para, evitar ficar colocando mais arquivos localmente no projeto, mas quando não tiver outro jeito, possibilitar a adição das capas de forma simples!

Dessa forma,  a nova arquitetura passa a mapear e resolver automaticamente múltiplos formatos de origem para as capas dos artigos no atributo `image_path`:

- **URLs Internacionais:** Endereços externos diretos da web (`https://...`).
- **Diretório Público:** Caminhos absolutos para arquivos estáticos (`/imagens/post.png`).
- **Mídias Co-localizadas:** Imagens locais salvas diretamente na pasta dos artigos, resolvidas via padrão de busca global do Vite.


> [!NOTE]
> As imagens de capa poderão ser informadas no frontmatter Markdown usando `image_path: 'https://...'` (URL da internet), `/caminho.png` (pasta `public/`) ou imagens locais em `src/data/posts/`. Também haverá suporte para aliases como `cover:` ou `image:`.

> [!NOTE]
> As tags poderão ser informadas no frontmatter como lista YAML (`tags: [React, TypeScript]`), lista multilinha ou string separada por vírgulas (`tags: React, TypeScript`).


Essa abordagem unificou a exibição das capas nos cards da página inicial, no topo do artigo e nas prévias do blog, permitindo total liberdade na organização dos arquivos da forma que eu quiser.

**Tags Híbridas e Busca em Tempo Real sem Dependências Pesadas**

Tratar entradas de dados em arquivos estáticos costuma gerar erros quando diferentes autores — ou a mesma pessoa em dias diferentes — formatam metadados de maneiras distintas. A camada de tratamento de dados foi desenhada para aceitar tags no YAML em lista inline (`[React, Dev]`), lista multilinha ou string separada por vírgulas, padronizando tudo em arrays do TypeScript.

Com esses dados limpos, a interface do blog ganhou uma barra de busca dinâmica e chips interativos de filtro por tags com contagem em tempo real. Toda essa lógica roda no lado do cliente, integrada ao sistema de internacionalização (PT/EN) do site.

## Mudanças no Código

### Dados dos Posts (`src/data/posts/`)

#### index.ts
- Adicionar campo `tags: string[]` à interface `Post`.
- Suportar carregamento de imagens locais em `src/data/posts/` via `import.meta.glob` (`./*.{png,jpg,jpeg,webp,svg,gif,avif}`).
- Atualizar `parseFrontmatter` para suportar arrays de tags (formatos `[tag1, tag2]`, multilinha `- tag1`, ou texto separado por vírgula).
- Atualizar `parsePost` para resolver URLs da internet (`http://`, `https://`), caminhos absolutos (`/img.png`) e imagens relativas da pasta de posts.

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

---

### Componentes e Páginas (`src/pages/`)

#### Blog.tsx
- Adicionar barra de busca por texto (filtra por título, resumo e tags) com ícone de pesquisa e botão de limpar.
- Adicionar barra de filtros por tag com chips interativos ("Todos" + tags extraídas dinamicamente dos posts).
- Exibir tags nos cards dos posts com clique interativo para filtrar.
- Exibir imagens de capa nos cards com efeitos de hover e transição suaves.
- Adicionar estado visual quando nenhum resultado for encontrado com botão "Limpar Busca / Filtros".
- Suporte a i18n (PT / EN) para todos os novos textos da interface.

#### BlogPost.tsx
- Exibir a imagem de capa em destaque no topo do post.
- Exibir as tags do post no cabeçalho/metadados com ícones correspondentes.
- Suporte a i18n (PT / EN).

---

## Como Adicionar Novos Posts

Após a implementação, para publicar um novo post basta:

1. Criar `src/data/posts/meu-post.md` com o seguinte template:
```markdown
---
slug: meu-post
title: Título do Post
excerpt: Resumo curto que aparece no card do blog.
date: 2024-01-15
readTime: 5 min       # opcional: calculado automaticamente se omitido
image_path: /images/blog/meu-post.jpg  # opcional
---

Conteúdo aqui...
```
2. Fazer commit — o post aparece automaticamente na listagem e tem sua própria URL `/blog/meu-post`.

# Conclusão

Delegar a reestruturação da arquitetura para uma ferramenta de IA acelerou a transição para um ecossistema estático de alto desempenho. Hoje, publicar um novo artigo no blog exige apenas a criação de um arquivo `.md` simples e um _commit_ no repositório, deixando toda a renderização e categorização a cargo da pipeline automatizada.

Qual foi a última vez que você usou uma ferramenta de inteligência artificial não apenas para gerar código rápido, mas para repensar a arquitetura de um projeto pessoal?

# Links Uteis

- Antigravity
- Vite 