---
type: tasks
status: active
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
---

# Tarefas do estudo-concursos

Fases e critérios em [[estudo-concursos/Architecture|Arquitetura]], seção 11.

## Em andamento

- [ ] Responder as questões em aberto da arquitetura (concurso-alvo, celular, tempo semanal)

## Próximas ações

### Antes de codar

- [ ] Revisar e aceitar (ou ajustar) as ADRs 001 a 006
- [ ] Definir o concurso/cargo-alvo inicial e juntar o edital para a primeira importação
- [ ] Decidir se haverá revisão no celular e, se sim, registrar ADR sobre PWA/sincronização
- [ ] Decidir se o design system do [[meu-pdi]] será reaproveitado
- [ ] Definir o nome final do projeto e criar `C:\Projetos\estudo-concursos` com Git

### Fase 0 — Fundação

- [ ] Montar o scaffolding (Vite, Hono, TypeScript, Vitest, Playwright) espelhando o meu-pdi
- [ ] Criar a migração 001 do SQLite com `concurso`, `disciplina`, `topico` e `assunto`
- [ ] Configurar o CI com `tsc`, ESLint e testes
- [ ] Implementar o backup diário com `VACUUM INTO` e o teste de restauração

### Fase 1 — Edital e cobertura

- [ ] Criar o CRUD de concurso, disciplina e tópico na camada de serviços
- [ ] Implementar o importador de tópicos a partir de lista Markdown/CSV
- [ ] Construir a tela de cobertura do edital com status por tópico
- [ ] Vincular tópico a nota do vault e abrir por `obsidian://`

### Fase 2 — Revisão espaçada

- [ ] Verificar versão e licença da biblioteca FSRS candidata e registrar na ADR-003
- [ ] Implementar `dominio/revisao.ts` com testes de card novo, atrasado e lapso
- [ ] Construir a fila diária e a avaliação em 4 níveis

### Fase 3 — Questões e erros

- [ ] Modelar `questao`, `tentativa` e a lista fechada de causas de erro
- [ ] Construir cadastro por colagem e a tela de responder questão
- [ ] Implementar o caderno de erros com filtros e a ação "virar card"

### Fases 4 a 7

- [ ] Detalhar as tarefas das Fases 4 a 7 ao concluir a Fase 3

## Concluídas

- [x] Documentar requisitos, arquitetura e ADRs propostas (2026-11-08) — [[2026-11-08-planejamento-arquitetura]]
