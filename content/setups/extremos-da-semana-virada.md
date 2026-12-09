---
title: Extremos da Semana (virada de mão)
date: 2026-12-09
tags: [setup, win]
---

**Abre dentro da faixa da semana anterior, põe ordem nos dois extremos e, se o rompimento falhar e bater o stop, vira a mão na hora apostando na reversão.**

🟡 promissor · Mini índice (WIN) · gráfico de 15 minutos · ordens válidas até as 15h

🎬 **Vídeo de origem:** [Arthur 777 – "STOP?! Virada de mão! payoff alto no mini índice"](https://youtu.be/p20GbzQCJlc) · testado de forma independente nos nossos dados em 05/12/2026 · página gerada em 09/12/2026 18:44 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 198.808** arriscando **1% do capital** por operação (+14% ao ano · pior queda −23% · cauda −27%)
> - **R\$ 327.063** arriscando **2% do capital** por operação (+26% ao ano · pior queda −44% · cauda −47%)
>
> - **R\$ 183.614** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **11 operações** · acerto 18% · **−0,44R por operação** (no teste 2024 →: +0,18R) · líquido −3.070 pts (−R\$ 614 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/extremos-da-semana-virada_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Faixa** | a **abertura do dia** tem de ficar **entre** a máxima e a mínima da semana anterior | igual |
| **2. Ordens** | compra parada na **máxima da semana anterior** | venda parada na **mínima da semana anterior** |
| **3. Validade** | as ordens valem até as **15h**; depois são canceladas | igual |
| **Alvo · stop** | 2.000 · 400 pts no vídeo → em ATR aqui | igual |
| **Virada de mão** | stop atingido → entra **na venda** no preço do stop, mesmo alvo e stop | stop atingido → entra **na compra** |
| **Limite** | **uma** virada por dia; se o stop da virada bater, para | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,21 / 1,54**), a mesma que a bateria testou em 05/12/2026. Os valores em pontos usam o ATR de 4.165 pts e o preço de 168.570 do último dado (09/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 9h00 às 15h00 (horário de abertura da vela) |
| **Stop** | 0,206 ATR · ≈ 857 pts hoje |
| **Alvo** | 1,544 ATR · ≈ 6.429 pts hoje (7,5× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma entrada por dia e, se der stop, uma virada de mão |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,21 / 1,54** — stop 0,206 ATR · alvo 1,544 ATR (7,5× o stop); hoje ≈ 857 pts de stop e 6.429 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 4.165 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,21 / 1,54** (principal) | stop 0,206 ATR · alvo 1,544 ATR (7,5× o stop) | 35% · 2,12 | +28,5 → +60,8 | +24,1% | −27,1% |
| **como no vídeo (alvo 2.000, stop 400)** | stop 400 · alvo 2.000 pts | 32% · 2,21 | +2,4 → +21,9 | +15,2% | −23,5% |
| **alvo 1.000** | stop 400 · alvo 1.000 pts | 35% · 1,84 | −8,8 → −4,2 | +10,2% | −21,5% |
| **alvo 3.000** | stop 400 · alvo 3.000 pts | 32% · 2,27 | +20,9 → +22,4 | +17,3% | −25,4% |
| **alvo 4.000, stop 600** | stop 600 · alvo 4.000 pts | 42% · 1,56 | +29,0 → +57,9 | +22,8% | −24,1% |
| **sem virada de mão (só o rompimento)** | stop 400 · alvo 2.000 pts | 34% · 2,16 | +8,9 → +39,4 | +16,5% | −15,1% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,21 / 1,54

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 250 | 346 | 596 |
| Operações por mês | 9,3 | 9,6 | 9,5 |
| Taxa de acerto | 34,8% | 35,8% | 35,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 40% / 20% | 1% / 37% / 26% | 1% / 38% / 23% |
| Stop típico | 396 pts | 406 pts | 399 pts |
| Ganho médio · perda média | +876 · −424 pts | +999 · −463 pts | +948 · −446 pts |
| Payoff (ganho médio ÷ perda média) | 2,07 | 2,16 | 2,12 |
| Fator de lucro (total ganho ÷ total perdido) | 1,10 | 1,20 | 1,16 |
| Resultado médio por operação | +28,5 pts (+43,5 sem custo) | +60,8 pts (+75,8 sem custo) | +47,3 pts (+62,3 sem custo) |
| **Lucro líquido** | **+7.134 pts · R\$ 1.427** | **+21.029 pts · R\$ 4.206** | **+28.162 pts · R\$ 5.632** |
| Pior queda (drawdown) | −11.389 pts · −R\$ 2.278 | −17.178 pts · −R\$ 3.436 | −17.178 pts · −R\$ 3.436 |
| Maior sequência de perdas | 13 seguidas | 16 seguidas | 16 seguidas |
| Compras: acerto · lucro | 38% · +9.263 pts | 34% · +4.477 pts | 35% · +13.741 pts |
| Vendas: acerto · lucro | 32% · −2.130 pts | 38% · +16.551 pts | 35% · +14.421 pts |

### Versão como no vídeo (alvo 2.000, stop 400)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 257 | 357 | 614 |
| Operações por mês | 9,5 | 9,9 | 9,7 |
| Taxa de acerto | 32,7% | 31,9% | 32,2% |
| Bateram o alvo / o stop / zeraram no fim do dia | 3% / 40% / 18% | 4% / 39% / 18% | 4% / 39% / 18% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +849 · −409 pts | +939 · −409 pts | +901 · −409 pts |
| Payoff (ganho médio ÷ perda média) | 2,08 | 2,30 | 2,21 |
| Fator de lucro (total ganho ÷ total perdido) | 1,01 | 1,08 | 1,05 |
| Resultado médio por operação | +2,4 pts (+17,4 sem custo) | +21,9 pts (+36,9 sem custo) | +13,8 pts (+28,8 sem custo) |
| **Lucro líquido** | **+615 pts · R\$ 123** | **+7.831 pts · R\$ 1.566** | **+8.447 pts · R\$ 1.689** |
| Pior queda (drawdown) | −10.114 pts · −R\$ 2.023 | −15.070 pts · −R\$ 3.014 | −15.070 pts · −R\$ 3.014 |
| Maior sequência de perdas | 13 seguidas | 25 seguidas | 25 seguidas |
| Compras: acerto · lucro | 36% · +5.342 pts | 32% · +4.780 pts | 34% · +10.122 pts |
| Vendas: acerto · lucro | 30% · −4.726 pts | 31% · +3.051 pts | 31% · −1.676 pts |

### Versão alvo 1.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 253 | 349 | 602 |
| Operações por mês | 9,4 | 9,7 | 9,6 |
| Taxa de acerto | 34,4% | 35,0% | 34,7% |
| Bateram o alvo / o stop / zeraram no fim do dia | 13% / 39% / 9% | 16% / 37% / 10% | 15% / 38% / 10% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +758 · −411 pts | +757 · −413 pts | +757 · −412 pts |
| Payoff (ganho médio ÷ perda média) | 1,85 | 1,83 | 1,84 |
| Fator de lucro (total ganho ÷ total perdido) | 0,97 | 0,98 | 0,98 |
| Resultado médio por operação | −8,8 pts (+6,2 sem custo) | −4,2 pts (+10,8 sem custo) | −6,1 pts (+8,9 sem custo) |
| **Lucro líquido** | **−2.237 pts · −R\$ 447** | **−1.450 pts · −R\$ 290** | **−3.686 pts · −R\$ 737** |
| Pior queda (drawdown) | −10.179 pts · −R\$ 2.036 | −16.535 pts · −R\$ 3.307 | −16.535 pts · −R\$ 3.307 |
| Maior sequência de perdas | 9 seguidas | 17 seguidas | 17 seguidas |
| Compras: acerto · lucro | 37% · +1.507 pts | 36% · −290 pts | 36% · +1.217 pts |
| Vendas: acerto · lucro | 31% · −3.744 pts | 34% · −1.160 pts | 33% · −4.903 pts |

### Versão alvo 3.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 257 | 358 | 615 |
| Operações por mês | 9,5 | 9,9 | 9,8 |
| Taxa de acerto | 32,7% | 31,8% | 32,2% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 40% / 19% | 1% / 39% / 21% | 1% / 39% / 20% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +906 · −409 pts | +945 · −409 pts | +928 · −409 pts |
| Payoff (ganho médio ÷ perda média) | 2,22 | 2,31 | 2,27 |
| Fator de lucro (total ganho ÷ total perdido) | 1,08 | 1,08 | 1,08 |
| Resultado médio por operação | +20,9 pts (+35,9 sem custo) | +22,4 pts (+37,4 sem custo) | +21,8 pts (+36,8 sem custo) |
| **Lucro líquido** | **+5.370 pts · R\$ 1.074** | **+8.031 pts · R\$ 1.606** | **+13.401 pts · R\$ 2.680** |
| Pior queda (drawdown) | −9.240 pts · −R\$ 1.848 | −16.355 pts · −R\$ 3.271 | −16.355 pts · −R\$ 3.271 |
| Maior sequência de perdas | 13 seguidas | 25 seguidas | 25 seguidas |
| Compras: acerto · lucro | 36% · +8.887 pts | 32% · +2.560 pts | 33% · +11.446 pts |
| Vendas: acerto · lucro | 30% · −3.516 pts | 32% · +5.471 pts | 31% · +1.955 pts |

### Versão alvo 4.000, stop 600

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 234 | 326 | 560 |
| Operações por mês | 8,7 | 9,1 | 8,9 |
| Taxa de acerto | 43,2% | 41,7% | 42,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 0% / 34% / 32% | 1% / 33% / 33% | 1% / 33% / 33% |
| Stop típico | 600 pts | 600 pts | 600 pts |
| Ganho médio · perda média | +788 · −547 pts | +911 · −553 pts | +859 · −551 pts |
| Payoff (ganho médio ÷ perda média) | 1,44 | 1,65 | 1,56 |
| Fator de lucro (total ganho ÷ total perdido) | 1,09 | 1,18 | 1,14 |
| Resultado médio por operação | +29,0 pts (+44,0 sem custo) | +57,9 pts (+72,9 sem custo) | +45,8 pts (+60,8 sem custo) |
| **Lucro líquido** | **+6.783 pts · R\$ 1.357** | **+18.873 pts · R\$ 3.775** | **+25.656 pts · R\$ 5.131** |
| Pior queda (drawdown) | −13.166 pts · −R\$ 2.633 | −15.234 pts · −R\$ 3.047 | −15.234 pts · −R\$ 3.047 |
| Maior sequência de perdas | 8 seguidas | 11 seguidas | 11 seguidas |
| Compras: acerto · lucro | 44% · +9.476 pts | 39% · +3.680 pts | 41% · +13.156 pts |
| Vendas: acerto · lucro | 42% · −2.693 pts | 44% · +15.193 pts | 43% · +12.499 pts |

### Versão sem virada de mão (só o rompimento)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 155 | 219 | 374 |
| Operações por mês | 5,7 | 6,1 | 5,9 |
| Taxa de acerto | 32,9% | 34,2% | 33,7% |
| Bateram o alvo / o stop / zeraram no fim do dia | 5% / 66% / 29% | 7% / 63% / 30% | 6% / 64% / 30% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +875 · −416 pts | +919 · −419 pts | +901 · −417 pts |
| Payoff (ganho médio ÷ perda média) | 2,10 | 2,19 | 2,16 |
| Fator de lucro (total ganho ÷ total perdido) | 1,03 | 1,14 | 1,10 |
| Resultado médio por operação | +8,9 pts (+23,9 sem custo) | +39,4 pts (+54,4 sem custo) | +26,7 pts (+41,7 sem custo) |
| **Lucro líquido** | **+1.375 pts · R\$ 275** | **+8.624 pts · R\$ 1.725** | **+9.999 pts · R\$ 2.000** |
| Pior queda (drawdown) | −7.878 pts · −R\$ 1.576 | −9.985 pts · −R\$ 1.997 | −9.985 pts · −R\$ 1.997 |
| Maior sequência de perdas | 9 seguidas | 22 seguidas | 22 seguidas |
| Compras: acerto · lucro | 41% · +7.815 pts | 38% · +11.726 pts | 39% · +19.541 pts |
| Vendas: acerto · lucro | 26% · −6.440 pts | 31% · −3.102 pts | 29% · −9.542 pts |

![Pontos acumulados com 1 contrato](setups/img/extremos-da-semana-virada_pontos.png)

> [!info]- O que significa cada número (clique para abrir)
> - **Taxa de acerto:** de cada 100 operações, quantas deram lucro.
> - **Payoff:** o ganho médio de uma operação boa dividido pela perda média de uma ruim. Payoff 2 = ganha o dobro do que perde.
> - **Fator de lucro:** tudo o que foi ganho dividido por tudo o que foi perdido. Acima de 1 = deu lucro.
> - **Risco/retorno:** o tamanho do alvo comparado com o do stop.
> - **Drawdown (pior queda):** a maior distância entre o ponto mais alto do lucro acumulado e o fundo que veio depois — o pior momento que alguém teria passado seguindo o setup.
> - **Sharpe:** quanto o investimento rendeu acima do CDI para cada unidade de oscilação. Acima de 1 é muito bom.
> - **Treino e teste:** os parâmetros vêm do vídeo; 2024 em diante funciona como prova — se o setup só funcionasse no passado, o teste ia mostrar.

## Comparação com o CDI e com o Ibovespa comprado

A conta usa **R\$ 10.000 de capital para cada contrato** (o número de contratos cresce junto com o capital). Na versão **+ CDI** o capital fica aplicado no CDI / Tesouro Selic (aceito como garantia) e o resultado do setup soma por cima — é a comparação justa. Na **pura**, o capital fica parado. Na linha **risco 1%**, cada operação usa o número de contratos que faz o stop (mais o custo) custar 1% do capital — em geral 3 a 4 vezes mais contratos que 1 por R\$ 10 mil. O Ibovespa já inclui dividendos. Sem imposto.

*Linhas: cada versão com 1 contrato por R\$ 10 mil e o capital no CDI · **risco 1%** = a versão principal arriscando 1% por operação · **pura** = a principal sem o CDI.*

| | R\$ 10.000 viraram · ao ano | Pior queda | Oscilação · Sharpe | Meses acima: CDI · Ibov | Pior · melhor mês |
|---|---|---|---|---|---|
| **ATR 0,21 / 1,54** | **R\$ 29.807** · +24,1% | −27,1% | 18,0% · 0,62 | 61% · 55% | −10,8% · +18,2% |
| **como no vídeo (alvo 2.000, stop 400)** | **R\$ 20.441** · +15,2% | −23,5% | 15,9% · 0,21 | 56% · 58% | −8,9% · +15,4% |
| **alvo 1.000** | **R\$ 16.340** · +10,2% | −21,5% | 13,3% · −0,11 | 52% · 52% | −6,9% · +10,4% |
| **alvo 3.000** | **R\$ 22.399** · +17,3% | −25,4% | 16,9% · 0,31 | 53% · 60% | −8,9% · +16,9% |
| **alvo 4.000, stop 600** | **R\$ 28.242** · +22,8% | −24,1% | 18,4% · 0,55 | 50% · 52% | −10,0% · +12,7% |
| **sem virada de mão (só o rompimento)** | **R\$ 21.607** · +16,5% | −15,1% | 12,5% · 0,32 | 48% · 50% | −5,7% · +10,6% |
| **risco 1%** | **R\$ 37.025** · +29,6% | −18,4% | 19,9% · 0,79 | 61% · 58% | −10,2% · +22,6% |
| **pura** | **R\$ 16.205** · +10,0% | −29,7% | 18,0% · −0,05 | 53% · 47% | −11,8% · +17,1% |
| **CDI** | **R\$ 18.397** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,3% · +1,3% |
| **Ibovespa** | **R\$ 15.927** · +9,6% | −21,5% | 18,8% · −0,06 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/extremos-da-semana-virada_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,21 / 1,54** | +6,1% | +28,5% | +5,7% | +29,5% | +26,8% | +26,0% | **+198,1%** (+24,1% · R\$ 29.807) |
| **como no vídeo (alvo 2.000, stop 400)** | −0,7% | +24,4% | +2,8% | +24,0% | +34,9% | −3,8% | **+104,4%** (+15,2% · R\$ 20.441) |
| **alvo 1.000** | +0,2% | +15,3% | +4,6% | +15,6% | +35,3% | −13,5% | **+63,4%** (+10,2% · R\$ 16.340) |
| **alvo 3.000** | −0,7% | +33,0% | +5,3% | +26,1% | +37,3% | −7,0% | **+124,0%** (+17,3% · R\$ 22.399) |
| **alvo 4.000, stop 600** | +4,0% | +36,2% | +0,9% | +39,7% | +20,3% | +17,5% | **+182,4%** (+22,8% · R\$ 28.242) |
| **sem virada de mão (só o rompimento)** | −3,0% | +27,9% | +4,9% | +28,6% | +31,0% | −1,5% | **+116,1%** (+16,5% · R\$ 21.607) |
| **risco 1%** | +5,5% | +42,6% | +0,9% | +39,3% | +35,4% | +29,3% | **+270,3%** (+29,6% · R\$ 37.025) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,1% | **+84,0%** (+12,8% · R\$ 18.397) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +4,3% | **+59,3%** (+9,6% · R\$ 15.927) |
| *Quem ganhou* | *ATR 0,21 / 1,54* | *risco 1%* | *Ibovespa* | *alvo 4.000, stop 600* | *alvo 3.000* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 09/12/2026.

![Retorno por ano](setups/img/extremos-da-semana-virada_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,21 / 1,54 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | +3,3% | +3,1% | +0,6% | −3,4% |
> | dez/2021 | +2,7% | +2,4% | +0,7% | +2,9% |
> | jan/2022 | +2,5% | +3,2% | +0,7% | +7,0% |
> | fev/2022 | +0,4% | +0,9% | +0,8% | +0,9% |
> | mar/2022 | +13,1% | +16,0% | +0,9% | +6,1% |
> | abr/2022 | −1,2% | −2,1% | +0,8% | −10,1% |
> | mai/2022 | +4,4% | +5,4% | +1,0% | +3,2% |
> | jun/2022 | +2,4% | +2,5% | +1,0% | −11,5% |
> | jul/2022 | +2,0% | +2,8% | +1,0% | +4,7% |
> | ago/2022 | +9,5% | +13,0% | +1,2% | +6,2% |
> | set/2022 | −2,8% | −2,9% | +1,1% | +0,5% |
> | out/2022 | +5,7% | +5,5% | +1,0% | +5,5% |
> | nov/2022 | −5,9% | −3,8% | +1,0% | −3,1% |
> | dez/2022 | −3,1% | −2,5% | +1,1% | −2,4% |
> | jan/2023 | +2,5% | +2,4% | +1,1% | +3,4% |
> | fev/2023 | −5,4% | −6,3% | +0,9% | −7,5% |
> | mar/2023 | −0,6% | −1,1% | +1,2% | −2,9% |
> | abr/2023 | +5,2% | +5,9% | +0,9% | +2,5% |
> | mai/2023 | +4,8% | +5,2% | +1,1% | +3,7% |
> | jun/2023 | +2,0% | +2,3% | +1,1% | +9,0% |
> | jul/2023 | −1,2% | −1,8% | +1,1% | +3,3% |
> | ago/2023 | −0,0% | −0,2% | +1,1% | −5,1% |
> | set/2023 | −0,5% | −1,2% | +1,0% | +0,7% |
> | out/2023 | −4,6% | −6,9% | +1,0% | −2,9% |
> | nov/2023 | +6,2% | +7,4% | +0,9% | +12,5% |
> | dez/2023 | −2,1% | −3,5% | +0,9% | +5,4% |
> | jan/2024 | +2,8% | +3,5% | +1,0% | −4,8% |
> | fev/2024 | +6,4% | +8,4% | +0,8% | +1,0% |
> | mar/2024 | −0,3% | −1,1% | +0,8% | −0,7% |
> | abr/2024 | +2,5% | +3,9% | +0,9% | −1,7% |
> | mai/2024 | +5,5% | +8,6% | +0,8% | −3,0% |
> | jun/2024 | +1,2% | +0,7% | +0,8% | +1,5% |
> | jul/2024 | −0,3% | +0,1% | +0,9% | +3,0% |
> | ago/2024 | +8,5% | +12,6% | +0,9% | +6,5% |
> | set/2024 | +1,9% | +2,2% | +0,8% | −3,1% |
> | out/2024 | +0,2% | −0,4% | +0,9% | −1,6% |
> | nov/2024 | −4,1% | −5,8% | +0,8% | −3,1% |
> | dez/2024 | +2,4% | +2,2% | +0,8% | −4,3% |
> | jan/2025 | −7,9% | −10,2% | +1,0% | +4,9% |
> | fev/2025 | +7,8% | +9,9% | +1,0% | −2,6% |
> | mar/2025 | +18,2% | +22,6% | +1,0% | +6,1% |
> | abr/2025 | −9,0% | −8,0% | +1,1% | +3,7% |
> | mai/2025 | +2,7% | +3,6% | +1,1% | +1,5% |
> | jun/2025 | +2,1% | +2,8% | +1,1% | +1,3% |
> | jul/2025 | −4,9% | −6,1% | +1,3% | −4,2% |
> | ago/2025 | +9,9% | +11,3% | +1,2% | +6,3% |
> | set/2025 | −5,1% | −6,8% | +1,2% | +3,4% |
> | out/2025 | +3,3% | +3,8% | +1,3% | +2,3% |
> | nov/2025 | +5,2% | +6,8% | +1,1% | +6,4% |
> | dez/2025 | +5,0% | +5,8% | +1,1% | +1,3% |
> | jan/2026 | +11,4% | +11,4% | +1,2% | +12,6% |
> | fev/2026 | +2,9% | +2,1% | +1,0% | +4,1% |
> | mar/2026 | +6,0% | +4,0% | +1,2% | −0,7% |
> | abr/2026 | +12,4% | +10,0% | +1,1% | −0,1% |
> | mai/2026 | +5,9% | +5,1% | +1,1% | −7,2% |
> | jun/2026 | +7,6% | +6,7% | +1,1% | −1,0% |
> | jul/2026 | +1,7% | +1,4% | +1,2% | +3,5% |
> | ago/2026 | +4,9% | +4,3% | +1,1% | −0,3% |
> | set/2026 | −10,8% | −7,2% | +1,1% | +5,0% |
> | out/2026 | −10,3% | −6,4% | +1,1% | −9,9% |
> | nov/2026 | −2,0% | −1,8% | +1,0% | +6,2% |
> | dez/2026 | −3,2% | −1,7% | +0,3% | −5,7% |
> | **Acumulado** | **+198,1%** | **+270,3%** | **+84,0%** | **+59,3%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,21 / 1,54** | +32% ao ano · queda −50% | +24% ao ano · queda −27% | +19% ao ano · queda −13% | +16% ao ano · queda −5% |
| **como no vídeo (alvo 2.000, stop 400)** | +15% ao ano · queda −44% | +15% ao ano · queda −24% | +14% ao ano · queda −11% | +14% ao ano · queda −4% |
| **alvo 1.000** | +6% ao ano · queda −45% | +10% ao ano · queda −21% | +12% ao ano · queda −9% | +12% ao ano · queda −3% |
| **alvo 3.000** | +19% ao ano · queda −47% | +17% ao ano · queda −25% | +15% ao ano · queda −12% | +14% ao ano · queda −4% |
| **alvo 4.000, stop 600** | +29% ao ano · queda −45% | +23% ao ano · queda −24% | +18% ao ano · queda −11% | +16% ao ano · queda −5% |
| **sem virada de mão (só o rompimento)** | +18% ao ano · queda −31% | +16% ao ano · queda −15% | +15% ao ano · queda −6% | +14% ao ano · queda −1% |

*Referência: CDI +13% ao ano · Ibovespa +10% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 05/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 612 operações, 32% de acerto e fator de lucro 1,12. O vídeo mostra: 896 operações · 33% de acerto · payoff 2,67 (desde 2015, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,09R por operação no treino (p 0,181) e +0,19R no teste (p 0,007). |
| **É sorte de parâmetro?** | 12 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (+0,00 a +0,19R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,09 → +0,19R · sem virada de mão: +0,11 → +0,25R · sem exigir abertura dentro da faixa: +0,03 → +0,12R · ordens válidas até 12h: +0,14 → +0,19R · ordens válidas o dia todo: +0,10 → +0,20R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,09 → +0,19R · 25 pts: +0,06 → +0,16R · 30 pts: +0,05 → +0,15R (treino → teste). |

### O que falta para virar ✅ aprovado

*Conta da bateria de 05/12/2026, refeita toda sexta à noite com os dados novos. Para subir de nível a regra exige passar com folga, para o veredito não mudar toda semana por oscilação.*

| Exigência | Hoje | Precisa | Situação |
|---|---|---|---|
| Resultado no treino (2021–2023) | +0,09R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no treino | p 0,181 | p abaixo de 0,08 | ❌ não cumpre |
| Resultado no teste (2024 em diante) | +0,19R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no teste | p 0,007 | p abaixo de 0,04 | ✅ cumpre |
| Parâmetros vizinhos que ganham | 12 de 12 | pelo menos 8 de 12 | ✅ cumpre |

*p = chance de entradas ao acaso, nos mesmos horários, renderem igual ou mais que o setup.*

**Pela porta original, este setup não vira aprovado.** O que o barra é o treino (2021–2023), que não recebe dado novo: nenhum pregão futuro muda o resultado dele. Já o p do treino é medido por sorteio, mas desde 03/12/2026 cada bloco tem semente própria e 180 mil entradas sorteadas: com o treino igual, o p sai igual de uma bateria para outra, e o veredito pelo treino não muda sozinho. A promoção continua exigindo folga. O caminho que não depende do treino é a segunda porta, logo abaixo. O teste, que é a parte que cresce a cada pregão, ele já cumpre.

Leitura: fraco no treino e forte no teste é o contrário do setup ajustado demais ao passado, mas a regra existe para não promover ninguém por um período só. Quem opera um promissor assim aposta que o teste continua valendo — o risco é de quem opera.

**A segunda porta: o resultado ao vivo.** Desde 03/12/2026 cada operação nova deste setup conta para uma aprovação que não depende do treino. A regra foi fixada antes de existir o dado: resultado positivo depois do custo, pelo menos 50 operações, p abaixo de 0,04 contra o acaso, e a mesma vizinhança da tabela acima. Quem passa recebe o selo **aprovado, confirmado ao vivo**.

| Exigência ao vivo | Hoje | Precisa | Situação |
|---|---|---|---|
| Operações desde 03/12/2026 | 2 | pelo menos 50 | ❌ ainda não |
| Resultado ao vivo | −1,02R por operação | acima de zero | ❌ ainda não |
| Ganha do acaso ao vivo | ainda sem medida | p abaixo de 0,04 | ❌ ainda não |

*Operações e resultado são contados todo dia, até a última operação registrada (07/12/2026 09:05); o p é medido na bateria semanal, de sexta à noite (a última foi em 05/12/2026). Se a versão principal do setup mudar, a contagem recomeça. Poucas operações não provam nada: por isso o mínimo é alto e o prazo é de meses. O risco é de quem opera.*

**O que o tiraria do site:** chance de sorte no teste acima de 0,12 (hoje 0,007), resultado do teste negativo, ou menos da metade dos vizinhos ganhando (hoje 12 de 12).

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,21 / 1,54 foi de −R\$ 3.436 por contrato (começou em ago/2026, ainda não recuperada); 16 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,21 / 1,54 + CDI ficou abaixo do CDI em 39% dos meses. O resultado aparece no ano.
- **Anos negativos:** 2023.
- **Acerto de ~36%:** a maioria das operações dá stop; sequências de stops são normais.
- ('A virada de mão SUBTRAI valor nos nossos dados', 'O vídeo apresenta a virada de mão como o ajuste que fez a estratégia funcionar. Nos nossos dados ela faz o contrário: a peça **sem virada de mão** rende **+0,109R no treino e +0,261R no teste** contra **+0,085R e +0,199R** da versão completa, com 364 operações em vez de 585 — as ~221 entradas de virada são negativas no agregado. A vantagem do setup está no **rompimento** dos extremos da semana, não na reversão.')
- ('Por que então o setup continua com a virada', 'Porque tirá-la agora seria escolher pelo resultado do teste, que é exatamente o que este site não faz. A versão publicada é a do vídeo, e a peça acima fica registrada como indício. Se os dados AO VIVO confirmarem, a troca se faz com dados que ninguém viu — aí ela vale. (Detalhe técnico: a versão principal é escolhida pelo treino com os valores em PONTOS do vídeo e só depois o stop e o alvo viram ATR; sob a saída em ATR que acabou sendo usada, o treino também prefere a versão sem virada. A comparação estrutural e a saída usada não coincidem — é limitação da bateria, não do setup.)')
- ('É rompimento, não reversão', 'Foi testado procurando um setup de REVERSÃO para descorrelacionar a carteira, e acabou sendo rompimento. Ele serve de aposta nova porque ficou em família própria (os extremos da SEMANA, decididos na abertura, são mecanismo diferente dos rompimentos intradiários), mas não é o diversificador contra-tendência que faltava.')
- **Poucos anos de dados** (desde out/2021) e **sem imposto** (day trade paga 20% sobre o lucro).

## Como o teste foi feito

- **Dados:** WIN\$N em velas de 1 minuto do MetaTrader 5, de 25/10/2021 a 09/12/2026, com os saltos das rolagens ajustados para os indicadores; resultados em **pontos reais** do contrato de cada época.
- **Execução realista:** cada operação acompanhada minuto a minuto; stop e alvo no mesmo minuto contam como **stop**; se o preço abriu além do stop, a saída foi no preço da abertura.
- **Custo:** 15 pontos por operação. **CDI:** série diária do Banco Central. **Ibovespa:** fechamento diário, comprado o período todo.
- **Os parâmetros vieram prontos do vídeo**; o período de 2024 em diante serviu como prova.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*

<!-- FICHA-COMPLETA-INICIO -->

## Todas as medidas

Os três modos de risco lado a lado. **dividido** é 1% repartido entre os setups da carteira; **1%** e **2%** são por operação, independentemente de quantos setups você opera.


<details>
<summary><b>Ficha completa de Extremos da Semana (virada de mão)</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 596 | 596 | 596 |
| Operações por ano | 116 | 116 | 116 |
| Taxa de acerto | 35,4% | 35,4% | 35,4% |
| Payoff (ganho médio ÷ perda média) | 2,21 | 2,21 | 2,21 |
| Expectativa por operação (em R) | 0,134 | 0,134 | 0,134 |
| Fator de lucro | 1,21 | 1,21 | 1,21 |
| Pontos no período | 28.162 | 28.162 | 28.162 |
| Lucro com 1 contrato fixo | R\$ 5.632 | R\$ 5.632 | R\$ 5.632 |
| Capital final | R\$ 198.808 | R\$ 198.808 | R\$ 327.063 |
| Múltiplo do capital | 1,99× | 1,99× | 3,27× |
| Rentabilidade ao ano | +14,4% | +14,4% | +26,0% |
| Pior queda do período | -23,1% | -23,1% | -43,7% |
| Pior queda dentro de um ano | -20,8% | -20,8% | -38,2% |
| Cauda — pior em 1 de 20 anos | -26,5% | -26,5% | -47,1% |
| Maior tempo sem novo topo (dias) | 711 | 711 | 721 |
| Meses positivos | 62% | 62% | 62% |
| Sharpe | 0,80 | 0,80 | 0,79 |
| Sortino | 1,40 | 1,40 | 1,38 |
| Pregões para dobrar o capital | 1.109 | 1.109 | 204 |
| Contratos na 1ª operação | 9 | 9 | 18 |
| Maior lote | 26 | 26 | 95 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
