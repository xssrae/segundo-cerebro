---
type: knowledge
status: evergreen
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo
  - memoria
  - algoritmos
---

# Repetição Espaçada e FSRS

## Conceito

Revisar um item pouco antes de esquecê-lo fixa a memória com menos revisões do
que reler em bloco. Sistemas de **repetição espaçada** calculam, para cada item
(card), o momento da próxima revisão a partir do histórico de acertos.

Famílias de algoritmo:

- **Leitner:** caixas com intervalos fixos; simples, ignora a dificuldade de
  cada item.
- **SM-2:** fator de facilidade por item e intervalos crescentes; foi o padrão
  histórico do Anki.
- **FSRS (Free Spaced Repetition Scheduler):** modela cada item com
  **estabilidade** (quanto tempo a memória dura), **dificuldade** e
  **recuperabilidade** (chance atual de lembrar), e agenda a revisão para uma
  **retenção-alvo** escolhida (90% é um valor comum). Os parâmetros podem ser
  otimizados com o histórico de revisões do próprio usuário.

Avaliação típica em 4 níveis: de novo, difícil, bom, fácil.

## Aplicação

- Estudo de conteúdo extenso e com prazo, como concursos e certificações.
- Guardar **cada avaliação como log imutável**; isso permite trocar de algoritmo
  ou otimizar parâmetros depois.
- Separar o estado volátil do item (próxima data, estabilidade) do conteúdo do
  card.
- Limitar cards novos por dia para não criar uma montanha de revisões futuras.
- Transformar erros em questões em novos cards fecha o ciclo entre prática e
  memorização.

## Limites e cuidados

- O algoritmo agenda; **não cria cards bons**. Cards ambíguos ou grandes demais
  produzem revisão ruim.
- Parâmetros padrão são ponto de partida; a otimização só faz sentido com
  volume de revisões.
- Bibliotecas e versões mudam: confirmar API e licença da implementação no
  momento do uso.
- Memorizar não substitui compreender e resolver problemas.

## Projetos relacionados

- [[estudo-concursos]] — decisão em [[ADR-003-revisao-espacada-com-fsrs]]
