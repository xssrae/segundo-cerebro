---
type: plan
status: active
created: 2026-11-17
updated: 2026-11-17
tags:
  - carreira
  - linkedin
---

# Plano de melhoria do perfil no LinkedIn

Plano da área [[Carreira]] para o perfil [[Linkedin|linkedin.com/in/xssrae]].
Público-alvo: recrutadores e líderes de backend, por causa do objetivo de
mudar de empresa em até dois anos registrado em [[Quem sou eu]].

## Diagnóstico

- Avaliação feita em 2026-10-12 com a rubrica de 12 itens do skill `/li-profile`.
- Perfil conferido de novo em 2026-11-17: headline, Sobre, destaques e
  competências continuam iguais.
- Fonte do cargo atual e dos projetos: catálogo de experiências e projetos do
  portfólio [[raeccoon-dev]], fornecido em 2026-11-17.
- Nota atual: **28/100**. Meta para 2026-12-15: **72/100** com números reais
  no cargo atual; cerca de **68/100** sem eles.

| Item | Hoje | Meta | O que falta |
| --- | --- | --- | --- |
| Cargo atual | 0/10 | 8/10 | Sem descrição desde jan/2026 |
| Headline | 3/12 | 10/12 | Só cargo e stack, 70 de 220 caracteres |
| Recomendações | 0/8 | 5/8 | Nenhuma recebida |
| Sobre, primeiras linhas | 2/10 | 9/10 | Abre com autodescrição e jargão |
| Sobre, corpo | 2/10 | 8/10 | Sem número, sem próximo passo, "Especialista" contradiz "Jr" |
| Atividade | 3/10 | 6/10 | Só compartilhamentos, 3 impressões em 7 dias |
| Competências | 1/6 | 5/6 | Topo mostra Cibersegurança, Linux, Python, Ethical Hacking |
| Banner | 1/6 | 5/6 | Banner institucional do Itaú |
| Destaques | 3/8 | 7/8 | Dois posts antigos e fora do foco, sem projeto |
| Experiência anterior | 4/8 | 7/8 | Estágio descreve tarefas, sem números, com erros |
| Contato | 4/6 | 6/6 | Sem link do GitHub |
| Foto | 5/6 | 5/6 | Já está boa |

## Posicionamento

No cargo atual, na comunidade de Recuperação PF, o trabalho já é arquitetura
orientada a eventos: microsserviços em Java e Kotlin com Kafka e SQS. O
[[noctus]] repete o mesmo tema fora do trabalho. Por isso o perfil passa a se
apresentar como **backend de sistemas orientados a eventos**, e não mais pelo
atendimento, que foi a área do estágio.

## Plano por item

Ordem: do item que mais perde pontos para o que menos perde.

### 1. Cargo atual (0 → 8)

- [ ] Colar o texto abaixo em Experiência → Engenheira de Software Jr
- [ ] Trocar o colchete por um número real (eventos por dia, latência, mensagens recuperadas da DLQ, custo) ou apagar a frase
- [ ] Vincular Java, Kotlin e Apache Kafka como competências do cargo

```
Comunidade de Recuperação PF: sistemas distribuídos para a recuperação de crédito de pessoa física.
- Construo microsserviços orientados a eventos em Java, Kotlin e Spring Boot, integrados por Apache Kafka e AWS SQS, com DLQ e controle de backpressure. [Resultado com número: eventos por dia, latência, mensagens recuperadas da DLQ.]
- Pipelines serverless de dados com Lambda, Glue e S3, tudo em Terraform.
- Instrumento os serviços com Datadog, Grafana e Splunk, e uso agentes de IA (Claude Code e Devin) do refinamento ao code review.
Stack: Java, Kotlin, Spring Boot, Kafka, SQS, Lambda, Glue, S3, Cassandra, Terraform, Docker e ECS.
```

### 2. Headline (3 → 10)

- [ ] Escolher uma das versões em [[#Descrições sugeridas]]
- [ ] Ler no celular: as primeiras palavras precisam fazer sentido sozinhas

### 3. Recomendações (0 → 5)

Meta: 3 recomendações recebidas, cada uma citando uma entrega.

- [ ] Pedir a quem acompanhou o estágio (liderança ou mentoria)
- [ ] Pedir a um colega da Recuperação PF
- [ ] Pedir a quem organizou a palestra na STEM GIRLS (prova de comunicação)
- [ ] Escrever antes uma recomendação para cada pessoa, para facilitar a troca

Mensagem de pedido:

```
Oi, [nome]! Estou atualizando meu LinkedIn e uma recomendação sua faria muita diferença. Se puder, fala de uma entrega concreta nossa, tipo [o consumidor Kafka / a jornada de cartões], e do resultado. Duas ou três frases já bastam. Se quiser, também escrevo uma pra você.
```

### 4. Sobre (4 → 17, somando as duas partes)

- [ ] Tirar "Especialista em DevOps", "sólida experiência", "alta performance" e "Habilidade comprovada"
- [ ] Colar a versão de [[#Descrições sugeridas]], mantendo a mesma linha da headline

### 5. Atividade (3 → 6)

Meta: 1 publicação própria por semana e 3 comentários com opinião.

- [ ] Publicar o 1º post a partir de um aprendizado já registrado no vault
- [ ] Separar 15 min em 3 dias da semana para comentar posts de backend, Kafka e AWS
- [ ] Parar de compartilhar sem comentário: se compartilhar, escrever 2 linhas próprias

Pautas com material pronto no vault:

- [[Kafka - Confirmar offset após efeito persistente]]: o erro que o Noctus evita
- [[Vite - Variáveis VITE são públicas no navegador]]: segredo que vaza para o navegador
- [[Autosave confiável em editores de entidades]]: o que o Rayo faz quando a gravação falha
- [[Repetição Espaçada e FSRS]]: o algoritmo por trás do [[estudo-concursos]]
- [[Once Upon Agentic AI - AWS Workshop]]: primeiro agente com Strands e MCP

### 6. Competências (1 → 5)

- [ ] Fixar Java, Apache Kafka e AWS como as 3 principais
- [ ] Adicionar Kotlin, Spring Boot, Amazon SQS, AWS Lambda, Terraform, Datadog e Arquitetura orientada a eventos
- [ ] Tirar do topo Cibersegurança, Ethical Hacking, Empreendedorismo e Desenvolvimento de carreira
- [ ] Pedir a 3 colegas que recomendem as 3 principais

### 7. Banner (1 → 5)

- [ ] Criar uma imagem de 1584 × 396 px, com o texto à direita (a foto cobre o canto esquerdo)
- [ ] Texto: `Backend orientado a eventos · Java, Kotlin, Kafka e AWS · github.com/xssrae`
- [ ] Conferir no celular se o texto aparece inteiro

### 8. Destaques (3 → 7)

- [ ] Manter: palestra na STEM GIRLS e post do projeto DevOps
- [ ] Remover: anúncio do estágio em Atendimento e post do RangeForce
- [ ] Adicionar o Noctus como link: `https://github.com/xssrae/noctus-service`, com descrição citando também o `noctus-lambda`
- [ ] Adicionar o perfil `https://github.com/xssrae` como forma de ver os projetos e entrar em contato
- [ ] Trocar o post do DevOps pelo 1º post novo quando ele superar 31 reações

### 9. Experiência anterior: estágio (4 → 7)

- [ ] Corrigir "Roterizados", "atravez" e "Responsável ciclo"
- [ ] Substituir o texto pelo bloco abaixo, com números reais

```
Jornadas de atendimento por chat e mensageria, do refinamento à implantação, para os canais digitais do banco.
- Entreguei [N] jornadas para app, web e WhatsApp consumindo APIs REST, algumas com IA generativa. A de rastreio de cartão [resultado com número: menos contatos, menos tempo, mais resolução sem atendente].
- Provisionei infraestrutura com Terraform, publiquei por pipelines de CI/CD e montei monitores de API no Datadog.
- Acelerei o desenvolvimento com GitHub Copilot e StackSpot.
```

### 10. Contato (4 → 6)

- [ ] Adicionar `github.com/xssrae` como site nas informações de contato
- [ ] Adicionar o portfólio quando ele estiver publicado em `main`

O nome de usuário `xssrae` já é o mesmo no LinkedIn e no GitHub.

### 11. Foto (5 → 5)

- [ ] Nenhuma ação agora; trocar quando a foto completar 2 anos

## Descrições sugeridas

Todas passaram pelo `/li-human` (sem travessão, sem caractere invisível, sem
palavra-clichê, sem pergunta retórica). O teste de VOZ do script só reconhece
inglês e foi ignorado.

### Headline

**A. Recomendada.** Cargo atual mais prova pública (179 caracteres):

```
Microsserviços orientados a eventos em Java e Kotlin no Itaú | Kafka, SQS e AWS em produção na Recuperação PF | Projeto antifraude aberto no GitHub | Vagas de backend: me chama 🌻🧩
```

**B.** Só se você for publicar sobre o tema toda semana (156 caracteres):

```
Backend Java e Kotlin para sistemas distribuídos | Kafka, SQS, Lambda e Terraform no Itaú | Escrevo sobre o que quebra em arquitetura orientada a eventos 🌻🧩
```

**C.** Puxa para desenvolvimento com IA (174 caracteres):

```
Engenheira backend no Itaú: microsserviços orientados a eventos com Java, Kotlin e Kafka | Desenvolvo com agentes de IA (Claude Code e Devin) no dia a dia | GitHub: xssrae 🌻🧩
```

### Sobre (1.164 caracteres)

```
Se o seu time está trocando chamadas síncronas por eventos e precisa de alguém que pense no que acontece quando a mesma mensagem chega duas vezes, é com isso que eu trabalho no Itaú.

Sou engenheira de software júnior na Recuperação PF, a comunidade que cuida da recuperação de crédito de pessoa física no banco. Construo microsserviços em Java, Kotlin e Spring Boot que conversam por Apache Kafka e AWS SQS. No dia a dia, isso é decidir particionamento, segurar backpressure, tratar DLQ e garantir que o que foi gravado bate com o que foi publicado. Também mexo em pipelines serverless de dados (Lambda, Glue e S3), Terraform e observabilidade com Datadog, Grafana e Splunk.

Antes, no estágio, construí jornadas de conversa para o app, a web e o WhatsApp do banco. Algumas com IA generativa.

Fora do trabalho, o Noctus é meu laboratório. Uma API Spring Boot avalia transações e publica no Kafka; uma Lambda em Python enriquece cada evento com a base de clientes e grava no S3. O offset só é confirmado com o dado salvo. O código está aberto no GitHub, com link no Destaque.

Tem uma vaga de backend ou quer trocar ideia sobre mensageria? Me manda mensagem aqui.
```

## Cronograma

| Quando | O quê |
| --- | --- |
| 17 a 23/11 | Itens 1, 2, 4 e 9: cargo atual, headline, Sobre e estágio |
| 24 a 30/11 | Itens 6, 7, 8 e 10: competências, banner, destaques e contato; enviar os 3 pedidos de recomendação |
| A partir de 24/11 | Item 5: 1 post por semana e 3 comentários |
| 15/12 | Reavaliar com `/li-profile` e atualizar a tabela do diagnóstico |

## Pontos de atenção

- O portfólio diz "4 anos de experiência em Engenharia de Software". O LinkedIn
  mostra cerca de 2 anos e 9 meses (Duk desde fev/2024 e Itaú desde jun/2024).
  Recrutadores comparam os dois: ou o LinkedIn passa a mostrar o que conta nos
  4 anos, ou o portfólio passa a usar o mesmo número.
- "Engenharia de microsserviços em alta escala", que aparece no portfólio, só
  entra no LinkedIn com um número que comprove a escala.
- Os números entre colchetes precisam vir de registro real (Datadog, Grafana,
  relatório do time). Sem número, a frase sai.
