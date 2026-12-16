---
title: Explosão da Bollinger
date: 2026-12-16
tags: [setup, win]
---

**Preço acima das médias de 50 e 200 e uma vela estourando a banda de Bollinger: entra a favor com stop curto e alvo três vezes maior.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · entradas das 10h às 16h

🎬 **Vídeo de origem:** [Arthur 777 – "só 10% de acerto? testei 3.000 trades"](https://youtu.be/V9EbJHI9wDw) · testado de forma independente nos nossos dados em 11/12/2026 · página gerada em 16/12/2026 18:44 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 297.537** arriscando **1% do capital** por operação (+24% ao ano · pior queda −37% · cauda −45%)
> - **R\$ 506.556** arriscando **2% do capital** por operação (+37% ao ano · pior queda −63% · cauda −71%)
>
> - **R\$ 184.081** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **28 operações** · acerto 36% · **+0,64R por operação** (no teste 2024 →: +0,14R) · líquido +6.778 pts (R\$ 1.356 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/explosao-da-bollinger_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Tendência** | fechamento **acima** das médias exponenciais de 50 e 200 | fechamento **abaixo** das duas médias |
| **2. Rompimento** | a vela fecha **acima da banda superior** (Bollinger 20, desvio 2) | fecha **abaixo da banda inferior** |
| **3. Horário** | entradas só das **10h às 16h** | igual |
| **Entrada** | **a mercado** na abertura da vela seguinte | igual |
| **Alvo · stop** | 1.000 · 300 pts no vídeo → em ATR aqui | igual |
| **Saída no tempo** | zera às **17h** | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,10 / 1,54**), a mesma que a bateria testou em 11/12/2026. Os valores em pontos usam o ATR de 3.913 pts e o preço de 166.600 do último dado (16/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h00 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,103 ATR · ≈ 403 pts hoje |
| **Alvo** | 1,544 ATR · ≈ 6.040 pts hoje (15,0× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 17h00 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,10 / 1,54** — stop 0,103 ATR · alvo 1,544 ATR (15,0× o stop); hoje ≈ 403 pts de stop e 6.040 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 3.913 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 17h00.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,10 / 1,54** (principal) | stop 0,103 ATR · alvo 1,544 ATR (15,0× o stop) | 26% · 3,31 | +20,8 → +32,6 | +27,2% | −14,0% |
| **como no vídeo (alvo 1.000)** | stop 300 · alvo 1.000 pts | 34% · 2,20 | +16,9 → +30,5 | +26,1% | −16,3% |
| **alvo 2.000** | stop 300 · alvo 2.000 pts | 32% · 2,35 | +14,3 → +34,4 | +25,0% | −21,8% |
| **alvo 3.000, stop 200 (payoff 5 do vídeo)** | stop 200 · alvo 3.000 pts | 24% · 3,48 | +13,4 → +17,6 | +20,6% | −14,4% |
| **alvo 600 (2 para 1)** | stop 300 · alvo 600 pts | 39% · 1,67 | +2,9 → +20,8 | +20,7% | −13,1% |
| **com break even a 300 pts** | stop 300 · alvo 1.000 pts | 29% · 2,89 | +19,5 → +35,2 | +28,8% | −15,0% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,10 / 1,54

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 512 | 717 | 1.229 |
| Operações por mês | 19,0 | 19,9 | 19,5 |
| Taxa de acerto | 27,3% | 25,1% | 26,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 0% / 71% / 29% | 0% / 72% / 28% | 0% / 72% / 28% |
| Stop típico | 198 pts | 190 pts | 195 pts |
| Ganho médio · perda média | +655 · −218 pts | +825 · −233 pts | +751 · −227 pts |
| Payoff (ganho médio ÷ perda média) | 3,01 | 3,54 | 3,31 |
| Fator de lucro (total ganho ÷ total perdido) | 1,13 | 1,19 | 1,17 |
| Resultado médio por operação | +20,8 pts (+35,8 sem custo) | +32,6 pts (+47,6 sem custo) | +27,7 pts (+42,7 sem custo) |
| **Lucro líquido** | **+10.649 pts · R\$ 2.130** | **+23.400 pts · R\$ 4.680** | **+34.049 pts · R\$ 6.810** |
| Pior queda (drawdown) | −10.774 pts · −R\$ 2.155 | −7.946 pts · −R\$ 1.589 | −10.774 pts · −R\$ 2.155 |
| Maior sequência de perdas | 16 seguidas | 22 seguidas | 22 seguidas |
| Compras: acerto · lucro | 32% · +11.046 pts | 25% · +17.478 pts | 28% · +28.524 pts |
| Vendas: acerto · lucro | 23% · −397 pts | 25% · +5.922 pts | 24% · +5.525 pts |

### Versão como no vídeo (alvo 1.000)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 520 | 743 | 1.263 |
| Operações por mês | 19,3 | 20,6 | 20,0 |
| Taxa de acerto | 34,8% | 33,2% | 33,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 16% / 61% / 23% | 19% / 61% / 20% | 17% / 61% / 22% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +611 · −300 pts | +691 · −298 pts | +657 · −299 pts |
| Payoff (ganho médio ÷ perda média) | 2,03 | 2,32 | 2,20 |
| Fator de lucro (total ganho ÷ total perdido) | 1,09 | 1,15 | 1,13 |
| Resultado médio por operação | +16,9 pts (+31,9 sem custo) | +30,5 pts (+45,5 sem custo) | +24,9 pts (+39,9 sem custo) |
| **Lucro líquido** | **+8.810 pts · R\$ 1.762** | **+22.670 pts · R\$ 4.534** | **+31.480 pts · R\$ 6.296** |
| Pior queda (drawdown) | −12.470 pts · −R\$ 2.494 | −9.195 pts · −R\$ 1.839 | −12.470 pts · −R\$ 2.494 |
| Maior sequência de perdas | 9 seguidas | 11 seguidas | 11 seguidas |
| Compras: acerto · lucro | 38% · +9.150 pts | 36% · +25.475 pts | 37% · +34.625 pts |
| Vendas: acerto · lucro | 32% · −340 pts | 30% · −2.805 pts | 31% · −3.145 pts |

### Versão alvo 2.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 481 | 666 | 1.147 |
| Operações por mês | 17,8 | 18,5 | 18,2 |
| Taxa de acerto | 33,5% | 31,7% | 32,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 2% / 62% / 36% | 4% / 63% / 33% | 3% / 62% / 35% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +637 · −299 pts | +754 · −299 pts | +703 · −299 pts |
| Payoff (ganho médio ÷ perda média) | 2,13 | 2,52 | 2,35 |
| Fator de lucro (total ganho ÷ total perdido) | 1,07 | 1,17 | 1,13 |
| Resultado médio por operação | +14,3 pts (+29,3 sem custo) | +34,4 pts (+49,4 sem custo) | +25,9 pts (+40,9 sem custo) |
| **Lucro líquido** | **+6.855 pts · R\$ 1.371** | **+22.900 pts · R\$ 4.580** | **+29.755 pts · R\$ 5.951** |
| Pior queda (drawdown) | −15.645 pts · −R\$ 3.129 | −8.715 pts · −R\$ 1.743 | −15.645 pts · −R\$ 3.129 |
| Maior sequência de perdas | 13 seguidas | 14 seguidas | 14 seguidas |
| Compras: acerto · lucro | 37% · +7.590 pts | 34% · +21.485 pts | 35% · +29.075 pts |
| Vendas: acerto · lucro | 30% · −735 pts | 30% · +1.415 pts | 30% · +680 pts |

### Versão alvo 3.000, stop 200 (payoff 5 do vídeo)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 528 | 747 | 1.275 |
| Operações por mês | 19,6 | 20,8 | 20,2 |
| Taxa de acerto | 25,8% | 22,8% | 24,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 0% / 72% / 28% | 1% / 75% / 24% | 1% / 74% / 25% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +656 · −210 pts | +795 · −212 pts | +734 · −211 pts |
| Payoff (ganho médio ÷ perda média) | 3,13 | 3,76 | 3,48 |
| Fator de lucro (total ganho ÷ total perdido) | 1,09 | 1,11 | 1,10 |
| Resultado médio por operação | +13,4 pts (+28,4 sem custo) | +17,6 pts (+32,6 sem custo) | +15,9 pts (+30,9 sem custo) |
| **Lucro líquido** | **+7.070 pts · R\$ 1.414** | **+13.150 pts · R\$ 2.630** | **+20.220 pts · R\$ 4.044** |
| Pior queda (drawdown) | −11.150 pts · −R\$ 2.230 | −8.275 pts · −R\$ 1.655 | −11.150 pts · −R\$ 2.230 |
| Maior sequência de perdas | 16 seguidas | 25 seguidas | 25 seguidas |
| Compras: acerto · lucro | 29% · +7.445 pts | 23% · +7.530 pts | 25% · +14.975 pts |
| Vendas: acerto · lucro | 23% · −375 pts | 23% · +5.620 pts | 23% · +5.245 pts |

### Versão alvo 600 (2 para 1)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 600 | 854 | 1.454 |
| Operações por mês | 22,2 | 23,7 | 23,1 |
| Taxa de acerto | 39,0% | 39,1% | 39,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 28% / 57% / 14% | 33% / 56% / 11% | 31% / 57% / 13% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +477 · −300 pts | +519 · −299 pts | +502 · −299 pts |
| Payoff (ganho médio ÷ perda média) | 1,59 | 1,73 | 1,67 |
| Fator de lucro (total ganho ÷ total perdido) | 1,02 | 1,11 | 1,07 |
| Resultado médio por operação | +2,9 pts (+17,9 sem custo) | +20,8 pts (+35,8 sem custo) | +13,4 pts (+28,4 sem custo) |
| **Lucro líquido** | **+1.755 pts · R\$ 351** | **+17.780 pts · R\$ 3.556** | **+19.535 pts · R\$ 3.907** |
| Pior queda (drawdown) | −11.125 pts · −R\$ 2.225 | −8.415 pts · −R\$ 1.683 | −11.125 pts · −R\$ 2.225 |
| Maior sequência de perdas | 9 seguidas | 10 seguidas | 10 seguidas |
| Compras: acerto · lucro | 42% · +5.775 pts | 42% · +20.385 pts | 42% · +26.160 pts |
| Vendas: acerto · lucro | 36% · −4.020 pts | 36% · −2.605 pts | 36% · −6.625 pts |

### Versão com break even a 300 pts

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 521 | 747 | 1.268 |
| Operações por mês | 19,3 | 20,8 | 20,1 |
| Taxa de acerto | 29,0% | 28,6% | 28,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 14% / 53% / 18% | 17% / 53% / 15% | 16% / 53% / 16% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +658 · −241 pts | +729 · −243 pts | +700 · −242 pts |
| Payoff (ganho médio ÷ perda média) | 2,73 | 3,00 | 2,89 |
| Fator de lucro (total ganho ÷ total perdido) | 1,11 | 1,20 | 1,17 |
| Resultado médio por operação | +19,5 pts (+34,5 sem custo) | +35,2 pts (+50,2 sem custo) | +28,8 pts (+43,8 sem custo) |
| **Lucro líquido** | **+10.150 pts · R\$ 2.030** | **+26.330 pts · R\$ 5.266** | **+36.480 pts · R\$ 7.296** |
| Pior queda (drawdown) | −11.365 pts · −R\$ 2.273 | −9.710 pts · −R\$ 1.942 | −11.365 pts · −R\$ 2.273 |
| Maior sequência de perdas | 15 seguidas | 17 seguidas | 17 seguidas |
| Compras: acerto · lucro | 32% · +10.880 pts | 31% · +25.500 pts | 32% · +36.380 pts |
| Vendas: acerto · lucro | 26% · −730 pts | 26% · +830 pts | 26% · +100 pts |

![Pontos acumulados com 1 contrato](setups/img/explosao-da-bollinger_pontos.png)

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
| **ATR 0,10 / 1,54** | **R\$ 33.907** · +27,2% | −14,0% | 17,0% · 0,79 | 58% · 56% | −6,9% · +14,1% |
| **como no vídeo (alvo 1.000)** | **R\$ 32.491** · +26,1% | −16,3% | 15,8% · 0,78 | 55% · 58% | −6,5% · +12,0% |
| **alvo 2.000** | **R\$ 31.003** · +25,0% | −21,8% | 17,4% · 0,68 | 53% · 56% | −6,8% · +12,7% |
| **alvo 3.000, stop 200 (payoff 5 do vídeo)** | **R\$ 25.914** · +20,6% | −14,4% | 16,0% · 0,50 | 56% · 55% | −6,9% · +12,1% |
| **alvo 600 (2 para 1)** | **R\$ 25.949** · +20,7% | −13,1% | 14,0% · 0,55 | 55% · 53% | −6,0% · +12,0% |
| **com break even a 300 pts** | **R\$ 36.088** · +28,8% | −15,0% | 15,2% · 0,95 | 50% · 63% | −6,0% · +12,7% |
| **risco 1%** | **R\$ 56.364** · +40,6% | −33,3% | 35,1% · 0,80 | 55% · 56% | −16,6% · +22,6% |
| **pura** | **R\$ 18.390** · +12,8% | −19,9% | 17,0% · 0,08 | 48% · 53% | −7,8% · +13,0% |
| **CDI** | **R\$ 18.444** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.501** · +9,0% | −22,3% | 18,8% · −0,09 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/explosao-da-bollinger_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,10 / 1,54** | −5,6% | +20,6% | +36,6% | +3,3% | +41,4% | +49,3% | **+239,1%** (+27,2% · R\$ 33.907) |
| **como no vídeo (alvo 1.000)** | −2,5% | +5,3% | +46,1% | +2,2% | +73,1% | +22,4% | **+224,9%** (+26,1% · R\$ 32.491) |
| **alvo 2.000** | −10,2% | +8,4% | +47,6% | +1,1% | +53,2% | +39,4% | **+210,0%** (+25,0% · R\$ 31.003) |
| **alvo 3.000, stop 200 (payoff 5 do vídeo)** | −10,5% | +20,9% | +33,7% | +2,3% | +39,1% | +25,9% | **+159,1%** (+20,6% · R\$ 25.914) |
| **alvo 600 (2 para 1)** | 0,0% | −0,4% | +31,2% | −1,1% | +73,4% | +15,8% | **+159,5%** (+20,7% · R\$ 25.949) |
| **com break even a 300 pts** | −0,2% | +5,7% | +46,3% | +5,8% | +81,3% | +21,9% | **+260,9%** (+28,8% · R\$ 36.088) |
| **risco 1%** | −12,2% | +24,2% | +66,0% | −10,9% | +100,5% | +74,4% | **+463,6%** (+40,6% · R\$ 56.364) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,4% | **+84,4%** (+12,8% · R\$ 18.444) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +1,5% | **+55,0%** (+9,0% · R\$ 15.501) |
| *Quem ganhou* | *CDI* | *risco 1%* | *risco 1%* | *CDI* | *risco 1%* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 16/12/2026.

![Retorno por ano](setups/img/explosao-da-bollinger_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,10 / 1,54 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | −1,8% | −3,9% | +0,6% | −3,4% |
> | dez/2021 | −3,9% | −8,6% | +0,7% | +2,9% |
> | jan/2022 | +2,2% | +3,9% | +0,7% | +7,0% |
> | fev/2022 | −3,3% | −9,1% | +0,8% | +0,9% |
> | mar/2022 | +3,2% | +5,6% | +0,9% | +6,1% |
> | abr/2022 | +5,6% | +12,6% | +0,8% | −10,1% |
> | mai/2022 | −5,6% | −11,5% | +1,0% | +3,2% |
> | jun/2022 | −0,7% | −3,6% | +1,0% | −11,5% |
> | jul/2022 | −6,9% | −16,6% | +1,0% | +4,7% |
> | ago/2022 | +9,4% | +22,6% | +1,2% | +6,2% |
> | set/2022 | +1,2% | +1,0% | +1,1% | +0,5% |
> | out/2022 | +4,6% | +8,0% | +1,0% | +5,5% |
> | nov/2022 | +5,5% | +7,3% | +1,0% | −3,1% |
> | dez/2022 | +5,2% | +8,3% | +1,1% | −2,4% |
> | jan/2023 | +6,2% | +11,1% | +1,1% | +3,4% |
> | fev/2023 | +6,3% | +12,2% | +0,9% | −7,5% |
> | mar/2023 | +1,6% | +1,9% | +1,2% | −2,9% |
> | abr/2023 | +3,9% | +7,9% | +0,9% | +2,5% |
> | mai/2023 | +5,0% | +10,4% | +1,1% | +3,7% |
> | jun/2023 | +3,1% | +5,9% | +1,1% | +9,0% |
> | jul/2023 | −1,7% | −5,4% | +1,1% | +3,3% |
> | ago/2023 | +4,0% | +8,7% | +1,1% | −5,1% |
> | set/2023 | 0,0% | −1,4% | +1,0% | +0,7% |
> | out/2023 | −1,0% | −5,4% | +1,0% | −2,9% |
> | nov/2023 | +4,5% | +9,1% | +0,9% | +12,5% |
> | dez/2023 | +0,2% | −1,1% | +0,9% | +5,4% |
> | jan/2024 | −0,1% | −2,5% | +1,0% | −4,8% |
> | fev/2024 | +3,8% | +9,4% | +0,8% | +1,0% |
> | mar/2024 | +0,8% | +0,7% | +0,8% | −0,7% |
> | abr/2024 | −2,3% | −7,1% | +0,9% | −1,7% |
> | mai/2024 | −4,2% | −13,2% | +0,8% | −3,0% |
> | jun/2024 | −1,2% | −4,8% | +0,8% | +1,5% |
> | jul/2024 | +0,7% | +2,2% | +0,9% | +3,0% |
> | ago/2024 | +2,9% | +6,5% | +0,9% | +6,5% |
> | set/2024 | +2,7% | +6,0% | +0,8% | −3,1% |
> | out/2024 | −2,9% | −9,6% | +0,9% | −1,6% |
> | nov/2024 | −1,6% | −5,8% | +0,8% | −3,1% |
> | dez/2024 | +5,1% | +10,1% | +0,8% | −4,3% |
> | jan/2025 | +2,3% | +4,9% | +1,0% | +4,9% |
> | fev/2025 | +2,3% | +4,3% | +1,0% | −2,6% |
> | mar/2025 | +9,3% | +21,8% | +1,0% | +6,1% |
> | abr/2025 | +0,4% | +0,3% | +1,1% | +3,7% |
> | mai/2025 | +7,4% | +17,4% | +1,1% | +1,5% |
> | jun/2025 | +2,1% | +4,2% | +1,1% | +1,3% |
> | jul/2025 | +1,1% | +0,9% | +1,3% | −4,2% |
> | ago/2025 | +4,8% | +9,2% | +1,2% | +6,3% |
> | set/2025 | +0,4% | −0,7% | +1,2% | +3,4% |
> | out/2025 | +1,6% | +1,8% | +1,3% | +2,3% |
> | nov/2025 | +8,0% | +20,4% | +1,1% | +6,4% |
> | dez/2025 | −3,8% | −8,7% | +1,1% | +1,3% |
> | jan/2026 | +3,3% | +5,8% | +1,2% | +12,6% |
> | fev/2026 | −1,4% | −2,5% | +1,0% | +4,1% |
> | mar/2026 | +1,0% | +1,2% | +1,2% | −0,7% |
> | abr/2026 | +4,7% | +5,1% | +1,1% | −0,1% |
> | mai/2026 | +5,1% | +7,6% | +1,1% | −7,2% |
> | jun/2026 | +0,8% | +0,9% | +1,1% | −1,0% |
> | jul/2026 | +8,8% | +15,0% | +1,2% | +3,5% |
> | ago/2026 | +9,8% | +14,2% | +1,1% | −0,3% |
> | set/2026 | −0,2% | +0,1% | +1,1% | +5,0% |
> | out/2026 | +1,4% | +0,3% | +1,1% | −9,9% |
> | nov/2026 | +14,1% | +18,2% | +1,0% | +6,2% |
> | dez/2026 | −5,1% | −6,0% | +0,6% | −8,3% |
> | **Acumulado** | **+239,1%** | **+463,6%** | **+84,4%** | **+55,0%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,10 / 1,54** | +40% ao ano · queda −32% | +27% ao ano · queda −14% | +20% ao ano · queda −6% | +17% ao ano · queda −3% |
| **como no vídeo (alvo 1.000)** | +38% ao ano · queda −35% | +26% ao ano · queda −16% | +20% ao ano · queda −5% | +16% ao ano · queda −2% |
| **alvo 2.000** | +34% ao ano · queda −44% | +25% ao ano · queda −22% | +19% ao ano · queda −8% | +16% ao ano · queda −2% |
| **alvo 3.000, stop 200 (payoff 5 do vídeo)** | +26% ao ano · queda −33% | +21% ao ano · queda −14% | +17% ao ano · queda −6% | +15% ao ano · queda −2% |
| **alvo 600 (2 para 1)** | +27% ao ano · queda −30% | +21% ao ano · queda −13% | +17% ao ano · queda −5% | +15% ao ano · queda −2% |
| **com break even a 300 pts** | +44% ao ano · queda −33% | +29% ao ano · queda −15% | +21% ao ano · queda −5% | +17% ao ano · queda −2% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 11/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1259 operações, 34% de acerto e fator de lucro 1,21. O vídeo mostra: 2.700 operações · 32% de acerto · payoff 2,73 (desde 2015, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,10R por operação no treino (p 0,048) e +0,15R no teste (p 0,002). |
| **É sorte de parâmetro?** | 12 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (+0,02 a +0,16R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,10 → +0,15R · sem a média de 50: +0,10 → +0,14R · sem a média de 200: +0,07 → +0,06R · Bollinger desvio 2,5: +0,12 → +0,16R · o dia todo (9h–17h): +0,08 → +0,10R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,10 → +0,15R · 25 pts: +0,05 → +0,10R · 30 pts: +0,02 → +0,08R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,10 / 1,54 foi de −R\$ 2.155 por contrato (começou em nov/2021, recuperada em dez/2022); 22 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,10 / 1,54 + CDI ficou abaixo do CDI em 42% dos meses. O resultado aparece no ano.
- **Stop curto** (~194 pts): o custo e o escorregão pesam mais — veja "E se o custo for maior?".
- **Anos negativos:** 2021, 2024.
- **As compras carregam o setup:** compras +0,23R × vendas +0,04R por operação.
- **Acerto de ~26%:** a maioria das operações dá stop; sequências de stops são normais.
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
<summary><b>Ficha completa de Explosão da Bollinger</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.229 | 1.229 | 1.229 |
| Operações por ano | 239 | 239 | 239 |
| Taxa de acerto | 26,0% | 26,0% | 26,0% |
| Payoff (ganho médio ÷ perda média) | 3,29 | 3,29 | 3,29 |
| Expectativa por operação (em R) | 0,116 | 0,116 | 0,116 |
| Fator de lucro | 1,16 | 1,16 | 1,16 |
| Pontos no período | 34.049 | 34.049 | 34.049 |
| Lucro com 1 contrato fixo | R\$ 6.810 | R\$ 6.810 | R\$ 6.810 |
| Capital final | R\$ 297.537 | R\$ 297.537 | R\$ 506.556 |
| Múltiplo do capital | 2,98× | 2,98× | 5,07× |
| Rentabilidade ao ano | +23,6% | +23,6% | +37,1% |
| Pior queda do período | -37,0% | -37,0% | -63,2% |
| Pior queda dentro de um ano | -34,9% | -34,9% | -60,2% |
| Cauda — pior em 1 de 20 anos | -45,3% | -45,3% | -71,3% |
| Maior tempo sem novo topo (dias) | 420 | 420 | 690 |
| Meses positivos | 60% | 60% | 60% |
| Sharpe | 0,79 | 0,79 | 0,79 |
| Sortino | 2,45 | 2,45 | 2,46 |
| Pregões para dobrar o capital | 1.005 | 1.005 | 883 |
| Contratos na 1ª operação | 17 | 17 | 35 |
| Maior lote | 55 | 55 | 183 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
