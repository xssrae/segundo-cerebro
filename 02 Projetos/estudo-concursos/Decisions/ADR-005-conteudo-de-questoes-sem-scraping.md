---
type: adr
status: proposed
created: 2026-11-08
updated: 2026-11-08
tags:
  - estudo-concursos
  - questoes
  - conteudo
---

# ADR-005 — Banco de questões próprio, sem scraping de plataformas

**Status:** Proposta em 2026-11-08
**Decisora:** Rae

## Contexto

O caderno de erros e a estatística por banca dependem de questões. Plataformas
de questões e cursos têm termos de uso e direitos sobre seus bancos e
comentários. Provas oficiais são publicadas pelas bancas, mas as condições de
reutilização variam e devem ser conferidas por fonte. Este ADR não é
aconselhamento jurídico; é a regra de trabalho do projeto.

## Decisão

1. O app **não faz scraping nem importação automatizada** de plataformas de
   questões, nem usa conta de terceiros por automação.
2. Entradas aceitas:
   - cadastro manual (digitar ou colar uma questão para uso pessoal);
   - importação de arquivo **JSON/CSV preparado pela própria Rae**;
   - questões **autorais** ou criadas por agente (não verificadas).
3. Toda questão registra **fonte** (banca, órgão, ano, número ou link) e
   `origem` (manual, importada, autoral, ia).
4. Uso estritamente pessoal: o app não exporta nem compartilha questões de
   terceiros.
5. Explicações e comentários são **escritos por Rae** ou gerados e verificados;
   não se copia comentário de plataforma.

## Consequências

- Benefícios: sem risco de violar termos de uso; conteúdo rastreável pela fonte;
  o ato de cadastrar a questão já é estudo ativo.
- Custos e limitações: o volume de questões cresce devagar, o que limita a
  confiabilidade de "incidência por banca" no início; mais fricção para entrar
  dados.
- Mitigação: mostrar o tamanho da amostra junto de qualquer estatística;
  permitir importação em lote de arquivo próprio; cadastro rápido por colagem.
- A revisitar: se uma plataforma oferecer exportação oficial ou API autorizada,
  avaliar importador específico.

## Alternativas consideradas

- **Scraping de plataformas:** rápido, mas viola termos de uso e é frágil;
  rejeitada.
- **Não ter questões, só cards:** perde o treino no formato da prova e o
  caderno de erros; rejeitada.
- **Usar só questões geradas por IA:** risco de erro conceitual e de se afastar
  do estilo real das bancas; aceitas apenas como complemento verificado
  ([[ADR-006-ia-opcional-via-agente-mcp]]).

## Referências

- [[estudo-concursos/Requisitos|Requisitos]], seção 6
- [[estudo-concursos/Architecture|Arquitetura]], riscos R4 e R5
