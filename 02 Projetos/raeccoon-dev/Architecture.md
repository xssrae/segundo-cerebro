---
type: architecture
status: current
created: 2026-09-13
updated: 2026-10-08
tags:
  - raeccoon-dev
  - react
  - vite
---

# Arquitetura do raeccoon-dev

## Visão geral

O portfólio é uma SPA estática. `BrowserRouter` seleciona páginas, contextos React controlam idioma e tema, catálogos TypeScript fornecem experiências e projetos, e arquivos Markdown são incorporados ao bundle para formar o blog.

## Componentes

- **Entrada e navegação:** `src/main.tsx` monta o `BrowserRouter`; `src/App.tsx` registra Home, experiências, projetos e blog.
- **Apresentação:** páginas React combinam classes Tailwind, estilos globais e animações Framer Motion.
- **Sistema de interação:** tokens CSS e as classes semânticas `ui-surface`, `ui-pill`, `ui-link` e `ui-icon-button` padronizam borda, raio, foco e estados sem deslocamento; hover fica restrito a ponteiros finos e movimento reduzido é respeitado.
- **Home moderna:** a página inicial reúne apresentação, grupos de habilidades, experiências, projetos em destaque e artigo destacado em seções responsivas.
- **Habilidades:** `SkillsStack` organiza cinco grupos definidos em `profile.ts`, com ícones de categoria e itens em chips; grupos vazios são omitidos.
- **Idioma e tema:** contextos compartilhados escolhem conteúdo PT/EN e aparência clara/escura.
- **Projetos:** catálogos em `src/data/projects/pt.ts` e `eng.ts` implementam o tipo `Project`; detalhes usam `index` numérico e fallback posicional. Cards e detalhes aceitam capa opcional, impacto, desafios e funcionalidades.
- **Blog:** `src/data/posts/index.ts` carrega Markdown e imagens locais com `import.meta.glob`, interpreta frontmatter e expõe posts ordenados por data.
- **Markdown:** React Markdown, GFM, alertas e destaque de código renderizam os artigos. Na branch observada, o componente voltou a usar `try/catch` durante a construção do JSX e não possui Error Boundary efetivo para falhas da fase de renderização.
- **Tipografia:** a linha incorporada a `origin/dev` carrega JetBrains Mono por Google Fonts em `index.html`; a entrega local via Fontsource existe apenas na linha divergente `feature/cards-home` até que as branches sejam reconciliadas.
- **Spotify:** `NowPlaying` consulta o Spotify diretamente no navegador; essa implementação possui risco registrado em [[credenciais-spotify-no-cliente]].
- **Entrega:** o workflow da branch observada executa `npm install`, build e lint numa matriz Node 18/20/22 e aciona o deploy Netlify em push para `main`. Não há `public/_redirects`, typecheck dedicado nem transporte explícito do artefato entre jobs nessa branch.

## Rotas

- `/`
- `/experience` e `/experience/:id`
- `/projects` e `/projects/:id`
- `/blog` e `/blog/:slug`

```mermaid
flowchart LR
    Browser[BrowserRouter] --> Pages[Páginas React]
    Lang[Contexto de idioma] --> Pages
    Theme[Contexto de tema] --> Pages
    Catalog[Catálogos PT e EN] --> Projects[Projetos]
    Markdown[Markdown e frontmatter] --> Build[Vite import.meta.glob]
    Build --> Blog[Blog e artigos]
    Pages --> Spotify[Spotify Web API]
    CI[GitHub Actions] --> Build[Build e lint]
    Build --> Netlify[Deploy Netlify preparado]
```

## Limites atuais

- Variáveis prefixadas por `VITE_` são incorporadas ao cliente; não podem conter client secret ou refresh token.
- A linha de `origin/dev` no merge `8cf16c5` não contém fallback de SPA; acesso direto e recarga de rotas profundas podem falhar no Netlify.
- Variações entre índices dos catálogos PT/EN podem comprometer a identidade posicional; enquanto o campo `index` existir, ele é o identificador público preservado.
- O workflow descreve um deploy, mas não comprova que `NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_ID` ou o site estejam configurados.
- O layout moderno já foi incorporado à referência local de `origin/dev`, mas os commits posteriores de `feature/cards-home` permanecem fora dessa linha. Antes de liberar em `main`, é necessário reconciliar os reforços de entrega e robustez descritos em [[divergencia-entre-modern-layout-e-refinos-de-entrega]].
- O checkout possui trabalho local não commitado que troca o asset de perfil, ajusta tokens de cor e revisa somente o catálogo profissional PT. Essas alterações ainda não constituem arquitetura consolidada.

## Fontes no repositório

- `src/App.tsx`
- `src/data/projects/`
- `src/data/posts/index.ts`
- `src/components/ui/NowPlaying.tsx`
- `src/components/home/SkillsStack.tsx`
- `src/data/profile.ts`
- `src/index.css`
- `public/_redirects` em `feature/cards-home` (ausente em `origin/dev`/`8cf16c5`)
- `.github/workflows/webpack.yml`
