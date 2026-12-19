---
title: Vai na Onda
date: 2026-12-18
tags: [setup, win]
---

**Três velas seguidas para o mesmo lado, renovando a máxima (ou a mínima) do dia com volume acima da média: entra a favor da onda.**

🟡 promissor · Mini índice (WIN) · gráfico de 15 minutos · velas das 9h45 às 16h00

🎬 **Vídeo de origem:** [Arthur 777 – "achei um padrão bizarro no mini índice"](https://youtu.be/5JZC82O-0Nc) · testado de forma independente nos nossos dados em 18/12/2026 · página gerada em 18/12/2026 21:49 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 300.087** arriscando **1% do capital** por operação (+24% ao ano · pior queda −26% · cauda −33%)
> - **R\$ 657.039** arriscando **2% do capital** por operação (+44% ao ano · pior queda −50% · cauda −57%)
>
> - **R\$ 184.268** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **31 operações** · acerto 32% · **+0,13R por operação** (no teste 2024 →: +0,17R) · líquido +2.882 pts (R\$ 576 por contrato)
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

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,21 / 1,03**), a mesma que a bateria testou em 18/12/2026. Os valores em pontos usam o ATR de 2.900 pts e o preço de 168.005 do último dado (18/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 9h45 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,206 ATR · ≈ 597 pts hoje |
| **Alvo** | 1,029 ATR · ≈ 2.984 pts hoje (5,0× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,21 / 1,03** — stop 0,206 ATR · alvo 1,029 ATR (5,0× o stop); hoje ≈ 597 pts de stop e 2.984 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 2.900 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,21 / 1,03** (principal) | stop 0,206 ATR · alvo 1,029 ATR (5,0× o stop) | 35% · 2,07 | +5,5 → +61,8 | +30,3% | −18,7% |
| **como no vídeo (todos os dias)** | stop 400 · alvo 400 pts | 52% · 0,94 | −16,3 → +18,9 | +13,8% | −18,9% |
| **sem as sextas (vídeo)** | stop 400 · alvo 400 pts | 52% · 0,93 | −12,9 → +13,9 | +12,6% | −17,6% |
| **até 17h00** | stop 400 · alvo 400 pts | 53% · 0,93 | −8,2 → +18,3 | +16,6% | −15,8% |
| **alvo 800** | stop 400 · alvo 800 pts | 39% · 1,64 | −11,7 → +29,6 | +18,3% | −21,8% |
| **alvo 2.000** | stop 400 · alvo 2.000 pts | 33% · 2,22 | −1,6 → +54,6 | +28,0% | −17,7% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,21 / 1,03

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 555 | 657 | 1.212 |
| Operações por mês | 20,6 | 18,2 | 19,2 |
| Taxa de acerto | 33,0% | 37,3% | 35,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 4% / 61% / 35% | 5% / 56% / 39% | 4% / 59% / 37% |
| Stop típico | 402 pts | 395 pts | 399 pts |
| Ganho médio · perda média | +864 · −417 pts | +926 · −452 pts | +899 · −435 pts |
| Payoff (ganho médio ÷ perda média) | 2,07 | 2,05 | 2,07 |
| Fator de lucro (total ganho ÷ total perdido) | 1,02 | 1,22 | 1,13 |
| Resultado médio por operação | +5,5 pts (+20,5 sem custo) | +61,8 pts (+76,8 sem custo) | +36,0 pts (+51,0 sem custo) |
| **Lucro líquido** | **+3.067 pts · R\$ 613** | **+40.576 pts · R\$ 8.115** | **+43.643 pts · R\$ 8.729** |
| Pior queda (drawdown) | −12.952 pts · −R\$ 2.590 | −10.155 pts · −R\$ 2.031 | −12.952 pts · −R\$ 2.590 |
| Maior sequência de perdas | 11 seguidas | 12 seguidas | 12 seguidas |
| Compras: acerto · lucro | 33% · +861 pts | 38% · +9.874 pts | 36% · +10.736 pts |
| Vendas: acerto · lucro | 33% · +2.205 pts | 37% · +30.702 pts | 35% · +32.907 pts |

### Versão como no vídeo (todos os dias)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 817 | 967 | 1.784 |
| Operações por mês | 30,3 | 26,9 | 28,3 |
| Taxa de acerto | 49,6% | 54,1% | 52,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 47% / 47% / 6% | 51% / 42% / 6% | 49% / 45% / 6% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +372 · −398 pts | +371 · −396 pts | +372 · −397 pts |
| Payoff (ganho médio ÷ perda média) | 0,93 | 0,94 | 0,94 |
| Fator de lucro (total ganho ÷ total perdido) | 0,92 | 1,10 | 1,01 |
| Resultado médio por operação | −16,3 pts (−1,3 sem custo) | +18,9 pts (+33,9 sem custo) | +2,8 pts (+17,8 sem custo) |
| **Lucro líquido** | **−13.290 pts · −R\$ 2.658** | **+18.260 pts · R\$ 3.652** | **+4.970 pts · R\$ 994** |
| Pior queda (drawdown) | −19.155 pts · −R\$ 3.831 | −6.945 pts · −R\$ 1.389 | −19.665 pts · −R\$ 3.933 |
| Maior sequência de perdas | 7 seguidas | 8 seguidas | 8 seguidas |
| Compras: acerto · lucro | 50% · −6.530 pts | 58% · +19.775 pts | 54% · +13.245 pts |
| Vendas: acerto · lucro | 49% · −6.760 pts | 51% · −1.515 pts | 50% · −8.275 pts |

### Versão sem as sextas (vídeo)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 642 | 767 | 1.409 |
| Operações por mês | 23,8 | 21,3 | 22,4 |
| Taxa de acerto | 50,2% | 53,5% | 52,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 47% / 47% / 6% | 51% / 43% / 7% | 49% / 45% / 7% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +370 · −399 pts | +370 · −395 pts | +370 · −397 pts |
| Payoff (ganho médio ÷ perda média) | 0,93 | 0,94 | 0,93 |
| Fator de lucro (total ganho ÷ total perdido) | 0,94 | 1,08 | 1,01 |
| Resultado médio por operação | −12,9 pts (+2,1 sem custo) | +13,9 pts (+28,9 sem custo) | +1,7 pts (+16,7 sem custo) |
| **Lucro líquido** | **−8.250 pts · −R\$ 1.650** | **+10.670 pts · R\$ 2.134** | **+2.420 pts · R\$ 484** |
| Pior queda (drawdown) | −17.245 pts · −R\$ 3.449 | −7.205 pts · −R\$ 1.441 | −17.245 pts · −R\$ 3.449 |
| Maior sequência de perdas | 8 seguidas | 8 seguidas | 8 seguidas |
| Compras: acerto · lucro | 50% · −3.220 pts | 58% · +17.785 pts | 55% · +14.565 pts |
| Vendas: acerto · lucro | 50% · −5.030 pts | 49% · −7.115 pts | 49% · −12.145 pts |

### Versão até 17h00

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 877 | 1.020 | 1.897 |
| Operações por mês | 32,5 | 28,3 | 30,1 |
| Taxa de acerto | 50,6% | 54,1% | 52,5% |
| Bateram o alvo / o stop / zeraram no fim do dia | 47% / 45% / 8% | 50% / 41% / 9% | 48% / 43% / 8% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +366 · −392 pts | +366 · −392 pts | +366 · −392 pts |
| Payoff (ganho médio ÷ perda média) | 0,93 | 0,93 | 0,93 |
| Fator de lucro (total ganho ÷ total perdido) | 0,96 | 1,10 | 1,03 |
| Resultado médio por operação | −8,2 pts (+6,8 sem custo) | +18,3 pts (+33,3 sem custo) | +6,1 pts (+21,1 sem custo) |
| **Lucro líquido** | **−7.205 pts · −R\$ 1.441** | **+18.695 pts · R\$ 3.739** | **+11.490 pts · R\$ 2.298** |
| Pior queda (drawdown) | −16.020 pts · −R\$ 3.204 | −7.285 pts · −R\$ 1.457 | −16.020 pts · −R\$ 3.204 |
| Maior sequência de perdas | 7 seguidas | 8 seguidas | 8 seguidas |
| Compras: acerto · lucro | 50% · −5.515 pts | 58% · +19.990 pts | 54% · +14.475 pts |
| Vendas: acerto · lucro | 51% · −1.690 pts | 51% · −1.295 pts | 51% · −2.985 pts |

### Versão alvo 800

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 664 | 802 | 1.466 |
| Operações por mês | 24,6 | 22,3 | 23,3 |
| Taxa de acerto | 37,0% | 40,4% | 38,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 25% / 59% / 17% | 29% / 54% / 16% | 27% / 56% / 17% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +641 · −396 pts | +653 · −393 pts | +648 · −394 pts |
| Payoff (ganho médio ÷ perda média) | 1,62 | 1,66 | 1,64 |
| Fator de lucro (total ganho ÷ total perdido) | 0,95 | 1,13 | 1,05 |
| Resultado médio por operação | −11,7 pts (+3,3 sem custo) | +29,6 pts (+44,6 sem custo) | +10,9 pts (+25,9 sem custo) |
| **Lucro líquido** | **−7.775 pts · −R\$ 1.555** | **+23.735 pts · R\$ 4.747** | **+15.960 pts · R\$ 3.192** |
| Pior queda (drawdown) | −18.570 pts · −R\$ 3.714 | −7.395 pts · −R\$ 1.479 | −18.570 pts · −R\$ 3.714 |
| Maior sequência de perdas | 11 seguidas | 11 seguidas | 11 seguidas |
| Compras: acerto · lucro | 39% · +2.105 pts | 42% · +15.485 pts | 41% · +17.590 pts |
| Vendas: acerto · lucro | 35% · −9.880 pts | 39% · +8.250 pts | 37% · −1.630 pts |

### Versão alvo 2.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 584 | 682 | 1.266 |
| Operações por mês | 21,6 | 18,9 | 20,1 |
| Taxa de acerto | 31,3% | 35,0% | 33,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 4% / 63% / 33% | 6% / 59% / 35% | 5% / 61% / 34% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +856 · −393 pts | +881 · −391 pts | +870 · −392 pts |
| Payoff (ganho médio ÷ perda média) | 2,18 | 2,25 | 2,22 |
| Fator de lucro (total ganho ÷ total perdido) | 0,99 | 1,21 | 1,11 |
| Resultado médio por operação | −1,6 pts (+13,4 sem custo) | +54,6 pts (+69,6 sem custo) | +28,7 pts (+43,7 sem custo) |
| **Lucro líquido** | **−910 pts · −R\$ 182** | **+37.240 pts · R\$ 7.448** | **+36.330 pts · R\$ 7.266** |
| Pior queda (drawdown) | −15.470 pts · −R\$ 3.094 | −8.635 pts · −R\$ 1.727 | −15.470 pts · −R\$ 3.094 |
| Maior sequência de perdas | 11 seguidas | 16 seguidas | 16 seguidas |
| Compras: acerto · lucro | 33% · +3.345 pts | 36% · +10.080 pts | 34% · +13.425 pts |
| Vendas: acerto · lucro | 30% · −4.255 pts | 35% · +27.160 pts | 33% · +22.905 pts |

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
| **ATR 0,21 / 1,03** | **R\$ 38.323** · +30,3% | −18,7% | 23,8% · 0,72 | 58% · 55% | −9,5% · +27,4% |
| **como no vídeo (todos os dias)** | **R\$ 19.324** · +13,8% | −18,9% | 15,0% · 0,13 | 39% · 55% | −8,6% · +11,4% |
| **sem as sextas (vídeo)** | **R\$ 18.273** · +12,6% | −17,6% | 13,3% · 0,05 | 47% · 47% | −9,9% · +9,7% |
| **até 17h00** | **R\$ 21.787** · +16,6% | −15,8% | 15,3% · 0,29 | 47% · 52% | −7,4% · +13,1% |
| **alvo 800** | **R\$ 23.474** · +18,3% | −21,8% | 18,8% · 0,34 | 48% · 55% | −8,9% · +13,6% |
| **alvo 2.000** | **R\$ 35.015** · +28,0% | −17,7% | 21,9% · 0,68 | 56% · 56% | −12,2% · +25,3% |
| **risco 1%** | **R\$ 56.143** · +40,4% | −19,8% | 25,9% · 0,97 | 63% · 56% | −10,6% · +24,1% |
| **pura** | **R\$ 20.763** · +15,5% | −25,2% | 23,8% · 0,21 | 45% · 50% | −10,3% · +25,8% |
| **CDI** | **R\$ 18.463** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.638** · +9,2% | −22,3% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/vai-na-onda_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,21 / 1,03** | −3,9% | +6,0% | +26,9% | +61,5% | +22,7% | +49,6% | **+283,2%** (+30,3% · R\$ 38.323) |
| **como no vídeo (todos os dias)** | −4,6% | +1,0% | −0,0% | +25,8% | +31,5% | +21,3% | **+93,2%** (+13,8% · R\$ 19.324) |
| **sem as sextas (vídeo)** | −8,6% | +6,8% | +7,8% | +14,3% | +25,3% | +21,2% | **+82,7%** (+12,6% · R\$ 18.273) |
| **até 17h00** | −3,9% | +2,0% | +9,8% | +24,9% | +31,8% | +22,8% | **+117,9%** (+16,6% · R\$ 21.787) |
| **alvo 800** | −1,3% | −5,0% | +13,6% | +46,0% | +27,0% | +18,8% | **+134,7%** (+18,3% · R\$ 23.474) |
| **alvo 2.000** | −13,8% | +15,6% | +24,3% | +60,5% | +34,8% | +30,6% | **+250,2%** (+28,0% · R\$ 35.015) |
| **risco 1%** | −3,7% | +9,2% | +36,6% | +95,9% | +36,3% | +46,3% | **+461,4%** (+40,4% · R\$ 56.143) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *CDI* | *alvo 2.000* | *risco 1%* | *risco 1%* | *risco 1%* | *ATR 0,21 / 1,03* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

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
> | mai/2022 | +1,3% | +2,3% | +1,0% | +3,2% |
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
> | jan/2024 | +3,6% | +4,7% | +1,0% | −4,8% |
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
> | dez/2026 | −4,3% | −2,1% | +0,7% | −7,5% |
> | **Acumulado** | **+283,2%** | **+461,4%** | **+84,6%** | **+56,4%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,21 / 1,03** | +42% ao ano · queda −40% | +30% ao ano · queda −19% | +22% ao ano · queda −9% | +18% ao ano · queda −4% |
| **como no vídeo (todos os dias)** | +12% ao ano · queda −47% | +14% ao ano · queda −19% | +14% ao ano · queda −6% | +13% ao ano · queda −2% |
| **sem as sextas (vídeo)** | +10% ao ano · queda −43% | +13% ao ano · queda −18% | +13% ao ano · queda −7% | +13% ao ano · queda −3% |
| **até 17h00** | +18% ao ano · queda −41% | +17% ao ano · queda −16% | +15% ao ano · queda −6% | +14% ao ano · queda −2% |
| **alvo 800** | +20% ao ano · queda −49% | +18% ao ano · queda −22% | +16% ao ano · queda −6% | +15% ao ano · queda −2% |
| **alvo 2.000** | +39% ao ano · queda −40% | +28% ao ano · queda −18% | +21% ao ano · queda −8% | +17% ao ano · queda −3% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 18/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1784 operações, 52% de acerto e fator de lucro 1,10. O vídeo mostra: ~3.078 operações · 54% de acerto · fator de lucro 1,22 · payoff 1,01 (desde 2016, sem as sextas, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,04R por operação no treino (p 0,243) e +0,17R no teste (p 0,000). |
| **É sorte de parâmetro?** | 6 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (−0,06 a +0,23R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,04 → +0,17R · sem o volume: +0,02 → +0,13R · sem renovar o extremo do dia: +0,07 → +0,10R · 2 velas em vez de 3: +0,01 → +0,11R · 4 velas em vez de 3: +0,05 → +0,20R · volume com média de 20: +0,01 → +0,14R · sem o horário (velas das 9h00 às 17h30): +0,05 → +0,11R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,04 → +0,17R · 25 pts: +0,01 → +0,15R · 30 pts: −0,00 → +0,14R (treino → teste). |

### O que falta para virar ✅ aprovado

*Conta da bateria de 18/12/2026, refeita toda sexta à noite com os dados novos. Para subir de nível a regra exige passar com folga, para o veredito não mudar toda semana por oscilação.*

| Exigência | Hoje | Precisa | Situação |
|---|---|---|---|
| Resultado no treino (2021–2023) | +0,04R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no treino | p 0,243 | p abaixo de 0,08 | ❌ não cumpre |
| Resultado no teste (2024 em diante) | +0,17R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no teste | p abaixo de 0,001 | p abaixo de 0,04 | ✅ cumpre |
| Parâmetros vizinhos que ganham | 6 de 12 | pelo menos 8 de 12 | ❌ não cumpre |

*p = chance de entradas ao acaso, nos mesmos horários, renderem igual ou mais que o setup.*

**Pela porta original, este setup não vira aprovado.** O que o barra é o treino (2021–2023), que não recebe dado novo: nenhum pregão futuro muda o resultado dele. Já o p do treino é medido por sorteio, mas desde 03/12/2026 cada bloco tem semente própria e 180 mil entradas sorteadas: com o treino igual, o p sai igual de uma bateria para outra, e o veredito pelo treino não muda sozinho. A promoção continua exigindo folga. O caminho que não depende do treino é a segunda porta, logo abaixo. O teste, que é a parte que cresce a cada pregão, ele já cumpre.

Leitura: fraco no treino e forte no teste é o contrário do setup ajustado demais ao passado, mas a regra existe para não promover ninguém por um período só. Quem opera um promissor assim aposta que o teste continua valendo — o risco é de quem opera.

**A segunda porta: o resultado ao vivo.** Desde 03/12/2026 cada operação nova deste setup conta para uma aprovação que não depende do treino. A regra foi fixada antes de existir o dado: resultado positivo depois do custo, pelo menos 50 operações, p abaixo de 0,04 contra o acaso, e a mesma vizinhança da tabela acima. Quem passa recebe o selo **aprovado, confirmado ao vivo**.

| Exigência ao vivo | Hoje | Precisa | Situação |
|---|---|---|---|
| Operações desde 03/12/2026 | 11 | pelo menos 50 | ❌ ainda não |
| Resultado ao vivo | −0,70R por operação | acima de zero | ❌ ainda não |
| Ganha do acaso ao vivo | p 0,977 | p abaixo de 0,04 | ❌ ainda não |

*Operações e resultado são contados todo dia, até a última operação registrada (17/12/2026 11:45); o p é medido na bateria semanal, de sexta à noite (a última foi em 18/12/2026). Se a versão principal do setup mudar, a contagem recomeça. Poucas operações não provam nada: por isso o mínimo é alto e o prazo é de meses. O risco é de quem opera.*

**O que o tiraria do site:** chance de sorte no teste acima de 0,12 (hoje abaixo de 0,001), resultado do teste negativo, ou menos da metade dos vizinhos ganhando (hoje 6 de 12).

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,21 / 1,03 foi de −R\$ 2.590 por contrato (começou em abr/2022, recuperada em dez/2023); 12 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,21 / 1,03 + CDI ficou abaixo do CDI em 42% dos meses. O resultado aparece no ano.
- **Anos negativos:** 2021, 2022.
- **Acerto de ~36%:** a maioria das operações dá stop; sequências de stops são normais.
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
<summary><b>Ficha completa de Vai na Onda</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.212 | 1.212 | 1.212 |
| Operações por ano | 236 | 236 | 236 |
| Taxa de acerto | 35,3% | 35,3% | 35,3% |
| Payoff (ganho médio ÷ perda média) | 2,15 | 2,15 | 2,15 |
| Expectativa por operação (em R) | 0,106 | 0,106 | 0,106 |
| Fator de lucro | 1,17 | 1,17 | 1,17 |
| Pontos no período | 43.643 | 43.643 | 43.643 |
| Lucro com 1 contrato fixo | R\$ 8.729 | R\$ 8.729 | R\$ 8.729 |
| Capital final | R\$ 300.087 | R\$ 300.087 | R\$ 657.039 |
| Múltiplo do capital | 3,00× | 3,00× | 6,57× |
| Rentabilidade ao ano | +23,8% | +23,8% | +44,2% |
| Pior queda do período | -25,8% | -25,8% | -49,7% |
| Pior queda dentro de um ano | -19,2% | -19,2% | -35,8% |
| Cauda — pior em 1 de 20 anos | -33,1% | -33,1% | -56,6% |
| Maior tempo sem novo topo (dias) | 617 | 617 | 639 |
| Meses positivos | 62% | 62% | 62% |
| Sharpe | 0,99 | 0,99 | 0,98 |
| Sortino | 3,01 | 3,01 | 3,01 |
| Pregões para dobrar o capital | 782 | 782 | 712 |
| Contratos na 1ª operação | 9 | 9 | 18 |
| Maior lote | 36 | 36 | 142 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
