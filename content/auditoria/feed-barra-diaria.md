---
title: "Feed × barra diária · 18/12/2026 21:51"
date: 2026-12-18
description: "Auditoria dos dados: Feed × barra diária. Medido em 18/12/2026 às 21:51."
---

*Medido em 18/12/2026 às 21:51 · parte da [Auditoria dos dados](/auditoria/)*

## O feed concorda com a barra diária?

O feed M15 é o que os setups leem **durante o pregão em curso**. A referência contra a qual ele é conferido chega depois: para as 26 ações, do **boletim ConsolidatedTradesEquities da B3** (coluna Referência = B3), e para o IBOV e o WIN, da barra diária do MT5. A diferença importa: referência que vem do próprio MT5 não acusa um feed do MT5 torto, e foi assim que o pico de 26/10/2026 passou cinco semanas invisível.

Quando um papel tem evento societário, o MT5 reajusta a série para trás e a B3 guarda o preço bruto do dia. Esses dias aparecem como **ajustados**, não como divergência: o teste é por dia e invariante de escala — se a máxima e a mínima do feed estão divididas pelo mesmo fator que as oficiais, o dia inteiro está em outra escala e nada está torto.

Esta seção mede **discordância entre duas fontes, não correção de uma delas** — mas, quando há como conferir fora do MT5, esta seção diz de que lado está o erro, porque linha que não diz isso faz consertar o lado errado.

Foi o que quase aconteceu em 30/11/2026 com o pregão de 26/10/2026. O feed e a barra diária discordam naquele dia, e quem está certa é a **barra diária**: o Ibovespa caiu **13,88%** naquele pregão, da máxima de 205.089 à mínima de 169.516, fechando em 176.608 — exatamente o que ela registra, conferido contra a imprensa do dia. Quem destoa é o **feed**, cujas barras de 10:00 e 10:15 já aparecem no nível de depois da queda, antes de ela acontecer. Apagar aquela abertura de 205.070, que parecia lixo, teria apagado o maior evento da série que alimenta o IMA.

| Ativo | Referência | Pregões comparáveis | Divergentes | Ajustados | Último pregão |
|---|---|---:|---:|---:|---|
| ABEV3 | B3 | 43 | 1 | 42 | 2026.12.17: **DIVERGE** — abertura -0.38, maxima -0.23, minima -0.37 |
| AXIA3 | B3 | 44 | 1 | 0 | 2026.12.17: bate |
| B3SA3 | B3 | 43 | 1 | 0 | 2026.12.17: bate |
| BBAS3 | B3 | 43 | 1 | 0 | 2026.12.17: bate |
| BBDC4 | B3 | 43 | 3 | 28 | 2026.12.17: bate |
| BPAC11 | B3 | 43 | 1 | 0 | 2026.12.17: bate |
| CPLE3 | B3 | 43 | 0 | 30 | 2026.12.17: bate |
| CSMG3 | B3 | 43 | 0 | 0 | 2026.12.17: bate |
| EMBJ3 | B3 | 44 | 1 | 0 | 2026.12.17: bate |
| ENEV3 | B3 | 43 | 1 | 0 | 2026.12.17: bate |
| EQTL3 | B3 | 43 | 0 | 33 | 2026.12.17: bate |
| GGBR4 | B3 | 43 | 0 | 17 | 2026.12.17: bate |
| IBOV | MT5 · IBOV | 138 | 7 | 0 | 2026.12.17: bate |
| ITSA4 | B3 | 43 | 6 | 24 | 2026.12.17: bate |
| ITUB4 | B3 | 43 | 2 | 28 | 2026.12.17: bate |
| PETR3 | B3 | 43 | 0 | 35 | 2026.12.17: bate |
| PETR4 | B3 | 43 | 0 | 35 | 2026.12.17: bate |
| PRIO3 | B3 | 43 | 1 | 0 | 2026.12.17: bate |
| RDOR3 | B3 | 44 | 0 | 44 | 2026.12.17: série **ajustada** (fator 0.9959) — não é divergência |
| RENT3 | B3 | 43 | 1 | 0 | 2026.12.17: bate |
| SBSP3 | B3 | 43 | 2 | 16 | 2026.12.17: bate |
| SUZB3 | B3 | 43 | 0 | 39 | 2026.12.17: bate |
| UGPA3 | B3 | 43 | 0 | 25 | 2026.12.17: bate |
| VALE3 | B3 | 43 | 1 | 0 | 2026.12.17: bate |
| VBBR3 | B3 | 43 | 1 | 0 | 2026.12.17: bate |
| VIVT3 | B3 | 43 | 0 | 1 | 2026.12.17: bate |
| WEGE3 | B3 | 43 | 1 | 0 | 2026.12.17: bate |
| WIN$N | MT5 · WINSN | 105 | 1 | 0 | 2026.12.17: bate |

**Divergências recentes com causa nomeada.** O dia continua contado como divergente, porque um trecho dele está em outra escala: o MT5 aplicou o ajuste do evento societário só a parte das barras.

- **ABEV3** · 2026.12.17: ajuste PARCIAL, trecho ANTES das 18:00 x 0.9752

Tolerância medida, não arbitrada: no índice, 1 ponto em 167 mil é arredondamento — aconteceu em 04, 05 e 06/11/2026 e em mais nenhum dos 125 pregões comparáveis. No WIN, onde o tick vale 5 pontos, qualquer diferença conta.

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
