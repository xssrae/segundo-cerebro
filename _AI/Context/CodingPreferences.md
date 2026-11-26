---
type: ai-context
status: current
created: 2026-10-08
updated: 2026-11-26
tags:
  - preferencias
  - contexto-ia
---

# Preferências de engenharia — contexto compacto

Padrões destilados dos `Learnings.md` dos projetos ativos. São regras
observadas, não preferências declaradas isoladamente.

## Evidência antes de afirmação

- Configuração versionada não comprova sistema funcionando. Workflow de CI,
  arquivo de hospedagem e Terraform preparam o fluxo; proteções de branch,
  segredos, site ativo e banco de produção precisam ser confirmados na conta
  externa antes de qualquer afirmação de prontidão.
- A validação local antecede qualquer afirmação sobre a nuvem.
- Estado do código é lido do repositório Git, não da documentação.

## Segurança

- Nenhum segredo chega ao bundle do cliente. Em Vite, qualquer `VITE_*` é
  público — ver [[Vite - Variáveis VITE são públicas no navegador]].
- Troca de token de terceiros acontece em função serverless ou backend.
- Documentos ricos vindos do cliente são validados no servidor por lista
  explícita de nós, marcas, protocolos e tamanho máximo.

## Dados e consistência

- Efeito persistente antes de confirmação: o offset Kafka é commitado somente
  após a gravação bem-sucedida — ver [[Kafka - Confirmar offset após efeito persistente]].
- Migrações são versionadas e aplicadas antes de promover a aplicação.
- Operações atômicas usam a API do driver em uso; não se transporta API de
  outro driver.
- Chave determinística reduz impacto de reprocessamento, mas não substitui
  controle correto de offset.

## Interface

- Autosave distingue alteração local, gravação pendente, sucesso e falha, com
  fila serial, retry e bloqueio de saída — ver [[Autosave confiável em editores de entidades]].
- Atualização otimista exige reversão e mensagem de erro quando a persistência
  falha.
- Hover é condicionado a `(hover: hover) and (pointer: fine)`.
- Estados de interação ficam centralizados em tokens e classes semânticas.
- Erros de render em React precisam de Error Boundary; `try/catch` em volta do
  JSX não captura a fase de render.
- Superfície sem fluxo utilizável sai da navegação.
- Ação destrutiva pede confirmação e persiste no servidor.
- Validação visual cobre 375, 768 e 1440 px, nos temas claro e escuro.
- Axe em todas as telas e diálogos — ver [[Acessibilidade - Erros comuns apontados pelo axe]].

## Testes

- E2E em portas próprias e somente leitura; escritas em testes de integração
  com banco novo por teste — ver [[Playwright - Isolamento do servidor nos testes E2E]].

## Decisões

- Decisão significativa vira ADR; ADR aceito não é editado, é substituído —
  ver [[ADR - Registro de decisão arquitetural]].

## Conteúdo bilíngue

- Catálogos PT e EN mantêm em sincronia índice, capa, impacto, desafios e
  funcionalidades, não apenas as chaves.

## Dependências

- Verificar os exports da versão instalada antes de assumir que um símbolo
  existe.
- Preferir dependência empacotada no build a dependência de rede em runtime.

## Integração de branches

- Uma branch de redesign baseada antes de reforços de qualidade pode
  reintroduzir regressões. Comparar branches antes da promoção faz parte do
  trabalho de integração.
