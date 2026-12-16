---
title: "Auditoria dos dados"
date: 2026-12-16
description: "A série do pregão chegou inteira? O que já foi publicado continua valendo? Medido todo dia, depois do fechamento."
---

# ✅ Dados íntegros

*Medido em 16/12/2026 às 20:55 · último pregão no acervo: 16/12/2026*

Esta página responde três perguntas sobre os dados que alimentam os setups, todo dia, depois do fechamento. Ela não conserta nada — mede e avisa.

> [!note] Medição datada, em página própria

> [O fechamento do WIN: de 15 pregões errados para 4](/auditoria/fechamento-do-win) — a série histórica truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões, até 165 pontos. Onze foram reparados em 29/11/2026 às 17h11, com fonte medida; quatro ficaram, por falta de fonte, e a decisão está registrada na página. O placar contra a barra diária passou de 79 para 90 pregões certos, de 94.

> [O volume do WIN: o campo que caiu a um terço e ninguém viu](/auditoria/volume-do-win) — medido em 01/12/2026 às 10h08 contra o boletim da B3, em 31 pregões: o volume em CONTRATOS do arquivo de minutos fecha com o oficial em 31 de 31, mas a contagem de NEGÓCIOS fecha em 7 de 31 — de 23/10/2026 em diante ela vale cerca de um terço do dia. O backtest dos setups lê os CONTRATOS, campo oficial; o monitor ao vivo e o resumo da noite leem o campo quebrado, pelo serie_win.py — então os dois lados decidem por grandezas diferentes, e o conserto espera janela sem pregão.

## As outras conferências desta rodada

- [Volume do feed × B3](/auditoria/volume-feed-b3) — **26 de 26** papéis com o volume do pregão de 15/12/2026 idêntico ao da B3 · medido em 16/12/2026 20:55
- [Feed × barra diária](/auditoria/feed-barra-diaria) — O feed concorda com a barra diária?
- [O que mudou e incidentes](/auditoria/mudou-e-incidentes) — O que já foi publicado mudou? · Incidentes registrados · Histórico das medições
- [Saúde da rodada](/auditoria/saude-da-rodada) — O deploy precisou de segunda tentativa? · Conta real × sinal · Algum aviso deixou de sair? · Algum reserva segurou a página?

Cada página acima é reescrita a cada rodada. Esta é a de 16/12/2026 às 20:55.

## A série do pregão chegou inteira?

| Ativo | Candles M1 | Mediana | Primeiro | Último | Maior vão | D1 bate com M1 |
|---|---:|---:|---|---|---:|---|
| WINSN | 563 | 564 | 09:03 ⚠ | 18:31 | 1 min | ainda não chegou |
| WDOSN | 570 | 570 | 09:00 | 18:29 | 1 min | ainda não chegou |
| DI1SN | 525 | 508 | 09:01 ⚠ | 17:59 | 2 min | ainda não chegou |
| IBOV | 494 | 493 | 10:00 | 18:18 | 1 min | ainda não chegou |

> [!info]- O que cada coluna mede
> - **Candles M1**: quantos minutos o pregão trouxe. A **mediana** é a dos 10 pregões anteriores do mesmo ativo — abaixo de 99% dela, o pregão está curto.
> - **Primeiro**: a hora do primeiro candle. Mais tarde que o costume significa que o começo do pregão não chegou.
> - **Maior vão**: o maior intervalo sem candle **dentro** do pregão. O último vão do dia não entra na conta: é o leilão de fechamento, em que não há negócio e por isso não há candle. Medido em 27/11/2026, o WIN tem 7 min entre 18:24 e 18:31, e a barra das 18:31 move 18.822 contratos em 20 negócios — é o fechamento oficial, não uma falha.
> - **D1 bate com M1**: a barra diária tem de ter a abertura do primeiro minuto, os extremos de todos os minutos e o fechamento do último. Quando não bate, um dos dois está errado. **Ainda não chegou** é a barra diária do pregão de hoje: ela só entra na sincronia da manhã seguinte (medido: a de 26/11/2026 entrou às 06:01 de 27/11/2026), e a falta dela não é falha.

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
