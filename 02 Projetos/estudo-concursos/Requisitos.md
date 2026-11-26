---
type: requirements
status: proposed
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
  - requisitos
---

# Requisitos do estudo-concursos

Documento de escopo do projeto [[estudo-concursos]]. Descreve **o que** o app
deve fazer; o **como** está em [[estudo-concursos/Architecture|Arquitetura]].

Tudo aqui é proposta de 2026-11-08, ainda não validada com uso. Hipóteses estão
marcadas como tal.

## 1. Problema e objetivo

Quem estuda para concurso lida com editais longos, muitas matérias, bancas com
estilos diferentes e meses de estudo sem feedback claro. Os riscos recorrentes
são: não saber o que falta cobrir, esquecer o que já estudou, repetir os mesmos
erros em questões e perder constância.

**Objetivo:** dar visibilidade do progresso contra o edital, garantir revisão no
momento certo e transformar erros em estudo direcionado, respeitando as horas
reais de uma pessoa que trabalha em CLT.

**Fora do objetivo:** substituir curso, livro ou plataforma de questões. O app
organiza e mede o estudo; não distribui conteúdo.

## 2. Usuária e contexto

- Usuária única: Rae, Engenheira de Software Jr ([[Quem sou eu]]).
- Uso local, em computador pessoal, sem login e sem nuvem na v1.
- Tempo de estudo limitado e variável por semana (trabalho em CLT).
- Já usa Obsidian como segundo cérebro e agentes de IA via MCP no dia a dia.

**Hipóteses a validar (questões em aberto):**

1. Concursos-alvo concretos ainda não definidos; o app deve funcionar sem
   concurso específico, com um perfil "TI generalista".
2. Revisar pelo celular pode ser necessário (ver risco R1 na arquitetura).
3. IA é complemento, não núcleo.

## 3. Glossário

| Termo | Significado no app |
|-------|--------------------|
| Concurso | Um certame específico: órgão, cargo, banca, ano, data de prova |
| Edital | Lista oficial de disciplinas e tópicos cobrados num concurso |
| Disciplina | Matéria do edital, com peso e número de questões |
| Tópico | Item do edital dentro de uma disciplina (pode ter subtópicos) |
| Assunto | Conceito canônico compartilhado entre editais (ex.: "Normalização") |
| Card | Pergunta/resposta para revisão espaçada |
| Questão | Item de prova (múltipla escolha ou Certo/Errado) com gabarito |
| Tentativa | Uma resposta dada a uma questão, com tempo e confiança |
| Caderno de erros | Questões erradas com a causa do erro classificada |
| Sessão de estudo | Bloco de tempo dedicado a um tópico |
| Domínio | Medida (0 a 1) de quanto de um tópico está consolidado |

## 4. Requisitos funcionais

Prioridade: **M** = MVP, **S** = segunda onda, **C** = candidato.

### 4.1 Edital e cobertura

| # | Requisito | Prio |
|---|-----------|------|
| RF01 | Cadastrar concurso (órgão, cargo, banca, ano, data da prova, link do edital) | M |
| RF02 | Cadastrar disciplinas com peso e número de questões | M |
| RF03 | Cadastrar tópicos hierárquicos por disciplina, por digitação ou importação de lista (Markdown/CSV) | M |
| RF04 | Mapear cada tópico a um assunto canônico, reaproveitando assuntos entre editais | M |
| RF05 | Status por tópico: não visto, estudando, revisado, dominado | M |
| RF06 | Percentual de cobertura do edital, por disciplina e total | M |
| RF07 | Vincular tópico a notas do vault por wikilink e abrir a nota por `obsidian://` | M |
| RF08 | Visão de sobreposição: assuntos comuns entre dois ou mais concursos-alvo | S |

### 4.2 Revisão espaçada

| # | Requisito | Prio |
|---|-----------|------|
| RF10 | Criar, editar e arquivar cards (frente/verso, com assunto) | M |
| RF11 | Fila diária de revisão com cards vencidos, ordenada por prioridade | M |
| RF12 | Avaliar o card em 4 níveis (de novo, difícil, bom, fácil) e reagendar via FSRS | M |
| RF13 | Retenção-alvo configurável | M |
| RF14 | Cards "cloze" (lacuna) além de pergunta/resposta | S |
| RF15 | Gerar cards a partir de uma nota do vault (via agente, ver ADR-006) | S |
| RF16 | Limite diário de cards novos | M |

### 4.3 Questões e caderno de erros

| # | Requisito | Prio |
|---|-----------|------|
| RF20 | Cadastrar questão: enunciado, tipo, alternativas, gabarito, banca, ano, órgão, fonte | M |
| RF21 | Tipos: múltipla escolha e Certo/Errado | M |
| RF22 | Responder questão registrando tempo e confiança (chute, incerto, certo) | M |
| RF23 | Ao errar, classificar a causa: desconhecimento, confusão de conceito, falta de atenção, pegadinha da banca, tempo | M |
| RF24 | Caderno de erros filtrável por disciplina, assunto, banca e causa | M |
| RF25 | Erro vira revisão: gerar card ou agendar nova tentativa da questão | M |
| RF26 | Modo Certo/Errado com pontuação líquida (erro anula acerto, como em muitas provas do Cebraspe; conferir a regra no edital) | S |
| RF27 | Comentário/explicação por questão, com a fonte | M |

### 4.4 Planejamento

| # | Requisito | Prio |
|---|-----------|------|
| RF30 | Informar disponibilidade semanal em minutos por dia | M |
| RF31 | Gerar plano da semana distribuindo minutos entre revisão, conteúdo novo e questões | M |
| RF32 | Priorizar tópicos por peso, incidência estimada, domínio e prazo | M |
| RF33 | Replanejar quando o dia falha, sem acumular dívida | M |
| RF34 | Registrar sessão de estudo (início, fim, tópico, tipo) | M |
| RF35 | Contagem regressiva e projeção de cobertura até a prova no ritmo atual | S |

### 4.5 Estatísticas e simulados

| # | Requisito | Prio |
|---|-----------|------|
| RF40 | Painel de constância: dias estudados, horas líquidas, sequência | M |
| RF41 | Acerto por disciplina, assunto e banca, com tendência | M |
| RF42 | Retenção real dos cards (taxa de acerto nas revisões) | S |
| RF43 | Simulado cronometrado a partir de filtro de questões | S |
| RF44 | Relatório de simulado: nota, tempo por questão, erros por causa | S |

### 4.6 Concursos-alvo e integração

| # | Requisito | Prio |
|---|-----------|------|
| RF50 | Lista de concursos monitorados (previstos/abertos/encerrados), cadastro manual | S |
| RF51 | Servidor MCP com ferramentas de leitura/escrita para agentes | S |
| RF52 | Backup diário do banco e restauração documentada | M |
| RF53 | Exportar dados em JSON | S |

### 4.7 Candidatos (sem compromisso)

Laboratórios práticos de SQL/redes/Linux, radar automático de editais,
sincronização com celular (PWA), tema de estudo por voz.

## 5. Requisitos não funcionais

| # | Requisito |
|---|-----------|
| RNF01 | **Privacidade:** dados locais, sem telemetria e sem conta; nenhum segredo no cliente |
| RNF02 | **Durabilidade:** nenhuma resposta ou revisão se perde; escrita transacional e backup diário |
| RNF03 | **Consistência:** a mesma validação vale para o painel e para agentes (camada de serviços) |
| RNF04 | **Concorrência:** painel e MCP abertos juntos sem corromper dados (WAL + versão por registro) |
| RNF05 | **Desempenho:** abrir a fila de revisão em menos de 1 s com 10 mil cards |
| RNF06 | **Acessibilidade:** navegação por teclado, contraste adequado e validação com axe |
| RNF07 | **Responsividade:** layout testado em 375, 768 e 1440 px, nos temas claro e escuro |
| RNF08 | **Testabilidade:** regras de FSRS, planejador e estatísticas testadas contra SQLite em memória |
| RNF09 | **Portabilidade:** funcionar em Windows 11 com Node 24 sem dependência nativa |

## 6. Regras de negócio

1. Um tópico só é "dominado" se houver desempenho que sustente: o status é
   sugerido pelo app a partir de acertos e retenção, e confirmado por Rae.
2. Questões e cards gerados por IA nascem como **não verificados** e só entram
   em estatísticas depois de confirmados ([[ADR-006-ia-opcional-via-agente-mcp]]).
3. O app nunca importa questões de plataformas por automação
   ([[ADR-005-conteudo-de-questoes-sem-scraping]]).
4. Excluir é sempre confirmado; arquivar é o padrão para cards e questões.
5. Datas em ISO; horários no fuso local.

## 7. Métricas de sucesso

| Métrica | Como medir | Meta inicial (hipótese) |
|---------|------------|-------------------------|
| Constância | dias com ao menos uma sessão por semana | ≥ 5 de 7 |
| Cumprimento do plano | minutos estudados ÷ minutos planejados | ≥ 80% |
| Retenção de cards | acerto nas revisões | próxima da retenção-alvo (90%) |
| Cobertura | tópicos revisados ÷ total do edital | acompanhar rumo à prova |
| Qualidade do erro | queda de erros por "falta de atenção" e repetidos | tendência de queda |

Metas são ponto de partida e devem ser recalibradas após 4 semanas de uso.

## 8. Critérios de aceite do MVP

O MVP está pronto quando, usando só o app, Rae consegue:

1. Cadastrar um concurso e importar a lista de tópicos do edital.
2. Ver a cobertura e atualizar o status dos tópicos.
3. Criar cards, revisá-los no dia certo e ver as datas se ajustarem.
4. Registrar questões, errar, classificar a causa e rever o erro depois.
5. Receber um plano semanal coerente com a disponibilidade informada.
6. Ver constância e acerto por disciplina.
7. Restaurar o banco a partir de um backup.

## 9. Fora de escopo (v1)

- Multiusuário, login ou compartilhamento
- Aplicativo móvel nativo
- Distribuição de conteúdo de cursos ou questões de terceiros
- Importação automatizada de plataformas de questões
- Aconselhamento sobre qual concurso prestar

## Referências

- [[estudo-concursos]]
- [[estudo-concursos/Architecture|Arquitetura]]
- [[Repetição Espaçada e FSRS]]
