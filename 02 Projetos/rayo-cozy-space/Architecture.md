---
type: architecture
status: current
created: 2026-09-13
updated: 2026-09-28
tags:
  - tanstack-start
  - postgresql
  - better-auth
---

# Arquitetura do rayo-cozy-space

## Visão geral

A aplicação é full-stack e centrada em um workspace privado por usuário. As rotas TanStack renderizam a interface e chamam funções de servidor autenticadas; essas funções validam a entrada, resolvem o workspace da sessão e persistem os dados no PostgreSQL por meio do Drizzle.

## Contexto do sistema

O usuário cria uma conta, mantém projetos e tarefas, executa sessões de foco, organiza habilidades e etiquetas, importa o workspace legado e consulta relatórios. A separação entre usuários ocorre pelo `ownerUserId` do workspace e pelo `workspaceId` das entidades de domínio.

## Componentes

- **Interface:** rotas em `src/routes`, shell compartilhado, páginas de visão geral e listas, além de editores dedicados em `/projects/$projectId` e `/tasks/$taskId`.
- **Edição de entidades:** Tiptap edita documentos ricos limitados a blocos aprovados; metadados, skills, tags e links estruturados compõem o mesmo rascunho de projeto ou tarefa.
- **Autosave:** `useAutosave` serializa gravações, evita duplicatas, expõe os estados `idle`, `saving`, `saved` e `error`, oferece retry e tenta concluir a gravação antes de navegar ou descarregar a página.
- **Estado do workspace:** provider consultando funções de servidor; a antiga persistência local é usada somente como fonte de importação assistida.
- **Superfícies de organização:** a interface expõe habilidades como taxonomia gerenciável. Etiquetas continuam no modelo e nas associações internas, mas não possuem item de navegação nem aba própria.
- **Ações de cartões:** projetos e tarefas oferecem arquivamento persistente por funções de servidor; a remoção de tarefa exige confirmação e invalida a consulta do workspace após sucesso.
- **Projetos:** os botões de importação e exportação foram retirados da página de projetos; a importação assistida continua sendo uma capacidade separada do workspace.
- **Backend:** funções autenticadas em `src/server` para workspace, foco, taxonomias, importação e relatórios.
- **Autenticação:** Better Auth com tabelas de usuário, conta, sessão e verificação; Resend é a integração prevista para mensagens reais.
- **Dados:** PostgreSQL com schema Drizzle, documentos ricos em JSONB, links ordenados de projeto/tarefa, relações de skills e tags, sessões de foco, pausas, preferências e controle de importação.
- **Infraestrutura local:** Compose inicia PostgreSQL, executa uma migração one-shot e só então inicia a aplicação na porta 3000.
- **Integração contínua:** pull requests para `dev` e `main` passam por política de branches, migrações, lint, tipos, testes, build Netlify e E2E com PostgreSQL de serviço.
- **Entrega preparada:** o build usa o adaptador Netlify quando `NETLIFY=true`; `main` é a branch de produção prevista. Conexão do site, proteções e segredos dependem de configuração externa ainda não confirmada. Neon permanece como banco gerenciado pretendido.

## Fluxo de dados

```mermaid
flowchart LR
    User[Usuário] --> UI[React e rotas TanStack]
    UI --> Auth[Better Auth]
    UI --> SF[Server Functions]
    UI --> Editors[Editores dedicados]
    Editors --> Autosave[Autosave serializado]
    Autosave --> SF
    SF --> Session[Resolver sessão e workspace]
    Session --> DB[(PostgreSQL)]
    Import[Workspace local legado] --> Assistant[Importação assistida]
    Assistant --> SF
    DB --> Reports[Relatórios e exportação CSV]
```

## Invariantes relevantes

- Cada usuário possui um único workspace proprietário.
- Projetos e tarefas são sempre filtrados pelo workspace autenticado.
- Tarefas concluídas ficam com progresso 100; a mudança para outro estado restaura um progresso não concluído.
- Há no máximo uma sessão de foco ativa ou pausada por workspace.
- Skills e tags são taxonomias separadas e podem ser associadas a projetos, tarefas e sessões.
- A importação legada é idempotente e só remove dados locais após sucesso e confirmação explícita.
- Conteúdo rico só aceita o subconjunto de nós e links seguros validado no servidor e tem limite serializado de 100 KB.
- Mover um cartão atualiza apenas estado, progresso e conclusão; não reenvia conteúdo potencialmente obsoleto do editor.
- Remover uma tarefa na interface significa arquivá-la de modo persistente, não apenas escondê-la no estado local.

## Fontes no repositório

- `src/db/schema.ts`
- `src/server/`
- `src/routes/`
- `src/hooks/use-autosave.ts`
- `src/lib/rich-document.ts`
- `compose.yaml`
- `.github/workflows/ci.yml`
- `netlify.toml`
- `README.md`
