---
title: "Auditoria dos dados"
date: 2026-12-02
description: "A série do pregão chegou inteira? O que já foi publicado continua valendo? Medido todo dia, depois do fechamento."
---

# ⚠ 8 ponto(s) de atenção

*Medido em 02/12/2026 às 20:42 · último pregão no acervo: 02/12/2026*

Esta página responde três perguntas sobre os dados que alimentam os setups, todo dia, depois do fechamento. Ela não conserta nada — mede e avisa.

> [!note] Medição datada, em página própria

> [O fechamento do WIN: de 15 pregões errados para 4](/auditoria/fechamento-do-win) — a série histórica truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões, até 165 pontos. Onze foram reparados em 29/11/2026 às 17h11, com fonte medida; quatro ficaram, por falta de fonte, e a decisão está registrada na página. O placar contra a barra diária passou de 79 para 90 pregões certos, de 94.

> [O volume do WIN: o campo que caiu a um terço e ninguém viu](/auditoria/volume-do-win) — medido em 01/12/2026 às 10h08 contra o boletim da B3, em 31 pregões: o volume em CONTRATOS do arquivo de minutos fecha com o oficial em 31 de 31, mas a contagem de NEGÓCIOS fecha em 7 de 31 — de 23/10/2026 em diante ela vale cerca de um terço do dia. O backtest dos setups lê os CONTRATOS, campo oficial; o monitor ao vivo e o resumo da noite leem o campo quebrado, pelo serie_win.py — então os dois lados decidem por grandezas diferentes, e o conserto espera janela sem pregão.

## A série do pregão chegou inteira?

| Ativo | Candles M1 | Mediana | Primeiro | Último | Maior vão | D1 bate com M1 |
|---|---:|---:|---|---|---:|---|
| WINSN | 564 | 564 | 09:02 | 18:31 | 1 min | **não** ⚠ |
| WDOSN | 570 | 570 | 09:00 | 18:29 | 1 min | **não** ⚠ |
| DI1SN | 484 ⚠ | 532 | 09:00 | 17:59 | 4 min ⚠ | **não** ⚠ |
| IBOV | 492 | 494 | 10:01 | 18:17 | 1 min | **não** ⚠ |

> [!info]- O que cada coluna mede
> - **Candles M1**: quantos minutos o pregão trouxe. A **mediana** é a dos 10 pregões anteriores do mesmo ativo — abaixo de 99% dela, o pregão está curto.
> - **Primeiro**: a hora do primeiro candle. Mais tarde que o costume significa que o começo do pregão não chegou.
> - **Maior vão**: o maior intervalo sem candle **dentro** do pregão. O último vão do dia não entra na conta: é o leilão de fechamento, em que não há negócio e por isso não há candle. Medido em 27/11/2026, o WIN tem 7 min entre 18:24 e 18:31, e a barra das 18:31 move 18.822 contratos em 20 negócios — é o fechamento oficial, não uma falha.
> - **D1 bate com M1**: a barra diária tem de ter a abertura do primeiro minuto, os extremos de todos os minutos e o fechamento do último. Quando não bate, um dos dois está errado.

### O que não está certo

- DI1SN: 484 candles em 2026.12.02, mediana dos últimos 10 pregões é 532 — faltam 48
- DI1SN: vão de 4 min dentro do pregão de 2026.12.02 (17:19 -> 17:23)
- BBDC4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.01) — conferir QUAL DOS DOIS lados esta errado antes de mexer

## O feed concorda com a barra diária?

O feed M15 é o que os setups leem **durante o pregão em curso**. A referência contra a qual ele é conferido chega depois: para as 26 ações, do **boletim ConsolidatedTradesEquities da B3** (coluna Referência = B3), e para o IBOV e o WIN, da barra diária do MT5. A diferença importa: referência que vem do próprio MT5 não acusa um feed do MT5 torto, e foi assim que o pico de 26/10/2026 passou cinco semanas invisível.

Quando um papel tem evento societário, o MT5 reajusta a série para trás e a B3 guarda o preço bruto do dia. Esses dias aparecem como **ajustados**, não como divergência: o teste é por dia e invariante de escala — se a máxima e a mínima do feed estão divididas pelo mesmo fator que as oficiais, o dia inteiro está em outra escala e nada está torto.

Esta seção mede **discordância entre duas fontes, não correção de uma delas** — mas, quando há como conferir fora do MT5, esta seção diz de que lado está o erro, porque linha que não diz isso faz consertar o lado errado.

Foi o que quase aconteceu em 30/11/2026 com o pregão de 26/10/2026. O feed e a barra diária discordam naquele dia, e quem está certa é a **barra diária**: o Ibovespa caiu **13,88%** naquele pregão, da máxima de 205.089 à mínima de 169.516, fechando em 176.608 — exatamente o que ela registra, conferido contra a imprensa do dia. Quem destoa é o **feed**, cujas barras de 10:00 e 10:15 já aparecem no nível de depois da queda, antes de ela acontecer. Apagar aquela abertura de 205.070, que parecia lixo, teria apagado o maior evento da série que alimenta o IMA.

| Ativo | Referência | Pregões comparáveis | Divergentes | Ajustados | Último pregão |
|---|---|---:|---:|---:|---|
| ABEV3 | B3 | 31 | 6 | 0 | 2026.12.01: bate |
| AXIA3 | B3 | 32 | 6 | 0 | 2026.12.01: bate |
| B3SA3 | B3 | 31 | 5 | 0 | 2026.12.01: bate |
| BBAS3 | B3 | 31 | 6 | 0 | 2026.12.01: bate |
| BBDC4 | B3 | 31 | 22 | 9 | 2026.12.01: **DIVERGE** — abertura -0.02, maxima -0.02, minima -0.02 |
| BPAC11 | B3 | 31 | 5 | 0 | 2026.12.01: bate |
| CPLE3 | B3 | 31 | 17 | 13 | 2026.12.01: bate |
| EMBJ3 | B3 | 32 | 6 | 0 | 2026.12.01: bate |
| ENEV3 | B3 | 31 | 5 | 0 | 2026.12.01: bate |
| EQTL3 | B3 | 31 | 5 | 0 | 2026.12.01: bate |
| GGBR4 | B3 | 31 | 5 | 12 | 2026.12.01: bate |
| IBOV | MT5 · IBOV | 127 | 3 | 0 | 2026.12.01: bate |
| ITSA4 | B3 | 31 | 30 | 0 | 2026.12.01: bate |
| ITUB4 | B3 | 31 | 30 | 0 | 2026.12.01: bate |
| PETR3 | B3 | 31 | 4 | 0 | 2026.12.01: bate |
| PETR4 | B3 | 31 | 6 | 0 | 2026.12.01: bate |
| PRIO3 | B3 | 31 | 6 | 0 | 2026.12.01: bate |
| RAIL3 | B3 | 31 | 0 | 0 | 2026.12.01: bate |
| RDOR3 | B3 | 32 | 5 | 0 | 2026.12.01: bate |
| RENT3 | B3 | 31 | 6 | 0 | 2026.12.01: bate |
| SBSP3 | B3 | 31 | 11 | 7 | 2026.12.01: bate |
| SUZB3 | B3 | 31 | 5 | 0 | 2026.12.01: bate |
| UGPA3 | B3 | 31 | 15 | 10 | 2026.12.01: bate |
| VALE3 | B3 | 31 | 6 | 0 | 2026.12.01: bate |
| VBBR3 | B3 | 31 | 6 | 0 | 2026.12.01: bate |
| VIVT3 | B3 | 31 | 0 | 1 | 2026.12.01: bate |
| WEGE3 | B3 | 31 | 6 | 0 | 2026.12.01: bate |
| WIN$N | MT5 · WINSN | 96 | 1 | 0 | 2026.12.01: bate |

Tolerância medida, não arbitrada: no índice, 1 ponto em 167 mil é arredondamento — aconteceu em 04, 05 e 06/11/2026 e em mais nenhum dos 125 pregões comparáveis. No WIN, onde o tick vale 5 pontos, qualquer diferença conta.

## O deploy precisou de segunda tentativa?

O site publica por um workflow do GitHub que tenta o deploy até três vezes, porque o GitHub Pages devolve erro 500 de vez em quando. Isso conserta o problema e **esconde a frequência dele**: a rodada termina em `success` e o campo que a API mostra não registra que a primeira tentativa falhou. O único rastro fica no resultado de cada PASSO, e é de lá que este número vem.

| Site | Rodadas olhadas | Janela | Precisaram de retry |
|---|---:|---|---:|
| pendulodemercado | 10 | 02/12 16:45 a 02/12 18:31 | **0** |
| safecluster | 10 | 30/11 10:47 a 02/12 17:22 | **0** |

Medido em **02/12/2026 às 19:00**. Cada retry que publicou é um erro 500 que o site tomou sem ninguém ver.

## O que já foi publicado mudou?

A comparação abaixo cobre **94 variantes** de setup — uma por arquivo de operações publicado —, pregão por pregão, contra a ficha da rodada anterior. Medição de 02/12/2026 às 20:42.

**Mudança em pregão anterior é o alarme desta página:** o site vai publicar hoje um número diferente do que publicou antes, e quem leu antes leu outra coisa.

### Série do DI1SN, pregão de 2026.12.02

- Candles: **260 → 484**
- Abertura do dia: **13,815 → 13,815**
- Máxima: 14 → 14 · Mínima: **13,79 → 13,79** · Fechamento: 13,895 → 13,885

### Série do IBOV, pregão de 2026.12.02

- Candles: **221 → 492**
- Abertura do dia: **174.637 → 174.637**
- Máxima: 174.985 → 174.985 · Mínima: **172.700 → 172.625** · Fechamento: 174.058 → 172.625

### Série do WDOSN, pregão de 2026.12.02

- Candles: **282 → 570**
- Abertura do dia: **5.613 → 5.613**
- Máxima: 5.641,5 → 5.641,5 · Mínima: **5.595 → 5.595** · Fechamento: 5.614,5 → 5.623,5

### Série do WINSN, pregão de 2026.12.02

- Candles: **280 → 564**
- Abertura do dia: **175.760 → 175.760**
- Máxima: 176.170 → 176.170 · Mínima: **173.440 → 173.435** · Fechamento: 174.835 → 173.650

### Operações do pregão de 02/12/2026

| Setup | Antes | Agora | Diferença |
|---|---|---|---:|
| bandas-de-vwap#5 | 2 op · -430 pts líq | 4 op · -860 pts líq | -430 pts |
| gps-de-medias#5 | 2 op · -630 pts líq | 3 op · -355 pts líq | +275 pts |
| por-do-sol | não havia | 1 op · 10 pts líq | +10 pts |
| por-do-sol#1 | não havia | 1 op · 35 pts líq | +35 pts |
| por-do-sol#2 | não havia | 1 op · 10 pts líq | +10 pts |
| por-do-sol#3 | não havia | 1 op · 10 pts líq | +10 pts |
| por-do-sol#4 | não havia | 1 op · 10 pts líq | +10 pts |
| por-do-sol#5 | não havia | 1 op · 35 pts líq | +35 pts |
| primeira-vela-80-min | 1 op · 655 pts líq | 1 op · 1.815 pts líq | +1.160 pts |
| primeira-vela-80-min#2 | 1 op · 655 pts líq | 1 op · 1.815 pts líq | +1.160 pts |
| primeira-vela-80-min#3 | 1 op · 655 pts líq | 1 op · 1.815 pts líq | +1.160 pts |
| primeira-vela-80-min#4 | 1 op · 655 pts líq | 1 op · 1.815 pts líq | +1.160 pts |
| reversao-duas-medias#1 | 1 op · 370 pts líq | 1 op · -415 pts líq | -785 pts |
| reversao-duas-medias#5 | 2 op · 235 pts líq | 2 op · -430 pts líq | -665 pts |
| tendencia-forte-do-dia | 1 op · -609,38 pts líq | 3 op · -703,75 pts líq | -94,38 pts |
| tendencia-forte-do-dia#1 | 1 op · -847,12 pts líq | 2 op · -30 pts líq | +817,12 pts |
| tendencia-forte-do-dia#2 | 3 op · -445 pts líq | 6 op · -90 pts líq | +355 pts |

**Por que uma operação aparece ou some quando a série muda:** as regras de cada setup estão na página dele. As que dependem da **abertura do dia**, dos **extremos do dia**, da **VWAP acumulada** ou da **primeira vela** mudam de resposta quando esses números mudam — e são exatamente os números que a tabela da série acima mostra.

## Conta real × sinal

Pregão de 02/12/2026 · **1** sinal(is) da regra · **0** posição(ões) na conta.

### Sinal sem negócio — a regra mandou e a conta não operou

Perda silenciosa: não aparece em nenhum outro lugar do site.

| Horário | Setup | Lado | Resultado que a regra previa |
|---|---|---|---:|
| 10:45 | Rompimento da Bollinger | venda | -357,28 pts |

## Incidentes registrados

Cada vez que um pregão já publicado mudou, fica registrado aqui — mesmo depois de a causa ter sido corrigida.

| Registrado em | Pregão | O que mudou | Antes | Depois | Diferença |
|---|---|---|---|---|---:|
| 02/12/2026 20:42 | 02/12/2026 | operações tendencia-forte-do-dia#2 | 3 op · -445 pts líq | 6 op · -90 pts líq | +355 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações tendencia-forte-do-dia#1 | 1 op · -847,12 pts líq | 2 op · -30 pts líq | +817,12 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações tendencia-forte-do-dia | 1 op · -609,38 pts líq | 3 op · -703,75 pts líq | -94,38 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações reversao-duas-medias#5 | 2 op · 235 pts líq | 2 op · -430 pts líq | -665 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações reversao-duas-medias#1 | 1 op · 370 pts líq | 1 op · -415 pts líq | -785 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações primeira-vela-80-min#4 | 1 op · 655 pts líq | 1 op · 1.815 pts líq | +1.160 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações primeira-vela-80-min#3 | 1 op · 655 pts líq | 1 op · 1.815 pts líq | +1.160 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações primeira-vela-80-min#2 | 1 op · 655 pts líq | 1 op · 1.815 pts líq | +1.160 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações primeira-vela-80-min | 1 op · 655 pts líq | 1 op · 1.815 pts líq | +1.160 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações por-do-sol#5 | não havia | 1 op · 35 pts líq | +35 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações por-do-sol#4 | não havia | 1 op · 10 pts líq | +10 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações por-do-sol#3 | não havia | 1 op · 10 pts líq | +10 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações por-do-sol#2 | não havia | 1 op · 10 pts líq | +10 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações por-do-sol#1 | não havia | 1 op · 35 pts líq | +35 pts |
| 02/12/2026 20:42 | 02/12/2026 | operações por-do-sol | não havia | 1 op · 10 pts líq | +10 pts |

Os 15 mais recentes. A lista completa está em [incidentes.csv](auditoria/incidentes.csv).

## Algum aviso deixou de sair?

Nenhum aviso ficou pelo caminho hoje. Todo alerta que o sistema quis mandar foi aceito pelo Telegram.

## Histórico das medições

| Medido em | Pregão | Problemas | Pregões alterados |
|---|---|---:|---:|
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
| 29/11/2026 16:25 | 2026.11.27 | 0 | 0 |
| 29/11/2026 16:19 | 2026.11.27 | 2 | 0 |
| 28/11/2026 08:21 | 2026.11.27 | 2 | 0 |
| 27/11/2026 20:25 | 2026.11.27 | 2 | 5 |
| 27/11/2026 13:32 | 2026.11.26 | 1 | 0 |
| 27/11/2026 13:09 | 2026.11.26 | 1 | 0 |
| 27/11/2026 12:24 | 2026.11.26 | 1 | 5 |

As 20 medições mais recentes. O histórico completo está em [historico.csv](auditoria/historico.csv).

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
