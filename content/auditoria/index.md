---
title: "Auditoria dos dados"
date: 2026-12-14
description: "A série do pregão chegou inteira? O que já foi publicado continua valendo? Medido todo dia, depois do fechamento."
---

# ⚠ 18 ponto(s) de atenção

*Medido em 14/12/2026 às 18:47 · último pregão no acervo: 14/12/2026*

Esta página responde três perguntas sobre os dados que alimentam os setups, todo dia, depois do fechamento. Ela não conserta nada — mede e avisa.

> [!note] Medição datada, em página própria

> [O fechamento do WIN: de 15 pregões errados para 4](/auditoria/fechamento-do-win) — a série histórica truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões, até 165 pontos. Onze foram reparados em 29/11/2026 às 17h11, com fonte medida; quatro ficaram, por falta de fonte, e a decisão está registrada na página. O placar contra a barra diária passou de 79 para 90 pregões certos, de 94.

> [O volume do WIN: o campo que caiu a um terço e ninguém viu](/auditoria/volume-do-win) — medido em 01/12/2026 às 10h08 contra o boletim da B3, em 31 pregões: o volume em CONTRATOS do arquivo de minutos fecha com o oficial em 31 de 31, mas a contagem de NEGÓCIOS fecha em 7 de 31 — de 23/10/2026 em diante ela vale cerca de um terço do dia. O backtest dos setups lê os CONTRATOS, campo oficial; o monitor ao vivo e o resumo da noite leem o campo quebrado, pelo serie_win.py — então os dois lados decidem por grandezas diferentes, e o conserto espera janela sem pregão.

## A série do pregão chegou inteira?

| Ativo | Candles M1 | Mediana | Primeiro | Último | Maior vão | D1 bate com M1 |
|---|---:|---:|---|---|---:|---|
| WINSN | 563 | 564 | 09:03 ⚠ | 18:31 | 1 min | **não** ⚠ |
| WDOSN | 570 | 570 | 09:00 | 18:29 | 1 min | **não** ⚠ |
| DI1SN | 458 ℹ | 522 | 09:00 | 17:59 | 7 min ℹ | **não** ⚠ |
| IBOV | 493 | 494 | 10:01 | 18:18 | 1 min | **não** ⚠ |

> [!info]- O que cada coluna mede
> - **Candles M1**: quantos minutos o pregão trouxe. A **mediana** é a dos 10 pregões anteriores do mesmo ativo — abaixo de 99% dela, o pregão está curto.
> - **Primeiro**: a hora do primeiro candle. Mais tarde que o costume significa que o começo do pregão não chegou.
> - **Maior vão**: o maior intervalo sem candle **dentro** do pregão. O último vão do dia não entra na conta: é o leilão de fechamento, em que não há negócio e por isso não há candle. Medido em 27/11/2026, o WIN tem 7 min entre 18:24 e 18:31, e a barra das 18:31 move 18.822 contratos em 20 negócios — é o fechamento oficial, não uma falha.
> - **D1 bate com M1**: a barra diária tem de ter a abertura do primeiro minuto, os extremos de todos os minutos e o fechamento do último. Quando não bate, um dos dois está errado.

### O que não está certo

- ABEV3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- AXIA3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- B3SA3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- BBAS3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- BBDC4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- BPAC11: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- GGBR4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- ITUB4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- PETR4: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- RDOR3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- SBSP3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- SUZB3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- VALE3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- VBBR3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- VIVT3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer
- WEGE3: o feed discorda da barra diaria no ultimo pregao comparavel (2026.12.11) — conferir QUAL DOS DOIS lados esta errado antes de mexer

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
| ABEV3 | B3 | 39 | 2 | 0 | 2026.12.11: **DIVERGE** — fechamento +0.02 |
| AXIA3 | B3 | 40 | 2 | 0 | 2026.12.11: **DIVERGE** — fechamento -0.01 |
| B3SA3 | B3 | 39 | 2 | 0 | 2026.12.11: **DIVERGE** — fechamento -0.06 |
| BBAS3 | B3 | 39 | 2 | 0 | 2026.12.11: **DIVERGE** — fechamento -0.01 |
| BBDC4 | B3 | 39 | 4 | 28 | 2026.12.11: **DIVERGE** — fechamento +0.01 |
| BPAC11 | B3 | 39 | 2 | 0 | 2026.12.11: **DIVERGE** — fechamento +0.17 |
| CPLE3 | B3 | 39 | 0 | 30 | 2026.12.11: bate |
| CSMG3 | B3 | 39 | 0 | 0 | 2026.12.11: bate |
| EMBJ3 | B3 | 40 | 1 | 0 | 2026.12.11: bate |
| ENEV3 | B3 | 39 | 1 | 0 | 2026.12.11: bate |
| EQTL3 | B3 | 39 | 0 | 33 | 2026.12.11: bate |
| GGBR4 | B3 | 39 | 1 | 17 | 2026.12.11: **DIVERGE** — fechamento -0.05 |
| IBOV | MT5 · IBOV | 135 | 7 | 0 | 2026.12.11: bate |
| ITSA4 | B3 | 39 | 6 | 24 | 2026.12.11: bate |
| ITUB4 | B3 | 39 | 3 | 28 | 2026.12.11: **DIVERGE** — fechamento +0.13 |
| PETR3 | B3 | 39 | 0 | 35 | 2026.12.11: bate |
| PETR4 | B3 | 39 | 1 | 35 | 2026.12.11: **DIVERGE** — fechamento +0.05 |
| PRIO3 | B3 | 39 | 1 | 0 | 2026.12.11: bate |
| RDOR3 | B3 | 40 | 2 | 0 | 2026.12.11: **DIVERGE** — fechamento -0.09 |
| RENT3 | B3 | 39 | 1 | 0 | 2026.12.11: bate |
| SBSP3 | B3 | 39 | 3 | 16 | 2026.12.11: **DIVERGE** — fechamento +0.05 |
| SUZB3 | B3 | 39 | 2 | 0 | 2026.12.11: **DIVERGE** — minima -0.73, fechamento -0.04 |
| UGPA3 | B3 | 39 | 0 | 25 | 2026.12.11: bate |
| VALE3 | B3 | 39 | 2 | 0 | 2026.12.11: **DIVERGE** — fechamento +0.05 |
| VBBR3 | B3 | 39 | 2 | 0 | 2026.12.11: **DIVERGE** — fechamento +0.09 |
| VIVT3 | B3 | 39 | 1 | 1 | 2026.12.11: **DIVERGE** — fechamento -0.01 |
| WEGE3 | B3 | 39 | 2 | 0 | 2026.12.11: **DIVERGE** — fechamento +0.22 |
| WIN$N | MT5 · WINSN | 104 | 1 | 0 | 2026.12.11: bate |

Tolerância medida, não arbitrada: no índice, 1 ponto em 167 mil é arredondamento — aconteceu em 04, 05 e 06/11/2026 e em mais nenhum dos 125 pregões comparáveis. No WIN, onde o tick vale 5 pontos, qualquer diferença conta.

## O deploy precisou de segunda tentativa?

O site publica por um workflow do GitHub que tenta o deploy até três vezes, porque o GitHub Pages devolve erro 500 de vez em quando. Isso conserta o problema e **esconde a frequência dele**: a rodada termina em `success` e o campo que a API mostra não registra que a primeira tentativa falhou. O único rastro fica no resultado de cada PASSO, e é de lá que este número vem.

| Site | Rodadas olhadas | Janela | Precisaram de retry |
|---|---:|---|---:|
| pendulodemercado | 10 | 11/12 17:00 a 11/12 18:47 | **0** |
| safecluster | 10 | 04/12 18:48 a 11/12 18:47 | **0** |

Medido em **11/12/2026 às 19:00**. Cada retry que publicou é um erro 500 que o site tomou sem ninguém ver.

## O que já foi publicado mudou?

A comparação abaixo cobre **94 variantes** de setup — uma por arquivo de operações publicado —, pregão por pregão, contra a ficha da rodada anterior. Medição de 14/12/2026 às 18:47.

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

**2 aviso(s) não saíram hoje.** O Telegram é o caminho pelo qual o sistema conta que algo quebrou: quando ele falha, a falha e o aviso da falha caem juntos. Por isso ficam registrados aqui, onde não dependem do canal que caiu.

| Hora | Destino | Começo da mensagem |
|---|---|---|
| 11:00 | privado | 🌊 *PÊNDULO DE MERCADO · 14/12 10:45* _\(15 min\)_ |
| 11:00 | privado | 🔔 *NOVO NÍVEL ALTO NO INTRADAY* |

> [!info]- O que foi guardado, e o que não foi
> Só a hora, o destino e o começo da mensagem. O conteúdo original não é reenviado nem guardado inteiro, e qualquer coisa com cara de token é trocada por `<token>` antes de ir para o disco.

## Algum reserva segurou a página?

Nenhum fallback acionado hoje nem ontem nos geradores do site: toda leitura das rodadas de produção usou a fonte principal.

## Histórico das medições

| Medido em | Pregão | Problemas | Pregões alterados |
|---|---|---:|---:|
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
| 01/12/2026 20:25 | 2026.12.01 | 6 | 1 |
| 30/11/2026 20:25 | 2026.11.30 | 2 | 3 |

As 20 medições mais recentes. O histórico completo está em [historico.csv](auditoria/historico.csv).

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
