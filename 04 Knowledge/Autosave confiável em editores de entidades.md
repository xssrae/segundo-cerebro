---
type: knowledge
status: evergreen
created: 2026-09-19
updated: 2026-09-19
tags:
  - autosave
  - frontend
  - persistencia
---

# Autosave confiável em editores de entidades

## Conceito

Autosave confiável é um protocolo observável entre o rascunho local e a persistência, não apenas um `setTimeout`. O usuário precisa saber quando há gravação, sucesso ou falha, e a aplicação deve impedir que concorrência e navegação descartem mudanças silenciosamente.

## Aplicação

- Comparar uma representação estável do rascunho com a última versão confirmada.
- Aplicar debounce às edições, mas manter uma operação `saveNow` para blur, navegação e retry.
- Serializar gravações em uma fila para preservar a ordem e evitar que uma resposta antiga vença uma nova.
- Reutilizar a promessa em andamento quando o mesmo snapshot já estiver sendo salvo.
- Expor estados como `idle`, `saving`, `saved` e `error` na própria tela.
- Em falha, manter o rascunho local, oferecer nova tentativa e bloquear a saída quando a gravação final não concluir.

## Limites e cuidados

- `beforeunload` é uma última barreira, não substitui feedback visível nem retry.
- Serialização por JSON só é apropriada para estados pequenos, determinísticos e sem ciclos.
- O servidor ainda deve validar autorização, versão e formato; autosave não resolve conflitos entre vários clientes por si só.
- Operações rápidas e estreitas, como mover um cartão, não devem reenviar um documento completo possivelmente obsoleto.

## Projetos relacionados

- [[rayo-cozy-space]]
- [[2026-09-19-editores-autosave-ci-netlify]]
