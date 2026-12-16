---
title: Vai na Onda
date: 2026-12-16
tags: [setup, win]
---

**Três velas seguidas para o mesmo lado, renovando a máxima (ou a mínima) do dia com volume acima da média: entra a favor da onda.**

🟡 promissor · Mini índice (WIN) · gráfico de 15 minutos · velas das 9h45 às 16h00

🎬 **Vídeo de origem:** [Arthur 777 – "achei um padrão bizarro no mini índice"](https://youtu.be/5JZC82O-0Nc) · testado de forma independente nos nossos dados em 11/12/2026 · página gerada em 16/12/2026 18:44 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 305.927** arriscando **1% do capital** por operação (+24% ao ano · pior queda −27% · cauda −31%)
> - **R\$ 688.692** arriscando **2% do capital** por operação (+46% ao ano · pior queda −50% · cauda −55%)
>
> - **R\$ 184.081** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **29 operações** · acerto 34% · **+0,20R por operação** (no teste 2024 →: +0,18R) · líquido +4.304 pts (R\$ 861 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/vai-na-onda_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Sequência** | **3 velas positivas** seguidas | **3 velas negativas** seguidas |
| **2. Extremo do dia** | a última **renova a máxima do dia** | a última **renova a mínima do dia** |
| **3. Volume** | volume da última **acima da média exponencial de 10** do volume | igual |
| **Entrada** | compra a mercado na abertura da vela seguinte | vende a mercado na abertura da vela seguinte |
| **Stop · alvo** | 400 · 400 pts no vídeo → em ATR aqui | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,21 / 1,03**), a mesma que a bateria testou em 11/12/2026. Os valores em pontos usam o ATR de 3.913 pts e o preço de 166.600 do último dado (16/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 9h45 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,206 ATR · ≈ 805 pts hoje |
| **Alvo** | 1,029 ATR · ≈ 4.026 pts hoje (5,0× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,21 / 1,03** — stop 0,206 ATR · alvo 1,029 ATR (5,0× o stop); hoje ≈ 805 pts de stop e 4.026 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 3.913 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,21 / 1,03** (principal) | stop 0,206 ATR · alvo 1,029 ATR (5,0× o stop) | 35% · 2,07 | +4,7 → +64,4 | +30,9% | −18,7% |
| **como no vídeo (todos os dias)** | stop 400 · alvo 400 pts | 52% · 0,94 | −16,1 → +24,4 | +16,3% | −20,0% |
| **sem as sextas (vídeo)** | stop 400 · alvo 400 pts | 52% · 0,93 | −13,2 → +19,8 | +14,5% | −18,7% |
| **até 17h00** | stop 400 · alvo 400 pts | 53% · 0,94 | −8,1 → +23,5 | +19,1% | −17,0% |
| **alvo 800** | stop 400 · alvo 800 pts | 39% · 1,64 | −10,7 → +30,2 | +18,8% | −20,8% |
| **alvo 2.000** | stop 400 · alvo 2.000 pts | 33% · 2,22 | −0,5 → +56,0 | +28,7% | −17,7% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,21 / 1,03

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 556 | 655 | 1.211 |
| Operações por mês | 20,6 | 18,2 | 19,2 |
| Taxa de acerto | 32,9% | 37,4% | 35,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 4% / 62% / 35% | 5% / 56% / 39% | 5% / 59% / 37% |
| Stop típico | 402 pts | 395 pts | 399 pts |
| Ganho médio · perda média | +864 · −417 pts | +927 · −451 pts | +900 · −435 pts |
| Payoff (ganho médio ÷ perda média) | 2,07 | 2,06 | 2,07 |
| Fator de lucro (total ganho ÷ total perdido) | 1,02 | 1,23 | 1,13 |
| Resultado médio por operação | +4,7 pts (+19,7 sem custo) | +64,4 pts (+79,4 sem custo) | +37,0 pts (+52,0 sem custo) |
| **Lucro líquido** | **+2.606 pts · R\$ 521** | **+42.203 pts · R\$ 8.441** | **+44.809 pts · R\$ 8.962** |
| Pior queda (drawdown) | −13.413 pts · −R\$ 2.683 | −10.155 pts · −R\$ 2.031 | −13.413 pts · −R\$ 2.683 |
| Maior sequência de perdas | 11 seguidas | 12 seguidas | 12 seguidas |
| Compras: acerto · lucro | 33% · +861 pts | 38% · +10.585 pts | 36% · +11.447 pts |
| Vendas: acerto · lucro | 33% · +1.744 pts | 37% · +31.618 pts | 35% · +33.362 pts |

### Versão como no vídeo (todos os dias)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 822 | 968 | 1.790 |
| Operações por mês | 30,4 | 26,9 | 28,4 |
| Taxa de acerto | 49,5% | 54,8% | 52,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 47% / 47% / 6% | 52% / 42% / 6% | 50% / 44% / 6% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +373 · −397 pts | +371 · −395 pts | +372 · −396 pts |
| Payoff (ganho médio ÷ perda média) | 0,94 | 0,94 | 0,94 |
| Fator de lucro (total ganho ÷ total perdido) | 0,92 | 1,14 | 1,03 |
| Resultado médio por operação | −16,1 pts (−1,1 sem custo) | +24,4 pts (+39,4 sem custo) | +5,8 pts (+20,8 sem custo) |
| **Lucro líquido** | **−13.205 pts · −R\$ 2.641** | **+23.595 pts · R\$ 4.719** | **+10.390 pts · R\$ 2.078** |
| Pior queda (drawdown) | −19.185 pts · −R\$ 3.837 | −6.560 pts · −R\$ 1.312 | −19.305 pts · −R\$ 3.861 |
| Maior sequência de perdas | 7 seguidas | 8 seguidas | 8 seguidas |
| Compras: acerto · lucro | 49% · −6.800 pts | 58% · +22.175 pts | 54% · +15.375 pts |
| Vendas: acerto · lucro | 50% · −6.405 pts | 52% · +1.420 pts | 51% · −4.985 pts |

### Versão sem as sextas (vídeo)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 646 | 767 | 1.413 |
| Operações por mês | 23,9 | 21,3 | 22,4 |
| Taxa de acerto | 50,0% | 54,2% | 52,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 47% / 47% / 6% | 51% / 42% / 7% | 49% / 44% / 6% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +371 · −397 pts | +370 · −395 pts | +371 · −396 pts |
| Payoff (ganho médio ÷ perda média) | 0,93 | 0,94 | 0,93 |
| Fator de lucro (total ganho ÷ total perdido) | 0,93 | 1,11 | 1,02 |
| Resultado médio por operação | −13,2 pts (+1,8 sem custo) | +19,8 pts (+34,8 sem custo) | +4,7 pts (+19,7 sem custo) |
| **Lucro líquido** | **−8.550 pts · −R\$ 1.710** | **+15.215 pts · R\$ 3.043** | **+6.665 pts · R\$ 1.333** |
| Pior queda (drawdown) | −17.930 pts · −R\$ 3.586 | −6.820 pts · −R\$ 1.364 | −17.930 pts · −R\$ 3.586 |
| Maior sequência de perdas | 8 seguidas | 8 seguidas | 8 seguidas |
| Compras: acerto · lucro | 50% · −3.490 pts | 59% · +19.385 pts | 55% · +15.895 pts |
| Vendas: acerto · lucro | 50% · −5.060 pts | 50% · −4.170 pts | 50% · −9.230 pts |

### Versão até 17h00

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 882 | 1.021 | 1.903 |
| Operações por mês | 32,7 | 28,4 | 30,2 |
| Taxa de acerto | 50,6% | 54,8% | 52,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 47% / 45% / 8% | 51% / 41% / 9% | 49% / 43% / 8% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +367 · −392 pts | +366 · −391 pts | +366 · −391 pts |
| Payoff (ganho médio ÷ perda média) | 0,94 | 0,94 | 0,94 |
| Fator de lucro (total ganho ÷ total perdido) | 0,96 | 1,13 | 1,05 |
| Resultado médio por operação | −8,1 pts (+6,9 sem custo) | +23,5 pts (+38,5 sem custo) | +8,9 pts (+23,9 sem custo) |
| **Lucro líquido** | **−7.120 pts · −R\$ 1.424** | **+24.030 pts · R\$ 4.806** | **+16.910 pts · R\$ 3.382** |
| Pior queda (drawdown) | −16.320 pts · −R\$ 3.264 | −7.135 pts · −R\$ 1.427 | −16.320 pts · −R\$ 3.264 |
| Maior sequência de perdas | 7 seguidas | 8 seguidas | 8 seguidas |
| Compras: acerto · lucro | 50% · −5.785 pts | 58% · +22.390 pts | 54% · +16.605 pts |
| Vendas: acerto · lucro | 51% · −1.335 pts | 52% · +1.640 pts | 51% · +305 pts |

### Versão alvo 800

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 664 | 802 | 1.466 |
| Operações por mês | 24,6 | 22,3 | 23,3 |
| Taxa de acerto | 37,2% | 40,4% | 38,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 25% / 58% / 17% | 30% / 54% / 16% | 27% / 56% / 17% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +640 · −396 pts | +654 · −393 pts | +648 · −394 pts |
| Payoff (ganho médio ÷ perda média) | 1,62 | 1,67 | 1,64 |
| Fator de lucro (total ganho ÷ total perdido) | 0,96 | 1,13 | 1,05 |
| Resultado médio por operação | −10,7 pts (+4,3 sem custo) | +30,2 pts (+45,2 sem custo) | +11,6 pts (+26,6 sem custo) |
| **Lucro líquido** | **−7.130 pts · −R\$ 1.426** | **+24.205 pts · R\$ 4.841** | **+17.075 pts · R\$ 3.415** |
| Pior queda (drawdown) | −17.925 pts · −R\$ 3.585 | −7.810 pts · −R\$ 1.562 | −17.925 pts · −R\$ 3.585 |
| Maior sequência de perdas | 11 seguidas | 11 seguidas | 11 seguidas |
| Compras: acerto · lucro | 39% · +2.105 pts | 42% · +15.955 pts | 41% · +18.060 pts |
| Vendas: acerto · lucro | 35% · −9.235 pts | 39% · +8.250 pts | 37% · −985 pts |

### Versão alvo 2.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 584 | 680 | 1.264 |
| Operações por mês | 21,6 | 18,9 | 20,1 |
| Taxa de acerto | 31,5% | 35,1% | 33,5% |
| Bateram o alvo / o stop / zeraram no fim do dia | 4% / 63% / 33% | 6% / 59% / 35% | 5% / 61% / 34% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +852 · −393 pts | +881 · −391 pts | +868 · −392 pts |
| Payoff (ganho médio ÷ perda média) | 2,17 | 2,25 | 2,22 |
| Fator de lucro (total ganho ÷ total perdido) | 1,00 | 1,22 | 1,11 |
| Resultado médio por operação | −0,5 pts (+14,5 sem custo) | +56,0 pts (+71,0 sem custo) | +29,9 pts (+44,9 sem custo) |
| **Lucro líquido** | **−265 pts · −R\$ 53** | **+38.070 pts · R\$ 7.614** | **+37.805 pts · R\$ 7.561** |
| Pior queda (drawdown) | −14.825 pts · −R\$ 2.965 | −8.635 pts · −R\$ 1.727 | −14.825 pts · −R\$ 2.965 |
| Maior sequência de perdas | 11 seguidas | 16 seguidas | 16 seguidas |
| Compras: acerto · lucro | 33% · +3.345 pts | 36% · +10.495 pts | 34% · +13.840 pts |
| Vendas: acerto · lucro | 31% · −3.610 pts | 35% · +27.575 pts | 33% · +23.965 pts |

![Pontos acumulados com 1 contrato](setups/img/vai-na-onda_pontos.png)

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
| **ATR 0,21 / 1,03** | **R\$ 39.212** · +30,9% | −18,7% | 23,8% · 0,74 | 56% · 55% | −9,5% · +27,4% |
| **como no vídeo (todos os dias)** | **R\$ 21.503** · +16,3% | −20,0% | 15,1% · 0,28 | 40% · 55% | −8,6% · +11,4% |
| **sem as sextas (vídeo)** | **R\$ 19.865** · +14,5% | −18,7% | 13,3% · 0,18 | 45% · 50% | −9,9% · +9,7% |
| **até 17h00** | **R\$ 24.242** · +19,1% | −17,0% | 15,4% · 0,43 | 50% · 52% | −7,4% · +13,1% |
| **alvo 800** | **R\$ 23.981** · +18,8% | −20,8% | 18,8% · 0,37 | 48% · 55% | −8,9% · +13,6% |
| **alvo 2.000** | **R\$ 36.032** · +28,7% | −17,7% | 21,9% · 0,71 | 56% · 56% | −12,2% · +25,3% |
| **risco 1%** | **R\$ 57.041** · +40,9% | −19,8% | 25,9% · 0,99 | 63% · 56% | −10,6% · +24,1% |
| **pura** | **R\$ 21.267** · +16,0% | −25,8% | 23,8% · 0,24 | 45% · 50% | −10,3% · +25,8% |
| **CDI** | **R\$ 18.444** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.501** · +9,0% | −22,3% | 18,8% · −0,09 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/vai-na-onda_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,21 / 1,03** | −3,9% | +5,0% | +26,9% | +62,1% | +22,7% | +53,9% | **+292,1%** (+30,9% · R\$ 39.212) |
| **como no vídeo (todos os dias)** | −5,4% | +1,2% | +0,7% | +30,2% | +34,6% | +27,2% | **+115,0%** (+16,3% · R\$ 21.503) |
| **sem as sextas (vídeo)** | −9,3% | +6,3% | +8,6% | +18,3% | +26,3% | +27,1% | **+98,6%** (+14,5% · R\$ 19.865) |
| **até 17h00** | −4,6% | +2,3% | +10,6% | +29,3% | +35,0% | +28,8% | **+142,4%** (+19,1% · R\$ 24.242) |
| **alvo 800** | −1,3% | −3,7% | +13,6% | +46,0% | +28,2% | +18,7% | **+139,8%** (+18,8% · R\$ 23.981) |
| **alvo 2.000** | −13,8% | +17,1% | +24,3% | +60,5% | +34,8% | +32,6% | **+260,3%** (+28,7% · R\$ 36.032) |
| **risco 1%** | −3,7% | +8,2% | +36,6% | +97,1% | +36,3% | +49,2% | **+470,4%** (+40,9% · R\$ 57.041) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,4% | **+84,4%** (+12,8% · R\$ 18.444) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +1,5% | **+55,0%** (+9,0% · R\$ 15.501) |
| *Quem ganhou* | *CDI* | *alvo 2.000* | *risco 1%* | *risco 1%* | *risco 1%* | *ATR 0,21 / 1,03* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 16/12/2026.

![Retorno por ano](setups/img/vai-na-onda_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,21 / 1,03 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | −8,9% | −8,4% | +0,6% | −3,4% |
> | dez/2021 | +5,5% | +5,1% | +0,7% | +2,9% |
> | jan/2022 | −0,7% | −0,7% | +0,7% | +7,0% |
> | fev/2022 | +1,1% | +2,0% | +0,8% | +0,9% |
> | mar/2022 | +9,0% | +10,8% | +0,9% | +6,1% |
> | abr/2022 | −2,0% | −3,4% | +0,8% | −10,1% |
> | mai/2022 | +0,4% | +1,3% | +1,0% | +3,2% |
> | jun/2022 | +0,1% | −0,2% | +1,0% | −11,5% |
> | jul/2022 | −5,0% | −6,9% | +1,0% | +4,7% |
> | ago/2022 | +10,3% | +12,6% | +1,2% | +6,2% |
> | set/2022 | −3,0% | −2,9% | +1,1% | +0,5% |
> | out/2022 | −1,5% | −0,9% | +1,0% | +5,5% |
> | nov/2022 | +4,5% | +3,6% | +1,0% | −3,1% |
> | dez/2022 | −6,8% | −5,5% | +1,1% | −2,4% |
> | jan/2023 | +7,2% | +7,3% | +1,1% | +3,4% |
> | fev/2023 | −9,5% | −10,6% | +0,9% | −7,5% |
> | mar/2023 | −3,7% | −4,3% | +1,2% | −2,9% |
> | abr/2023 | +1,4% | +1,7% | +0,9% | +2,5% |
> | mai/2023 | +1,7% | +1,7% | +1,1% | +3,7% |
> | jun/2023 | +7,4% | +10,4% | +1,1% | +9,0% |
> | jul/2023 | −1,7% | −2,1% | +1,1% | +3,3% |
> | ago/2023 | +5,6% | +6,8% | +1,1% | −5,1% |
> | set/2023 | −3,5% | −5,8% | +1,0% | +0,7% |
> | out/2023 | +6,1% | +8,1% | +1,0% | −2,9% |
> | nov/2023 | +5,7% | +6,8% | +0,9% | +12,5% |
> | dez/2023 | +8,9% | +14,6% | +0,9% | +5,4% |
> | jan/2024 | +4,0% | +5,3% | +1,0% | −4,8% |
> | fev/2024 | +2,8% | +3,8% | +0,8% | +1,0% |
> | mar/2024 | −1,3% | −2,7% | +0,8% | −0,7% |
> | abr/2024 | +5,2% | +7,0% | +0,9% | −1,7% |
> | mai/2024 | +0,8% | +1,2% | +0,8% | −3,0% |
> | jun/2024 | +0,5% | −0,4% | +0,8% | +1,5% |
> | jul/2024 | +7,1% | +14,0% | +0,9% | +3,0% |
> | ago/2024 | +3,4% | +5,0% | +0,9% | +6,5% |
> | set/2024 | +10,5% | +15,9% | +0,8% | −3,1% |
> | out/2024 | +0,6% | +1,1% | +0,9% | −1,6% |
> | nov/2024 | +5,7% | +8,8% | +0,8% | −3,1% |
> | dez/2024 | +10,7% | +12,6% | +0,8% | −4,3% |
> | jan/2025 | +8,5% | +11,4% | +1,0% | +4,9% |
> | fev/2025 | +5,4% | +7,1% | +1,0% | −2,6% |
> | mar/2025 | +1,4% | +2,3% | +1,0% | +6,1% |
> | abr/2025 | −7,0% | −4,8% | +1,1% | +3,7% |
> | mai/2025 | +8,2% | +10,4% | +1,1% | +1,5% |
> | jun/2025 | +2,0% | +2,6% | +1,1% | +1,3% |
> | jul/2025 | −1,4% | −1,8% | +1,3% | −4,2% |
> | ago/2025 | +1,5% | +1,5% | +1,2% | +6,3% |
> | set/2025 | +2,8% | +3,8% | +1,2% | +3,4% |
> | out/2025 | −0,0% | −0,3% | +1,3% | +2,3% |
> | nov/2025 | −1,9% | −2,4% | +1,1% | +6,4% |
> | dez/2025 | +2,2% | +2,8% | +1,1% | +1,3% |
> | jan/2026 | +0,9% | +3,2% | +1,2% | +12,6% |
> | fev/2026 | +3,9% | +2,9% | +1,0% | +4,1% |
> | mar/2026 | +15,5% | +9,6% | +1,2% | −0,7% |
> | abr/2026 | +5,0% | +5,2% | +1,1% | −0,1% |
> | mai/2026 | −4,6% | −3,5% | +1,1% | −7,2% |
> | jun/2026 | −2,7% | −1,7% | +1,1% | −1,0% |
> | jul/2026 | +27,4% | +24,1% | +1,2% | +3,5% |
> | ago/2026 | +1,7% | +1,6% | +1,1% | −0,3% |
> | set/2026 | +1,0% | +0,8% | +1,1% | +5,0% |
> | out/2026 | −6,5% | −4,3% | +1,1% | −9,9% |
> | nov/2026 | +8,4% | +5,8% | +1,0% | +6,2% |
> | dez/2026 | −1,6% | −0,3% | +0,6% | −8,3% |
> | **Acumulado** | **+292,1%** | **+470,4%** | **+84,4%** | **+55,0%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,21 / 1,03** | +44% ao ano · queda −41% | +31% ao ano · queda −19% | +22% ao ano · queda −9% | +18% ao ano · queda −4% |
| **como no vídeo (todos os dias)** | +17% ao ano · queda −47% | +16% ao ano · queda −20% | +15% ao ano · queda −7% | +14% ao ano · queda −2% |
| **sem as sextas (vídeo)** | +14% ao ano · queda −44% | +14% ao ano · queda −19% | +14% ao ano · queda −8% | +13% ao ano · queda −3% |
| **até 17h00** | +23% ao ano · queda −42% | +19% ao ano · queda −17% | +16% ao ano · queda −6% | +15% ao ano · queda −2% |
| **alvo 800** | +21% ao ano · queda −47% | +19% ao ano · queda −21% | +16% ao ano · queda −6% | +15% ao ano · queda −2% |
| **alvo 2.000** | +40% ao ano · queda −38% | +29% ao ano · queda −18% | +21% ao ano · queda −8% | +17% ao ano · queda −3% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 11/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1786 operações, 53% de acerto e fator de lucro 1,13. O vídeo mostra: ~3.078 operações · 54% de acerto · fator de lucro 1,22 · payoff 1,01 (desde 2016, sem as sextas, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,03R por operação no treino (p 0,261) e +0,18R no teste (p 0,000). |
| **É sorte de parâmetro?** | 6 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (−0,05 a +0,24R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,03 → +0,18R · sem o volume: +0,02 → +0,13R · sem renovar o extremo do dia: +0,07 → +0,10R · 2 velas em vez de 3: +0,01 → +0,12R · 4 velas em vez de 3: +0,04 → +0,20R · volume com média de 20: +0,01 → +0,15R · sem o horário (velas das 9h00 às 17h30): +0,05 → +0,12R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,03 → +0,18R · 25 pts: +0,01 → +0,16R · 30 pts: −0,00 → +0,15R (treino → teste). |

### O que falta para virar ✅ aprovado

*Conta da bateria de 11/12/2026, refeita toda sexta à noite com os dados novos. Para subir de nível a regra exige passar com folga, para o veredito não mudar toda semana por oscilação.*

| Exigência | Hoje | Precisa | Situação |
|---|---|---|---|
| Resultado no treino (2021–2023) | +0,03R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no treino | p 0,261 | p abaixo de 0,08 | ❌ não cumpre |
| Resultado no teste (2024 em diante) | +0,18R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no teste | p abaixo de 0,001 | p abaixo de 0,04 | ✅ cumpre |
| Parâmetros vizinhos que ganham | 6 de 12 | pelo menos 8 de 12 | ❌ não cumpre |

*p = chance de entradas ao acaso, nos mesmos horários, renderem igual ou mais que o setup.*

**Pela porta original, este setup não vira aprovado.** O que o barra é o treino (2021–2023), que não recebe dado novo: nenhum pregão futuro muda o resultado dele. Já o p do treino é medido por sorteio, mas desde 03/12/2026 cada bloco tem semente própria e 180 mil entradas sorteadas: com o treino igual, o p sai igual de uma bateria para outra, e o veredito pelo treino não muda sozinho. A promoção continua exigindo folga. O caminho que não depende do treino é a segunda porta, logo abaixo. O teste, que é a parte que cresce a cada pregão, ele já cumpre.

Leitura: fraco no treino e forte no teste é o contrário do setup ajustado demais ao passado, mas a regra existe para não promover ninguém por um período só. Quem opera um promissor assim aposta que o teste continua valendo — o risco é de quem opera.

**A segunda porta: o resultado ao vivo.** Desde 03/12/2026 cada operação nova deste setup conta para uma aprovação que não depende do treino. A regra foi fixada antes de existir o dado: resultado positivo depois do custo, pelo menos 50 operações, p abaixo de 0,04 contra o acaso, e a mesma vizinhança da tabela acima. Quem passa recebe o selo **aprovado, confirmado ao vivo**.

| Exigência ao vivo | Hoje | Precisa | Situação |
|---|---|---|---|
| Operações desde 03/12/2026 | 9 | pelo menos 50 | ❌ ainda não |
| Resultado ao vivo | −0,63R por operação | acima de zero | ❌ ainda não |
| Ganha do acaso ao vivo | p 0,716 | p abaixo de 0,04 | ❌ ainda não |

*Operações e resultado são contados todo dia, até a última operação registrada (16/12/2026 16:00); o p é medido na bateria semanal, de sexta à noite (a última foi em 11/12/2026). Se a versão principal do setup mudar, a contagem recomeça. Poucas operações não provam nada: por isso o mínimo é alto e o prazo é de meses. O risco é de quem opera.*

**O que o tiraria do site:** chance de sorte no teste acima de 0,12 (hoje abaixo de 0,001), resultado do teste negativo, ou menos da metade dos vizinhos ganhando (hoje 6 de 12).

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,21 / 1,03 foi de −R\$ 2.683 por contrato (começou em abr/2022, recuperada em dez/2023); 12 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,21 / 1,03 + CDI ficou abaixo do CDI em 44% dos meses. O resultado aparece no ano.
- **Anos negativos:** 2021, 2022.
- **Acerto de ~36%:** a maioria das operações dá stop; sequências de stops são normais.
- **Poucos anos de dados** (desde out/2021) e **sem imposto** (day trade paga 20% sobre o lucro).

## Como o teste foi feito

- **Dados:** WIN\$N em velas de 1 minuto do MetaTrader 5, de 25/10/2021 a 16/12/2026, com os saltos das rolagens ajustados para os indicadores; resultados em **pontos reais** do contrato de cada época.
- **Execução realista:** cada operação acompanhada minuto a minuto; stop e alvo no mesmo minuto contam como **stop**; se o preço abriu além do stop, a saída foi no preço da abertura.
- **Custo:** 15 pontos por operação. **CDI:** série diária do Banco Central. **Ibovespa:** fechamento diário, comprado o período todo.
- **Os parâmetros vieram prontos do vídeo**; o período de 2024 em diante serviu como prova.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*

<!-- FICHA-COMPLETA-INICIO -->

## Todas as medidas

Os três modos de risco lado a lado. **dividido** é 1% repartido entre os setups da carteira; **1%** e **2%** são por operação, independentemente de quantos setups você opera.


<details>
<summary><b>Ficha completa de Vai na Onda</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.211 | 1.211 | 1.211 |
| Operações por ano | 236 | 236 | 236 |
| Taxa de acerto | 35,3% | 35,3% | 35,3% |
| Payoff (ganho médio ÷ perda média) | 2,15 | 2,15 | 2,15 |
| Expectativa por operação (em R) | 0,107 | 0,107 | 0,107 |
| Fator de lucro | 1,18 | 1,18 | 1,18 |
| Pontos no período | 44.809 | 44.809 | 44.809 |
| Lucro com 1 contrato fixo | R\$ 8.962 | R\$ 8.962 | R\$ 8.962 |
| Capital final | R\$ 305.927 | R\$ 305.927 | R\$ 688.692 |
| Múltiplo do capital | 3,06× | 3,06× | 6,89× |
| Rentabilidade ao ano | +24,3% | +24,3% | +45,6% |
| Pior queda do período | -27,1% | -27,1% | -50,3% |
| Pior queda dentro de um ano | -19,3% | -19,3% | -36,6% |
| Cauda — pior em 1 de 20 anos | -31,4% | -31,4% | -54,6% |
| Maior tempo sem novo topo (dias) | 617 | 617 | 639 |
| Meses positivos | 62% | 62% | 62% |
| Sharpe | 1,00 | 1,00 | 1,00 |
| Sortino | 3,08 | 3,08 | 3,08 |
| Pregões para dobrar o capital | 798 | 798 | 712 |
| Contratos na 1ª operação | 9 | 9 | 18 |
| Maior lote | 36 | 36 | 143 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
