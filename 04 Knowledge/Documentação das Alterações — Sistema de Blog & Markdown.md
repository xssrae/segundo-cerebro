---
type: reference
status: active
created: 2026-09-19
updated: 2026-09-19
tags:
  - blog
  - markdown
  - raeccoon-dev
---

# Documentação das Alterações — Sistema de Blog & Markdown

Este documento descreve as correções e melhorias implementadas no carregamento de arquivos Markdown (`.md`), na apresentação em layout de cards e na experiência de leitura no projeto **xssrae.dev**.

---

## 1. Contexto & Problema Identificado

* **Problema:** Os arquivos `.md` criados em `src/data/posts/` (como `em-breve.md` e `exemplo-post.md`) não apareciam na página do Blog (`/blog`).
* **Causa Raiz:** O arquivo [index.ts](file:///c:/Projetos/raeccoon-dev/src/data/posts/index.ts) tentava importar arquivos via `import.meta.glob('./posts/*.md')` em vez de referenciar a pasta atual `./*.md`. Além disso, o parsing de frontmatter dependia de biblioteca externa que exigia compatibilidade com Node `Buffer`.

---

## 2. Alterações Realizadas

### A. Processamento Dinâmico de Markdown
* **Arquivo:** [src/data/posts/index.ts](file:///c:/Projetos/raeccoon-dev/src/data/posts/index.ts)
* **Ajustes:**
  * **Glob Import corrigido:** Configurado `import.meta.glob<string>('./*.md', { query: '?raw', import: 'default', eager: true })` para carregar todos os posts da pasta em tempo de bundle.
  * **Parser de Frontmatter Nativo:** Criação de função pura para extração de metadados (`slug`, `title`, `excerpt`, `date`, `readTime`, `image_path`) sem necessidade de polyfills do Node.
  * **Cálculo Automático de Leitura:** Estimativa de tempo de leitura (`estimateReadTime`) calculada com base no volume de palavras quando não fornecido explicitamente.
  * **Ordenação Cronológica:** Posts com datas são ordenados do mais recente ao mais antigo.

---

### B. Layout de Cards no Blog
* **Arquivo:** [src/pages/Blog.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/Blog.tsx)
* **Ajustes:**
  * **Grid de Cards Responsivo:** Estruturado em 1, 2 ou 3 colunas (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`) com espaçamento adaptativo.
  * **Design & Interatividade:** Cada card apresenta índice numérico (`#01`, `#02`), indicador interativo de "Ler artigo", título com transição no hover, resumo do conteúdo e rodapé com tempo de leitura e data.
  * **Capa Condicional:** Imagem de capa exibida apenas quando presente no frontmatter, evitando espaços vazios.
  * **Estado Vazio:** Mensagem amigável bilíngue caso não haja artigos cadastrados.

---

### C. Página do Artigo em Modo Leitura
* **Arquivo:** [src/pages/BlogPost.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/BlogPost.tsx)
* **Ajustes:**
  * **Experiência Focada:** Container centralizado (`max-w-3xl`) com selo identificador `MODO LEITURA / READING MODE`.
  * **Suporte a Internacionalização:** Textos de navegação e mensagens de "Post não encontrado" integrados ao `useLanguage()`.
  * **Renderização Completa:** Suporte a títulos, parágrafos, listas, tabelas GFM, citações e blocos de código com destaque de sintaxe (`rehype-highlight` + `highlight.js`).
  * **Navegação de Retorno:** Botões de volta ao topo e rodapé direcionando para a listagem do blog.

---

### D. Ajustes de Home e Qualidade de Código (Lint)
* **[src/pages/Home.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/Home.tsx):** Destaque de post no Home adaptado para renderização fluida mesmo sem imagem de capa; dependência desnecessária removida do `useMemo`.
* **[src/pages/Projects.tsx](file:///c:/Projetos/raeccoon-dev/src/pages/Projects.tsx):** Dependência desnecessária removida do `useMemo` para atender aos padrões do `eslint-plugin-react-hooks`.

---

## 3. Validação dos Resultados

| Comando | Resultado | Status |
| :--- | :--- | :--- |
| `npm run lint` | 0 erros, 0 avisos | ✅ Aprovado |
| `npm run build` | Build Vite executado em < 500ms gerando `/dist` | ✅ Aprovado |

---

## 4. Como Adicionar Novos Posts

Basta criar um novo arquivo `.md` dentro de `src/data/posts/` seguindo o formato:

```markdown
---
slug: meu-novo-artigo
title: Título do Artigo
excerpt: Breve resumo que aparecerá no card.
date: '2026-09-01'
image_path: ''
readTime: ''
---

# Título do Conteúdo

Escreva seu conteúdo em Markdown normalmente aqui...
```
