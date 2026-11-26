---
type: knowledge
status: evergreen
created: 2026-09-13
updated: 2026-09-13
tags:
  - vite
  - security
---

# Vite - Variáveis VITE são públicas no navegador

## Conceito

Variáveis acessadas como `import.meta.env.VITE_*` são substituídas durante o build e incorporadas ao código entregue ao navegador. O prefixo permite exposição ao cliente; ele não protege o valor.

## Aplicação

- Usar `VITE_*` apenas para configuração pública, como URLs públicas e identificadores não secretos.
- Manter client secrets, refresh tokens e chaves privadas em um servidor ou função serverless.
- Expor ao frontend somente uma resposta mínima e sanitizada.

## Limites e cuidados

- Ignorar `.env` no Git impede commit acidental, mas não impede que o valor seja publicado no bundle.
- Se um segredo chegou a um build público, removê-lo do código não basta: a credencial deve ser rotacionada.
- Não registrar valores reais em documentação, logs ou screenshots.

## Projetos relacionados

- [[raeccoon-dev]]
- [[credenciais-spotify-no-cliente]]
