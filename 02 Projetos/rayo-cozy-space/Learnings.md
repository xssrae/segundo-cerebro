---
type: learning
status: active
created: 2026-09-13
updated: 2026-09-28
tags:
  - rayo
---
# Aprendizados do rayo-cozy-space

- A autenticação local depende de alinhar a origem real do navegador, `BETTER_AUTH_URL` e a porta fixa do servidor. Ver [[Autenticação local - Alinhamento entre origem e URL base]].
- Migrações Drizzle devem ser versionadas e aplicadas antes da promoção da aplicação.
- Em Postgres.js, operações atômicas do projeto usam `db.transaction`; não se deve transportar APIs específicas de outros drivers.
- O Kanban combina atualização otimista com reversão e mensagem de erro quando a persistência falha.
- A localização da interface deve cobrir toda a superfície visível, preservando valores internos de contrato.
- O tema persiste em `rayo-theme`, respeita a preferência do sistema como fallback e mantém controle acessível.
- A nota [[Retomada das melhorias de experiência]] registra uma pausa histórica, não o resultado final dos testes.
- Um editor com autosave precisa distinguir alteração local, gravação pendente, sucesso e falha; fila serial, retry e bloqueio de saída evitam perda silenciosa. Ver [[Autosave confiável em editores de entidades]].
- Documentos Tiptap persistidos como JSON devem ser validados no servidor por uma lista explícita de nós, marcas, protocolos de link e tamanho máximo.
- Movimentos rápidos no Kanban devem usar uma operação estreita de status, sem reenviar o rascunho completo que pode estar aberto em outra rota.
- Arquivos de CI e hospedagem preparam o fluxo, mas não comprovam proteções de branch, segredos ou site ativo nas contas externas.
- Uma superfície sem fluxo utilizável deve ser removida da navegação; no Rayo, etiquetas permanecem como metadados internos sem página própria.
- Ações destrutivas em cartões precisam ficar acessíveis pelo menu, pedir confirmação e persistir no servidor; ocultar o cartão apenas no cliente não é suficiente.
- Formulários compactos de criação ainda precisam expor rótulos, estados de envio/erro e reorganização responsiva dos campos.
