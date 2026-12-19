---
title: Bandas de VWAP
date: 2026-12-18
tags: [setup, win]
---

**Quando o preço se afasta da VWAP do dia a favor da média de 200, entra atrás de um alvo longo e protege a operação no primeiro lucro.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · das 10h às 16h

🎬 **Vídeo de origem:** [Arthur 777 – "criei uma VWAP secreta"](https://youtu.be/50zdea2qbsM) · testado de forma independente nos nossos dados em 18/12/2026 · página gerada em 18/12/2026 21:49 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 162.946** arriscando **1% do capital** por operação (+10% ao ano · pior queda −27% · cauda −27%)
> - **R\$ 219.218** arriscando **2% do capital** por operação (+16% ao ano · pior queda −51% · cauda −48%)
>
> - **R\$ 184.268** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **34 operações** · acerto 15% · **−0,22R por operação** (no teste 2024 →: +0,05R) · líquido −6.008 pts (−R\$ 1.202 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/bandas-de-vwap_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Direção** | fechamento **acima** da média exponencial de 200 | fechamento **abaixo** da média de 200 |
| **2. Vela** | vela **positiva** | vela **negativa** |
| **3. Banda** | fecha **acima da VWAP do dia + 500 pts** (em ATR aqui) | fecha **abaixo da VWAP do dia − 500 pts** |
| **4. Horário** | só das **10h às 16h** | igual |
| **Entrada** | **a mercado** na abertura da vela seguinte | igual |
| **Alvo · stop** | 1.900 · 400 pts no vídeo → em ATR aqui | igual |
| **Break even** | vela fechando com **100 pts** de lucro move o stop para a entrada | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,21 / 0,62**), a mesma que a bateria testou em 18/12/2026. Os valores em pontos usam o ATR de 2.900 pts e o preço de 168.005 do último dado (18/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h00 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,206 ATR · ≈ 597 pts hoje |
| **Alvo** | 0,617 ATR · ≈ 1.790 pts hoje (3,0× o stop) |
| **Break even** | vela fechando com lucro de 0,051 ATR · ≈ 149 pts hoje leva o stop para o preço de entrada |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 17h00 |
| **Distância exigida pelo filtro** | 500 pts no vídeo = 0,257 ATR · ≈ 746 pts hoje |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,21 / 0,62** — stop 0,206 ATR · alvo 0,617 ATR (3,0× o stop); hoje ≈ 597 pts de stop e 1.790 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 2.900 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 17h00.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,21 / 0,62** (principal) | stop 0,206 ATR · alvo 0,617 ATR (3,0× o stop) | 25% · 3,21 | +10,4 → +14,0 | +20,0% | −31,1% |
| **como no vídeo (alvo 1.900, break even 100)** | stop 400 · alvo 1.900 pts | 23% · 3,54 | −2,9 → +19,5 | +18,0% | −21,0% |
| **sem break even** | stop 400 · alvo 1.900 pts | 36% · 1,83 | −8,9 → +21,6 | +15,8% | −19,3% |
| **alvo 1.200** | stop 400 · alvo 1.200 pts | 24% · 3,36 | +1,6 → +16,2 | +18,9% | −17,4% |
| **alvo 2.000, stop 600** | stop 600 · alvo 2.000 pts | 25% · 2,99 | −4,1 → +7,3 | +12,4% | −25,4% |
| **bandas de 250 pts** | stop 400 · alvo 1.900 pts | 21% · 3,62 | −5,2 → −6,2 | +3,8% | −32,9% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,21 / 0,62

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 667 | 915 | 1.582 |
| Operações por mês | 24,7 | 25,4 | 25,1 |
| Taxa de acerto | 23,4% | 26,3% | 25,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 8% / 34% / 20% | 9% / 33% / 23% | 9% / 34% / 21% |
| Stop típico | 391 pts | 382 pts | 387 pts |
| Ganho médio · perda média | +725 · −208 pts | +714 · −236 pts | +718 · −224 pts |
| Payoff (ganho médio ÷ perda média) | 3,49 | 3,02 | 3,21 |
| Fator de lucro (total ganho ÷ total perdido) | 1,07 | 1,08 | 1,07 |
| Resultado médio por operação | +10,4 pts (+25,4 sem custo) | +14,0 pts (+29,0 sem custo) | +12,5 pts (+27,5 sem custo) |
| **Lucro líquido** | **+6.950 pts · R\$ 1.390** | **+12.797 pts · R\$ 2.559** | **+19.747 pts · R\$ 3.949** |
| Pior queda (drawdown) | −11.540 pts · −R\$ 2.308 | −19.862 pts · −R\$ 3.972 | −19.862 pts · −R\$ 3.972 |
| Maior sequência de perdas | 22 seguidas | 17 seguidas | 22 seguidas |
| Compras: acerto · lucro | 26% · +11.546 pts | 26% · +6.820 pts | 26% · +18.366 pts |
| Vendas: acerto · lucro | 22% · −4.597 pts | 27% · +5.978 pts | 24% · +1.381 pts |

### Versão como no vídeo (alvo 1.900, break even 100)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 639 | 883 | 1.522 |
| Operações por mês | 23,7 | 24,5 | 24,2 |
| Taxa de acerto | 22,1% | 23,8% | 23,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 35% / 26% | 4% / 37% / 24% | 3% / 36% / 25% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +708 · −204 pts | +778 · −217 pts | +750 · −212 pts |
| Payoff (ganho médio ÷ perda média) | 3,47 | 3,58 | 3,54 |
| Fator de lucro (total ganho ÷ total perdido) | 0,98 | 1,12 | 1,06 |
| Resultado médio por operação | −2,9 pts (+12,1 sem custo) | +19,5 pts (+34,5 sem custo) | +10,1 pts (+25,1 sem custo) |
| **Lucro líquido** | **−1.855 pts · −R\$ 371** | **+17.205 pts · R\$ 3.441** | **+15.350 pts · R\$ 3.070** |
| Pior queda (drawdown) | −11.795 pts · −R\$ 2.359 | −13.155 pts · −R\$ 2.631 | −16.515 pts · −R\$ 3.303 |
| Maior sequência de perdas | 21 seguidas | 24 seguidas | 24 seguidas |
| Compras: acerto · lucro | 23% · +4.195 pts | 23% · +12.720 pts | 23% · +16.915 pts |
| Vendas: acerto · lucro | 21% · −6.050 pts | 25% · +4.485 pts | 23% · −1.565 pts |

### Versão sem break even

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 514 | 726 | 1.240 |
| Operações por mês | 19,0 | 20,2 | 19,7 |
| Taxa de acerto | 36,6% | 35,8% | 36,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 55% / 44% | 5% / 54% / 41% | 3% / 54% / 42% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +631 · −378 pts | +729 · −373 pts | +688 · −375 pts |
| Payoff (ganho médio ÷ perda média) | 1,67 | 1,95 | 1,83 |
| Fator de lucro (total ganho ÷ total perdido) | 0,96 | 1,09 | 1,04 |
| Resultado médio por operação | −8,9 pts (+6,1 sem custo) | +21,6 pts (+36,6 sem custo) | +9,0 pts (+24,0 sem custo) |
| **Lucro líquido** | **−4.550 pts · −R\$ 910** | **+15.685 pts · R\$ 3.137** | **+11.135 pts · R\$ 2.227** |
| Pior queda (drawdown) | −13.665 pts · −R\$ 2.733 | −11.420 pts · −R\$ 2.284 | −18.475 pts · −R\$ 3.695 |
| Maior sequência de perdas | 11 seguidas | 12 seguidas | 12 seguidas |
| Compras: acerto · lucro | 40% · +4.610 pts | 35% · +7.420 pts | 37% · +12.030 pts |
| Vendas: acerto · lucro | 34% · −9.160 pts | 37% · +8.265 pts | 36% · −895 pts |

### Versão alvo 1.200

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 698 | 981 | 1.679 |
| Operações por mês | 25,9 | 27,2 | 26,7 |
| Taxa de acerto | 22,1% | 25,4% | 24,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 8% / 35% / 20% | 10% / 37% / 19% | 9% / 36% / 20% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +728 · −204 pts | +717 · −222 pts | +721 · −214 pts |
| Payoff (ganho médio ÷ perda média) | 3,57 | 3,23 | 3,36 |
| Fator de lucro (total ganho ÷ total perdido) | 1,01 | 1,10 | 1,06 |
| Resultado médio por operação | +1,6 pts (+16,6 sem custo) | +16,2 pts (+31,2 sem custo) | +10,1 pts (+25,1 sem custo) |
| **Lucro líquido** | **+1.145 pts · R\$ 229** | **+15.850 pts · R\$ 3.170** | **+16.995 pts · R\$ 3.399** |
| Pior queda (drawdown) | −12.620 pts · −R\$ 2.524 | −10.710 pts · −R\$ 2.142 | −15.715 pts · −R\$ 3.143 |
| Maior sequência de perdas | 21 seguidas | 16 seguidas | 21 seguidas |
| Compras: acerto · lucro | 24% · +5.960 pts | 25% · +11.380 pts | 25% · +17.340 pts |
| Vendas: acerto · lucro | 21% · −4.815 pts | 25% · +4.470 pts | 23% · −345 pts |

### Versão alvo 2.000, stop 600

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 589 | 817 | 1.406 |
| Operações por mês | 21,8 | 22,7 | 22,3 |
| Taxa de acerto | 24,3% | 26,1% | 25,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 25% / 32% | 3% / 27% / 31% | 2% / 26% / 31% |
| Stop típico | 600 pts | 600 pts | 600 pts |
| Ganho médio · perda média | +725 · −238 pts | +772 · −263 pts | +753 · −252 pts |
| Payoff (ganho médio ÷ perda média) | 3,05 | 2,94 | 2,99 |
| Fator de lucro (total ganho ÷ total perdido) | 0,98 | 1,04 | 1,01 |
| Resultado médio por operação | −4,1 pts (+10,9 sem custo) | +7,3 pts (+22,3 sem custo) | +2,5 pts (+17,5 sem custo) |
| **Lucro líquido** | **−2.435 pts · −R\$ 487** | **+5.950 pts · R\$ 1.190** | **+3.515 pts · R\$ 703** |
| Pior queda (drawdown) | −11.145 pts · −R\$ 2.229 | −16.035 pts · −R\$ 3.207 | −16.200 pts · −R\$ 3.240 |
| Maior sequência de perdas | 20 seguidas | 18 seguidas | 20 seguidas |
| Compras: acerto · lucro | 24% · +2.475 pts | 25% · +8.075 pts | 25% · +10.550 pts |
| Vendas: acerto · lucro | 24% · −4.910 pts | 27% · −2.125 pts | 26% · −7.035 pts |

### Versão bandas de 250 pts

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 1.029 | 1.463 | 2.492 |
| Operações por mês | 38,1 | 40,6 | 39,6 |
| Taxa de acerto | 21,0% | 21,1% | 21,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 2% / 38% / 23% | 3% / 40% / 21% | 3% / 39% / 22% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +768 · −211 pts | +799 · −222 pts | +786 · −217 pts |
| Payoff (ganho médio ÷ perda média) | 3,65 | 3,60 | 3,62 |
| Fator de lucro (total ganho ÷ total perdido) | 0,97 | 0,96 | 0,97 |
| Resultado médio por operação | −5,2 pts (+9,8 sem custo) | −6,2 pts (+8,8 sem custo) | −5,8 pts (+9,2 sem custo) |
| **Lucro líquido** | **−5.390 pts · −R\$ 1.078** | **−9.105 pts · −R\$ 1.821** | **−14.495 pts · −R\$ 2.899** |
| Pior queda (drawdown) | −20.950 pts · −R\$ 4.190 | −21.055 pts · −R\$ 4.211 | −24.795 pts · −R\$ 4.959 |
| Maior sequência de perdas | 25 seguidas | 22 seguidas | 25 seguidas |
| Compras: acerto · lucro | 23% · −85 pts | 21% · −3.750 pts | 22% · −3.835 pts |
| Vendas: acerto · lucro | 20% · −5.305 pts | 21% · −5.355 pts | 20% · −10.660 pts |

![Pontos acumulados com 1 contrato](setups/img/bandas-de-vwap_pontos.png)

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
| **ATR 0,21 / 0,62** | **R\$ 25.241** · +20,0% | −31,1% | 18,0% · 0,43 | 56% · 55% | −20,0% · +12,2% |
| **como no vídeo (alvo 1.900, break even 100)** | **R\$ 23.232** · +18,0% | −21,0% | 17,5% · 0,34 | 50% · 55% | −10,9% · +11,5% |
| **sem break even** | **R\$ 21.101** · +15,8% | −19,3% | 18,8% · 0,23 | 47% · 53% | −11,0% · +13,6% |
| **alvo 1.200** | **R\$ 24.073** · +18,9% | −17,4% | 17,2% · 0,39 | 55% · 61% | −7,9% · +11,2% |
| **alvo 2.000, stop 600** | **R\$ 18.156** · +12,4% | −25,4% | 18,6% · 0,07 | 50% · 53% | −13,4% · +12,5% |
| **bandas de 250 pts** | **R\$ 12.093** · +3,8% | −32,9% | 23,0% · −0,25 | 48% · 50% | −20,2% · +16,1% |
| **risco 1%** | **R\$ 30.401** · +24,5% | −20,1% | 19,7% · 0,60 | 56% · 56% | −12,1% · +14,9% |
| **pura** | **R\$ 13.673** · +6,3% | −33,4% | 18,0% · −0,24 | 45% · 50% | −20,8% · +11,0% |
| **CDI** | **R\$ 18.463** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.638** · +9,2% | −22,3% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/bandas-de-vwap_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,21 / 0,62** | +0,6% | +37,6% | +4,1% | +9,7% | +42,4% | +12,2% | **+152,4%** (+20,0% · R\$ 25.241) |
| **como no vídeo (alvo 1.900, break even 100)** | −3,0% | +26,3% | −1,4% | +6,6% | +50,4% | +20,0% | **+132,3%** (+18,0% · R\$ 23.232) |
| **sem break even** | −3,8% | +21,3% | −2,4% | +7,6% | +38,6% | +24,2% | **+111,0%** (+15,8% · R\$ 21.101) |
| **alvo 1.200** | −1,2% | +31,5% | −1,3% | +9,4% | +48,4% | +15,6% | **+140,7%** (+18,9% · R\$ 24.073) |
| **alvo 2.000, stop 600** | −2,0% | +24,0% | −2,1% | +5,8% | +27,1% | +13,6% | **+81,6%** (+12,4% · R\$ 18.156) |
| **bandas de 250 pts** | −4,2% | +20,8% | −5,0% | +4,9% | +26,1% | −16,8% | **+20,9%** (+3,8% · R\$ 12.093) |
| **risco 1%** | +0,3% | +41,5% | +1,5% | +9,3% | +61,5% | +19,6% | **+204,0%** (+24,5% · R\$ 30.401) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *CDI* | *risco 1%* | *Ibovespa* | *CDI* | *risco 1%* | *sem break even* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

![Retorno por ano](setups/img/bandas-de-vwap_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,21 / 0,62 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | −5,2% | −4,9% | +0,6% | −3,4% |
> | dez/2021 | +6,1% | +5,5% | +0,7% | +2,9% |
> | jan/2022 | +0,9% | +1,1% | +0,7% | +7,0% |
> | fev/2022 | −2,8% | −3,6% | +0,8% | +0,9% |
> | mar/2022 | +8,3% | +8,9% | +0,9% | +6,1% |
> | abr/2022 | +4,7% | +6,2% | +0,8% | −10,1% |
> | mai/2022 | +0,1% | −0,3% | +1,0% | +3,2% |
> | jun/2022 | −1,2% | −1,5% | +1,0% | −11,5% |
> | jul/2022 | −5,0% | −5,8% | +1,0% | +4,7% |
> | ago/2022 | +11,7% | +14,9% | +1,2% | +6,2% |
> | set/2022 | +4,8% | +5,4% | +1,1% | +0,5% |
> | out/2022 | +7,1% | +7,2% | +1,0% | +5,5% |
> | nov/2022 | +1,4% | +1,3% | +1,0% | −3,1% |
> | dez/2022 | +3,6% | +3,3% | +1,1% | −2,4% |
> | jan/2023 | +7,1% | +7,2% | +1,1% | +3,4% |
> | fev/2023 | +3,8% | +4,0% | +0,9% | −7,5% |
> | mar/2023 | −2,5% | −2,8% | +1,2% | −2,9% |
> | abr/2023 | −5,5% | −6,3% | +0,9% | +2,5% |
> | mai/2023 | −1,8% | −2,4% | +1,1% | +3,7% |
> | jun/2023 | −0,3% | −0,5% | +1,1% | +9,0% |
> | jul/2023 | +1,6% | +1,8% | +1,1% | +3,3% |
> | ago/2023 | −0,8% | −1,2% | +1,1% | −5,1% |
> | set/2023 | −0,8% | −1,8% | +1,0% | +0,7% |
> | out/2023 | +3,6% | +4,7% | +1,0% | −2,9% |
> | nov/2023 | +0,7% | +0,4% | +0,9% | +12,5% |
> | dez/2023 | −0,3% | −0,7% | +0,9% | +5,4% |
> | jan/2024 | +5,6% | +7,9% | +1,0% | −4,8% |
> | fev/2024 | +3,9% | +5,2% | +0,8% | +1,0% |
> | mar/2024 | +0,5% | +0,4% | +0,8% | −0,7% |
> | abr/2024 | −4,4% | −5,4% | +0,9% | −1,7% |
> | mai/2024 | −0,1% | −0,4% | +0,8% | −3,0% |
> | jun/2024 | +1,4% | +1,6% | +0,8% | +1,5% |
> | jul/2024 | −0,3% | +0,2% | +0,9% | +3,0% |
> | ago/2024 | +3,7% | +5,0% | +0,9% | +6,5% |
> | set/2024 | +1,1% | +1,1% | +0,8% | −3,1% |
> | out/2024 | −7,1% | −10,7% | +0,9% | −1,6% |
> | nov/2024 | −2,0% | −3,0% | +0,8% | −3,1% |
> | dez/2024 | +7,8% | +8,8% | +0,8% | −4,3% |
> | jan/2025 | +8,4% | +10,9% | +1,0% | +4,9% |
> | fev/2025 | +4,8% | +6,0% | +1,0% | −2,6% |
> | mar/2025 | +6,7% | +8,8% | +1,0% | +6,1% |
> | abr/2025 | −6,3% | −6,9% | +1,1% | +3,7% |
> | mai/2025 | +7,3% | +10,0% | +1,1% | +1,5% |
> | jun/2025 | −0,1% | −0,2% | +1,1% | +1,3% |
> | jul/2025 | +2,6% | +3,1% | +1,3% | −4,2% |
> | ago/2025 | +11,3% | +13,2% | +1,2% | +6,3% |
> | set/2025 | −1,5% | −2,2% | +1,2% | +3,4% |
> | out/2025 | −0,8% | −1,4% | +1,3% | +2,3% |
> | nov/2025 | +6,5% | +8,9% | +1,1% | +6,4% |
> | dez/2025 | −1,4% | +0,8% | +1,1% | +1,3% |
> | jan/2026 | +2,1% | +2,3% | +1,2% | +12,6% |
> | fev/2026 | +3,5% | +2,8% | +1,0% | +4,1% |
> | mar/2026 | +7,5% | +5,4% | +1,2% | −0,7% |
> | abr/2026 | +12,2% | +9,4% | +1,1% | −0,1% |
> | mai/2026 | +2,4% | +2,3% | +1,1% | −7,2% |
> | jun/2026 | +4,0% | +3,7% | +1,1% | −1,0% |
> | jul/2026 | +2,9% | +3,0% | +1,2% | +3,5% |
> | ago/2026 | +10,5% | +8,4% | +1,1% | −0,3% |
> | set/2026 | −8,0% | −4,8% | +1,1% | +5,0% |
> | out/2026 | −20,0% | −12,1% | +1,1% | −9,9% |
> | nov/2026 | +4,5% | +2,9% | +1,0% | +6,2% |
> | dez/2026 | −5,6% | −3,3% | +0,7% | −7,5% |
> | **Acumulado** | **+152,4%** | **+204,0%** | **+84,6%** | **+56,4%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,21 / 0,62** | +24% ao ano · queda −55% | +20% ao ano · queda −31% | +17% ao ano · queda −16% | +15% ao ano · queda −7% |
| **como no vídeo (alvo 1.900, break even 100)** | +20% ao ano · queda −41% | +18% ao ano · queda −21% | +16% ao ano · queda −10% | +14% ao ano · queda −4% |
| **sem break even** | +15% ao ano · queda −46% | +16% ao ano · queda −19% | +15% ao ano · queda −9% | +14% ao ano · queda −4% |
| **alvo 1.200** | +22% ao ano · queda −38% | +19% ao ano · queda −17% | +16% ao ano · queda −8% | +15% ao ano · queda −3% |
| **alvo 2.000, stop 600** | +8% ao ano · queda −47% | +12% ao ano · queda −25% | +13% ao ano · queda −12% | +13% ao ano · queda −5% |
| **bandas de 250 pts** | −9% ao ano · queda −61% | +4% ao ano · queda −33% | +9% ao ano · queda −17% | +11% ao ano · queda −8% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 18/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1522 operações, 23% de acerto e fator de lucro 1,17. O vídeo mostra: 3.940 operações · ~50% de acerto · payoff 1,41 (desde 2015, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,02R por operação no treino (p 0,115) e +0,05R no teste (p 0,004). |
| **É sorte de parâmetro?** | 11 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (−0,00 a +0,08R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,02 → +0,05R · sem o filtro da média de 200: −0,01 → +0,04R · sem exigir a cor da vela: +0,00 → +0,05R · bandas de 1.000 pts: −0,03 → +0,07R · sem break even: +0,01 → +0,05R · o dia todo (9h–17h): +0,02 → +0,03R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,02 → +0,05R · 25 pts: −0,00 → +0,03R · 30 pts: −0,01 → +0,01R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,21 / 0,62 foi de −R\$ 3.972 por contrato (começou em set/2026, ainda não recuperada); 22 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,21 / 0,62 + CDI ficou abaixo do CDI em 44% dos meses. O resultado aparece no ano.
- **Anos negativos:** 2021, 2023, 2024.
- **As compras carregam o setup:** compras +0,06R × vendas +0,02R por operação.
- **Acerto de ~25%:** a maioria das operações dá stop; sequências de stops são normais.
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
<summary><b>Ficha completa de Bandas de VWAP</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.582 | 1.582 | 1.582 |
| Operações por ano | 308 | 308 | 308 |
| Taxa de acerto | 25,1% | 25,1% | 25,1% |
| Payoff (ganho médio ÷ perda média) | 3,29 | 3,29 | 3,29 |
| Expectativa por operação (em R) | 0,038 | 0,038 | 0,038 |
| Fator de lucro | 1,10 | 1,10 | 1,10 |
| Pontos no período | 19.747 | 19.747 | 19.747 |
| Lucro com 1 contrato fixo | R\$ 3.949 | R\$ 3.949 | R\$ 3.949 |
| Capital final | R\$ 162.946 | R\$ 162.946 | R\$ 219.218 |
| Múltiplo do capital | 1,63× | 1,63× | 2,19× |
| Rentabilidade ao ano | +10,0% | +10,0% | +16,5% |
| Pior queda do período | -27,4% | -27,4% | -51,4% |
| Pior queda dentro de um ano | -23,0% | -23,0% | -43,1% |
| Cauda — pior em 1 de 20 anos | -27,2% | -27,2% | -48,4% |
| Maior tempo sem novo topo (dias) | 752 | 752 | 910 |
| Meses positivos | 57% | 57% | 56% |
| Sharpe | 0,60 | 0,60 | 0,59 |
| Sortino | 1,08 | 1,08 | 1,07 |
| Pregões para dobrar o capital | 1.199 | 1.199 | 952 |
| Contratos na 1ª operação | 9 | 9 | 18 |
| Maior lote | 23 | 23 | 63 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
