---
title: "Auditoria dos dados"
date: 2026-11-29
description: "A série do pregão chegou inteira? O que já foi publicado continua valendo? Medido todo dia, depois do fechamento."
---

# ✅ Dados íntegros

*Medido em 29/11/2026 às 20:38 · último pregão no acervo: 27/11/2026*

Esta página responde três perguntas sobre os dados que alimentam os setups, todo dia, depois do fechamento. Ela não conserta nada — mede e avisa.

> [!note] Medição datada, em página própria

> [O fechamento do WIN: de 15 pregões errados para 4](/auditoria/fechamento-do-win) — a série histórica truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões, até 165 pontos. Onze foram reparados em 29/11/2026 às 17h11, com fonte medida; quatro ficaram, por falta de fonte, e a decisão está registrada na página. O placar contra a barra diária passou de 79 para 90 pregões certos, de 94.

## A série do pregão chegou inteira?

| Ativo | Candles M1 | Mediana | Primeiro | Último | Maior vão | D1 bate com M1 |
|---|---:|---:|---|---|---:|---|
| WINSN | 563 | 566 | 09:03 ⚠ | 18:31 | 1 min | sim |
| WDOSN | 567 | 570 | 09:03 ⚠ | 18:29 | 1 min | sim |
| DI1SN | 534 | 528 | 09:03 ⚠ | 17:59 | 2 min | sim |
| IBOV | 492 | 493 | 10:02 ⚠ | 18:18 | 1 min | sim |

> [!info]- O que cada coluna mede
> - **Candles M1**: quantos minutos o pregão trouxe. A **mediana** é a dos 10 pregões anteriores do mesmo ativo — abaixo de 99% dela, o pregão está curto.
> - **Primeiro**: a hora do primeiro candle. Mais tarde que o costume significa que o começo do pregão não chegou.
> - **Maior vão**: o maior intervalo sem candle **dentro** do pregão. O último vão do dia não entra na conta: é o leilão de fechamento, em que não há negócio e por isso não há candle. Medido em 27/11/2026, o WIN tem 7 min entre 18:24 e 18:31, e a barra das 18:31 move 18.822 contratos em 20 negócios — é o fechamento oficial, não uma falha.
> - **D1 bate com M1**: a barra diária tem de ter a abertura do primeiro minuto, os extremos de todos os minutos e o fechamento do último. Quando não bate, um dos dois está errado.

## O que já foi publicado mudou?

A comparação abaixo cobre **87 variantes** de setup — uma por arquivo de operações publicado —, pregão por pregão, contra a ficha da rodada anterior. Medição de 29/11/2026 às 20:38.

### 70 variantes entraram na conferência nesta rodada

Elas **não** são número publicado que mudou: já estavam no site e só não eram conferidas, porque a varredura olhava apenas a variante principal de cada setup. A partir desta rodada, alteração em qualquer uma delas aparece nesta página.

| Setup | Variantes que entraram | Operações no histórico |
|---|---|---|
| adx-da-manha | #1, #2 | 3.870 |
| bandas-de-vwap | #1, #2, #3, #4, #5 | 8.271 |
| donchian-com-medias | #1, #2, #3, #4, #5 | 10.399 |
| explosao-da-bollinger | #1, #2, #3, #4, #5 | 6.335 |
| extremos-da-semana-virada | #1, #2, #3, #4, #5 | 2.756 |
| fibo-50-do-dia | #1, #2, #3, #4, #5 | 1.168 |
| gps-de-medias | #1, #2, #3, #4, #5 | 7.196 |
| ifr-de-tendencia | #1, #2, #3 | 1.888 |
| macd-na-tendencia | #1, #2, #3, #4 | 4.267 |
| por-do-sol | #1, #2, #3, #4, #5 | 2.883 |
| primeira-vela-80-min | #1, #2, #3, #4 | 2.233 |
| primeira-vela-de-quinta | #1, #2, #3, #4, #5 | 2.428 |
| pullback-na-media | #1, #2 | 432 |
| rompe-media-200 | #1, #2, #3, #4, #5 | 1.109 |
| rompimento-da-bollinger | #1, #2, #3 | 766 |
| tendencia-forte-do-dia | #1, #2 | 5.312 |
| vai-na-onda | #1, #2, #3, #4, #5 | 7.763 |

Nenhum pregão anterior mudou nesta rodada. Os números publicados ontem continuam sendo os de hoje.

## Conta real × sinal

Pregão de 27/11/2026 · **1** sinal(is) da regra · **1** posição(ões) na conta.

### Operações que bateram

| Horário | Setup | Sinal (pts líq) | Conta (pts) | Contratos | Saída | Resultado |
|---|---|---:|---:|---:|---|---:|
| 11:00 | IFR de Tendência | -381,18 | -365 | 2 | stop | R$ -146,00 |

A coluna do sinal é a simulação do site, com 2.000 contratos e preenchimento ideal; a da conta é o que aconteceu. Comparar reais seria comparar coisas diferentes — o que vale conferir é existência, horário e pontos por contrato.

**Tudo que a regra mandou foi feito, e o robô não operou nada além disso.**

## Incidentes registrados

Cada vez que um pregão já publicado mudou, fica registrado aqui — mesmo depois de a causa ter sido corrigida.

| Registrado em | Pregão | O que mudou | Antes | Depois | Diferença |
|---|---|---|---|---|---:|
| 29/11/2026 17:13 | 2026.11.18 | serie WINSN | 565 candles · fechamento 168.805 | 566 candles · fechamento 168.970 | +1 candles |
| 29/11/2026 17:13 | 2026.11.17 | serie WINSN | 565 candles · fechamento 171.565 | 566 candles · fechamento 171.540 | +1 candles |
| 29/11/2026 17:13 | 2026.11.16 | serie WINSN | 565 candles · fechamento 170.935 | 566 candles · fechamento 171.000 | +1 candles |
| 29/11/2026 17:13 | 2026.11.13 | serie WINSN | 565 candles · fechamento 174.230 | 566 candles · fechamento 174.360 | +1 candles |
| 27/11/2026 20:25 | 27/11/2026 | operações vai-na-onda | 1 op · -723,27 pts líq | 2 op · 1.776,73 pts líq | +2.500 pts |
| 27/11/2026 20:25 | 27/11/2026 | operações por-do-sol | não havia | 1 op · 15 pts líq | +15 pts |
| 27/11/2026 20:25 | 27/11/2026 | operações adx-da-manha | 1 op · 2.200 pts líq | 1 op · 2.379,14 pts líq | +179,14 pts |
| 27/11/2026 20:25 | 2026.11.27 | serie WINSN | 141 candles · mínima 181.910 · fechamento 181.950 | 563 candles · mínima 177.050 · fechamento 177.600 | +422 candles |
| 27/11/2026 20:25 | 2026.11.27 | serie WDOSN | 141 candles · máxima 5.562,5 · fechamento 5.536 | 567 candles · máxima 5.591,5 · fechamento 5.576,5 | +426 candles |
| 27/11/2026 20:25 | 2026.11.27 | serie IBOV | 82 candles · mínima 176.814 · fechamento 180.825 | 492 candles · mínima 175.899 · fechamento 176.573 | +410 candles |
| 27/11/2026 20:25 | 2026.11.27 | serie DI1SN | 141 candles · máxima 13,95 · fechamento 13,89 | 534 candles · máxima 13,97 · fechamento 13,93 | +393 candles |
| 27/11/2026 12:24 | 26/11/2026 | operações tendencia-forte-do-dia | 3 op · 2.827,42 pts líq | 4 op · 4.469,58 pts líq | +1.642,17 pts |
| 27/11/2026 12:24 | 26/11/2026 | operações primeira-vela-de-quinta | não havia | 1 op · 591,32 pts líq | +591,32 pts |
| 27/11/2026 12:24 | 26/11/2026 | operações macd-na-tendencia | 1 op · 3.016,61 pts líq | 2 op · 3.001,61 pts líq | -15 pts |
| 27/11/2026 12:24 | 26/11/2026 | operações ifr-de-tendencia | 2 op · 1.347,15 pts líq | 2 op · 1.347,09 pts líq | -0,06 pts |

Os 15 mais recentes. A lista completa está em [incidentes.csv](auditoria/incidentes.csv).

## Algum aviso deixou de sair?

Nenhum aviso ficou pelo caminho hoje. Todo alerta que o sistema quis mandar foi aceito pelo Telegram.

## Histórico das medições

| Medido em | Pregão | Problemas | Pregões alterados |
|---|---|---:|---:|
| 29/11/2026 20:31 | 2026.11.27 | 0 | 0 |
| 29/11/2026 17:46 | 2026.11.27 | 0 | 0 |
| 29/11/2026 17:22 | 2026.11.27 | 0 | 0 |
| 29/11/2026 17:18 | 2026.11.27 | 0 | 0 |
| 29/11/2026 17:13 | 2026.11.27 | 0 | 4 |
| 29/11/2026 16:31 | 2026.11.27 | 0 | 0 |
| 29/11/2026 16:27 | 2026.11.27 | 0 | 0 |
| 29/11/2026 16:25 | 2026.11.27 | 0 | 0 |
| 29/11/2026 16:19 | 2026.11.27 | 2 | 0 |
| 28/11/2026 08:21 | 2026.11.27 | 2 | 0 |
| 27/11/2026 20:25 | 2026.11.27 | 2 | 5 |
| 27/11/2026 13:32 | 2026.11.26 | 1 | 0 |
| 27/11/2026 13:09 | 2026.11.26 | 1 | 0 |
| 27/11/2026 12:24 | 2026.11.26 | 1 | 5 |
| 27/11/2026 12:19 | 2026.11.26 | 1 | 5 |
| 27/11/2026 12:13 | 2026.11.26 | 1 | 0 |
| 27/11/2026 12:12 | 2026.11.26 | 1 | 5 |
| 27/11/2026 12:08 | 2026.11.26 | 1 | 5 |
| 27/11/2026 12:02 | 2026.11.27 | 12 | 5 |

As 20 medições mais recentes. O histórico completo está em [historico.csv](auditoria/historico.csv).

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
