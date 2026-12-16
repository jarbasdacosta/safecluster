---
title: "Auditoria dos dados"
date: 2026-12-16
description: "A série do pregão chegou inteira? O que já foi publicado continua valendo? Medido todo dia, depois do fechamento."
---

# ✅ Dados íntegros

*Medido em 16/12/2026 às 20:30 · último pregão no acervo: 16/12/2026*

Esta página responde três perguntas sobre os dados que alimentam os setups, todo dia, depois do fechamento. Ela não conserta nada — mede e avisa.

> [!note] Medição datada, em página própria

> [O fechamento do WIN: de 15 pregões errados para 4](/auditoria/fechamento-do-win) — a série histórica truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões, até 165 pontos. Onze foram reparados em 29/11/2026 às 17h11, com fonte medida; quatro ficaram, por falta de fonte, e a decisão está registrada na página. O placar contra a barra diária passou de 79 para 90 pregões certos, de 94.

> [O volume do WIN: o campo que caiu a um terço e ninguém viu](/auditoria/volume-do-win) — medido em 01/12/2026 às 10h08 contra o boletim da B3, em 31 pregões: o volume em CONTRATOS do arquivo de minutos fecha com o oficial em 31 de 31, mas a contagem de NEGÓCIOS fecha em 7 de 31 — de 23/10/2026 em diante ela vale cerca de um terço do dia. O backtest dos setups lê os CONTRATOS, campo oficial; o monitor ao vivo e o resumo da noite leem o campo quebrado, pelo serie_win.py — então os dois lados decidem por grandezas diferentes, e o conserto espera janela sem pregão.

## A série do pregão chegou inteira?

| Ativo | Candles M1 | Mediana | Primeiro | Último | Maior vão | D1 bate com M1 |
|---|---:|---:|---|---|---:|---|
| WINSN | 563 | 564 | 09:03 ⚠ | 18:31 | 1 min | **não** ⚠ |
| WDOSN | 570 | 570 | 09:00 | 18:29 | 1 min | **não** ⚠ |
| DI1SN | 525 | 508 | 09:01 ⚠ | 17:59 | 2 min | **não** ⚠ |
| IBOV | 494 | 493 | 10:00 | 18:18 | 1 min | **não** ⚠ |

> [!info]- O que cada coluna mede
> - **Candles M1**: quantos minutos o pregão trouxe. A **mediana** é a dos 10 pregões anteriores do mesmo ativo — abaixo de 99% dela, o pregão está curto.
> - **Primeiro**: a hora do primeiro candle. Mais tarde que o costume significa que o começo do pregão não chegou.
> - **Maior vão**: o maior intervalo sem candle **dentro** do pregão. O último vão do dia não entra na conta: é o leilão de fechamento, em que não há negócio e por isso não há candle. Medido em 27/11/2026, o WIN tem 7 min entre 18:24 e 18:31, e a barra das 18:31 move 18.822 contratos em 20 negócios — é o fechamento oficial, não uma falha.
> - **D1 bate com M1**: a barra diária tem de ter a abertura do primeiro minuto, os extremos de todos os minutos e o fechamento do último. Quando não bate, um dos dois está errado.

## O feed concorda com a barra diária?

O feed M15 é o que os setups leem **durante o pregão em curso**. A referência contra a qual ele é conferido chega depois: para as 26 ações, do **boletim ConsolidatedTradesEquities da B3** (coluna Referência = B3), e para o IBOV e o WIN, da barra diária do MT5. A diferença importa: referência que vem do próprio MT5 não acusa um feed do MT5 torto, e foi assim que o pico de 26/10/2026 passou cinco semanas invisível.

Quando um papel tem evento societário, o MT5 reajusta a série para trás e a B3 guarda o preço bruto do dia. Esses dias aparecem como **ajustados**, não como divergência: o teste é por dia e invariante de escala — se a máxima e a mínima do feed estão divididas pelo mesmo fator que as oficiais, o dia inteiro está em outra escala e nada está torto.

Esta seção mede **discordância entre duas fontes, não correção de uma delas** — mas, quando há como conferir fora do MT5, esta seção diz de que lado está o erro, porque linha que não diz isso faz consertar o lado errado.

Foi o que quase aconteceu em 30/11/2026 com o pregão de 26/10/2026. O feed e a barra diária discordam naquele dia, e quem está certa é a **barra diária**: o Ibovespa caiu **13,88%** naquele pregão, da máxima de 205.089 à mínima de 169.516, fechando em 176.608 — exatamente o que ela registra, conferido contra a imprensa do dia. Quem destoa é o **feed**, cujas barras de 10:00 e 10:15 já aparecem no nível de depois da queda, antes de ela acontecer. Apagar aquela abertura de 205.070, que parecia lixo, teria apagado o maior evento da série que alimenta o IMA.

| Ativo | Referência | Pregões comparáveis | Divergentes | Ajustados | Último pregão |
|---|---|---:|---:|---:|---|
| ABEV3 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| AXIA3 | B3 | 42 | 1 | 0 | 2026.12.15: bate |
| B3SA3 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| BBAS3 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| BBDC4 | B3 | 41 | 3 | 28 | 2026.12.15: bate |
| BPAC11 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| CPLE3 | B3 | 41 | 0 | 30 | 2026.12.15: bate |
| CSMG3 | B3 | 41 | 0 | 0 | 2026.12.15: bate |
| EMBJ3 | B3 | 42 | 1 | 0 | 2026.12.15: bate |
| ENEV3 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| EQTL3 | B3 | 41 | 0 | 33 | 2026.12.15: bate |
| GGBR4 | B3 | 41 | 0 | 17 | 2026.12.15: bate |
| IBOV | MT5 · IBOV | 137 | 7 | 0 | 2026.12.15: bate |
| ITSA4 | B3 | 41 | 6 | 24 | 2026.12.15: bate |
| ITUB4 | B3 | 41 | 2 | 28 | 2026.12.15: bate |
| PETR3 | B3 | 41 | 0 | 35 | 2026.12.15: bate |
| PETR4 | B3 | 41 | 0 | 35 | 2026.12.15: bate |
| PRIO3 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| RDOR3 | B3 | 42 | 1 | 0 | 2026.12.15: bate |
| RENT3 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| SBSP3 | B3 | 41 | 2 | 16 | 2026.12.15: bate |
| SUZB3 | B3 | 41 | 0 | 39 | 2026.12.15: bate |
| UGPA3 | B3 | 41 | 0 | 25 | 2026.12.15: bate |
| VALE3 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| VBBR3 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| VIVT3 | B3 | 41 | 0 | 1 | 2026.12.15: bate |
| WEGE3 | B3 | 41 | 1 | 0 | 2026.12.15: bate |
| WIN$N | MT5 · WINSN | 105 | 1 | 0 | 2026.12.15: bate |

Tolerância medida, não arbitrada: no índice, 1 ponto em 167 mil é arredondamento — aconteceu em 04, 05 e 06/11/2026 e em mais nenhum dos 125 pregões comparáveis. No WIN, onde o tick vale 5 pontos, qualquer diferença conta.

## O volume do feed bate com a B3?

**26 de 26** papéis com o volume do pregão de 15/12/2026 idêntico ao da B3 · medido em 16/12/2026 20:30

O preço pode estar certo e o volume não: o feed recebe ao vivo um negócio que a B3 cancela depois, ou deixa de receber um lote. Todo dia às 07:45 o volume dos três últimos pregões é conferido contra o arquivo de negócios da B3 e **corrigido barra a barra**, mas só quando esse arquivo fecha exato com o boletim do dia. Quando o arquivo vem incompleto, nada é mexido e o caso fica dito na coluna Causa. O preço nunca é alterado. Acima de 0,5% no último pregão vira aviso; resíduo de até 0,1% é o normal e só aparece aqui.

**4 barra(s) corrigida(s)** pelo arquivo de negócios da B3, a mais nova primeiro:

| Barra | Papel | Antes | Depois | Motivo | Medido em |
|---|---|---:|---:|---|---|
| 14/12/2026 18:00 | RENT3 | 905.900 | 975.900 | negócio que o feed não recebeu (leilão de fechamento) | 15/12/2026 09:32 |
| 10/12/2026 15:00 | BPAC11 | 3.270.300 | 2.770.300 | negócio cancelado pela B3 depois de impresso | 15/12/2026 09:32 |
| 23/11/2026 17:45 | WEGE3 | 1.276.800 | 1.376.800 | negócio que o feed não recebeu (leilão de fechamento) | 15/12/2026 09:32 |
| 23/11/2026 16:00 | PRIO3 | 562.500 | 362.500 | negócio cancelado pela B3 depois de impresso | 15/12/2026 09:32 |

Divergências dos 15 pregões mais recentes, o mais novo primeiro:

| Pregão | Papel | Feed | B3 | Diferença | | Causa |
|---|---|---:|---:|---:|---|---|
| 09/12/2026 | VIVT3 | 5.573.000 | 5.595.600 | -22.600 (-0,40%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | VBBR3 | 18.634.900 | 18.654.600 | -19.700 (-0,11%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | VALE3 | 19.192.500 | 19.213.400 | -20.900 (-0,11%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | UGPA3 | 9.389.200 | 9.396.900 | -7.700 (-0,08%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | SBSP3 | 13.725.600 | 13.804.300 | -78.700 (-0,57%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | RENT3 | 10.381.500 | 10.391.900 | -10.400 (-0,10%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | RDOR3 | 4.480.500 | 4.496.800 | -16.300 (-0,36%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | PRIO3 | 4.330.500 | 4.334.000 | -3.500 (-0,08%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | PETR4 | 31.635.400 | 31.664.000 | -28.600 (-0,09%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | PETR3 | 8.923.400 | 8.931.700 | -8.300 (-0,09%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | ITUB4 | 33.171.700 | 33.211.400 | -39.700 (-0,12%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | ITSA4 | 27.684.800 | 27.749.500 | -64.700 (-0,23%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | GGBR4 | 8.906.100 | 8.919.700 | -13.600 (-0,15%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | EQTL3 | 9.288.700 | 9.323.200 | -34.500 (-0,37%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | ENEV3 | 8.021.400 | 8.046.500 | -25.100 (-0,31%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | EMBJ3 | 6.272.000 | 6.317.800 | -45.800 (-0,72%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | CSMG3 | 4.405.700 | 4.419.400 | -13.700 (-0,31%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | CPLE3 | 13.669.400 | 14.713.300 | -1.043.900 (-7,09%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | BPAC11 | 12.542.900 | 12.561.400 | -18.500 (-0,15%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | BBDC4 | 75.085.900 | 75.153.300 | -67.400 (-0,09%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 09/12/2026 | AXIA3 | 14.478.200 | 14.603.900 | -125.700 (-0,86%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 08/12/2026 | ENEV3 | 8.795.800 | 8.800.600 | -4.800 (-0,05%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 04/12/2026 | WEGE3 | 11.698.800 | 11.699.900 | -1.100 (-0,01%) | ⚪ | o feed é igual ao pregão regular; a diferença é o after-market, que o boletim soma e o M15 não tem |
| 04/12/2026 | VBBR3 | 7.590.000 | 7.590.100 | -100 (-0,00%) | ⚪ | o feed é igual ao pregão regular; a diferença é o after-market, que o boletim soma e o M15 não tem |
| 04/12/2026 | VALE3 | 12.187.800 | 12.188.100 | -300 (-0,00%) | ⚪ | o feed é igual ao pregão regular; a diferença é o after-market, que o boletim soma e o M15 não tem |
| 04/12/2026 | SBSP3 | 15.018.500 | 15.021.100 | -2.600 (-0,02%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | RENT3 | 11.833.500 | 11.834.100 | -600 (-0,01%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | PRIO3 | 5.668.200 | 5.668.600 | -400 (-0,01%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | PETR4 | 56.864.400 | 56.868.200 | -3.800 (-0,01%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | PETR3 | 5.884.200 | 5.884.300 | -100 (-0,00%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | ITUB4 | 18.844.700 | 18.845.200 | -500 (-0,00%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | ITSA4 | 10.907.500 | 10.907.900 | -400 (-0,00%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | GGBR4 | 7.334.100 | 7.335.200 | -1.100 (-0,01%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | EQTL3 | 15.297.700 | 15.307.600 | -9.900 (-0,06%) | ⚪ | o feed é igual ao pregão regular; a diferença é o after-market, que o boletim soma e o M15 não tem |
| 04/12/2026 | ENEV3 | 6.730.800 | 6.731.000 | -200 (-0,00%) | ⚪ | o feed é igual ao pregão regular; a diferença é o after-market, que o boletim soma e o M15 não tem |
| 04/12/2026 | EMBJ3 | 7.054.000 | 7.061.100 | -7.100 (-0,10%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | CPLE3 | 8.042.400 | 8.042.500 | -100 (-0,00%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | BPAC11 | 12.483.000 | 12.484.700 | -1.700 (-0,01%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | BBDC4 | 34.711.700 | 34.719.600 | -7.900 (-0,02%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | BBAS3 | 37.201.600 | 37.209.900 | -8.300 (-0,02%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | B3SA3 | 36.964.900 | 36.966.100 | -1.200 (-0,00%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | AXIA3 | 7.966.400 | 7.969.300 | -2.900 (-0,04%) | ⚪ | o feed é igual ao arquivo de negócios da B3; a diferença está no boletim |
| 04/12/2026 | ABEV3 | 25.248.400 | 25.248.500 | -100 (-0,00%) | ⚪ | o feed é igual ao pregão regular; a diferença é o after-market, que o boletim soma e o M15 não tem |
| 27/11/2026 | WEGE3 | 12.928.500 | 12.936.100 | -7.600 (-0,06%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | VIVT3 | 7.132.200 | 7.135.100 | -2.900 (-0,04%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | VBBR3 | 16.311.500 | 16.316.600 | -5.100 (-0,03%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | VALE3 | 31.802.700 | 31.847.900 | -45.200 (-0,14%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | UGPA3 | 11.220.100 | 11.226.900 | -6.800 (-0,06%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | SUZB3 | 14.708.000 | 14.712.800 | -4.800 (-0,03%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | SBSP3 | 44.551.200 | 44.567.100 | -15.900 (-0,04%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | RENT3 | 33.797.700 | 33.801.700 | -4.000 (-0,01%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | RDOR3 | 9.812.700 | 9.817.000 | -4.300 (-0,04%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | PRIO3 | 9.622.000 | 9.625.100 | -3.100 (-0,03%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | GGBR4 | 18.049.600 | 18.057.000 | -7.400 (-0,04%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | ENEV3 | 19.740.000 | 19.748.100 | -8.100 (-0,04%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | EMBJ3 | 9.663.500 | 9.668.400 | -4.900 (-0,05%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | CSMG3 | 6.883.100 | 6.884.700 | -1.600 (-0,02%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | BPAC11 | 37.788.600 | 37.797.200 | -8.600 (-0,02%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | BBAS3 | 131.269.900 | 131.283.000 | -13.100 (-0,01%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | B3SA3 | 102.368.300 | 102.384.500 | -16.200 (-0,02%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | AXIA3 | 17.039.000 | 17.048.200 | -9.200 (-0,05%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 27/11/2026 | ABEV3 | 46.597.700 | 46.620.700 | -23.000 (-0,05%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 25/11/2026 | SBSP3 | 33.815.200 | 33.015.200 | +800.000 (+2,42%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | WEGE3 | 10.431.000 | 10.434.400 | -3.400 (-0,03%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | VIVT3 | 5.249.300 | 5.284.500 | -35.200 (-0,67%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | VBBR3 | 10.081.800 | 10.150.900 | -69.100 (-0,68%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | VALE3 | 23.273.000 | 23.314.600 | -41.600 (-0,18%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | SUZB3 | 8.295.800 | 8.297.100 | -1.300 (-0,02%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | SBSP3 | 19.275.800 | 19.498.000 | -222.200 (-1,14%) | 🔴 | diferença sem barra única que a explique |
| 19/11/2026 | RENT3 | 13.796.700 | 13.832.000 | -35.300 (-0,26%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | RDOR3 | 5.762.900 | 5.803.000 | -40.100 (-0,69%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | PRIO3 | 9.752.000 | 9.773.600 | -21.600 (-0,22%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | GGBR4 | 12.820.300 | 12.830.300 | -10.000 (-0,08%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | EMBJ3 | 5.398.900 | 5.513.100 | -114.200 (-2,07%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | CSMG3 | 6.025.700 | 6.163.000 | -137.300 (-2,23%) | 🔴 | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | BPAC11 | 19.796.400 | 19.857.400 | -61.000 (-0,31%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | BBAS3 | 65.957.800 | 66.147.900 | -190.100 (-0,29%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | B3SA3 | 73.038.300 | 73.044.800 | -6.500 (-0,01%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | AXIA3 | 21.025.500 | 21.044.600 | -19.100 (-0,09%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 19/11/2026 | ABEV3 | 32.917.800 | 32.940.200 | -22.400 (-0,07%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 18/11/2026 | AXIA3 | 22.827.800 | 22.839.700 | -11.900 (-0,05%) | ⚪ | arquivo de negócios da B3 incompleto nesse dia: não dá para conferir nem corrigir |
| 13/11/2026 | WEGE3 | 7.740.800 | 7.742.500 | -1.700 (-0,02%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | VIVT3 | 6.291.500 | 6.291.600 | -100 (-0,00%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | VALE3 | 11.191.600 | 11.200.700 | -9.100 (-0,08%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | SUZB3 | 3.840.700 | 3.841.100 | -400 (-0,01%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | SBSP3 | 10.777.600 | 10.785.700 | -8.100 (-0,08%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | RDOR3 | 8.503.700 | 8.503.800 | -100 (-0,00%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | PRIO3 | 10.460.200 | 10.465.600 | -5.400 (-0,05%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | GGBR4 | 5.458.200 | 5.458.300 | -100 (-0,00%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | EMBJ3 | 3.841.200 | 3.842.100 | -900 (-0,02%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | CSMG3 | 2.567.900 | 2.572.800 | -4.900 (-0,19%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | BPAC11 | 10.283.000 | 10.283.100 | -100 (-0,00%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | BBAS3 | 85.573.800 | 85.606.900 | -33.100 (-0,04%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | B3SA3 | 34.809.000 | 34.811.100 | -2.100 (-0,01%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | AXIA3 | 17.950.900 | 17.951.600 | -700 (-0,00%) | ⚪ | não conferido pelo corretor |
| 13/11/2026 | ABEV3 | 13.244.800 | 13.247.400 | -2.600 (-0,02%) | ⚪ | não conferido pelo corretor |
| 10/11/2026 | BBAS3 | 28.192.800 | 27.692.800 | +500.000 (+1,81%) | 🔴 | não conferido pelo corretor |
| 09/11/2026 | WEGE3 | 16.641.500 | 16.070.700 | +570.800 (+3,55%) | 🔴 | não conferido pelo corretor |
| 06/11/2026 | WEGE3 | 13.172.400 | 13.172.700 | -300 (-0,00%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | VIVT3 | 5.001.400 | 5.001.500 | -100 (-0,00%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | VBBR3 | 16.564.400 | 16.564.600 | -200 (-0,00%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | VALE3 | 19.016.100 | 19.025.900 | -9.800 (-0,05%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | SUZB3 | 13.908.000 | 13.908.600 | -600 (-0,00%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | PRIO3 | 12.510.700 | 12.512.200 | -1.500 (-0,01%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | PETR4 | 49.069.700 | 47.084.100 | +1.985.600 (+4,22%) | 🔴 | não conferido pelo corretor |
| 06/11/2026 | EMBJ3 | 4.927.900 | 4.928.000 | -100 (-0,00%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | CSMG3 | 3.379.200 | 3.379.700 | -500 (-0,01%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | BBAS3 | 30.735.100 | 30.754.000 | -18.900 (-0,06%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | B3SA3 | 34.507.000 | 34.507.200 | -200 (-0,00%) | ⚪ | não conferido pelo corretor |
| 06/11/2026 | AXIA3 | 13.419.100 | 13.422.000 | -2.900 (-0,02%) | ⚪ | não conferido pelo corretor |
| 05/11/2026 | VALE3 | 24.039.400 | 23.599.400 | +440.000 (+1,86%) | 🔴 | não conferido pelo corretor |
| 30/10/2026 | WEGE3 | 16.833.400 | 16.840.900 | -7.500 (-0,04%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | VIVT3 | 5.552.900 | 5.554.100 | -1.200 (-0,02%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | VBBR3 | 14.543.200 | 14.549.200 | -6.000 (-0,04%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | VALE3 | 34.838.200 | 34.856.400 | -18.200 (-0,05%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | SUZB3 | 12.388.600 | 12.391.000 | -2.400 (-0,02%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | RENT3 | 18.977.200 | 18.995.900 | -18.700 (-0,10%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | PRIO3 | 8.976.000 | 8.982.400 | -6.400 (-0,07%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | ENEV3 | 16.990.000 | 16.991.500 | -1.500 (-0,01%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | EMBJ3 | 7.014.700 | 7.018.600 | -3.900 (-0,06%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | CSMG3 | 7.130.200 | 7.134.900 | -4.700 (-0,07%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | BPAC11 | 29.959.200 | 29.977.500 | -18.300 (-0,06%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | BBAS3 | 61.272.900 | 61.343.200 | -70.300 (-0,11%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | B3SA3 | 91.190.700 | 91.210.400 | -19.700 (-0,02%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | AXIA3 | 15.261.200 | 15.266.100 | -4.900 (-0,03%) | ⚪ | não conferido pelo corretor |
| 30/10/2026 | ABEV3 | 44.291.400 | 44.294.000 | -2.600 (-0,01%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | WEGE3 | 19.315.900 | 19.328.400 | -12.500 (-0,06%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | VIVT3 | 5.404.500 | 5.405.400 | -900 (-0,02%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | VBBR3 | 14.353.000 | 14.353.800 | -800 (-0,01%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | VALE3 | 23.534.700 | 23.729.500 | -194.800 (-0,82%) | 🔴 | não conferido pelo corretor |
| 29/10/2026 | SUZB3 | 12.702.700 | 12.753.100 | -50.400 (-0,40%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | RENT3 | 24.350.400 | 24.354.200 | -3.800 (-0,02%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | RDOR3 | 12.635.900 | 10.870.200 | +1.765.700 (+16,24%) | 🔴 | não conferido pelo corretor |
| 29/10/2026 | PRIO3 | 10.041.800 | 10.048.100 | -6.300 (-0,06%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | ENEV3 | 13.261.000 | 13.412.100 | -151.100 (-1,13%) | 🔴 | não conferido pelo corretor |
| 29/10/2026 | EMBJ3 | 10.426.300 | 10.433.800 | -7.500 (-0,07%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | CSMG3 | 6.176.400 | 6.178.300 | -1.900 (-0,03%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | BPAC11 | 25.027.800 | 25.045.700 | -17.900 (-0,07%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | BBAS3 | 69.956.900 | 70.352.700 | -395.800 (-0,56%) | 🔴 | não conferido pelo corretor |
| 29/10/2026 | B3SA3 | 83.140.800 | 83.241.000 | -100.200 (-0,12%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | AXIA3 | 15.856.900 | 15.880.900 | -24.000 (-0,15%) | ⚪ | não conferido pelo corretor |
| 29/10/2026 | ABEV3 | 85.652.500 | 85.754.600 | -102.100 (-0,12%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | WEGE3 | 22.119.600 | 22.144.400 | -24.800 (-0,11%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | VIVT3 | 11.466.000 | 11.471.900 | -5.900 (-0,05%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | VBBR3 | 18.544.400 | 18.545.500 | -1.100 (-0,01%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | VALE3 | 38.264.600 | 38.289.400 | -24.800 (-0,06%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | SUZB3 | 24.926.000 | 24.934.800 | -8.800 (-0,04%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | RENT3 | 35.634.100 | 35.638.000 | -3.900 (-0,01%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | RDOR3 | 17.615.400 | 17.618.700 | -3.300 (-0,02%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | PRIO3 | 15.522.000 | 15.531.300 | -9.300 (-0,06%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | ENEV3 | 18.160.400 | 18.183.700 | -23.300 (-0,13%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | EMBJ3 | 7.071.000 | 7.091.800 | -20.800 (-0,29%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | CSMG3 | 10.419.700 | 10.421.700 | -2.000 (-0,02%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | BPAC11 | 38.721.200 | 38.785.600 | -64.400 (-0,17%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | BBAS3 | 87.366.700 | 87.724.800 | -358.100 (-0,41%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | B3SA3 | 113.873.600 | 113.925.800 | -52.200 (-0,05%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | AXIA3 | 28.241.100 | 28.350.400 | -109.300 (-0,39%) | ⚪ | não conferido pelo corretor |
| 28/10/2026 | ABEV3 | 83.445.000 | 83.493.000 | -48.000 (-0,06%) | ⚪ | não conferido pelo corretor |

🔴 acima de 0,5% · ⚪ até 0,5%

A causa vem do que o corretor mediu em cada pregão, de 18/11/2026 em diante (última medição em 16/12/2026 09:38). "Não conferido pelo corretor" e "sem causa conhecida" querem dizer que ninguém mediu: não é causa inventada.

## O deploy precisou de segunda tentativa?

O site publica por um workflow do GitHub que tenta o deploy até três vezes, porque o GitHub Pages devolve erro 500 de vez em quando. Isso conserta o problema e **esconde a frequência dele**: a rodada termina em `success` e o campo que a API mostra não registra que a primeira tentativa falhou. O único rastro fica no resultado de cada PASSO, e é de lá que este número vem.

| Site | Rodadas olhadas | Janela | Precisaram de retry |
|---|---:|---|---:|
| pendulodemercado | — | — | não medido: a API respondeu 404 Not Found |
| safecluster | 10 | 12/12 14:04 a 16/12 18:47 | **0** |

Medido em **16/12/2026 às 18:48**. Cada retry que publicou é um erro 500 que o site tomou sem ninguém ver.

## O que já foi publicado mudou?

A comparação abaixo cobre **94 variantes** de setup — uma por arquivo de operações publicado —, pregão por pregão, contra a ficha da rodada anterior. Medição de 16/12/2026 às 20:30.

Nenhum pregão anterior mudou nesta rodada. Os números publicados ontem continuam sendo os de hoje.

## Conta real × sinal

Pregão de 16/12/2026 · **0** sinal(is) da regra · **0** posição(ões) na conta.

**Tudo que a regra mandou foi feito, e o robô não operou nada além disso.**

## Incidentes registrados

Cada vez que um pregão já publicado mudou, fica registrado aqui — mesmo depois de a causa ter sido corrigida.

| Registrado em | Pregão | O que mudou | Antes | Depois | Diferença |
|---|---|---|---|---|---:|
| 16/12/2026 18:47 | 31/10/2024 | operações rompimento-da-bollinger#3 | 1 op · -146,71 pts líq | 1 op · -146,72 pts líq | -0 pts |
| 16/12/2026 18:47 | 31/10/2022 | operações pullback-na-media#1 | 1 op · -579,23 pts líq | 1 op · -579,22 pts líq | +0 pts |
| 16/12/2026 18:47 | 31/08/2023 | operações rompimento-da-bollinger#3 | 2 op · -265,74 pts líq | 2 op · -265,73 pts líq | +0 pts |
| 16/12/2026 18:47 | 31/08/2023 | operações primeira-vela-80-min#1 | não havia | 1 op · 1.105 pts líq | +1.105 pts |
| 16/12/2026 18:47 | 31/08/2022 | operações rompimento-da-bollinger#3 | 1 op · -126,06 pts líq | 1 op · -126,05 pts líq | +0 pts |
| 16/12/2026 18:47 | 31/07/2025 | operações tendencia-forte-do-dia#1 | 5 op · -1.264,57 pts líq | 5 op · -1.264,58 pts líq | -0 pts |
| 16/12/2026 18:47 | 31/03/2023 | operações macd-na-tendencia#1 | 1 op · -15 pts líq | 1 op · 65 pts líq | +80 pts |
| 16/12/2026 18:47 | 31/01/2024 | operações adx-da-manha#1 | 1 op · 1.650,49 pts líq | 1 op · 1.650,5 pts líq | +0 pts |
| 16/12/2026 18:47 | 31/01/2024 | operações adx-da-manha | 1 op · 1.650,49 pts líq | 1 op · 1.650,5 pts líq | +0 pts |
| 16/12/2026 18:47 | 30/12/2021 | operações primeira-vela-80-min#1 | 1 op · 505 pts líq | deixou de existir | -505 pts |
| 16/12/2026 18:47 | 30/12/2021 | operações adx-da-manha | 1 op · -173,65 pts líq | 1 op · -173,66 pts líq | -0 pts |
| 16/12/2026 18:47 | 30/11/2023 | operações adx-da-manha#1 | 1 op · -206,08 pts líq | 1 op · -206,09 pts líq | -0 pts |
| 16/12/2026 18:47 | 30/11/2023 | operações adx-da-manha | 1 op · -206,08 pts líq | 1 op · -206,09 pts líq | -0 pts |
| 16/12/2026 18:47 | 30/10/2025 | operações tendencia-forte-do-dia#1 | 1 op · -379,72 pts líq | 1 op · -379,73 pts líq | -0 pts |
| 16/12/2026 18:47 | 30/10/2023 | operações tendencia-forte-do-dia#1 | 4 op · 1.123,98 pts líq | 4 op · 1.123,97 pts líq | -0 pts |

Os 15 mais recentes. A lista completa está em [incidentes.csv](auditoria/incidentes.csv).

## Algum aviso deixou de sair?

Nenhum aviso ficou pelo caminho hoje. Todo alerta que o sistema quis mandar foi aceito pelo Telegram.

## Algum reserva segurou a página?

Nenhum fallback acionado hoje nem ontem nos geradores do site: toda leitura das rodadas de produção usou a fonte principal.

## Histórico das medições

| Medido em | Pregão | Problemas | Pregões alterados |
|---|---|---:|---:|
| 16/12/2026 18:47 | 2026.12.16 | 26 | 1282 |
| 15/12/2026 18:47 | 2026.12.15 | 0 | 0 |
| 15/12/2026 09:38 | 2026.12.14 | 0 | 0 |
| 15/12/2026 08:19 | 2026.12.14 | 1 | 0 |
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

As 20 medições mais recentes. O histórico completo está em [historico.csv](auditoria/historico.csv).

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
