---
type: resource
status: active
created: 2026-09-28
updated: 2026-09-28
tags:
  - aws
  - agentes-ia
  - strands
  - workshop
---

# Once Upon Agentic AI — AWS Workshop

## Referência

- Tipo: workshop prático com repositório de exercícios
- Origem: [AWS Workshop Studio](https://catalog.us-east-1.prod.workshops.aws/workshops/e1493217-4bc7-42f4-87d9-e231acd743bc/en-US/0-pre-requisites)
- Repositório local: `C:\Projetos\aws-builders-workshops\sample-once-upon-agentic-ai`
- Branch e commit observados: `main`, `92467f6`
- Acesso em: 2026-09-28

## Conteúdo relevante

O workshop ensina desenvolvimento progressivo de agentes em Python com Strands:

1. criação de um agente básico e configuração de modelo e prompt;
2. uso de tools nativas;
3. criação de tools com `@tool`;
4. integração cliente/servidor pelo MCP;
5. orquestração multiagente com A2A, FastAPI e saída estruturada.

O cenário didático é um mestre de D&D. Nos capítulos finais, o orquestrador consulta agentes especializados, usa um serviço MCP de dados e devolve uma resposta estruturada.

## Estado observado

- Python 3.10 ou superior.
- `pyproject.toml` é a fonte de dependências; o repositório não inclui lockfile.
- `strands-agents[a2a]>=1.44` preserva a API A2A usada no capítulo 5.
- `mcp<2` preserva os símbolos e a forma de configuração ensinados nos capítulos 4 e 5.
- Os arquivos dos capítulos contêm `TODO`s intencionais. No estado mais recente, `1_strands_basics/simple_agent.py` possui uma alteração local não commitada que habilita logs `DEBUG` do namespace `strands`; a criação e a invocação do primeiro agente continuam pendentes.

## Uso no vault

- Fonte de estudo para agentes com MCP e A2A.
- Referência prática complementar ao projeto [[futureminds-byte]].
- Só extrair conhecimento para `04 Knowledge` depois que houver aprendizado confirmado durante a execução dos capítulos.

## Observações

O checkout deixou de estar limpo durante esta atualização por causa da alteração local em `simple_agent.py`. Essa edição foi apenas lida e preservada. Dependências não foram instaladas e os exemplos não foram executados nesta atualização documental.
