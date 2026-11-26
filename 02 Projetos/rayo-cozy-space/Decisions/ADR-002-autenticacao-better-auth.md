---
type: adr
status: accepted
created: 2026-09-13
updated: 2026-09-13
tags:
  - rayo
  - autenticacao
---

# ADR-002 — Better Auth com e-mail e senha

## Contexto

O produto requer contas individuais e isolamento de dados sem depender de cadastro manual de senhas no banco.

## Decisão

Usar Better Auth para cadastro, login, sessão, verificação de e-mail e recuperação de senha. As funções de domínio resolvem a sessão no servidor antes de acessar o workspace.

## Consequências

- Credenciais e sessões seguem o fluxo da biblioteca, não SQL manual.
- `BETTER_AUTH_SECRET` e `BETTER_AUTH_URL` tornam-se configurações obrigatórias em produção.
- A entrega real de mensagens depende do Resend; em desenvolvimento pode existir apenas prévia controlada.
- Origens locais precisam coincidir com a URL base configurada.

## Referências

- [[database-url-e-origem-better-auth-local]]
- [[Autenticação local - Alinhamento entre origem e URL base]]
