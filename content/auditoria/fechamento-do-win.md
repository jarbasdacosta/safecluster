---
title: "O fechamento do WIN: 1 pregão em 6 publica o número errado"
date: 2026-11-29
description: "Qual das duas séries do WIN traz o fechamento oficial do dia, medido em 94 pregões contra a barra diária da B3 — e o que isso muda para quem opera."
---

# 15 de 94 pregões

*Medido em 29/11/2026 às 15h50 · janela de 15/07/2026 a 27/11/2026 · 94 pregões · 3 535 velas de 15 minutos*

Em **15 dos últimos 94 pregões** o fechamento do WIN que vem do arquivo histórico **não é** o fechamento oficial do dia. O erro chega a **165 pontos** e fica em **81,3 pontos** na média dos pregões errados — R$ 16,27 por contrato, R$ 33,00 no pior caso.

A causa é estreita e tem nome: **o leilão de fechamento**.

## Existem duas séries do WIN, e elas não terminam no mesmo horário

O sistema guarda o WIN em dois lugares, e os dois são o mesmo símbolo `WIN$N` — não são contratos diferentes. O ajuste de rolagem não tem nada a ver com isto: no pregão que originou a investigação, 24/11/2026, o fator de ajuste é exatamente `1,0000000000` ao longo de todo o dia.

| Série | Onde fica | Última vela do pregão |
|---|---|---|
| Arquivo histórico | `dados/mt5/WINSN_M1.csv`, minuto a minuto desde 25/10/2021 | 18:15 em **94** dos 94 pregões |
| Feed ao vivo | `output/mt5/WIN$N_M15.csv`, desde 15/07/2026 | 18:30 em **22** pregões, 18:15 nos outros 72 |

Aquela barra das 18:30 é o leilão de fechamento. Ela tem volume pequeno — de **20 a 99 contratos**, contra centenas de milhares nas velas da sessão — e é ela que carrega o preço de fechamento oficial.

## Qual das duas acerta, medido contra a barra diária da B3

A régua não é preferência: é o fechamento do `WINSN_D1.csv`, a barra diária. Cada série foi julgada pela **sua própria** última barra do dia.

| Resultado | Pregões | Proporção |
|---|---|---|
| As duas batem o oficial | 79 | 84,0% |
| **Só o feed** bate | **15** | **16,0%** |
| Só o arquivo bate | 0 | 0% |
| Nenhuma das duas bate | 0 | 0% |

E as 22 barras de leilão do feed batem o fechamento oficial em **22 de 22**.

Ou seja: o feed nunca errou o fechamento do dia nesta janela. O arquivo histórico errou em 15 pregões, sempre porque trunca o leilão.

## Dentro do pregão as duas séries concordam

Isto importa, porque separa o que é confiável do que não é. Nas 3 535 velas em comum:

| Campo | Velas que diferem | Proporção | Maior diferença |
|---|---|---|---|
| Fechamento | 20 | 0,57% | 350 pontos — mas **19 das 20 são a vela das 18:15** |
| Abertura | 25 | 0,71% | 10 pontos |
| Máxima | 4 | 0,11% | 125 pontos — **todas às 18:15** |
| Mínima | 2 | 0,06% | 135 pontos — **todas às 18:15** |

Fora da última vela do dia, o fechamento das duas séries discorda em **uma única vela** em 3 535, e por 1 tique (5 pontos). As 25 diferenças de abertura também são de 1 tique, e têm causa medida: nas 25, a abertura do feed é igual ao fechamento da vela anterior em **25 de 25**, e a do arquivo em **0 de 25** — com taxa base de 48,61% e 47,91%, isso é regra e não coincidência. Leitura, não medição: quando o primeiro tique do período é só cotação, sem negócio, a vela abre no último preço conhecido e o negócio seguinte corrige máxima, mínima e fechamento, mas não a abertura.

**Conclusão prática: o problema é a última vela do dia, não a série.**

## Onde está o risco, e o que não fazer

A leitura **do pregão em curso** vem do feed e está certa — inclusive o fechamento, porque a barra do leilão chega por ali.

O risco está no **passado**. A série histórica, que é a base dos estudos e dos backtests, usa o arquivo — e portanto carrega um fechamento errado em 1 de cada 6 pregões. Qualquer regra que leia o fechamento do dia (média que inclui o último fechamento, IFR diário, "fechou acima de X", decisão de carregar posição) está lendo, nesses pregões, um número até 165 pontos fora. Num day-trade de WIN em que a vantagem inteira de um setup costuma ser de 100 a 200 pontos, 81 pontos de erro na referência não é ruído: pode inverter o sinal.

O que **não** fazer:

**Não trocar a fonte achando que resolve.** O feed só existe desde 15/07/2026; o arquivo tem cinco anos. Substituir um pelo outro troca um erro conhecido por uma série curta.

**Não corrigir a série histórica sem decidir o que fazer com o backtest.** Acertar o fechamento dos 15 pregões muda os resultados já publicados de cinco anos de estudos. Isso é decisão, não conserto — e é de quem opera.

**Não confiar na última vela do dia em estudo nenhum** enquanto a correção não for decidida. As velas de dentro do pregão concordam em 3 516 de 3 535; a das 18:15 é a exceção, e é a única que está sob suspeita.

Esta página mede e aponta. A avaliação acima é leitura de risco, e o risco é de quem opera.

## O que foi consertado em 29/11/2026

Ao medir isto apareceu um defeito maior, e já corrigido às 16h13: o limpador de pós-fechamento, que tira do acervo as barras depois do fim da sessão, **podia apagar justamente a barra do leilão do WIN** — a única que carrega o fechamento oficial.

Ele decidia pelo volume: o corte é 10% da mediana do volume da sessão. Numa ação isso defende o leilão, porque lá o leilão é grande em relação à sessão (volume 47 contra piso 35, medido em 30/09). No WIN a proporção é invertida: o leilão tem 20 a 99 contratos e o piso sai entre **4 072 e 16 614** — um fator de 100 a 500. Rodando o próprio limpador em modo seco nos 22 pregões com leilão, em **6 deles** ele apagaria a barra do fechamento oficial.

Agora o fechamento oficial tem precedência sobre o volume: barra cujo fechamento é igual ao da barra diária daquele dia não é apagada. O piso continua decidindo quando a barra diária ainda não chegou — ela entra na manhã seguinte — e para os 26 papéis que não têm arquivo diário.

## O que continua aberto

**Ninguém confere o feed contra o oficial.** A auditoria diária compara o arquivo histórico com a barra diária, e avisa quando não batem — é a coluna "D1 bate com M1" da página de auditoria. O feed não passa por essa conferência, e é ele que alimenta a leitura do pregão em curso.

**A correção da série histórica não foi decidida.** Os números agora existem; a decisão não.

## Quando esta página é atualizada

Esta página é uma medição datada, de 29/11/2026 às 15h50, e não se atualiza sozinha: quando for refeita, a data no topo muda. O que roda todo dia, depois do fechamento, é a auditoria dos dados, e é lá que a divergência entre o arquivo e o fechamento oficial aparece no dia em que acontece.

Medido por `medir_duas_series_win_v2.py` e `medir_leilao_fechamento_win_v2.py`; o conserto do limpador é o commit `c26ecde`, com portão de 8 provas em `conferir_limpador_d1_v2.py`.
