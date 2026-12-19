---
title: GPS de Médias
date: 2026-12-18
tags: [setup, win]
---

**Quando as oito médias curtas estão enfileiradas e o preço rompe a banda de Bollinger, entra a favor com stop curto e alvo seis vezes maior.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · 10h–11h e 14h–16h

🎬 **Vídeo de origem:** [Arthur 777 – "criei um GPS BRUTAL de médias"](https://youtu.be/g0FJNSNubW8) · testado de forma independente nos nossos dados em 18/12/2026 · página gerada em 18/12/2026 21:49 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 676.694** arriscando **1% do capital** por operação (+45% ao ano · pior queda −25% · cauda −42%)
> - **R\$ 1.807.639** arriscando **2% do capital** por operação (+76% ao ano · pior queda −45% · cauda −68%)
>
> - **R\$ 184.268** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **37 operações** · acerto 22% · **+0,30R por operação** (no teste 2024 →: +0,17R) · líquido +4.177 pts (R\$ 835 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/gps-de-medias_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Rompimento** | a vela fecha **acima da banda superior** (Bollinger 20, desvio 2) | fecha **abaixo da banda inferior** |
| **2. Nuvem** | a vela fecha **acima** das médias exponenciais de 3 a 10 | fecha **abaixo** de todas elas |
| **3. Alinhamento** | as médias estão em ordem: **3 > 4 > 5 > … > 10** | em ordem inversa: **3 < 4 < … < 10** |
| **4. Horário** | só das **10h às 11h** e das **14h às 16h** | igual |
| **Entrada** | **a mercado** na abertura da vela seguinte | igual |
| **Alvo · stop** | 1.800 · 300 pts no vídeo → em ATR aqui | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,10 / 1,29**), a mesma que a bateria testou em 18/12/2026. Os valores em pontos usam o ATR de 2.900 pts e o preço de 168.005 do último dado (18/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h00 às 11h00 e das 14h00 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,103 ATR · ≈ 298 pts hoje |
| **Alvo** | 1,286 ATR · ≈ 3.730 pts hoje (12,5× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,10 / 1,29** — stop 0,103 ATR · alvo 1,286 ATR (12,5× o stop); hoje ≈ 298 pts de stop e 3.730 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 2.900 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,10 / 1,29** (principal) | stop 0,103 ATR · alvo 1,286 ATR (12,5× o stop) | 23% · 4,16 | +53,7 → +31,7 | +35,4% | −15,3% |
| **como no vídeo (alvo 1.800)** | stop 300 · alvo 1.800 pts | 28% · 2,76 | +29,0 → +16,5 | +22,7% | −12,0% |
| **alvo 1.000** | stop 300 · alvo 1.000 pts | 31% · 2,34 | +14,5 → +9,3 | +17,9% | −12,0% |
| **alvo 2.500, stop 200** | stop 200 · alvo 2.500 pts | 21% · 4,25 | +42,2 → +14,2 | +26,7% | −14,1% |
| **com break even a 300 pts** | stop 300 · alvo 1.800 pts | 23% · 3,75 | +25,6 → +25,7 | +25,5% | −10,2% |
| **o dia todo (9h–17h)** | stop 300 · alvo 1.800 pts | 26% · 2,85 | +11,0 → −1,6 | +12,4% | −21,6% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,10 / 1,29

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 512 | 747 | 1.259 |
| Operações por mês | 19,0 | 20,8 | 20,0 |
| Taxa de acerto | 23,2% | 22,5% | 22,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 74% / 24% | 1% / 76% / 22% | 1% / 75% / 23% |
| Stop típico | 197 pts | 193 pts | 195 pts |
| Ganho médio · perda média | +944 · −216 pts | +969 · −240 pts | +958 · −230 pts |
| Payoff (ganho médio ÷ perda média) | 4,37 | 4,03 | 4,16 |
| Fator de lucro (total ganho ÷ total perdido) | 1,32 | 1,17 | 1,23 |
| Resultado médio por operação | +53,7 pts (+68,7 sem custo) | +31,7 pts (+46,7 sem custo) | +40,7 pts (+55,7 sem custo) |
| **Lucro líquido** | **+27.498 pts · R\$ 5.500** | **+23.715 pts · R\$ 4.743** | **+51.213 pts · R\$ 10.243** |
| Pior queda (drawdown) | −5.843 pts · −R\$ 1.169 | −8.974 pts · −R\$ 1.795 | −8.974 pts · −R\$ 1.795 |
| Maior sequência de perdas | 16 seguidas | 19 seguidas | 19 seguidas |
| Compras: acerto · lucro | 25% · +16.290 pts | 23% · +16.781 pts | 24% · +33.070 pts |
| Vendas: acerto · lucro | 21% · +11.208 pts | 22% · +6.934 pts | 22% · +18.142 pts |

### Versão como no vídeo (alvo 1.800)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 489 | 708 | 1.197 |
| Operações por mês | 18,1 | 19,7 | 19,0 |
| Taxa de acerto | 28,4% | 28,5% | 28,5% |
| Bateram o alvo / o stop / zeraram no fim do dia | 5% / 68% / 27% | 6% / 69% / 26% | 6% / 68% / 26% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +872 · −306 pts | +825 · −306 pts | +844 · −306 pts |
| Payoff (ganho médio ÷ perda média) | 2,85 | 2,69 | 2,76 |
| Fator de lucro (total ganho ÷ total perdido) | 1,13 | 1,08 | 1,10 |
| Resultado médio por operação | +29,0 pts (+44,0 sem custo) | +16,5 pts (+31,5 sem custo) | +21,6 pts (+36,6 sem custo) |
| **Lucro líquido** | **+14.195 pts · R\$ 2.839** | **+11.715 pts · R\$ 2.343** | **+25.910 pts · R\$ 5.182** |
| Pior queda (drawdown) | −9.340 pts · −R\$ 1.868 | −6.195 pts · −R\$ 1.239 | −9.340 pts · −R\$ 1.868 |
| Maior sequência de perdas | 14 seguidas | 18 seguidas | 18 seguidas |
| Compras: acerto · lucro | 31% · +11.835 pts | 32% · +16.900 pts | 32% · +28.735 pts |
| Vendas: acerto · lucro | 26% · +2.360 pts | 26% · −5.185 pts | 26% · −2.825 pts |

### Versão alvo 1.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 516 | 763 | 1.279 |
| Operações por mês | 19,1 | 21,2 | 20,3 |
| Taxa de acerto | 31,2% | 30,9% | 31,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 17% / 66% / 17% | 18% / 66% / 16% | 18% / 66% / 16% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +721 · −306 pts | +714 · −306 pts | +717 · −306 pts |
| Payoff (ganho médio ÷ perda média) | 2,36 | 2,33 | 2,34 |
| Fator de lucro (total ganho ÷ total perdido) | 1,07 | 1,04 | 1,05 |
| Resultado médio por operação | +14,5 pts (+29,5 sem custo) | +9,3 pts (+24,3 sem custo) | +11,4 pts (+26,4 sem custo) |
| **Lucro líquido** | **+7.505 pts · R\$ 1.501** | **+7.125 pts · R\$ 1.425** | **+14.630 pts · R\$ 2.926** |
| Pior queda (drawdown) | −9.225 pts · −R\$ 1.845 | −9.040 pts · −R\$ 1.808 | −9.225 pts · −R\$ 1.845 |
| Maior sequência de perdas | 14 seguidas | 15 seguidas | 15 seguidas |
| Compras: acerto · lucro | 34% · +10.215 pts | 36% · +17.680 pts | 35% · +27.895 pts |
| Vendas: acerto · lucro | 28% · −2.710 pts | 27% · −10.555 pts | 27% · −13.265 pts |

### Versão alvo 2.500, stop 200

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 534 | 778 | 1.312 |
| Operações por mês | 19,8 | 21,6 | 20,8 |
| Taxa de acerto | 21,7% | 21,1% | 21,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 76% / 23% | 2% / 78% / 20% | 2% / 77% / 21% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +953 · −210 pts | +865 · −213 pts | +901 · −212 pts |
| Payoff (ganho médio ÷ perda média) | 4,53 | 4,06 | 4,25 |
| Fator de lucro (total ganho ÷ total perdido) | 1,26 | 1,08 | 1,15 |
| Resultado médio por operação | +42,2 pts (+57,2 sem custo) | +14,2 pts (+29,2 sem custo) | +25,6 pts (+40,6 sem custo) |
| **Lucro líquido** | **+22.545 pts · R\$ 4.509** | **+11.035 pts · R\$ 2.207** | **+33.580 pts · R\$ 6.716** |
| Pior queda (drawdown) | −5.950 pts · −R\$ 1.190 | −9.190 pts · −R\$ 1.838 | −9.190 pts · −R\$ 1.838 |
| Maior sequência de perdas | 25 seguidas | 18 seguidas | 25 seguidas |
| Compras: acerto · lucro | 24% · +13.250 pts | 22% · +7.265 pts | 22% · +20.515 pts |
| Vendas: acerto · lucro | 20% · +9.295 pts | 21% · +3.770 pts | 20% · +13.065 pts |

### Versão com break even a 300 pts

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 494 | 717 | 1.211 |
| Operações por mês | 18,3 | 19,9 | 19,2 |
| Taxa de acerto | 23,3% | 23,3% | 23,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 5% / 59% / 20% | 5% / 57% / 20% | 5% / 57% / 20% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +925 · −247 pts | +896 · −238 pts | +907 · −242 pts |
| Payoff (ganho médio ÷ perda média) | 3,74 | 3,76 | 3,75 |
| Fator de lucro (total ganho ÷ total perdido) | 1,13 | 1,14 | 1,14 |
| Resultado médio por operação | +25,6 pts (+40,6 sem custo) | +25,7 pts (+40,7 sem custo) | +25,6 pts (+40,6 sem custo) |
| **Lucro líquido** | **+12.625 pts · R\$ 2.525** | **+18.430 pts · R\$ 3.686** | **+31.055 pts · R\$ 6.211** |
| Pior queda (drawdown) | −5.745 pts · −R\$ 1.149 | −6.670 pts · −R\$ 1.334 | −6.670 pts · −R\$ 1.334 |
| Maior sequência de perdas | 14 seguidas | 15 seguidas | 15 seguidas |
| Compras: acerto · lucro | 25% · +10.880 pts | 25% · +18.840 pts | 25% · +29.720 pts |
| Vendas: acerto · lucro | 21% · +1.745 pts | 22% · −410 pts | 22% · +1.335 pts |

### Versão o dia todo (9h–17h)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 932 | 1.371 | 2.303 |
| Operações por mês | 34,5 | 38,1 | 36,6 |
| Taxa de acerto | 28,2% | 24,9% | 26,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 5% / 68% / 27% | 6% / 72% / 22% | 6% / 70% / 24% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +819 · −307 pts | +914 · −306 pts | +873 · −306 pts |
| Payoff (ganho médio ÷ perda média) | 2,67 | 2,99 | 2,85 |
| Fator de lucro (total ganho ÷ total perdido) | 1,05 | 0,99 | 1,02 |
| Resultado médio por operação | +11,0 pts (+26,0 sem custo) | −1,6 pts (+13,4 sem custo) | +3,5 pts (+18,5 sem custo) |
| **Lucro líquido** | **+10.215 pts · R\$ 2.043** | **−2.170 pts · −R\$ 434** | **+8.045 pts · R\$ 1.609** |
| Pior queda (drawdown) | −13.385 pts · −R\$ 2.677 | −14.535 pts · −R\$ 2.907 | −14.535 pts · −R\$ 2.907 |
| Maior sequência de perdas | 17 seguidas | 19 seguidas | 19 seguidas |
| Compras: acerto · lucro | 30% · +12.590 pts | 28% · +20.310 pts | 29% · +32.900 pts |
| Vendas: acerto · lucro | 26% · −2.375 pts | 22% · −22.480 pts | 24% · −24.855 pts |

![Pontos acumulados com 1 contrato](setups/img/gps-de-medias_pontos.png)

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
| **ATR 0,10 / 1,29** | **R\$ 46.658** · +35,4% | −15,3% | 19,7% · 1,02 | 65% · 58% | −8,4% · +12,6% |
| **como no vídeo (alvo 1.800)** | **R\$ 28.334** · +22,7% | −12,0% | 18,9% · 0,54 | 55% · 48% | −6,4% · +12,1% |
| **alvo 1.000** | **R\$ 23.095** · +17,9% | −12,0% | 16,5% · 0,35 | 50% · 47% | −4,1% · +12,0% |
| **alvo 2.500, stop 200** | **R\$ 33.361** · +26,7% | −14,1% | 17,9% · 0,74 | 55% · 53% | −4,8% · +10,8% |
| **com break even a 300 pts** | **R\$ 31.721** · +25,5% | −10,2% | 17,8% · 0,69 | 58% · 60% | −5,9% · +10,4% |
| **o dia todo (9h–17h)** | **R\$ 18.125** · +12,4% | −21,6% | 26,8% · 0,12 | 48% · 44% | −13,4% · +17,3% |
| **risco 1%** | **R\$ 128.314** · +65,2% | −23,3% | 41,0% · 1,13 | 65% · 63% | −11,4% · +26,2% |
| **pura** | **R\$ 25.282** · +20,0% | −16,5% | 19,7% · 0,41 | 56% · 50% | −9,0% · +11,3% |
| **CDI** | **R\$ 18.463** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.638** · +9,2% | −22,3% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/gps-de-medias_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,10 / 1,29** | −0,6% | +40,1% | +54,4% | +22,4% | +15,5% | +53,5% | **+366,6%** (+35,4% · R\$ 46.658) |
| **como no vídeo (alvo 1.800)** | −3,0% | +19,6% | +41,9% | +17,5% | +19,8% | +22,2% | **+183,3%** (+22,7% · R\$ 28.334) |
| **alvo 1.000** | +0,3% | +5,9% | +36,8% | +15,2% | +28,8% | +7,2% | **+130,9%** (+17,9% · R\$ 23.095) |
| **alvo 2.500, stop 200** | −5,0% | +33,7% | +53,4% | +15,1% | +16,2% | +28,0% | **+233,6%** (+26,7% · R\$ 33.361) |
| **com break even a 300 pts** | −1,3% | +27,5% | +27,2% | +24,5% | +30,9% | +21,6% | **+217,2%** (+25,5% · R\$ 31.721) |
| **o dia todo (9h–17h)** | −12,1% | +13,4% | +48,0% | +14,2% | +1,1% | +6,3% | **+81,2%** (+12,4% · R\$ 18.125) |
| **risco 1%** | −4,2% | +68,9% | +118,4% | +46,2% | +29,3% | +92,1% | **+1183,1%** (+65,2% · R\$ 128.314) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *CDI* | *risco 1%* | *risco 1%* | *risco 1%* | *Ibovespa* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

![Retorno por ano](setups/img/gps-de-medias_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,10 / 1,29 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | +2,2% | +3,3% | +0,6% | −3,4% |
> | dez/2021 | −2,7% | −7,3% | +0,7% | +2,9% |
> | jan/2022 | +2,6% | +5,4% | +0,7% | +7,0% |
> | fev/2022 | −0,6% | −2,6% | +0,8% | +0,9% |
> | mar/2022 | +6,2% | +13,1% | +0,9% | +6,1% |
> | abr/2022 | +3,7% | +7,6% | +0,8% | −10,1% |
> | mai/2022 | +3,2% | +5,6% | +1,0% | +3,2% |
> | jun/2022 | −0,9% | −4,8% | +1,0% | −11,5% |
> | jul/2022 | −3,6% | −9,6% | +1,0% | +4,7% |
> | ago/2022 | +11,2% | +26,2% | +1,2% | +6,2% |
> | set/2022 | −3,1% | −7,2% | +1,1% | +0,5% |
> | out/2022 | +3,2% | +5,4% | +1,0% | +5,5% |
> | nov/2022 | +8,1% | +11,0% | +1,0% | −3,1% |
> | dez/2022 | +5,5% | +8,7% | +1,1% | −2,4% |
> | jan/2023 | +7,4% | +13,7% | +1,1% | +3,4% |
> | fev/2023 | +9,3% | +19,3% | +0,9% | −7,5% |
> | mar/2023 | +5,8% | +11,8% | +1,2% | −2,9% |
> | abr/2023 | +3,7% | +7,4% | +0,9% | +2,5% |
> | mai/2023 | +5,4% | +11,6% | +1,1% | +3,7% |
> | jun/2023 | −1,4% | −5,4% | +1,1% | +9,0% |
> | jul/2023 | +4,9% | +10,1% | +1,1% | +3,3% |
> | ago/2023 | +5,5% | +12,5% | +1,1% | −5,1% |
> | set/2023 | −3,3% | −10,1% | +1,0% | +0,7% |
> | out/2023 | +3,2% | +6,4% | +1,0% | −2,9% |
> | nov/2023 | +3,4% | +5,5% | +0,9% | +12,5% |
> | dez/2023 | +1,0% | +1,6% | +0,9% | +5,4% |
> | jan/2024 | +0,5% | −0,4% | +1,0% | −4,8% |
> | fev/2024 | +6,9% | +17,8% | +0,8% | +1,0% |
> | mar/2024 | +3,1% | +8,1% | +0,8% | −0,7% |
> | abr/2024 | +6,2% | +16,6% | +0,9% | −1,7% |
> | mai/2024 | −2,8% | −9,4% | +0,8% | −3,0% |
> | jun/2024 | +1,2% | +1,9% | +0,8% | +1,5% |
> | jul/2024 | −1,1% | −2,9% | +0,9% | +3,0% |
> | ago/2024 | +5,7% | +14,7% | +0,9% | +6,5% |
> | set/2024 | +3,6% | +8,8% | +0,8% | −3,1% |
> | out/2024 | −1,6% | −6,3% | +0,9% | −1,6% |
> | nov/2024 | +0,3% | −1,7% | +0,8% | −3,1% |
> | dez/2024 | −1,2% | −4,1% | +0,8% | −4,3% |
> | jan/2025 | +2,3% | +5,8% | +1,0% | +4,9% |
> | fev/2025 | −1,5% | −5,1% | +1,0% | −2,6% |
> | mar/2025 | +6,4% | +13,6% | +1,0% | +6,1% |
> | abr/2025 | −6,9% | −11,4% | +1,1% | +3,7% |
> | mai/2025 | +6,7% | +15,8% | +1,1% | +1,5% |
> | jun/2025 | +1,5% | +2,8% | +1,1% | +1,3% |
> | jul/2025 | +4,5% | +9,3% | +1,3% | −4,2% |
> | ago/2025 | +4,7% | +8,7% | +1,2% | +6,3% |
> | set/2025 | −1,7% | −5,4% | +1,2% | +3,4% |
> | out/2025 | −0,1% | −2,3% | +1,3% | +2,3% |
> | nov/2025 | +2,6% | +4,4% | +1,1% | +6,4% |
> | dez/2025 | −2,9% | −6,1% | +1,1% | +1,3% |
> | jan/2026 | +12,6% | +25,2% | +1,2% | +12,6% |
> | fev/2026 | +0,5% | −0,3% | +1,0% | +4,1% |
> | mar/2026 | −1,9% | −2,7% | +1,2% | −0,7% |
> | abr/2026 | +8,9% | +11,5% | +1,1% | −0,1% |
> | mai/2026 | +5,6% | +8,1% | +1,1% | −7,2% |
> | jun/2026 | +0,3% | +0,1% | +1,1% | −1,0% |
> | jul/2026 | +12,2% | +21,1% | +1,2% | +3,5% |
> | ago/2026 | +1,1% | +1,2% | +1,1% | −0,3% |
> | set/2026 | +1,8% | +3,2% | +1,1% | +5,0% |
> | out/2026 | +3,0% | +1,8% | +1,1% | −9,9% |
> | nov/2026 | +10,1% | +13,2% | +1,0% | +6,2% |
> | dez/2026 | −8,4% | −10,1% | +0,7% | −7,5% |
> | **Acumulado** | **+366,6%** | **+1183,1%** | **+84,6%** | **+56,4%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,10 / 1,29** | +57% ao ano · queda −29% | +35% ao ano · queda −15% | +24% ao ano · queda −7% | +19% ao ano · queda −3% |
| **como no vídeo (alvo 1.800)** | +29% ao ano · queda −29% | +23% ao ano · queda −12% | +18% ao ano · queda −5% | +16% ao ano · queda −2% |
| **alvo 1.000** | +20% ao ano · queda −28% | +18% ao ano · queda −12% | +16% ao ano · queda −5% | +14% ao ano · queda −2% |
| **alvo 2.500, stop 200** | +38% ao ano · queda −29% | +27% ao ano · queda −14% | +20% ao ano · queda −6% | +16% ao ano · queda −2% |
| **com break even a 300 pts** | +35% ao ano · queda −22% | +25% ao ano · queda −10% | +19% ao ano · queda −4% | +16% ao ano · queda −2% |
| **o dia todo (9h–17h)** | +5% ao ano · queda −45% | +12% ao ano · queda −22% | +14% ao ano · queda −10% | +13% ao ano · queda −4% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 18/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1197 operações, 29% de acerto e fator de lucro 1,18. O vídeo mostra: 2.374 operações · 27% de acerto · payoff 3,48 (desde 2015, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,25R por operação no treino (p 0,011) e +0,17R no teste (p 0,011). |
| **É sorte de parâmetro?** | 9 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (−0,03 a +0,25R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,25 → +0,17R · sem exigir o alinhamento das médias: +0,25 → +0,17R · sem exigir estar acima da nuvem: +0,25 → +0,17R · sem a Bollinger (só a nuvem): −0,03 → +0,00R · o dia todo (9h–17h): +0,11 → +0,04R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,25 → +0,17R · 25 pts: +0,20 → +0,12R · 30 pts: +0,17 → +0,10R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,10 / 1,29 foi de −R\$ 1.795 por contrato (começou em set/2026, recuperada em nov/2026); 19 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,10 / 1,29 + CDI ficou abaixo do CDI em 35% dos meses. O resultado aparece no ano.
- **Stop curto** (~195 pts): o custo e o escorregão pesam mais — veja "E se o custo for maior?".
- **Anos negativos:** 2021.
- **As compras carregam o setup:** compras +0,29R × vendas +0,12R por operação.
- **Acerto de ~23%:** a maioria das operações dá stop; sequências de stops são normais.
- **Poucos anos de dados** (desde out/2021) e **sem imposto** (day trade paga 20% sobre o lucro).

## Como o teste foi feito

- **Dados:** WIN\$N em velas de 1 minuto do MetaTrader 5, de 25/10/2021 a 18/12/2026, com os saltos das rolagens ajustados para os indicadores; resultados em **pontos reais** do contrato de cada época.
- **Execução realista:** cada operação acompanhada minuto a minuto; stop e alvo no mesmo minuto contam como **stop**; se o preço abriu além do stop, a saída foi no preço da abertura.
- **Custo:** 15 pontos por operação. **CDI:** série diária do Banco Central. **Ibovespa:** fechamento diário, comprado o período todo.
- **Os parâmetros vieram prontos do vídeo**; o período de 2024 em diante serviu como prova.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*

<!-- FICHA-COMPLETA-INICIO -->

## Todas as medidas

Os três modos de risco lado a lado. **dividido** é 1% repartido entre os setups da carteira; **1%** e **2%** são por operação, independentemente de quantos setups você opera.


<details>
<summary><b>Ficha completa de GPS de Médias</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.259 | 1.259 | 1.259 |
| Operações por ano | 245 | 245 | 245 |
| Taxa de acerto | 22,8% | 22,8% | 22,8% |
| Payoff (ganho médio ÷ perda média) | 4,22 | 4,22 | 4,22 |
| Expectativa por operação (em R) | 0,187 | 0,187 | 0,187 |
| Fator de lucro | 1,25 | 1,25 | 1,25 |
| Pontos no período | 51.213 | 51.213 | 51.213 |
| Lucro com 1 contrato fixo | R\$ 10.243 | R\$ 10.243 | R\$ 10.243 |
| Capital final | R\$ 676.694 | R\$ 676.694 | R\$ 1.807.639 |
| Múltiplo do capital | 6,77× | 6,77× | 18,08× |
| Rentabilidade ao ano | +45,0% | +45,0% | +75,5% |
| Pior queda do período | -24,5% | -24,5% | -44,9% |
| Pior queda dentro de um ano | -24,5% | -24,5% | -44,4% |
| Cauda — pior em 1 de 20 anos | -41,8% | -41,8% | -67,9% |
| Maior tempo sem novo topo (dias) | 304 | 304 | 306 |
| Meses positivos | 63% | 63% | 63% |
| Sharpe | 1,13 | 1,13 | 1,08 |
| Sortino | 4,76 | 4,76 | 4,57 |
| Pregões para dobrar o capital | 348 | 348 | 312 |
| Contratos na 1ª operação | 17 | 17 | 35 |
| Maior lote | 127 | 127 | 688 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
