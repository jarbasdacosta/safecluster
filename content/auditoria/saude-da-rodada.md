---
title: "Saúde da rodada · 18/12/2026 21:51"
date: 2026-12-18
description: "Auditoria dos dados: Saúde da rodada. Medido em 18/12/2026 às 21:51."
---

*Medido em 18/12/2026 às 21:51 · parte da [Auditoria dos dados](/auditoria/)*

## O deploy precisou de segunda tentativa?

O site publica por um workflow do GitHub que tenta o deploy até três vezes, porque o GitHub Pages devolve erro 500 de vez em quando. Isso conserta o problema e **esconde a frequência dele**: a rodada termina em `success` e o campo que a API mostra não registra que a primeira tentativa falhou. O único rastro fica no resultado de cada PASSO, e é de lá que este número vem.

| Site | Rodadas olhadas | Janela | Precisaram de retry |
|---|---:|---|---:|
| pendulodemercado | — | — | não medido: a API respondeu 404 Not Found |
| safecluster | 10 | 15/12 08:08 a 18/12 18:53 | **0** |

Medido em **18/12/2026 às 18:53**. Cada retry que publicou é um erro 500 que o site tomou sem ninguém ver.

## Conta real × sinal

Pregão de 18/12/2026 · **0** sinal(is) da regra · **0** posição(ões) na conta.

**Tudo que a regra mandou foi feito, e o robô não operou nada além disso.**

## Algum aviso deixou de sair?

**1 aviso(s) não saíram hoje.** O Telegram é o caminho pelo qual o sistema conta que algo quebrou: quando ele falha, a falha e o aviso da falha caem juntos. Por isso ficam registrados aqui, onde não dependem do canal que caiu.

| Hora | Destino | Começo da mensagem |
|---|---|---|
| 11:00 | privado | 🌊 *PÊNDULO DE MERCADO · 18/12 10:45* _\(15 min\)_ |

> [!info]- O que foi guardado, e o que não foi
> Só a hora, o destino e o começo da mensagem. O conteúdo original não é reenviado nem guardado inteiro, e qualquer coisa com cara de token é trocada por `<token>` antes de ir para o disco.

## Algum reserva segurou a página?

Nenhum fallback acionado hoje nem ontem nos geradores do site: toda leitura das rodadas de produção usou a fonte principal.

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
