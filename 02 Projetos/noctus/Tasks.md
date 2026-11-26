---
type: tasks
status: active
created: 2026-09-13
updated: 2026-09-13
tags:
  - noctus
---
# Tarefas do Noctus

## Próximas ações

- [ ] Implantar e validar o fluxo em uma conta AWS sem alterar o contrato `FraudAssessment`.
- [ ] Confirmar os modos MSK e Kafka self-managed com configurações reais e mutuamente exclusivas.
- [ ] Definir métricas, logs, alarmes e procedimento de reprocessamento para Lambda, Kafka e SQS de falhas.
- [ ] Documentar rollback e recuperação quando a Curated ou o consumidor estiver indisponível.

## Concluídas documentadas

- [x] Criar o serviço de fraude Java com Maven, testes e execução local.
- [x] Integrar `fraud-detection-topic` ao worker/Lambda de curadoria.
- [x] Preservar `FraudAssessment` e validar as três decisões de risco localmente.
- [x] Preparar Terraform para os modos MSK e Kafka self-managed.
