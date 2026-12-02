---
title: "Auditoria dos dados"
date: 2026-12-02
description: "A série do pregão chegou inteira? O que já foi publicado continua valendo? Medido todo dia, depois do fechamento."
---

# ⚠ 4 ponto(s) de atenção

*Medido em 02/12/2026 às 17:22 · último pregão no acervo: 01/12/2026*

Esta página responde três perguntas sobre os dados que alimentam os setups, todo dia, depois do fechamento. Ela não conserta nada — mede e avisa.

> [!note] Medição datada, em página própria

> [O fechamento do WIN: de 15 pregões errados para 4](/auditoria/fechamento-do-win) — a série histórica truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões, até 165 pontos. Onze foram reparados em 29/11/2026 às 17h11, com fonte medida; quatro ficaram, por falta de fonte, e a decisão está registrada na página. O placar contra a barra diária passou de 79 para 90 pregões certos, de 94.

> [O volume do WIN: o campo que caiu a um terço e ninguém viu](/auditoria/volume-do-win) — medido em 01/12/2026 às 10h08 contra o boletim da B3, em 31 pregões: o volume em CONTRATOS do arquivo de minutos fecha com o oficial em 31 de 31, mas a contagem de NEGÓCIOS fecha em 7 de 31 — de 23/10/2026 em diante ela vale cerca de um terço do dia. O backtest dos setups lê os CONTRATOS, campo oficial; o monitor ao vivo e o resumo da noite leem o campo quebrado, pelo serie_win.py — então os dois lados decidem por grandezas diferentes, e o conserto espera janela sem pregão.

## A série do pregão chegou inteira?

| Ativo | Candles M1 | Mediana | Primeiro | Último | Maior vão | D1 bate com M1 |
|---|---:|---:|---|---|---:|---|
| WINSN | 563 | 565 | 09:03 ⚠ | 18:31 | 1 min | sim |
| WDOSN | 570 | 570 | 09:00 | 18:29 | 1 min | sim |
| DI1SN | 533 | 532 | 09:00 | 17:59 | 3 min | sim |
| IBOV | 494 | 492 | 10:01 | 18:19 | 1 min | sim |

> [!info]- O que cada coluna mede
> - **Candles M1**: quantos minutos o pregão trouxe. A **mediana** é a dos 10 pregões anteriores do mesmo ativo — abaixo de 99% dela, o pregão está curto.
> - **Primeiro**: a hora do primeiro candle. Mais tarde que o costume significa que o começo do pregão não chegou.
> - **Maior vão**: o maior intervalo sem candle **dentro** do pregão. O último vão do dia não entra na conta: é o leilão de fechamento, em que não há negócio e por isso não há candle. Medido em 27/11/2026, o WIN tem 7 min entre 18:24 e 18:31, e a barra das 18:31 move 18.822 contratos em 20 negócios — é o fechamento oficial, não uma falha.
> - **D1 bate com M1**: a barra diária tem de ter a abertura do primeiro minuto, os extremos de todos os minutos e o fechamento do último. Quando não bate, um dos dois está errado.

### O que não está certo

- BBDC4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.11.30) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- CPLE3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.11.30) — CAUSA: ajuste PARCIAL, o trecho ANTES das 18:00 esta multiplicado por 0.9855 e o resto do dia nao
- ITSA4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.11.30) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- ITUB4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.11.30) — conferir QUAL DOS DOIS lados esta errado antes de mexer

## O feed concorda com a barra diária?

O feed M15 é o que os setups leem **durante o pregão em curso**. A referência contra a qual ele é conferido chega depois: para as 26 ações, do **boletim ConsolidatedTradesEquities da B3** (coluna Referência = B3), e para o IBOV e o WIN, da barra diária do MT5. A diferença importa: referência que vem do próprio MT5 não acusa um feed do MT5 torto, e foi assim que o pico de 26/10/2026 passou cinco semanas invisível.

Quando um papel tem evento societário, o MT5 reajusta a série para trás e a B3 guarda o preço bruto do dia. Esses dias aparecem como **ajustados**, não como divergência: o teste é por dia e invariante de escala — se a máxima e a mínima do feed estão divididas pelo mesmo fator que as oficiais, o dia inteiro está em outra escala e nada está torto.

Esta seção mede **discordância entre duas fontes, não correção de uma delas** — mas, quando há como conferir fora do MT5, esta seção diz de que lado está o erro, porque linha que não diz isso faz consertar o lado errado.

Foi o que quase aconteceu em 30/11/2026 com o pregão de 26/10/2026. O feed e a barra diária discordam naquele dia, e quem está certa é a **barra diária**: o Ibovespa caiu **13,88%** naquele pregão, da máxima de 205.089 à mínima de 169.516, fechando em 176.608 — exatamente o que ela registra, conferido contra a imprensa do dia. Quem destoa é o **feed**, cujas barras de 10:00 e 10:15 já aparecem no nível de depois da queda, antes de ela acontecer. Apagar aquela abertura de 205.070, que parecia lixo, teria apagado o maior evento da série que alimenta o IMA.

| Ativo | Referência | Pregões comparáveis | Divergentes | Ajustados | Último pregão |
|---|---|---:|---:|---:|---|
| ABEV3 | B3 | 30 | 6 | 0 | 2026.11.30: bate |
| AXIA3 | B3 | 31 | 6 | 0 | 2026.11.30: bate |
| B3SA3 | B3 | 30 | 5 | 0 | 2026.11.30: bate |
| BBAS3 | B3 | 30 | 6 | 0 | 2026.11.30: bate |
| BBDC4 | B3 | 30 | 21 | 9 | 2026.11.30: **DIVERGE** — abertura -0.02, maxima -0.02, minima -0.02 |
| BPAC11 | B3 | 30 | 5 | 0 | 2026.11.30: bate |
| CPLE3 | B3 | 30 | 17 | 13 | 2026.11.30: **DIVERGE** — abertura -0.24, maxima -0.02, minima -0.24 |
| EMBJ3 | B3 | 31 | 6 | 0 | 2026.11.30: bate |
| ENEV3 | B3 | 30 | 5 | 0 | 2026.11.30: bate |
| EQTL3 | B3 | 30 | 5 | 0 | 2026.11.30: bate |
| GGBR4 | B3 | 30 | 5 | 12 | 2026.11.30: bate |
| IBOV | MT5 · IBOV | 127 | 3 | 0 | 2026.12.01: bate |
| ITSA4 | B3 | 30 | 30 | 0 | 2026.11.30: **DIVERGE** — abertura -0.02, minima -0.02 |
| ITUB4 | B3 | 30 | 30 | 0 | 2026.11.30: **DIVERGE** — abertura -0.01, minima -0.01 |
| PETR3 | B3 | 30 | 4 | 0 | 2026.11.30: bate |
| PETR4 | B3 | 30 | 6 | 0 | 2026.11.30: bate |
| PRIO3 | B3 | 30 | 6 | 0 | 2026.11.30: bate |
| RAIL3 | B3 | 30 | 0 | 0 | 2026.11.30: bate |
| RDOR3 | B3 | 31 | 5 | 0 | 2026.11.30: bate |
| RENT3 | B3 | 30 | 6 | 0 | 2026.11.30: bate |
| SBSP3 | B3 | 30 | 11 | 7 | 2026.11.30: bate |
| SUZB3 | B3 | 30 | 5 | 0 | 2026.11.30: bate |
| UGPA3 | B3 | 30 | 15 | 10 | 2026.11.30: bate |
| VALE3 | B3 | 30 | 6 | 0 | 2026.11.30: bate |
| VBBR3 | B3 | 30 | 6 | 0 | 2026.11.30: bate |
| VIVT3 | B3 | 30 | 0 | 1 | 2026.11.30: bate |
| WEGE3 | B3 | 30 | 6 | 0 | 2026.11.30: bate |
| WIN$N | MT5 · WINSN | 96 | 1 | 0 | 2026.12.01: bate |

Tolerância medida, não arbitrada: no índice, 1 ponto em 167 mil é arredondamento — aconteceu em 04, 05 e 06/11/2026 e em mais nenhum dos 125 pregões comparáveis. No WIN, onde o tick vale 5 pontos, qualquer diferença conta.

## O deploy precisou de segunda tentativa?

O site publica por um workflow do GitHub que tenta o deploy até três vezes, porque o GitHub Pages devolve erro 500 de vez em quando. Isso conserta o problema e **esconde a frequência dele**: a rodada termina em `success` e o campo que a API mostra não registra que a primeira tentativa falhou. O único rastro fica no resultado de cada PASSO, e é de lá que este número vem.

| Site | Rodadas olhadas | Janela | Precisaram de retry |
|---|---:|---|---:|
| pendulodemercado | 10 | 01/12 16:30 a 01/12 18:30 | **0** |
| safecluster | 10 | 29/11 19:49 a 01/12 13:29 | **0** |

Medido em **01/12/2026 às 19:00**. Cada retry que publicou é um erro 500 que o site tomou sem ninguém ver.

## O que já foi publicado mudou?

A comparação abaixo cobre **94 variantes** de setup — uma por arquivo de operações publicado —, pregão por pregão, contra a ficha da rodada anterior. Medição de 02/12/2026 às 17:22.

### 7 variantes entraram na conferência nesta rodada

Elas **não** são número publicado que mudou: já estavam no site e só não eram conferidas, porque a varredura olhava apenas a variante principal de cada setup. A partir desta rodada, alteração em qualquer uma delas aparece nesta página.

| Setup | Variantes que entraram | Operações no histórico |
|---|---|---|
| reversao-duas-medias | principal, #1, #2, #3, #4, #5, #6 | 1.908 |

Nenhum pregão anterior mudou nesta rodada. Os números publicados ontem continuam sendo os de hoje.

## Conta real × sinal

Pregão de 01/12/2026 · **2** sinal(is) da regra · **2** posição(ões) na conta.

### Operações que bateram

| Horário | Setup | Sinal (pts líq) | Conta (pts) | Contratos | Saída | Resultado |
|---|---|---:|---:|---:|---|---:|
| 14:30 | IFR de Tendência | -367,55 | -355 | 2 | stop | R$ -142,00 |
| 15:30 | IFR de Tendência | -366,81 | -350 | 2 | stop | R$ -140,00 |

A coluna do sinal é a simulação do site, com 2.000 contratos e preenchimento ideal; a da conta é o que aconteceu. Comparar reais seria comparar coisas diferentes — o que vale conferir é existência, horário e pontos por contrato.

**Tudo que a regra mandou foi feito, e o robô não operou nada além disso.**

## Incidentes registrados

Cada vez que um pregão já publicado mudou, fica registrado aqui — mesmo depois de a causa ter sido corrigida.

| Registrado em | Pregão | O que mudou | Antes | Depois | Diferença |
|---|---|---|---|---|---:|
| 01/12/2026 20:25 | 2026.11.30 | serie WDOSN | 533 candles · máxima 5.570 · fechamento 5.550,5 | 534 candles · máxima 5.609 · fechamento 5.607,5 | +1 candles |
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

Os 15 mais recentes. A lista completa está em [incidentes.csv](auditoria/incidentes.csv).

## Algum aviso deixou de sair?

Nenhum aviso ficou pelo caminho hoje. Todo alerta que o sistema quis mandar foi aceito pelo Telegram.

## Histórico das medições

| Medido em | Pregão | Problemas | Pregões alterados |
|---|---|---:|---:|
| 01/12/2026 20:25 | 2026.12.01 | 6 | 1 |
| 30/11/2026 20:25 | 2026.11.30 | 2 | 3 |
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

As 20 medições mais recentes. O histórico completo está em [historico.csv](auditoria/historico.csv).

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
