---
type: knowledge
status: evergreen
created: 2026-09-13
updated: 2026-09-13
tags:
  - autenticacao
  - desenvolvimento-local
---

# Autenticação local - Alinhamento entre origem e URL base

## Conceito

Bibliotecas de autenticação validam a origem da requisição contra sua URL base ou lista de origens confiáveis. Hostnames equivalentes para desenvolvimento, como `localhost` e `127.0.0.1`, continuam sendo origens diferentes.

## Aplicação

- Escolher um hostname e uma porta canônicos para aplicação, callback e testes E2E.
- Configurar a URL base da autenticação com exatamente essa origem.
- Usar a mesma origem ao abrir o navegador e no `baseURL` da automação.
- Fixar a porta de desenvolvimento quando callbacks dependem dela.

## Limites e cuidados

- Não resolver o problema confiando amplamente em qualquer origem local.
- Proxies e HTTPS podem exigir configuração adicional de cabeçalhos e URL externa.
- Configurações de desenvolvimento não devem ampliar as origens aceitas em produção.

## Projetos relacionados

- [[rayo-cozy-space]]
- [[database-url-e-origem-better-auth-local]]
