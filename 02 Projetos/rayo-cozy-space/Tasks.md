---
type: tasks
status: active
created: 2026-09-13
updated: 2026-09-28
tags:
  - rayo
---

# Tarefas do rayo-cozy-space

## Próximas ações

- [ ] Conectar o repositório ao Netlify, selecionar `main` como produção e confirmar o build SSR no ambiente da conta.
- [ ] Criar/configurar o banco Neon de produção e cadastrar `DATABASE_URL` nos escopos necessários de build e functions.
- [ ] Definir a etapa que aplica migrações versionadas ao banco de produção antes de promover a aplicação.
- [ ] Configurar segredos de produção e entrega real de e-mails pelo Resend.
- [ ] Configurar no GitHub as proteções de `dev` e `main` e exigir os checks documentados.
- [ ] Registrar evidências de saúde, rollback e recuperação do banco no processo de deploy.
- [ ] Validar em deploy preview as rotas diretas dos editores, reload e recuperação após falha de autosave.
- [ ] Promover `feat/projetos-tarefas-editor` para `dev` pelo fluxo definido e confirmar que o commit `d8b4318` integra sem regressões.

## Concluídas documentadas

- [x] Migrar o workspace local para uma aplicação full-stack com PostgreSQL.
- [x] Disponibilizar execução local completa com Compose e migração one-shot.
- [x] Localizar a interface em PT-BR e adicionar tema persistente.
- [x] Implementar e validar o fluxo Kanban editável e responsivo.
- [x] Criar editores dedicados de projeto e tarefa com conteúdo rico, metadados e links estruturados.
- [x] Persistir documentos ricos e relações ordenadas por migração Drizzle.
- [x] Implementar autosave observável com fila, bloqueio de saída, erro e retry.
- [x] Preparar Git Flow, CI e configuração de build para Netlify no repositório.
- [x] Remover da interface os controles de importação/exportação de projetos e a superfície sem uso de etiquetas.
- [x] Adicionar remoção de tarefas por menu, confirmação e arquivamento persistente.
- [x] Reformular a criação de habilidades com campos claros, feedback de erro e layout responsivo.
