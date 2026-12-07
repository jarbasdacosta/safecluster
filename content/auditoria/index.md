---
title: "Auditoria dos dados"
date: 2026-12-07
description: "A série do pregão chegou inteira? O que já foi publicado continua valendo? Medido todo dia, depois do fechamento."
---

# ⚠ 18 ponto(s) de atenção

*Medido em 07/12/2026 às 18:47 · último pregão no acervo: 07/12/2026*

Esta página responde três perguntas sobre os dados que alimentam os setups, todo dia, depois do fechamento. Ela não conserta nada — mede e avisa.

> [!note] Medição datada, em página própria

> [O fechamento do WIN: de 15 pregões errados para 4](/auditoria/fechamento-do-win) — a série histórica truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões, até 165 pontos. Onze foram reparados em 29/11/2026 às 17h11, com fonte medida; quatro ficaram, por falta de fonte, e a decisão está registrada na página. O placar contra a barra diária passou de 79 para 90 pregões certos, de 94.

> [O volume do WIN: o campo que caiu a um terço e ninguém viu](/auditoria/volume-do-win) — medido em 01/12/2026 às 10h08 contra o boletim da B3, em 31 pregões: o volume em CONTRATOS do arquivo de minutos fecha com o oficial em 31 de 31, mas a contagem de NEGÓCIOS fecha em 7 de 31 — de 23/10/2026 em diante ela vale cerca de um terço do dia. O backtest dos setups lê os CONTRATOS, campo oficial; o monitor ao vivo e o resumo da noite leem o campo quebrado, pelo serie_win.py — então os dois lados decidem por grandezas diferentes, e o conserto espera janela sem pregão.

## A série do pregão chegou inteira?

| Ativo | Candles M1 | Mediana | Primeiro | Último | Maior vão | D1 bate com M1 |
|---|---:|---:|---|---|---:|---|
| WINSN | 563 | 563 | 09:03 | 18:31 | 1 min | **não** ⚠ |
| WDOSN | 570 | 570 | 09:00 | 18:29 | 1 min | **não** ⚠ |
| DI1SN | 514 ⚠ | 532 | 09:01 ⚠ | 17:59 | 4 min ⚠ | **não** ⚠ |
| IBOV | 493 | 493 | 10:01 | 18:18 | 1 min | **não** ⚠ |

> [!info]- O que cada coluna mede
> - **Candles M1**: quantos minutos o pregão trouxe. A **mediana** é a dos 10 pregões anteriores do mesmo ativo — abaixo de 99% dela, o pregão está curto.
> - **Primeiro**: a hora do primeiro candle. Mais tarde que o costume significa que o começo do pregão não chegou.
> - **Maior vão**: o maior intervalo sem candle **dentro** do pregão. O último vão do dia não entra na conta: é o leilão de fechamento, em que não há negócio e por isso não há candle. Medido em 27/11/2026, o WIN tem 7 min entre 18:24 e 18:31, e a barra das 18:31 move 18.822 contratos em 20 negócios — é o fechamento oficial, não uma falha.
> - **D1 bate com M1**: a barra diária tem de ter a abertura do primeiro minuto, os extremos de todos os minutos e o fechamento do último. Quando não bate, um dos dois está errado.

### O que não está certo

- DI1SN: 514 candles em 2026.12.07, mediana dos últimos 10 pregões é 532 — faltam 18
- DI1SN: vão de 4 min dentro do pregão de 2026.12.07 (14:20 -> 14:24)
- B3SA3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- BBAS3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- BBDC4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- BPAC11: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- EMBJ3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- ENEV3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- EQTL3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- GGBR4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- ITSA4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- ITUB4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- PETR3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- PETR4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- PRIO3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- SBSP3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- VBBR3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- WEGE3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.04) — conferir QUAL DOS DOIS lados esta errado antes de mexer

## O feed concorda com a barra diária?

O feed M15 é o que os setups leem **durante o pregão em curso**. A referência contra a qual ele é conferido chega depois: para as 26 ações, do **boletim ConsolidatedTradesEquities da B3** (coluna Referência = B3), e para o IBOV e o WIN, da barra diária do MT5. A diferença importa: referência que vem do próprio MT5 não acusa um feed do MT5 torto, e foi assim que o pico de 26/10/2026 passou cinco semanas invisível.

Quando um papel tem evento societário, o MT5 reajusta a série para trás e a B3 guarda o preço bruto do dia. Esses dias aparecem como **ajustados**, não como divergência: o teste é por dia e invariante de escala — se a máxima e a mínima do feed estão divididas pelo mesmo fator que as oficiais, o dia inteiro está em outra escala e nada está torto.

Esta seção mede **discordância entre duas fontes, não correção de uma delas** — mas, quando há como conferir fora do MT5, esta seção diz de que lado está o erro, porque linha que não diz isso faz consertar o lado errado.

Foi o que quase aconteceu em 30/11/2026 com o pregão de 26/10/2026. O feed e a barra diária discordam naquele dia, e quem está certa é a **barra diária**: o Ibovespa caiu **13,88%** naquele pregão, da máxima de 205.089 à mínima de 169.516, fechando em 176.608 — exatamente o que ela registra, conferido contra a imprensa do dia. Quem destoa é o **feed**, cujas barras de 10:00 e 10:15 já aparecem no nível de depois da queda, antes de ela acontecer. Apagar aquela abertura de 205.070, que parecia lixo, teria apagado o maior evento da série que alimenta o IMA.

| Ativo | Referência | Pregões comparáveis | Divergentes | Ajustados | Último pregão |
|---|---|---:|---:|---:|---|
| ABEV3 | B3 | 34 | 6 | 0 | 2026.12.04: bate |
| AXIA3 | B3 | 35 | 6 | 0 | 2026.12.04: bate |
| B3SA3 | B3 | 34 | 6 | 0 | 2026.12.04: **DIVERGE** — fechamento +0.09 |
| BBAS3 | B3 | 34 | 7 | 0 | 2026.12.04: **DIVERGE** — fechamento +0.03 |
| BBDC4 | B3 | 34 | 6 | 26 | 2026.12.04: **DIVERGE** — fechamento +0.01 |
| BPAC11 | B3 | 34 | 6 | 0 | 2026.12.04: **DIVERGE** — fechamento -0.01 |
| CPLE3 | B3 | 34 | 17 | 13 | 2026.12.04: bate |
| CSMG3 | B3 | 34 | 0 | 0 | 2026.12.04: bate |
| EMBJ3 | B3 | 35 | 7 | 0 | 2026.12.04: **DIVERGE** — fechamento +0.05 |
| ENEV3 | B3 | 34 | 6 | 0 | 2026.12.04: **DIVERGE** — fechamento -0.04 |
| EQTL3 | B3 | 34 | 4 | 30 | 2026.12.04: **DIVERGE** — fechamento -0.03 |
| GGBR4 | B3 | 34 | 6 | 12 | 2026.12.04: **DIVERGE** — fechamento -0.01 |
| IBOV | MT5 · IBOV | 130 | 2 | 0 | 2026.12.04: bate |
| ITSA4 | B3 | 34 | 7 | 24 | 2026.12.04: **DIVERGE** — fechamento +0.03 |
| ITUB4 | B3 | 34 | 3 | 28 | 2026.12.04: **DIVERGE** — fechamento +0.04 |
| PETR3 | B3 | 34 | 5 | 0 | 2026.12.04: **DIVERGE** — fechamento -0.09 |
| PETR4 | B3 | 34 | 7 | 0 | 2026.12.04: **DIVERGE** — fechamento +0.03 |
| PRIO3 | B3 | 34 | 7 | 0 | 2026.12.04: **DIVERGE** — fechamento -0.03 |
| RDOR3 | B3 | 35 | 5 | 0 | 2026.12.04: bate |
| RENT3 | B3 | 34 | 6 | 0 | 2026.12.04: bate |
| SBSP3 | B3 | 34 | 12 | 7 | 2026.12.04: **DIVERGE** — fechamento -0.05 |
| SUZB3 | B3 | 34 | 5 | 0 | 2026.12.04: bate |
| UGPA3 | B3 | 34 | 15 | 10 | 2026.12.04: bate |
| VALE3 | B3 | 34 | 6 | 0 | 2026.12.04: bate |
| VBBR3 | B3 | 34 | 7 | 0 | 2026.12.04: **DIVERGE** — fechamento -0.05 |
| VIVT3 | B3 | 34 | 0 | 1 | 2026.12.04: bate |
| WEGE3 | B3 | 34 | 7 | 0 | 2026.12.04: **DIVERGE** — fechamento +0.07 |
| WIN$N | MT5 · WINSN | 99 | 1 | 0 | 2026.12.04: bate |

**Divergências recentes com causa nomeada.** O dia continua contado como divergente, porque um trecho dele está em outra escala: o MT5 aplicou o ajuste do evento societário só a parte das barras.

- **CPLE3** · 2026.11.13: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9857
- **CPLE3** · 2026.11.17: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9857
- **CPLE3** · 2026.11.18: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9856
- **CPLE3** · 2026.11.19: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9855
- **CPLE3** · 2026.11.23: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9854
- **CPLE3** · 2026.11.26: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9857
- **CPLE3** · 2026.11.30: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9855
- **UGPA3** · 2026.11.13: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9683
- **UGPA3** · 2026.11.16: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9684
- **UGPA3** · 2026.11.17: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9682
- **UGPA3** · 2026.11.18: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9684
- **UGPA3** · 2026.11.19: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9684
- **UGPA3** · 2026.11.23: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9683

Tolerância medida, não arbitrada: no índice, 1 ponto em 167 mil é arredondamento — aconteceu em 04, 05 e 06/11/2026 e em mais nenhum dos 125 pregões comparáveis. No WIN, onde o tick vale 5 pontos, qualquer diferença conta.

## O deploy precisou de segunda tentativa?

O site publica por um workflow do GitHub que tenta o deploy até três vezes, porque o GitHub Pages devolve erro 500 de vez em quando. Isso conserta o problema e **esconde a frequência dele**: a rodada termina em `success` e o campo que a API mostra não registra que a primeira tentativa falhou. O único rastro fica no resultado de cada PASSO, e é de lá que este número vem.

| Site | Rodadas olhadas | Janela | Precisaram de retry |
|---|---:|---|---:|
| pendulodemercado | 10 | 04/12 16:45 a 04/12 18:48 | **0** |
| safecluster | 10 | 03/12 10:23 a 04/12 18:48 | **0** |

Medido em **04/12/2026 às 19:00**. Cada retry que publicou é um erro 500 que o site tomou sem ninguém ver.

## O que já foi publicado mudou?

A comparação abaixo cobre **94 variantes** de setup — uma por arquivo de operações publicado —, pregão por pregão, contra a ficha da rodada anterior. Medição de 07/12/2026 às 18:47.

Nenhum pregão anterior mudou nesta rodada. Os números publicados ontem continuam sendo os de hoje.

## Conta real × sinal

Pregão de 07/12/2026 · **0** sinal(is) da regra · **0** posição(ões) na conta.

**Tudo que a regra mandou foi feito, e o robô não operou nada além disso.**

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

## Histórico das medições

| Medido em | Pregão | Problemas | Pregões alterados |
|---|---|---:|---:|
| 05/12/2026 18:14 | 2026.12.04 | 16 | 0 |
| 05/12/2026 09:51 | 2026.12.04 | 0 | 230 |
| 04/12/2026 18:48 | 2026.12.04 | 0 | 0 |
| 03/12/2026 20:20 | 2026.12.03 | 0 | 0 |
| 02/12/2026 22:12 | 2026.12.02 | 3 | 0 |
| 02/12/2026 21:22 | 2026.12.02 | 3 | 0 |
| 02/12/2026 20:42 | 2026.12.02 | 3 | 5 |
| 02/12/2026 17:22 | 2026.12.01 | 4 | 0 |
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

As 20 medições mais recentes. O histórico completo está em [historico.csv](auditoria/historico.csv).

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
