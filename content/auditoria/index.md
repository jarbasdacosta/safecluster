---
title: "Auditoria dos dados"
date: 2026-12-15
description: "A série do pregão chegou inteira? O que já foi publicado continua valendo? Medido todo dia, depois do fechamento."
---

# ⚠ 1 ponto(s) de atenção

*Medido em 15/12/2026 às 08:19 · último pregão no acervo: 14/12/2026*

Esta página responde três perguntas sobre os dados que alimentam os setups, todo dia, depois do fechamento. Ela não conserta nada — mede e avisa.

> [!note] Medição datada, em página própria

> [O fechamento do WIN: de 15 pregões errados para 4](/auditoria/fechamento-do-win) — a série histórica truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões, até 165 pontos. Onze foram reparados em 29/11/2026 às 17h11, com fonte medida; quatro ficaram, por falta de fonte, e a decisão está registrada na página. O placar contra a barra diária passou de 79 para 90 pregões certos, de 94.

> [O volume do WIN: o campo que caiu a um terço e ninguém viu](/auditoria/volume-do-win) — medido em 01/12/2026 às 10h08 contra o boletim da B3, em 31 pregões: o volume em CONTRATOS do arquivo de minutos fecha com o oficial em 31 de 31, mas a contagem de NEGÓCIOS fecha em 7 de 31 — de 23/10/2026 em diante ela vale cerca de um terço do dia. O backtest dos setups lê os CONTRATOS, campo oficial; o monitor ao vivo e o resumo da noite leem o campo quebrado, pelo serie_win.py — então os dois lados decidem por grandezas diferentes, e o conserto espera janela sem pregão.

## A série do pregão chegou inteira?

| Ativo | Candles M1 | Mediana | Primeiro | Último | Maior vão | D1 bate com M1 |
|---|---:|---:|---|---|---:|---|
| WINSN | 563 | 564 | 09:03 ⚠ | 18:31 | 1 min | sim |
| WDOSN | 570 | 570 | 09:00 | 18:29 | 1 min | sim |
| DI1SN | 458 ℹ | 522 | 09:00 | 17:59 | 7 min ℹ | sim |
| IBOV | 493 | 494 | 10:01 | 18:18 | 1 min | sim |

> [!info]- O que cada coluna mede
> - **Candles M1**: quantos minutos o pregão trouxe. A **mediana** é a dos 10 pregões anteriores do mesmo ativo — abaixo de 99% dela, o pregão está curto.
> - **Primeiro**: a hora do primeiro candle. Mais tarde que o costume significa que o começo do pregão não chegou.
> - **Maior vão**: o maior intervalo sem candle **dentro** do pregão. O último vão do dia não entra na conta: é o leilão de fechamento, em que não há negócio e por isso não há candle. Medido em 27/11/2026, o WIN tem 7 min entre 18:24 e 18:31, e a barra das 18:31 move 18.822 contratos em 20 negócios — é o fechamento oficial, não uma falha.
> - **D1 bate com M1**: a barra diária tem de ter a abertura do primeiro minuto, os extremos de todos os minutos e o fechamento do último. Quando não bate, um dos dois está errado.

### O que não está certo

- RENT3: volume do dia no feed difere da B3 no ultimo pregao (14/12/2026): feed 9.139.900 x B3 9.209.900 (-0,76%) — o preco pode estar certo; conferir negocio cancelado, direto ou barra perdida antes de mexer

### Poucos negócios (informativo, não é falha do feed)

- DI1SN: 458 candles em 2026.12.14, mediana dos últimos 10 pregões é 522 — faltam 64
- DI1SN: vão de 7 min dentro do pregão de 2026.12.14 (15:44 -> 15:51)

No mesmo pregão o WIN e o WDO chegaram inteiros, então o feed estava no ar: os minutos faltam porque não houve negócio neles, e o MT5 só grava o minuto que tem negócio. Se o WIN ou o WDO também faltassem, isto estaria em "O que não está certo".

## O feed concorda com a barra diária?

O feed M15 é o que os setups leem **durante o pregão em curso**. A referência contra a qual ele é conferido chega depois: para as 26 ações, do **boletim ConsolidatedTradesEquities da B3** (coluna Referência = B3), e para o IBOV e o WIN, da barra diária do MT5. A diferença importa: referência que vem do próprio MT5 não acusa um feed do MT5 torto, e foi assim que o pico de 26/10/2026 passou cinco semanas invisível.

Quando um papel tem evento societário, o MT5 reajusta a série para trás e a B3 guarda o preço bruto do dia. Esses dias aparecem como **ajustados**, não como divergência: o teste é por dia e invariante de escala — se a máxima e a mínima do feed estão divididas pelo mesmo fator que as oficiais, o dia inteiro está em outra escala e nada está torto.

Esta seção mede **discordância entre duas fontes, não correção de uma delas** — mas, quando há como conferir fora do MT5, esta seção diz de que lado está o erro, porque linha que não diz isso faz consertar o lado errado.

Foi o que quase aconteceu em 30/11/2026 com o pregão de 26/10/2026. O feed e a barra diária discordam naquele dia, e quem está certa é a **barra diária**: o Ibovespa caiu **13,88%** naquele pregão, da máxima de 205.089 à mínima de 169.516, fechando em 176.608 — exatamente o que ela registra, conferido contra a imprensa do dia. Quem destoa é o **feed**, cujas barras de 10:00 e 10:15 já aparecem no nível de depois da queda, antes de ela acontecer. Apagar aquela abertura de 205.070, que parecia lixo, teria apagado o maior evento da série que alimenta o IMA.

| Ativo | Referência | Pregões comparáveis | Divergentes | Ajustados | Último pregão |
|---|---|---:|---:|---:|---|
| ABEV3 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| AXIA3 | B3 | 41 | 1 | 0 | 2026.12.14: bate |
| B3SA3 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| BBAS3 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| BBDC4 | B3 | 40 | 3 | 28 | 2026.12.14: bate |
| BPAC11 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| CPLE3 | B3 | 40 | 0 | 30 | 2026.12.14: bate |
| CSMG3 | B3 | 40 | 0 | 0 | 2026.12.14: bate |
| EMBJ3 | B3 | 41 | 1 | 0 | 2026.12.14: bate |
| ENEV3 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| EQTL3 | B3 | 40 | 0 | 33 | 2026.12.14: bate |
| GGBR4 | B3 | 40 | 0 | 17 | 2026.12.14: bate |
| IBOV | MT5 · IBOV | 136 | 7 | 0 | 2026.12.14: bate |
| ITSA4 | B3 | 40 | 6 | 24 | 2026.12.14: bate |
| ITUB4 | B3 | 40 | 2 | 28 | 2026.12.14: bate |
| PETR3 | B3 | 40 | 0 | 35 | 2026.12.14: bate |
| PETR4 | B3 | 40 | 0 | 35 | 2026.12.14: bate |
| PRIO3 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| RDOR3 | B3 | 41 | 1 | 0 | 2026.12.14: bate |
| RENT3 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| SBSP3 | B3 | 40 | 2 | 16 | 2026.12.14: bate |
| SUZB3 | B3 | 40 | 1 | 38 | 2026.12.14: bate |
| UGPA3 | B3 | 40 | 0 | 25 | 2026.12.14: bate |
| VALE3 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| VBBR3 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| VIVT3 | B3 | 40 | 0 | 1 | 2026.12.14: bate |
| WEGE3 | B3 | 40 | 1 | 0 | 2026.12.14: bate |
| WIN$N | MT5 · WINSN | 105 | 1 | 0 | 2026.12.14: bate |

**Divergências recentes com causa nomeada.** O dia continua contado como divergente, porque um trecho dele está em outra escala: o MT5 aplicou o ajuste do evento societário só a parte das barras.

- **SUZB3** · 2026.12.11: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9854

Tolerância medida, não arbitrada: no índice, 1 ponto em 167 mil é arredondamento — aconteceu em 04, 05 e 06/11/2026 e em mais nenhum dos 125 pregões comparáveis. No WIN, onde o tick vale 5 pontos, qualquer diferença conta.

## O volume do feed bate com a B3?

**25 de 26** papéis com o volume do pregão de 14/12/2026 idêntico ao da B3 · medido em 15/12/2026 08:20

O preço pode estar certo e o volume não. Em 11/12/2026 o SUZB3 teve fechamento, leilão e barras corretos, e mesmo assim o feed somou 513.600 ações a mais que a B3: um lote escondido numa barra (negócio cancelado depois de impresso, negócio direto ou lote não recebido). Esta seção **denuncia e não corrige**: sem a lista de negócios do dia não há como saber de qual barra tirar. Acima de 0,5% no último pregão vira aviso; resíduo de até 0,1% é o normal e só aparece aqui.

Divergências dos 15 pregões mais recentes, o mais novo primeiro:

| Pregão | Papel | Feed | B3 | Diferença | |
|---|---|---:|---:|---:|---|
| 14/12/2026 | RENT3 | 9.139.900 | 9.209.900 | -70.000 (-0,76%) | 🔴 |
| 11/12/2026 | SUZB3 | 5.741.300 | 5.227.700 | +513.600 (+9,82%) | 🔴 |
| 10/12/2026 | BPAC11 | 16.592.300 | 16.092.300 | +500.000 (+3,11%) | 🔴 |
| 09/12/2026 | VIVT3 | 5.573.000 | 5.595.600 | -22.600 (-0,40%) | ⚪ |
| 09/12/2026 | VBBR3 | 18.634.900 | 18.654.600 | -19.700 (-0,11%) | ⚪ |
| 09/12/2026 | VALE3 | 19.192.500 | 19.213.400 | -20.900 (-0,11%) | ⚪ |
| 09/12/2026 | UGPA3 | 9.389.200 | 9.396.900 | -7.700 (-0,08%) | ⚪ |
| 09/12/2026 | SBSP3 | 13.725.600 | 13.804.300 | -78.700 (-0,57%) | 🔴 |
| 09/12/2026 | RENT3 | 10.381.500 | 10.391.900 | -10.400 (-0,10%) | ⚪ |
| 09/12/2026 | RDOR3 | 4.480.500 | 4.496.800 | -16.300 (-0,36%) | ⚪ |
| 09/12/2026 | PRIO3 | 4.330.500 | 4.334.000 | -3.500 (-0,08%) | ⚪ |
| 09/12/2026 | PETR4 | 31.635.400 | 31.664.000 | -28.600 (-0,09%) | ⚪ |
| 09/12/2026 | PETR3 | 8.923.400 | 8.931.700 | -8.300 (-0,09%) | ⚪ |
| 09/12/2026 | ITUB4 | 33.171.700 | 33.211.400 | -39.700 (-0,12%) | ⚪ |
| 09/12/2026 | ITSA4 | 27.684.800 | 27.749.500 | -64.700 (-0,23%) | ⚪ |
| 09/12/2026 | GGBR4 | 8.906.100 | 8.919.700 | -13.600 (-0,15%) | ⚪ |
| 09/12/2026 | EQTL3 | 9.288.700 | 9.323.200 | -34.500 (-0,37%) | ⚪ |
| 09/12/2026 | ENEV3 | 8.021.400 | 8.046.500 | -25.100 (-0,31%) | ⚪ |
| 09/12/2026 | EMBJ3 | 6.272.000 | 6.317.800 | -45.800 (-0,72%) | 🔴 |
| 09/12/2026 | CSMG3 | 4.405.700 | 4.419.400 | -13.700 (-0,31%) | ⚪ |
| 09/12/2026 | CPLE3 | 13.669.400 | 14.713.300 | -1.043.900 (-7,09%) | 🔴 |
| 09/12/2026 | BPAC11 | 12.542.900 | 12.561.400 | -18.500 (-0,15%) | ⚪ |
| 09/12/2026 | BBDC4 | 75.085.900 | 75.153.300 | -67.400 (-0,09%) | ⚪ |
| 09/12/2026 | AXIA3 | 14.478.200 | 14.603.900 | -125.700 (-0,86%) | 🔴 |
| 08/12/2026 | ENEV3 | 8.795.800 | 8.800.600 | -4.800 (-0,05%) | ⚪ |
| 04/12/2026 | WEGE3 | 11.698.800 | 11.699.900 | -1.100 (-0,01%) | ⚪ |
| 04/12/2026 | VBBR3 | 7.590.000 | 7.590.100 | -100 (-0,00%) | ⚪ |
| 04/12/2026 | VALE3 | 12.187.800 | 12.188.100 | -300 (-0,00%) | ⚪ |
| 04/12/2026 | SBSP3 | 15.018.500 | 15.021.100 | -2.600 (-0,02%) | ⚪ |
| 04/12/2026 | RENT3 | 11.833.500 | 11.834.100 | -600 (-0,01%) | ⚪ |
| 04/12/2026 | PRIO3 | 5.668.200 | 5.668.600 | -400 (-0,01%) | ⚪ |
| 04/12/2026 | PETR4 | 56.864.400 | 56.868.200 | -3.800 (-0,01%) | ⚪ |
| 04/12/2026 | PETR3 | 5.884.200 | 5.884.300 | -100 (-0,00%) | ⚪ |
| 04/12/2026 | ITUB4 | 18.844.700 | 18.845.200 | -500 (-0,00%) | ⚪ |
| 04/12/2026 | ITSA4 | 10.907.500 | 10.907.900 | -400 (-0,00%) | ⚪ |
| 04/12/2026 | GGBR4 | 7.334.100 | 7.335.200 | -1.100 (-0,01%) | ⚪ |
| 04/12/2026 | EQTL3 | 15.297.700 | 15.307.600 | -9.900 (-0,06%) | ⚪ |
| 04/12/2026 | ENEV3 | 6.730.800 | 6.731.000 | -200 (-0,00%) | ⚪ |
| 04/12/2026 | EMBJ3 | 7.054.000 | 7.061.100 | -7.100 (-0,10%) | ⚪ |
| 04/12/2026 | CPLE3 | 8.042.400 | 8.042.500 | -100 (-0,00%) | ⚪ |
| 04/12/2026 | BPAC11 | 12.483.000 | 12.484.700 | -1.700 (-0,01%) | ⚪ |
| 04/12/2026 | BBDC4 | 34.711.700 | 34.719.600 | -7.900 (-0,02%) | ⚪ |
| 04/12/2026 | BBAS3 | 37.201.600 | 37.209.900 | -8.300 (-0,02%) | ⚪ |
| 04/12/2026 | B3SA3 | 36.964.900 | 36.966.100 | -1.200 (-0,00%) | ⚪ |
| 04/12/2026 | AXIA3 | 7.966.400 | 7.969.300 | -2.900 (-0,04%) | ⚪ |
| 04/12/2026 | ABEV3 | 25.248.400 | 25.248.500 | -100 (-0,00%) | ⚪ |
| 01/12/2026 | BBDC4 | 60.055.100 | 55.002.500 | +5.052.600 (+9,19%) | 🔴 |
| 27/11/2026 | WEGE3 | 12.928.500 | 12.936.100 | -7.600 (-0,06%) | ⚪ |
| 27/11/2026 | VIVT3 | 7.132.200 | 7.135.100 | -2.900 (-0,04%) | ⚪ |
| 27/11/2026 | VBBR3 | 16.311.500 | 16.316.600 | -5.100 (-0,03%) | ⚪ |
| 27/11/2026 | VALE3 | 31.802.700 | 31.847.900 | -45.200 (-0,14%) | ⚪ |
| 27/11/2026 | UGPA3 | 11.220.100 | 11.226.900 | -6.800 (-0,06%) | ⚪ |
| 27/11/2026 | SUZB3 | 14.708.000 | 14.712.800 | -4.800 (-0,03%) | ⚪ |
| 27/11/2026 | SBSP3 | 44.551.200 | 44.567.100 | -15.900 (-0,04%) | ⚪ |
| 27/11/2026 | RENT3 | 33.797.700 | 33.801.700 | -4.000 (-0,01%) | ⚪ |
| 27/11/2026 | RDOR3 | 9.812.700 | 9.817.000 | -4.300 (-0,04%) | ⚪ |
| 27/11/2026 | PRIO3 | 9.622.000 | 9.625.100 | -3.100 (-0,03%) | ⚪ |
| 27/11/2026 | GGBR4 | 18.049.600 | 18.057.000 | -7.400 (-0,04%) | ⚪ |
| 27/11/2026 | ENEV3 | 19.740.000 | 19.748.100 | -8.100 (-0,04%) | ⚪ |
| 27/11/2026 | EMBJ3 | 9.663.500 | 9.668.400 | -4.900 (-0,05%) | ⚪ |
| 27/11/2026 | CSMG3 | 6.883.100 | 6.884.700 | -1.600 (-0,02%) | ⚪ |
| 27/11/2026 | BPAC11 | 37.788.600 | 37.797.200 | -8.600 (-0,02%) | ⚪ |
| 27/11/2026 | BBAS3 | 131.269.900 | 131.283.000 | -13.100 (-0,01%) | ⚪ |
| 27/11/2026 | B3SA3 | 102.368.300 | 102.384.500 | -16.200 (-0,02%) | ⚪ |
| 27/11/2026 | AXIA3 | 17.039.000 | 17.048.200 | -9.200 (-0,05%) | ⚪ |
| 27/11/2026 | ABEV3 | 46.597.700 | 46.620.700 | -23.000 (-0,05%) | ⚪ |
| 25/11/2026 | SBSP3 | 33.815.200 | 33.015.200 | +800.000 (+2,42%) | 🔴 |
| 23/11/2026 | WEGE3 | 11.200.700 | 11.300.700 | -100.000 (-0,88%) | 🔴 |
| 23/11/2026 | PRIO3 | 10.858.000 | 10.658.000 | +200.000 (+1,88%) | 🔴 |
| 19/11/2026 | WEGE3 | 10.431.000 | 10.434.400 | -3.400 (-0,03%) | ⚪ |
| 19/11/2026 | VIVT3 | 5.249.300 | 5.284.500 | -35.200 (-0,67%) | 🔴 |
| 19/11/2026 | VBBR3 | 10.081.800 | 10.150.900 | -69.100 (-0,68%) | 🔴 |
| 19/11/2026 | VALE3 | 23.273.000 | 23.314.600 | -41.600 (-0,18%) | ⚪ |
| 19/11/2026 | SUZB3 | 8.295.800 | 8.297.100 | -1.300 (-0,02%) | ⚪ |
| 19/11/2026 | SBSP3 | 19.275.800 | 19.498.000 | -222.200 (-1,14%) | 🔴 |
| 19/11/2026 | RENT3 | 13.796.700 | 13.832.000 | -35.300 (-0,26%) | ⚪ |
| 19/11/2026 | RDOR3 | 5.762.900 | 5.803.000 | -40.100 (-0,69%) | 🔴 |
| 19/11/2026 | PRIO3 | 9.752.000 | 9.773.600 | -21.600 (-0,22%) | ⚪ |
| 19/11/2026 | GGBR4 | 12.820.300 | 12.830.300 | -10.000 (-0,08%) | ⚪ |
| 19/11/2026 | EMBJ3 | 5.398.900 | 5.513.100 | -114.200 (-2,07%) | 🔴 |
| 19/11/2026 | CSMG3 | 6.025.700 | 6.163.000 | -137.300 (-2,23%) | 🔴 |
| 19/11/2026 | BPAC11 | 19.796.400 | 19.857.400 | -61.000 (-0,31%) | ⚪ |
| 19/11/2026 | BBAS3 | 65.957.800 | 66.147.900 | -190.100 (-0,29%) | ⚪ |
| 19/11/2026 | B3SA3 | 73.038.300 | 73.044.800 | -6.500 (-0,01%) | ⚪ |
| 19/11/2026 | AXIA3 | 21.025.500 | 21.044.600 | -19.100 (-0,09%) | ⚪ |
| 19/11/2026 | ABEV3 | 32.917.800 | 32.940.200 | -22.400 (-0,07%) | ⚪ |
| 18/11/2026 | AXIA3 | 22.827.800 | 22.839.700 | -11.900 (-0,05%) | ⚪ |
| 13/11/2026 | WEGE3 | 7.740.800 | 7.742.500 | -1.700 (-0,02%) | ⚪ |
| 13/11/2026 | VIVT3 | 6.291.500 | 6.291.600 | -100 (-0,00%) | ⚪ |
| 13/11/2026 | VALE3 | 11.191.600 | 11.200.700 | -9.100 (-0,08%) | ⚪ |
| 13/11/2026 | SUZB3 | 3.840.700 | 3.841.100 | -400 (-0,01%) | ⚪ |
| 13/11/2026 | SBSP3 | 10.777.600 | 10.785.700 | -8.100 (-0,08%) | ⚪ |
| 13/11/2026 | RDOR3 | 8.503.700 | 8.503.800 | -100 (-0,00%) | ⚪ |
| 13/11/2026 | PRIO3 | 10.460.200 | 10.465.600 | -5.400 (-0,05%) | ⚪ |
| 13/11/2026 | GGBR4 | 5.458.200 | 5.458.300 | -100 (-0,00%) | ⚪ |
| 13/11/2026 | EMBJ3 | 3.841.200 | 3.842.100 | -900 (-0,02%) | ⚪ |
| 13/11/2026 | CSMG3 | 2.567.900 | 2.572.800 | -4.900 (-0,19%) | ⚪ |
| 13/11/2026 | BPAC11 | 10.283.000 | 10.283.100 | -100 (-0,00%) | ⚪ |
| 13/11/2026 | BBAS3 | 85.573.800 | 85.606.900 | -33.100 (-0,04%) | ⚪ |
| 13/11/2026 | B3SA3 | 34.809.000 | 34.811.100 | -2.100 (-0,01%) | ⚪ |
| 13/11/2026 | AXIA3 | 17.950.900 | 17.951.600 | -700 (-0,00%) | ⚪ |
| 13/11/2026 | ABEV3 | 13.244.800 | 13.247.400 | -2.600 (-0,02%) | ⚪ |
| 10/11/2026 | BBAS3 | 28.192.800 | 27.692.800 | +500.000 (+1,81%) | 🔴 |
| 09/11/2026 | WEGE3 | 16.641.500 | 16.070.700 | +570.800 (+3,55%) | 🔴 |

🔴 acima de 0,5% · ⚪ até 0,5%

## O deploy precisou de segunda tentativa?

O site publica por um workflow do GitHub que tenta o deploy até três vezes, porque o GitHub Pages devolve erro 500 de vez em quando. Isso conserta o problema e **esconde a frequência dele**: a rodada termina em `success` e o campo que a API mostra não registra que a primeira tentativa falhou. O único rastro fica no resultado de cada PASSO, e é de lá que este número vem.

| Site | Rodadas olhadas | Janela | Precisaram de retry |
|---|---:|---|---:|
| pendulodemercado | — | — | não medido: a API respondeu 404 Not Found |
| safecluster | 10 | 08/12 18:47 a 14/12 18:47 | **0** |

Medido em **14/12/2026 às 18:48**. Cada retry que publicou é um erro 500 que o site tomou sem ninguém ver.

## O que já foi publicado mudou?

A comparação abaixo cobre **94 variantes** de setup — uma por arquivo de operações publicado —, pregão por pregão, contra a ficha da rodada anterior. Medição de 15/12/2026 às 08:19.

Nenhum pregão anterior mudou nesta rodada. Os números publicados ontem continuam sendo os de hoje.

## Conta real × sinal

Pregão de 14/12/2026 · **1** sinal(is) da regra · **1** posição(ões) na conta.

### Sinal sem negócio — a regra mandou e a conta não operou

Perda silenciosa: não aparece em nenhum outro lugar do site.

| Horário | Setup | Lado | Resultado que a regra previa |
|---|---|---|---:|
| 11:00 | IFR de Tendência | venda | -342,79 pts |

### Operações fora do robô

Não é alarme: são posições que nunca passaram pela carteira de setups — mão própria ou outro robô na mesma conta. Ficam aqui para o resultado do dia fechar com o extrato da corretora.

| Entrada | De quem | Contratos | Pontos | Saída | Resultado |
|---|---|---:|---:|---|---:|
| 11:00 | fora do robô | 1 | -330 | stop | R$ -66,00 |

## Incidentes registrados

Cada vez que um pregão já publicado mudou, fica registrado aqui — mesmo depois de a causa ter sido corrigida.

| Registrado em | Pregão | O que mudou | Antes | Depois | Diferença |
|---|---|---|---|---|---:|
| 05/12/2026 09:51 | 31/10/2022 | operações reversao-duas-medias#6 | 1 op · 2.058,59 pts líq | 2 op · -477,36 pts líq | -2.535,95 pts |
| 05/12/2026 09:51 | 31/10/2022 | operações reversao-duas-medias#4 | 2 op · 1.730 pts líq | 2 op · 1.230 pts líq | -500 pts |
| 05/12/2026 09:51 | 31/10/2022 | operações reversao-duas-medias#2 | 2 op · 1.230 pts líq | 1 op · 985 pts líq | -245 pts |
| 05/12/2026 09:51 | 31/10/2022 | operações reversao-duas-medias#1 | 1 op · 985 pts líq | 2 op · 1.230 pts líq | +245 pts |
| 05/12/2026 09:51 | 31/10/2022 | operações reversao-duas-medias | 2 op · 1.230 pts líq | 2 op · 1.730 pts líq | +500 pts |
| 05/12/2026 09:51 | 31/08/2023 | operações reversao-duas-medias#5 | 2 op · -430 pts líq | deixou de existir | +430 pts |
| 05/12/2026 09:51 | 31/08/2023 | operações reversao-duas-medias#4 | 1 op · -165 pts líq | deixou de existir | +165 pts |
| 05/12/2026 09:51 | 31/08/2023 | operações reversao-duas-medias#2 | 1 op · -215 pts líq | 1 op · -415 pts líq | -200 pts |
| 05/12/2026 09:51 | 31/08/2023 | operações reversao-duas-medias#1 | 1 op · -415 pts líq | deixou de existir | +415 pts |
| 05/12/2026 09:51 | 31/07/2024 | operações reversao-duas-medias#6 | 1 op · -136,65 pts líq | 1 op · -106,23 pts líq | +30,41 pts |
| 05/12/2026 09:51 | 31/07/2024 | operações reversao-duas-medias#4 | 1 op · -165 pts líq | 1 op · -215 pts líq | -50 pts |
| 05/12/2026 09:51 | 31/07/2024 | operações reversao-duas-medias#2 | 1 op · -215 pts líq | 1 op · -415 pts líq | -200 pts |
| 05/12/2026 09:51 | 31/07/2024 | operações reversao-duas-medias#1 | 1 op · -415 pts líq | 1 op · -215 pts líq | +200 pts |
| 05/12/2026 09:51 | 31/07/2024 | operações reversao-duas-medias | 1 op · -215 pts líq | 1 op · -165 pts líq | +50 pts |
| 05/12/2026 09:51 | 31/07/2023 | operações reversao-duas-medias#6 | 2 op · -431,84 pts líq | 2 op · -331,38 pts líq | +100,46 pts |

Os 15 mais recentes. A lista completa está em [incidentes.csv](auditoria/incidentes.csv).

## Algum aviso deixou de sair?

Nenhum aviso ficou pelo caminho hoje. Todo alerta que o sistema quis mandar foi aceito pelo Telegram.

## Algum reserva segurou a página?

Nenhum fallback acionado hoje nem ontem nos geradores do site: toda leitura das rodadas de produção usou a fonte principal.

## Histórico das medições

| Medido em | Pregão | Problemas | Pregões alterados |
|---|---|---:|---:|
| 15/12/2026 08:08 | 2026.12.14 | 1 | 0 |
| 14/12/2026 18:47 | 2026.12.14 | 16 | 0 |
| 12/12/2026 20:39 | 2026.12.11 | 0 | 0 |
| 12/12/2026 14:52 | 2026.12.11 | 0 | 0 |
| 12/12/2026 14:30 | 2026.12.11 | 1 | 0 |
| 12/12/2026 14:04 | 2026.12.11 | 16 | 0 |
| 11/12/2026 21:36 | 2026.12.11 | 2 | 0 |
| 11/12/2026 18:47 | 2026.12.11 | 2 | 0 |
| 10/12/2026 18:47 | 2026.12.10 | 2 | 0 |
| 09/12/2026 18:47 | 2026.12.09 | 3 | 0 |
| 08/12/2026 18:47 | 2026.12.08 | 2 | 0 |
| 07/12/2026 18:47 | 2026.12.07 | 18 | 0 |
| 05/12/2026 18:14 | 2026.12.04 | 16 | 0 |
| 05/12/2026 09:51 | 2026.12.04 | 0 | 230 |
| 04/12/2026 18:48 | 2026.12.04 | 0 | 0 |
| 03/12/2026 20:20 | 2026.12.03 | 0 | 0 |
| 02/12/2026 22:12 | 2026.12.02 | 3 | 0 |
| 02/12/2026 21:22 | 2026.12.02 | 3 | 0 |
| 02/12/2026 20:42 | 2026.12.02 | 3 | 5 |
| 02/12/2026 17:22 | 2026.12.01 | 4 | 0 |

As 20 medições mais recentes. O histórico completo está em [historico.csv](auditoria/historico.csv).

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
