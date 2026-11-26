---
type: knowledge
status: evergreen
created: 2026-09-13
updated: 2026-09-13
tags:
  - kafka
  - resiliencia
---

# Kafka - Confirmar offset após efeito persistente

## Conceito

Um consumidor com efeitos externos deve confirmar o offset somente depois que o efeito necessário termina com sucesso. Confirmar antes pode transformar uma falha transitória em perda lógica da mensagem.

## Aplicação

1. Consumir e desserializar a mensagem.
2. Validar o contrato.
3. Executar a operação persistente de forma idempotente.
4. Confirmar o offset apenas após sucesso.
5. Em falha, não confirmar e deixar a política de retry ou dead-letter atuar.

Uma chave determinística, como um identificador de avaliação no caminho S3, permite repetir a etapa persistente sem criar objetos diferentes para o mesmo evento.

## Limites e cuidados

- O padrão oferece processamento efetivamente ao menos uma vez, não uma transação atômica entre Kafka e o sistema externo.
- O efeito externo precisa tolerar repetição.
- Poison messages exigem limite de retry, observabilidade e uma estratégia de isolamento.

## Projetos relacionados

- [[noctus]]
- [[bucket-localstack-e-commit-de-offset]]
