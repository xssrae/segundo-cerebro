---
type: learning
status: active
created: 2026-09-13
updated: 2026-09-28
tags:
  - raeccoon-dev
---

# Aprendizados do raeccoon-dev

- Rotas e links de projetos devem preservar o plural `/projects` e o identificador numérico do catálogo.
- A página de detalhe deve renderizar somente campos reais de `Project`, mantendo `githubUrl` como ação externa condicional.
- Antes de escolher um ícone, verificar os exports da versão instalada; `lucide-react@1.25.0` oferece `GitFork` e `ExternalLink`, mas não o ícone de marca `Github` usado na tentativa inicial.
- Quando o npm global estiver quebrado, as verificações podem usar os binários locais de Vite e ESLint sem alterar o projeto.
- Frontmatter e imagens do blog são processados em build time; veja [[Documentação das Alterações — Sistema de Blog & Markdown]] e [[Walkthrough - Capas de Posts e Filtro Busca por Tags no Blog]].
- Segredos não podem ser enviados ao bundle por variáveis `VITE_*`. Ver [[Vite - Variáveis VITE são públicas no navegador]].
- Uma SPA com `BrowserRouter` precisa de fallback no provedor estático. Ver [[SPA com BrowserRouter em hospedagem estática]].
- Estados de interação reutilizáveis ficam mais consistentes quando tokens e classes semânticas centralizam borda, raio, foco, hover e seleção.
- Hover visual deve ser condicionado a `(hover: hover) and (pointer: fine)` para não produzir estados presos ou irrelevantes em superfícies touch.
- Uma fonte empacotada por Fontsource remove a dependência de rede em runtime e torna o build responsável pela tipografia efetivamente entregue.
- Erros ocorridos durante a renderização de React Markdown precisam de Error Boundary; `try/catch` em torno do JSX não captura falhas da fase de render.
- Configuração de workflow e fallback versionados não confirmam, sozinhos, que o deploy Netlify esteja ativo na conta externa.
- Layout de cards de habilidades e largura dos itens são preocupações separadas; ajustes visuais precisam ser confirmados em desktop, tablet e mobile, nos temas claro e escuro.
- Uma branch de redesign baseada antes dos reforços de qualidade pode reintroduzir dependência de fonte remota, tratamento ineficaz de erros de renderização e ausência de fallback SPA. Comparar as branches antes da promoção é parte do trabalho de integração.
- Catálogos bilíngues devem manter em sincronia não só os índices, mas também capas, impacto, desafios e funcionalidades.
