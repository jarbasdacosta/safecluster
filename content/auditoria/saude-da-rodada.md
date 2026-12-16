---
title: "Saúde da rodada · 16/12/2026 20:55"
date: 2026-12-16
description: "Auditoria dos dados: Saúde da rodada. Medido em 16/12/2026 às 20:55."
---

*Medido em 16/12/2026 às 20:55 · parte da [Auditoria dos dados](/auditoria/)*

## O deploy precisou de segunda tentativa?

O site publica por um workflow do GitHub que tenta o deploy até três vezes, porque o GitHub Pages devolve erro 500 de vez em quando. Isso conserta o problema e **esconde a frequência dele**: a rodada termina em `success` e o campo que a API mostra não registra que a primeira tentativa falhou. O único rastro fica no resultado de cada PASSO, e é de lá que este número vem.

| Site | Rodadas olhadas | Janela | Precisaram de retry |
|---|---:|---|---:|
| pendulodemercado | — | — | não medido: a API respondeu 404 Not Found |
| safecluster | 10 | 12/12 14:04 a 16/12 18:47 | **0** |

Medido em **16/12/2026 às 18:48**. Cada retry que publicou é um erro 500 que o site tomou sem ninguém ver.

## Conta real × sinal

Pregão de 16/12/2026 · **0** sinal(is) da regra · **0** posição(ões) na conta.

**Tudo que a regra mandou foi feito, e o robô não operou nada além disso.**

## Algum aviso deixou de sair?

Nenhum aviso ficou pelo caminho hoje. Todo alerta que o sistema quis mandar foi aceito pelo Telegram.

## Algum reserva segurou a página?

Nenhum fallback acionado hoje nem ontem nos geradores do site: toda leitura das rodadas de produção usou a fonte principal.

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
