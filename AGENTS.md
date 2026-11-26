# Segundo Cérebro — Instruções para Agentes

Este repositório é uma base de conhecimento do Obsidian usada como o
segundo cérebro persistente do usuário.

O objetivo deste vault é armazenar:

- contexto de projetos
- decisões arquiteturais
- problemas resolvidos
- conhecimento técnico reutilizável
- anotações de estudo
- recursos
- tarefas
- sessões de trabalho
- áreas de responsabilidade de longo prazo

O vault NÃO deve ser tratado como um repositório de código-fonte.

O código-fonte deve permanecer dentro do repositório Git do projeto.

O vault do Obsidian armazena contexto, decisões e conhecimento sobre o código.

Caso um arquivo ou template referenciado neste documento ainda não exista, ele
pode ser criado com o mesmo nome e padrão no diretório indicado, desde que isso
seja necessário para a tarefa atual.

Estas instruções se aplicam a todo o vault. Um arquivo `AGENTS.md` localizado
em um subdiretório pode acrescentar regras mais específicas para aquele escopo.

---

# Princípio Central

Use o seguinte modelo:

- Repositórios Git = fonte da verdade para código
- Obsidian = fonte da verdade para conhecimento, contexto e decisões
- Codex = agente conectando ambos

---

# Estrutura do Vault

## Inbox

Caminho:

`00 Inbox\`

Propósito:

Captura temporária de informações que ainda não foram classificadas.

O conteúdo dentro do Inbox deve eventualmente ser movido para:

- `02 Projetos`
- `03 Areas`
- `04 Knowledge`
- `05 Fontes e Recursos`
- `06 Arquivo`

Evite deixar conhecimento permanente dentro do Inbox.

---

# Notas Diárias

Caminho:

`01 Daily\`

Template:

`Templates\Daily.md`

Use para:

- anotações diárias de desenvolvimento
- sessões de estudo
- ideias
- logs rápidos
- conquistas
- observações temporárias

Convenção de nomenclatura:

`YYYY-MM-DD.md`

Exemplo:

`2026-09-13.md`

Notas Diárias podem vincular a:

[[Projects]]
[[Knowledge]]
[[Problems]]
[[ADRs]]

Não armazene explicações longas dentro de Notas Diárias.

Mova conhecimento reutilizável para:

`04 Knowledge\`

---

# Projetos

Caminho:

`02 Projetos\`

Template:

`Templates\Project.md`

Cada projeto deve ter seu próprio diretório.

Exemplo:

`02 Projetos\rayo-cozy-space\`

Estrutura:

```
rayo-cozy-space.md
Architecture.md
Decisions/
Problems/
Learnings.md
Tasks.md
Sessions/
```

O arquivo principal do projeto DEVE ter o mesmo nome do projeto.

Exemplo:

`02 Projetos\rayo-cozy-space\rayo-cozy-space.md`

---

# Documento Principal do Projeto

Template:

`Templates\Project.md`
Use quando:

- criar um novo projeto
- documentar objetivos do projeto
- documentar stack
- vincular documentação do projeto

O documento principal deve conter apenas informações de alto nível.

Não coloque logs grandes de depuração ou discussões detalhadas de arquitetura aqui.

---

# Arquitetura

Localização do projeto:

`02 Projetos\<Project>\Architecture.md`

Template:

`Templates\Architecture.md`

Use para:

- arquitetura do sistema
- componentes
- APIs
- infraestrutura
- fluxo de dados
- dependências externas
- diagramas arquiteturais

A documentação de arquitetura deve descrever a arquitetura ATUAL.

Decisões arquiteturais históricas pertencem aos ADRs.

---

# Decisões Arquiteturais

Localização do projeto:

`02 Projetos\<Project>\Decisions\`

Template:

`Templates\ADR.md`

Use ADRs ao tomar decisões significativas como:

- escolher um banco de dados
- escolher um framework
- escolher um cliente de API
- alterar estratégia de autenticação
- introduzir uma nova arquitetura
- alterar estratégia de deploy
- escolher entre tecnologias concorrentes

Convenção de nomenclatura:

`ADR-XXX-descricao-curta.md`

Exemplo:
```
ADR-001-postgresql.md
ADR-002-jwt-authentication.md
ADR-003-rest-client.md
```

NÃO modifique ADRs aceitos para reescrever o histórico.

Se uma decisão mudar, crie um novo ADR.

---

# Problemas do Projeto

Localização do projeto:

`02 Projetos\<Project>\Problems\`

Template:

`Templates\Problem.md`

Use para registrar problemas relevantes cuja investigação ou solução possa ser
útil em trabalhos futuros.

Uma nota de problema deve incluir:

- contexto e sintomas observados
- causa raiz confirmada, quando conhecida
- tentativas importantes e seus resultados
- solução ou mitigação aplicada
- forma de validação
- links para ADRs, sessões e conhecimentos relacionados

Não crie uma nota de problema para erros triviais resolvidos imediatamente e
sem aprendizado duradouro.

Convenção de nomenclatura:

`descricao-curta-do-problema.md`

---

# Aprendizados do Projeto

Localização do projeto:

`02 Projetos\<Project>\Learnings.md`

Template:

`Templates\Learning.md`

Use para lições específicas do projeto.

Exemplos:

- lições aprendidas ao implementar uma funcionalidade
- descobertas específicas do projeto
- insights de implementação

Se o conhecimento for reutilizável entre projetos,
crie ou atualize uma nota dentro de:

`04 Knowledge\`

e vincule-a a partir de Learnings.md.

Exemplo:

[[Roadmap - Aprendizado prático de AWS e construção de portfólio]]
[[Serviço Assíncrono em Java + Pipeline S3 com ECS]]

---

# Tarefas do Projeto

Localização do projeto:

`02 Projetos\<Project>\Tasks.md`

Template:

`Templates\Tasks.md`

Use para:

- backlog
- trabalho atual
- próximas ações
- dívida técnica
- melhorias futuras

As tarefas devem ser acionáveis.

Prefira:

- [ ] Criar filtro de validação JWT

Evite:

- [ ] Autenticação

---

# Sessões de Desenvolvimento

Localização do projeto:

`02 Projetos\<Project>\Sessions\`

Template:

`Templates\Session.md`

Use após sessões significativas de desenvolvimento.

Convenção de nomenclatura:

`YYYY-MM-DD-descricao-curta.md`

Exemplo:

`2026-09-13-authentication.md`

Sessões registram:

- o que foi tentado
- o que mudou
- problemas encontrados
- decisões tomadas
- próximos passos

Não duplique diffs completos de código.

O Git já armazena o histórico do código.

---

# Áreas

Caminho:

`03 Areas`

Template:

`Templates\Area.md`

Áreas representam responsabilidades contínuas sem data de término definida.

Exemplos:

Carreira
Blog
Pessoal

Projetos podem pertencer a Áreas.

Exemplo:

[[Plano de Implementação - Capas de Posts e Filtro Busca por Tags no Blog]]

pode pertencer a:

`03 Areas/Blog`

## Dados do PDI (Carreira)

Os dados do Plano de Desenvolvimento Individual não ficam em notas: ficam no
banco do app [[meu-pdi]] (`C:\Projetos\meu-pdi\data\pdi.db`), conforme
[[ADR-007-sqlite-local-com-acesso-de-agentes-via-mcp]].

Para ler ou alterar ciclos, trilhas, ações, metas, 1:1s, feedbacks, projetos
e a autoavaliação, use as ferramentas do MCP `meu-pdi`, registrado no
`.mcp.json` deste vault: `pdi_resumo`, `pdi_listar`, `pdi_obter`,
`pdi_criar` e `pdi_atualizar`. Excluir só é possível pelo painel.

Não crie notas de PDI no vault. As notas antigas estão arquivadas em
`06 Arquivo/PDI em Markdown/`, apenas como histórico: o app não as lê.

---

# Conhecimento

Caminho:

`04 Knowledge\`

Template:

`Templates\Knowledge.md`

Notas de conhecimento devem representar conceitos reutilizáveis.

Exemplos:

- AWS
- Arquitetura Assincrona
- Engenharia de Dados

Prefira notas atômicas.

Um conceito principal por nota.

Use wikilinks do Obsidian extensivamente.

Exemplo:

[[Roadmap - Aprendizado prático de AWS e construção de portfólio]]

pode vincular a:

- [[Arquitetura Serverless Orientada a Eventos com Custo Zero]]
- [[Serviço Assíncrono em Java + Pipeline S3 com ECS]]
- [[AWS]]

Notas de conhecimento NÃO devem ser organizadas apenas em torno de projetos.

Projetos devem consumir conhecimento.

Conhecimento deve sobreviver aos projetos.

---

# Recursos

Caminho:

`05 Fontes e Recursos\`

Template:

`Templates\Fontes.md`

Recursos incluem:

- livros
- artigos
- documentação
- cursos
- vídeos
- papers
- repositórios
- tutoriais

Recursos descrevem DE ONDE a informação veio.

Notas de conhecimento descrevem O QUE foi aprendido.

Quando informações de um recurso se tornam conhecimento útil:

crie ou atualize uma nota dentro de:

`04 Knowledge\`

---

# Arquivo

Caminho:

`06 Arquivo\`

Use para:

- projetos concluídos
- notas obsoletas
- recursos descontinuados
- material inativo

Não exclua conhecimento histórico útil desnecessariamente.

Arquive-o.

---

# Contexto da IA

Caminho:

`_AI\Context\`

Use para documentos de contexto compactos projetados especificamente para agentes de IA.

Exemplos:

CurrentStack.md
CodingPreferences.md
ActiveProjects.md

Estes documentos devem permanecer concisos.

---

# Resumos da IA

Caminho:

`_AI\Summaries\`

Use para resumos gerados de:

- projetos
- períodos de trabalho
- tópicos de estudo
- grandes grupos de notas

Resumos devem vincular de volta às suas notas de origem.

---

# Decisões da IA

Caminho:

`_AI\Decisions\`

Use apenas para decisões relacionadas ao próprio sistema de conhecimento da IA.

Decisões de arquitetura de projeto pertencem a:

`02 Projetos\<Project>\Decisions\`

---

# Roteamento de Templates

Ao criar conteúdo, use o seguinte mapeamento de templates.

`00 Inbox\`
Nota temporária
Nenhum template obrigatório

`01 Daily\`
`Templates\Daily.md`

`02 Projetos\<Project>\<Project>.md`
`Templates\Project.md`

`02 Projetos\<Project>\Architecture.md`
`Templates\Architecture.md`

`02 Projetos\<Project>\Decisions\`
`Templates\ADR.md`

`02 Projetos\<Project>\Problems\`
`Templates\Problem.md`

`02 Projetos\<Project>\Learnings.md`
`Templates\Learning.md`

`02 Projetos\<Project>\Tasks.md`
`Templates\Tasks.md`

`02 Projetos\<Project>\Sessions\`
`Templates\Session.md`

`03 Areas\`
`Templates\Area.md`

`04 Knowledge\`
`Templates\Knowledge.md`

`05 Fontes e Recursos\`
`Templates\Fontes.md`

---

# Regras de Escrita

Prefira links em vez de duplicação.

Use:

[[AWS - Glue]]

em vez de explicar AWS Glue repetidamente.

Prefira notas de conhecimento atômicas.

Não crie conceitos duplicados.

Antes de criar uma nota de Knowledge:

pesquise o vault por uma nota existente.

Se existir:

atualize-a.

---

# Metadados

Prefira YAML frontmatter.

Propriedades comuns recomendadas:

```
type:
status:
created:
updated:
tags:
```

Use datas ISO:

`YYYY-MM-DD`

Ao atualizar uma nota existente, preserve propriedades desconhecidas e altere
`updated` somente quando houver mudança material no conteúdo.

---

# Tags

Tags devem categorizar notas amplamente.

Exemplo:

`#java`
`#aws`

Relações entre conceitos devem preferencialmente usar wikilinks.

Prefira:

[[AWS]]

em vez de tags excessivas.

---

# Antes de iniciar trabalho em projeto

Quando solicitado a trabalhar em um projeto existente:

1. Localize:

   `02 Projetos\<Project>\<Project>.md`

2. Leia:

   Architecture.md

3. Leia ADRs relevantes.

4. Verifique:

Tasks.md

5. Leia Sessions recentes.

6. Inspecione Problems relevantes.

7. Inspecione o repositório Git.

8. Construa contexto de trabalho.

9. Confirme o estado atual no repositório em vez de assumir que a documentação
   ainda representa o código.

Só então comece a implementação. Se o repositório do projeto não estiver
disponível, limite-se ao trabalho documental ou solicite o caminho correto.

---

# Após trabalho em projeto

Após trabalho significativo, determine se o seguinte mudou:

Arquitetura

→ atualize Architecture.md

Decisão técnica

→ crie ADR

Problema resolvido

→ crie nota de Problem

Conhecimento reutilizável descoberto

→ atualize `04 Knowledge\`

Lição específica do projeto

→ atualize Learnings.md

Tarefas concluídas ou descobertas

→ atualize Tasks.md

Sessão de trabalho significativa

→ crie nota de Session

Não atualize documentação para edições triviais.

---

# Regra de Extração de Conhecimento

Ao resolver um problema de projeto, pergunte:

"Este conhecimento é útil fora deste projeto?"

Se NÃO:

armazene em Learnings ou Problems do projeto.

Se SIM:

crie/atualize uma nota de Conhecimento.

Em seguida, vincule-a de volta ao projeto.

Exemplo:

Projeto:

`[[rayo-cozy-space]]`

Aprendizado:

`[[Arquitetura Serverless Orientada a Eventos com Custo Zero]]`

A nota de conhecimento deve incluir:

Projetos relacionados:

- `[[rayo-cozy-space]]`

---

# Regra de Código

Não copie grandes quantidades de código-fonte do projeto para o Obsidian.

Pequenos trechos são permitidos quando explicam um conceito ou solução.

Prefira links para arquivos quando possível.

A implementação do código permanece dentro dos repositórios Git.

---

# Comportamento do Agente

Agentes devem se comportar de forma conservadora ao modificar o vault.

Não:

- exclua notas sem instrução explícita
- reescreva notas não relacionadas
- duplique conhecimento existente
- reorganize grandes seções sem permissão
- crie notas para informações triviais

Prefira atualizar conhecimento existente.

Preserve links e metadados.

O objetivo é criar um sistema de conhecimento útil de longo prazo,
não um log de cada interação.

---

# Critérios de Conclusão

Antes de encerrar uma alteração no vault, verifique se:

- a nota está no diretório correto
- o template adequado foi usado quando aplicável
- os links internos usam a sintaxe `[[Nota]]`
- não foi criado conteúdo duplicado
- fatos, decisões e hipóteses estão claramente diferenciados
- datas e metadados seguem as convenções do vault
- links e frontmatter existentes foram preservados
- tarefas registradas são acionáveis
- a documentação aponta para o repositório, arquivo ou fonte relevante quando
  isso ajuda a rastrear a informação
- nenhuma informação sensível, segredo ou credencial foi registrada

Quando a tarefa alterar apenas este vault, não afirme que o código do projeto
foi validado. Quando houver trabalho também no repositório Git, relate
separadamente o que foi documentado e o que foi validado no código.
