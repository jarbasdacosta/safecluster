---
title: "Auditoria dos dados"
date: 2026-11-30
description: "A série do pregão chegou inteira? O que já foi publicado continua valendo? Medido todo dia, depois do fechamento."
---

# ⚠ 5 ponto(s) de atenção

*Medido em 30/11/2026 às 20:25 · último pregão no acervo: 30/11/2026*

Esta página responde três perguntas sobre os dados que alimentam os setups, todo dia, depois do fechamento. Ela não conserta nada — mede e avisa.

> [!note] Medição datada, em página própria

> [O fechamento do WIN: de 15 pregões errados para 4](/auditoria/fechamento-do-win) — a série histórica truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões, até 165 pontos. Onze foram reparados em 29/11/2026 às 17h11, com fonte medida; quatro ficaram, por falta de fonte, e a decisão está registrada na página. O placar contra a barra diária passou de 79 para 90 pregões certos, de 94.

## A série do pregão chegou inteira?

| Ativo | Candles M1 | Mediana | Primeiro | Último | Maior vão | D1 bate com M1 |
|---|---:|---:|---|---|---:|---|
| WINSN | 564 | 566 | 09:02 ⚠ | 18:31 | 1 min | **não** ⚠ |
| WDOSN | 533 ⚠ | 570 | 09:00 | 18:28 | 4 min ⚠ | **não** ⚠ |
| DI1SN | 537 | 530 | 09:01 ⚠ | 17:59 | 2 min | **não** ⚠ |
| IBOV | 495 | 492 | 10:01 | 18:20 | 1 min | **não** ⚠ |

> [!info]- O que cada coluna mede
> - **Candles M1**: quantos minutos o pregão trouxe. A **mediana** é a dos 10 pregões anteriores do mesmo ativo — abaixo de 99% dela, o pregão está curto.
> - **Primeiro**: a hora do primeiro candle. Mais tarde que o costume significa que o começo do pregão não chegou.
> - **Maior vão**: o maior intervalo sem candle **dentro** do pregão. O último vão do dia não entra na conta: é o leilão de fechamento, em que não há negócio e por isso não há candle. Medido em 27/11/2026, o WIN tem 7 min entre 18:24 e 18:31, e a barra das 18:31 move 18.822 contratos em 20 negócios — é o fechamento oficial, não uma falha.
> - **D1 bate com M1**: a barra diária tem de ter a abertura do primeiro minuto, os extremos de todos os minutos e o fechamento do último. Quando não bate, um dos dois está errado.

### O que não está certo

- WDOSN: 533 candles em 2026.11.30, mediana dos últimos 10 pregões é 570 — faltam 37
- WDOSN: vão de 4 min dentro do pregão de 2026.11.30 (16:30 -> 16:34)

## O feed concorda com a barra diária?

O feed M15 é o que os setups leem **durante o pregão em curso**, o único que ainda não tem barra diária. A barra diária chega na manhã seguinte, e é contra ela que o feed de ontem é conferido aqui.

Esta seção mede **discordância entre duas fontes, não correção de uma delas** — mas, quando há como conferir fora do MT5, esta seção diz de que lado está o erro, porque linha que não diz isso faz consertar o lado errado.

Foi o que quase aconteceu em 30/11/2026 com o pregão de 26/10/2026. O feed e a barra diária discordam naquele dia, e quem está certa é a **barra diária**: o Ibovespa caiu **13,88%** naquele pregão, da máxima de 205.089 à mínima de 169.516, fechando em 176.608 — exatamente o que ela registra, conferido contra a imprensa do dia. Quem destoa é o **feed**, cujas barras de 10:00 e 10:15 já aparecem no nível de depois da queda, antes de ela acontecer. Apagar aquela abertura de 205.070, que parecia lixo, teria apagado o maior evento da série que alimenta o IMA.

| Ativo | Oficial | Pregões comparáveis | Divergentes | Último pregão |
|---|---|---:|---:|---|
| IBOV | IBOV | 125 | 3 | 2026.11.27: bate |
| WIN$N | WINSN | 94 | 1 | 2026.11.27: bate |

Tolerância medida, não arbitrada: no índice, 1 ponto em 167 mil é arredondamento — aconteceu em 04, 05 e 06/11/2026 e em mais nenhum dos 125 pregões comparáveis. No WIN, onde o tick vale 5 pontos, qualquer diferença conta.

**26 feeds não têm barra diária no acervo** e não podem ser conferidos contra nada: `ABEV3`, `AXIA3`, `B3SA3`, `BBAS3`, `BBDC4`, `BPAC11`, `CPLE3`, `EMBJ3`, `ENEV3`, `EQTL3`, `GGBR4`, `ITSA4`, `ITUB4`, `PETR3`, `PETR4`, `PRIO3`, `RAIL3`, `RDOR3`, `RENT3`, `SBSP3`, `SUZB3`, `UGPA3`, `VALE3`, `VBBR3`, `VIVT3`, `WEGE3`. São as ações que alimentam os indicadores de amplitude.

## O que já foi publicado mudou?

A comparação abaixo cobre **87 variantes** de setup — uma por arquivo de operações publicado —, pregão por pregão, contra a ficha da rodada anterior. Medição de 30/11/2026 às 20:25.

**Mudança em pregão anterior é o alarme desta página:** o site vai publicar hoje um número diferente do que publicou antes, e quem leu antes leu outra coisa.

### Série do DI1SN, pregão de 2026.11.30

- Candles: **30 → 537**
- Abertura do dia: **13,94 → 13,94**
- Máxima: 13,95 → 13,95 · Mínima: **13,805 → 13,735** · Fechamento: 13,82 → 13,8

### Série do WDOSN, pregão de 2026.11.30

- Candles: **31 → 533**
- Abertura do dia: **5.560 → 5.560**
- Máxima: 5.563 → 5.570 · Mínima: **5.523 → 5.520** · Fechamento: 5.525,5 → 5.550,5

### Série do WINSN, pregão de 2026.11.30

- Candles: **29 → 564**
- Abertura do dia: **178.220 → 178.220**
- Máxima: 178.710 → 179.975 · Mínima: **177.315 → 177.315** · Fechamento: 178.655 → 179.780

## Conta real × sinal

Pregão de 30/11/2026 · **2** sinal(is) da regra · **2** posição(ões) na conta.

### Operações que bateram

| Horário | Setup | Sinal (pts líq) | Conta (pts) | Contratos | Saída | Resultado |
|---|---|---:|---:|---:|---|---:|
| 10:45 | Pullback na Média | -586,82 | -570 | 1 | stop | R$ -114,00 |
| 12:16 | Pullback na Média | -586,82 | -570 | 1 | stop | R$ -114,00 |

A coluna do sinal é a simulação do site, com 2.000 contratos e preenchimento ideal; a da conta é o que aconteceu. Comparar reais seria comparar coisas diferentes — o que vale conferir é existência, horário e pontos por contrato.

**Tudo que a regra mandou foi feito, e o robô não operou nada além disso.**

## Incidentes registrados

Cada vez que um pregão já publicado mudou, fica registrado aqui — mesmo depois de a causa ter sido corrigida.

| Registrado em | Pregão | O que mudou | Antes | Depois | Diferença |
|---|---|---|---|---|---:|
| 30/11/2026 20:25 | 2026.11.30 | serie WINSN | 29 candles · máxima 178.710 · fechamento 178.655 | 564 candles · máxima 179.975 · fechamento 179.780 | +535 candles |
| 30/11/2026 20:25 | 2026.11.30 | serie WDOSN | 31 candles · máxima 5.563 · mínima 5.523 · fechamento 5.525,5 | 533 candles · máxima 5.570 · mínima 5.520 · fechamento 5.550,5 | +502 candles |
| 30/11/2026 20:25 | 2026.11.30 | serie DI1SN | 30 candles · mínima 13,805 · fechamento 13,82 | 537 candles · mínima 13,735 · fechamento 13,8 | +507 candles |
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

Os 15 mais recentes. A lista completa está em [incidentes.csv](auditoria/incidentes.csv).

## Algum aviso deixou de sair?

Nenhum aviso ficou pelo caminho hoje. Todo alerta que o sistema quis mandar foi aceito pelo Telegram.

## Histórico das medições

| Medido em | Pregão | Problemas | Pregões alterados |
|---|---|---:|---:|
| 30/11/2026 16:57 | 2026.11.27 | 0 | 0 |
| 30/11/2026 10:43 | 2026.11.27 | 0 | 0 |
| 29/11/2026 20:38 | 2026.11.27 | 0 | 0 |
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

As 20 medições mais recentes. O histórico completo está em [historico.csv](auditoria/historico.csv).

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
