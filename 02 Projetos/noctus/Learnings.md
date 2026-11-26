---
type: learning
status: active
created: 2026-09-13
updated: 2026-09-13
tags:
  - noctus
---

# Aprendizados do Noctus

- O repositório Java usa Maven exclusivamente; não introduzir Gradle.
- Separar avaliação de fraude e curadoria deixa uma única responsabilidade pela escrita na Curated.
- Uma chave S3 determinística reduz o impacto de reprocessamentos, mas não substitui o controle correto do offset.
- O consumidor local deve confirmar a mensagem somente após a persistência bem-sucedida. Ver [[Kafka - Confirmar offset após efeito persistente]].
- Containers LocalStack já existentes podem não reexecutar scripts de inicialização; a existência do bucket precisa ser verificada antes do E2E.
- Quando uma classe Spring possui múltiplos construtores, o construtor de injeção deve ser inequívoco e protegido por teste de criação de contexto.
- A validação local deve anteceder qualquer afirmação de prontidão operacional na AWS.
