---
type: tasks
status: active
created: 2026-09-13
updated: 2026-10-08
tags:
  - raeccoon-dev
---

# Tarefas do raeccoon-dev

## Prioridade alta

- [ ] Remover client secret e refresh token Spotify do bundle e realizar a troca de token em função serverless ou backend.
- [ ] Revogar e substituir credenciais caso alguma variável sensível `VITE_SPOTIFY_*` já tenha sido usada em build publicado.
- [ ] Reconciliar `origin/dev`/`8cf16c5` com os reforços de `feature/cards-home` antes de liberar em `main`: restaurar fallback SPA, fonte local, Error Boundary e pipeline Node 22 com typecheck e artefato único.
- [ ] Concluir o trabalho local de 2026-10-07: versionar a nova foto de perfil, remover o asset JPG substituído e confirmar que o import da Home aponta para um arquivo rastreado.
- [ ] Sincronizar em `src/data/jobs/eng.ts` as revisões profissionais feitas no catálogo PT, preservando equivalência semântica entre os idiomas.
- [ ] Remover whitespace final de `src/data/jobs/pt.ts` e validar formatação antes do commit.

## Próximas ações

- [ ] Validar acesso direto e recarga em `/projects/0`, `/blog/<slug>` e `/experience/<id>` no ambiente publicado.
- [ ] Documentar as variáveis públicas permitidas e o endpoint seguro da integração Spotify.
- [ ] Confirmar na conta externa os segredos, o site e a execução do deploy Netlify em `main`.
- [ ] Validar a Home moderna e os cards de habilidades em 375, 768 e 1440 px, nos temas claro e escuro, após a reconciliação das branches.

## Concluídas documentadas

- [x] Corrigir o padrão de rota para `/projects/:id`.
- [x] Apresentar detalhes de projeto a partir dos campos reais do catálogo.
- [x] Transformar `githubUrl` em ação externa condicional.
- [x] Adicionar fallback SPA do Netlify para `index.html`.
- [x] Centralizar estados de interação em classes semânticas com foco visível, hover por capacidade e movimento reduzido.
- [x] Empacotar JetBrains Mono Variable localmente e proteger a renderização Markdown com Error Boundary.
- [x] Preparar em `feature/cards-home` o workflow de lint, typecheck, build, artefato e deploy Netlify.
- [x] Criar a Home moderna com grupos de habilidades, experiências, projetos e artigo destacado na branch `feat/modern-layout`.
- [x] Adicionar capas opcionais e apresentação responsiva aos cards e detalhes de projetos.
