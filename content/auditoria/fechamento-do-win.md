---
title: "O fechamento do WIN: de 15 pregões errados para 4"
date: 2026-11-29
description: "O arquivo histórico do WIN truncava o leilão de fechamento e errava o fechamento oficial em 15 de 94 pregões. Onze foram corrigidos em 29/11/2026; quatro ficaram, por falta de fonte."
---

# 4 de 94 pregões

*Medido em 29/11/2026 às 17h11, depois do reparo · janela de 15/07/2026 a 27/11/2026 · 94 pregões*

Eram **15**. Até as 17h11 de hoje, o fechamento do WIN que vem do arquivo histórico não era o fechamento oficial em 15 dos últimos 94 pregões, com erro de até **165 pontos** — R$ 33,00 por contrato. Agora são **4**, e os quatro têm causa conhecida e decisão registrada.

A causa é estreita e tem nome: **o leilão de fechamento**.

> [!info] Atualização de 01/12/2026 às 10h20 — a falta de fonte dos quatro pregões caiu
> O reparo de 26, 27, 28 e 29/10/2026 foi recusado porque a contagem de negócios do dia era cerca de três vezes a soma dos minutos, e reconstruir sem explicar essa diferença seria indefensável. A diferença está explicada, e não tem relação com leilão: é o campo de contagem de negócios do MT5, que caiu a cerca de um terço em todo o acervo a partir de 23/10/2026. O que a reconstrução usa — contratos — decompõe nesses quatro dias, com 99,8% a 99,9% já no arquivo, e o resíduo cabe no minuto que falta. O fechamento oficial dos quatro está no boletim da B3: 178.360, 178.400, 173.300 e 171.050 pontos. Os números e o que isso muda para quem opera estão em [O volume do WIN](/auditoria/volume-do-win).

## O que estava errado

O sistema guarda o WIN em dois lugares, e os dois são o mesmo símbolo `WIN$N` — não são contratos diferentes. O ajuste de rolagem não tem nada a ver: no pregão que originou a investigação, 24/11/2026, o fator de ajuste é exatamente `1,0000000000` ao longo de todo o dia.

| Série | Onde fica | Última vela do pregão |
|---|---|---|
| Arquivo histórico | `dados/mt5/WINSN_M1.csv`, minuto a minuto desde 25/10/2021 | 18:15, nos 94 pregões |
| Feed ao vivo | `output/mt5/WIN$N_M15.csv`, desde 15/07/2026 | 18:30 em 22 pregões, 18:15 nos outros |

A barra das 18:30 é o leilão de fechamento. Tem volume pequeno — **20 a 99 contratos**, contra centenas de milhares nas velas da sessão — e é ela que carrega o preço oficial. O arquivo não tinha esse minuto em 15 pregões: terminava em 18:24.

**Não era defeito de régua.** A reamostragem está certa: nos pregões em que o arquivo vai até 18:31, a dobra de toco leva aquela barra corretamente para a vela das 18:15. O minuto simplesmente não existia.

## O placar contra a barra diária da B3

A régua não é preferência: é o fechamento do `WINSN_D1.csv`. Cada série julgada pela **sua própria** última barra do dia.

| Resultado | Antes do reparo | Depois |
|---|---|---|
| As duas fontes batem o oficial | 79 — 84,0% | **90 — 95,7%** |
| Só o feed bate | 15 — 16,0% | **4 — 4,3%** |
| Só o arquivo bate | 0 | 0 |
| Nenhuma das duas bate | 0 | 0 |

As 22 barras de leilão do feed batem o fechamento oficial em **22 de 22**. O feed nunca errou o fechamento do dia nesta janela.

## O que foi corrigido às 17h11, e de onde veio cada número

Foram acrescentadas ao arquivo 11 barras, uma por pregão, todas com fonte medida:

| Campo | Fonte |
|---|---|
| Carimbo | 18:31 — a forma observada em 14 de 14 pregões que já tinham a barra |
| Abertura, máxima, mínima, fechamento | o fechamento oficial do `_D1.csv`, conferido contra a barra das 18:30 do feed |
| Volume em negócios | a coluna `volume` do feed, que é `tick_volume` — conferido em três velas de 27/11: 76.482 contra 76.482, 45.571 contra 45.571, 20 contra 20 |
| Volume em contratos | o total do dia no `_D1.csv` menos a soma dos minutos que já existiam |
| Spread | 0, como nas 14 barras conhecidas |

A reconstrução do volume em contratos **se prova antes de escrever**: nos pregões que já têm a barra do leilão, a subtração tem de reproduzir o valor conhecido. Reproduz em **13 dos 14**, sem arredondamento. No 14º, 24/11, dá 26.909 contra 26.692 — 217 contratos, 0,81%; naquele dia o arquivo também erra o volume em negócios por 1, o que indica que falta a ele cerca de um negócio. O script aborta se a prova cair abaixo de 13 acertos ou se o erro passar de 1%.

Depois do reparo, `soma dos minutos = total do dia` nesses pregões. O dia passou a fechar com o total oficial, o que antes não valia.

**Os 4 incidentes registrados na auditoria em 29/11/2026 às 17h13 são o rastro deste reparo** — `série WINSN, 565 candles → 566 candles`, nos pregões de 13, 16, 17 e 18/11. Não é dado reescrito sem explicação: é esta correção.

## Os 4 que ficaram, e por quê

26, 27, 28 e 29 de outubro de 2026. Nesses pregões o arquivo não tem o minuto do leilão **e o feed também não** — o Service não capturou o leilão naqueles dias.

O preço seria sólido, porque vem da barra diária. O volume não: a linha do `_D1.csv` desses dias **não decompõe**. O volume em negócios do D1 é cerca de 3 vezes a soma dos minutos (6.623.002 contra 2.771.294 em 26/10), enquanto nos pregões sadios a diferença é exatamente zero. Reconstruir volume a partir de uma linha que não fecha seria dar aparência de medida a um palpite.

Decisão de 29/11/2026: **não escrever número sem fonte**, nem zero nem reconstruído. O custo é o fechamento errado em 4 de 94 pregões, contra 15 antes. Para fechar esses quatro é preciso a fonte oficial da B3 do leilão daqueles dias.

## Onde está o risco, e o que não fazer

A leitura **do pregão em curso** vem do feed e está certa, inclusive o fechamento.

No **passado**, a série histórica — base dos estudos e dos backtests — agora erra o fechamento do dia em 4 de 94 pregões, não mais em 15. Qualquer regra que leia o fechamento do dia (média que inclui o último fechamento, IFR diário, "fechou acima de X", decisão de carregar posição) continua lendo um número errado nesses quatro, até 140 pontos.

E uma consequência que não é do defeito, mas do conserto — agora medida. As operações dos setups foram recalculadas sobre a série corrigida às 17h46, e um teste A/B contra a série antiga, às 19h44, mostrou que **1 de 87 variantes mudou**: em `adx-da-manha` variante 1 apareceu uma operação, 04/11/2026 às 11:15, venda, stop, −268,51 pontos líquidos, e o total foi de 1.990 para 1.991 operações. A preocupação ao autorizar o reparo era mexer em cinco anos de backtest; o tamanho do mexido é **uma operação em 87 variantes**. Resultado publicado antes de 29/11/2026 às 17h46 foi calculado sobre a série antiga.

O teste A/B teve controle positivo, porque resultado igual seria ambíguo entre "nada mudou" e "o recálculo não leu a série que eu mandei": apontando o diretório da série para uma pasta vazia, a rodada quebra dizendo que falta o arquivo. Logo ela lê de onde foi mandada, e igual significa igual.

O que **não** fazer:

**Não trocar a fonte achando que resolve.** O feed só existe desde 15/07/2026; o arquivo tem cinco anos.

**Não confiar na última vela do dia nos quatro pregões de outubro** listados acima, em estudo nenhum.

**Não comparar resultado novo com resultado antigo sem olhar a data.** A série mudou hoje às 17h11.

Esta página mede e aponta. A avaliação acima é leitura de risco, e o risco é de quem opera.

## Um defeito achado de raspão, e corrigido antes

Ao medir isto apareceu coisa pior, corrigida às 16h13: o limpador de pós-fechamento **podia apagar justamente a barra do leilão do WIN** — a única que carrega o fechamento oficial.

Ele decidia pelo volume, com corte em 10% da mediana do volume da sessão. Numa ação isso defende o leilão, porque lá o leilão é grande em relação à sessão (volume 47 contra piso 35, medido em 30/09). No WIN a proporção é invertida: leilão de 20 a 99 contratos contra piso entre **4.072 e 16.614** — fator de 100 a 500. Rodando o próprio limpador em modo seco nos 22 pregões com leilão, em **6 deles** ele apagaria a barra do fechamento oficial.

Agora o fechamento oficial tem precedência sobre o volume, e a proteção é estreita de propósito: vale para a primeira barra que trouxe o oficial, não para repetições, e não vale quando o oficial já está entre as barras que ficam.

## Quando esta página é atualizada

Esta página é uma medição datada, de 29/11/2026 às 17h11, e não se atualiza sozinha: quando for refeita, a data no topo muda. O que roda todo dia, depois do fechamento, é a auditoria dos dados, e é lá que a divergência entre o arquivo e o fechamento oficial aparece no dia em que acontece.

Medido por `medir_duas_series_win_v2.py` e `medir_leilao_fechamento_win_v2.py`; reparado por `reparar_leilao_m1_win_v3.py`; o conserto do limpador é o commit `c26ecde`, com portão de 8 provas em `conferir_limpador_d1_v2.py`.
