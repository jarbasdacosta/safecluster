---
title: Explosão da Bollinger
date: 2026-12-18
tags: [setup, win]
---

**Preço acima das médias de 50 e 200 e uma vela estourando a banda de Bollinger: entra a favor com stop curto e alvo três vezes maior.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · entradas das 10h às 16h

🎬 **Vídeo de origem:** [Arthur 777 – "só 10% de acerto? testei 3.000 trades"](https://youtu.be/V9EbJHI9wDw) · testado de forma independente nos nossos dados em 18/12/2026 · página gerada em 18/12/2026 21:49 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 179.589** arriscando **1% do capital** por operação (+12% ao ano · pior queda −37% · cauda −32%)
> - **R\$ 261.514** arriscando **2% do capital** por operação (+21% ao ano · pior queda −62% · cauda −55%)
>
> - **R\$ 184.268** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **31 operações** · acerto 32% · **+0,31R por operação** (no teste 2024 →: +0,06R) · líquido +5.296 pts (R\$ 1.059 por contrato)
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

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,15 / 0,51**), a mesma que a bateria testou em 18/12/2026. Os valores em pontos usam o ATR de 2.900 pts e o preço de 168.005 do último dado (18/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h00 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,154 ATR · ≈ 448 pts hoje |
| **Alvo** | 0,515 ATR · ≈ 1.492 pts hoje (3,3× o stop) |
| **Break even** | vela fechando com lucro de 0,154 ATR · ≈ 448 pts hoje leva o stop para o preço de entrada |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 17h00 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,15 / 0,51** — stop 0,154 ATR · alvo 0,515 ATR (3,3× o stop); hoje ≈ 448 pts de stop e 1.492 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 2.900 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 17h00.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,15 / 0,51** (principal) | stop 0,154 ATR · alvo 0,515 ATR (3,3× o stop) | 28% · 2,78 | +25,6 → +15,9 | +22,5% | −15,9% |
| **como no vídeo (alvo 1.000)** | stop 300 · alvo 1.000 pts | 34% · 2,18 | +16,4 → +26,8 | +24,7% | −16,3% |
| **alvo 2.000** | stop 300 · alvo 2.000 pts | 32% · 2,34 | +13,7 → +31,3 | +23,9% | −21,8% |
| **alvo 3.000, stop 200 (payoff 5 do vídeo)** | stop 200 · alvo 3.000 pts | 24% · 3,48 | +13,0 → +17,0 | +20,3% | −14,4% |
| **alvo 600 (2 para 1)** | stop 300 · alvo 600 pts | 39% · 1,67 | +2,6 → +17,4 | +19,2% | −13,0% |
| **com break even a 300 pts** | stop 300 · alvo 1.000 pts | 29% · 2,86 | +19,5 → +31,1 | +27,3% | −14,5% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,15 / 0,51

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 508 | 721 | 1.229 |
| Operações por mês | 18,8 | 20,0 | 19,5 |
| Taxa de acerto | 29,5% | 27,7% | 28,5% |
| Bateram o alvo / o stop / zeraram no fim do dia | 14% / 51% / 20% | 16% / 54% / 17% | 15% / 53% / 18% |
| Stop típico | 297 pts | 288 pts | 292 pts |
| Ganho médio · perda média | +683 · −250 pts | +770 · −274 pts | +733 · −264 pts |
| Payoff (ganho médio ÷ perda média) | 2,73 | 2,82 | 2,78 |
| Fator de lucro (total ganho ÷ total perdido) | 1,15 | 1,08 | 1,11 |
| Resultado médio por operação | +25,6 pts (+40,6 sem custo) | +15,9 pts (+30,9 sem custo) | +19,9 pts (+34,9 sem custo) |
| **Lucro líquido** | **+12.986 pts · R\$ 2.597** | **+11.496 pts · R\$ 2.299** | **+24.482 pts · R\$ 4.896** |
| Pior queda (drawdown) | −11.962 pts · −R\$ 2.392 | −10.716 pts · −R\$ 2.143 | −11.962 pts · −R\$ 2.392 |
| Maior sequência de perdas | 15 seguidas | 19 seguidas | 19 seguidas |
| Compras: acerto · lucro | 34% · +12.519 pts | 30% · +12.255 pts | 32% · +24.774 pts |
| Vendas: acerto · lucro | 26% · +467 pts | 26% · −759 pts | 26% · −292 pts |

### Versão como no vídeo (alvo 1.000)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 520 | 747 | 1.267 |
| Operações por mês | 19,3 | 20,8 | 20,1 |
| Taxa de acerto | 34,8% | 33,1% | 33,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 16% / 61% / 23% | 18% / 61% / 20% | 17% / 61% / 22% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +611 · −301 pts | +686 · −299 pts | +654 · −300 pts |
| Payoff (ganho médio ÷ perda média) | 2,03 | 2,30 | 2,18 |
| Fator de lucro (total ganho ÷ total perdido) | 1,08 | 1,13 | 1,11 |
| Resultado médio por operação | +16,4 pts (+31,4 sem custo) | +26,8 pts (+41,8 sem custo) | +22,5 pts (+37,5 sem custo) |
| **Lucro líquido** | **+8.540 pts · R\$ 1.708** | **+20.030 pts · R\$ 4.006** | **+28.570 pts · R\$ 5.714** |
| Pior queda (drawdown) | −12.470 pts · −R\$ 2.494 | −9.195 pts · −R\$ 1.839 | −12.470 pts · −R\$ 2.494 |
| Maior sequência de perdas | 9 seguidas | 11 seguidas | 11 seguidas |
| Compras: acerto · lucro | 38% · +9.150 pts | 36% · +24.190 pts | 37% · +33.340 pts |
| Vendas: acerto · lucro | 32% · −610 pts | 30% · −4.160 pts | 31% · −4.770 pts |

### Versão alvo 2.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 481 | 670 | 1.151 |
| Operações por mês | 17,8 | 18,6 | 18,3 |
| Taxa de acerto | 33,5% | 31,5% | 32,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 2% / 62% / 36% | 4% / 63% / 33% | 3% / 63% / 34% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +637 · −300 pts | +751 · −300 pts | +702 · −300 pts |
| Payoff (ganho médio ÷ perda média) | 2,12 | 2,51 | 2,34 |
| Fator de lucro (total ganho ÷ total perdido) | 1,07 | 1,15 | 1,12 |
| Resultado médio por operação | +13,7 pts (+28,7 sem custo) | +31,3 pts (+46,3 sem custo) | +23,9 pts (+38,9 sem custo) |
| **Lucro líquido** | **+6.585 pts · R\$ 1.317** | **+20.980 pts · R\$ 4.196** | **+27.565 pts · R\$ 5.513** |
| Pior queda (drawdown) | −15.645 pts · −R\$ 3.129 | −8.825 pts · −R\$ 1.765 | −15.645 pts · −R\$ 3.129 |
| Maior sequência de perdas | 13 seguidas | 14 seguidas | 14 seguidas |
| Compras: acerto · lucro | 37% · +7.590 pts | 34% · +20.525 pts | 35% · +28.115 pts |
| Vendas: acerto · lucro | 30% · −1.005 pts | 30% · +455 pts | 30% · −550 pts |

### Versão alvo 3.000, stop 200 (payoff 5 do vídeo)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 529 | 749 | 1.278 |
| Operações por mês | 19,6 | 20,8 | 20,3 |
| Taxa de acerto | 25,7% | 22,7% | 23,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 0% / 72% / 28% | 1% / 75% / 24% | 1% / 74% / 25% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +656 · −210 pts | +795 · −212 pts | +734 · −211 pts |
| Payoff (ganho médio ÷ perda média) | 3,13 | 3,76 | 3,48 |
| Fator de lucro (total ganho ÷ total perdido) | 1,08 | 1,10 | 1,10 |
| Resultado médio por operação | +13,0 pts (+28,0 sem custo) | +17,0 pts (+32,0 sem custo) | +15,3 pts (+30,3 sem custo) |
| **Lucro líquido** | **+6.855 pts · R\$ 1.371** | **+12.720 pts · R\$ 2.544** | **+19.575 pts · R\$ 3.915** |
| Pior queda (drawdown) | −11.150 pts · −R\$ 2.230 | −8.275 pts · −R\$ 1.655 | −11.150 pts · −R\$ 2.230 |
| Maior sequência de perdas | 16 seguidas | 25 seguidas | 25 seguidas |
| Compras: acerto · lucro | 29% · +7.445 pts | 23% · +7.315 pts | 25% · +14.760 pts |
| Vendas: acerto · lucro | 23% · −590 pts | 23% · +5.405 pts | 23% · +4.815 pts |

### Versão alvo 600 (2 para 1)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 599 | 857 | 1.456 |
| Operações por mês | 22,2 | 23,8 | 23,1 |
| Taxa de acerto | 39,1% | 38,7% | 38,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 29% / 57% / 14% | 32% / 57% / 11% | 31% / 57% / 12% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +477 · −302 pts | +518 · −299 pts | +501 · −300 pts |
| Payoff (ganho médio ÷ perda média) | 1,58 | 1,73 | 1,67 |
| Fator de lucro (total ganho ÷ total perdido) | 1,01 | 1,09 | 1,06 |
| Resultado médio por operação | +2,6 pts (+17,6 sem custo) | +17,4 pts (+32,4 sem custo) | +11,3 pts (+26,3 sem custo) |
| **Lucro líquido** | **+1.575 pts · R\$ 315** | **+14.925 pts · R\$ 2.985** | **+16.500 pts · R\$ 3.300** |
| Pior queda (drawdown) | −11.035 pts · −R\$ 2.207 | −8.415 pts · −R\$ 1.683 | −11.150 pts · −R\$ 2.230 |
| Maior sequência de perdas | 9 seguidas | 10 seguidas | 10 seguidas |
| Compras: acerto · lucro | 43% · +5.865 pts | 41% · +17.955 pts | 42% · +23.820 pts |
| Vendas: acerto · lucro | 36% · −4.290 pts | 36% · −3.030 pts | 36% · −7.320 pts |

### Versão com break even a 300 pts

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 521 | 751 | 1.272 |
| Operações por mês | 19,3 | 20,9 | 20,2 |
| Taxa de acerto | 29,0% | 28,5% | 28,7% |
| Bateram o alvo / o stop / zeraram no fim do dia | 14% / 53% / 18% | 17% / 54% / 15% | 16% / 53% / 16% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +658 · −241 pts | +723 · −245 pts | +696 · −243 pts |
| Payoff (ganho médio ÷ perda média) | 2,73 | 2,96 | 2,86 |
| Fator de lucro (total ganho ÷ total perdido) | 1,11 | 1,18 | 1,15 |
| Resultado médio por operação | +19,5 pts (+34,5 sem custo) | +31,1 pts (+46,1 sem custo) | +26,4 pts (+41,4 sem custo) |
| **Lucro líquido** | **+10.180 pts · R\$ 2.036** | **+23.390 pts · R\$ 4.678** | **+33.570 pts · R\$ 6.714** |
| Pior queda (drawdown) | −11.065 pts · −R\$ 2.213 | −9.710 pts · −R\$ 1.942 | −11.065 pts · −R\$ 2.213 |
| Maior sequência de perdas | 15 seguidas | 17 seguidas | 17 seguidas |
| Compras: acerto · lucro | 32% · +11.180 pts | 31% · +24.215 pts | 31% · +35.395 pts |
| Vendas: acerto · lucro | 26% · −1.000 pts | 26% · −825 pts | 26% · −1.825 pts |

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
| **ATR 0,15 / 0,51** | **R\$ 28.067** · +22,5% | −15,9% | 16,8% · 0,57 | 48% · 55% | −6,8% · +15,4% |
| **como no vídeo (alvo 1.000)** | **R\$ 30.693** · +24,7% | −16,3% | 15,8% · 0,71 | 55% · 56% | −6,6% · +12,0% |
| **alvo 2.000** | **R\$ 29.707** · +23,9% | −21,8% | 17,4% · 0,63 | 52% · 56% | −6,8% · +12,7% |
| **alvo 3.000, stop 200 (payoff 5 do vídeo)** | **R\$ 25.608** · +20,3% | −14,4% | 16,0% · 0,48 | 56% · 55% | −6,9% · +12,1% |
| **alvo 600 (2 para 1)** | **R\$ 24.452** · +19,2% | −13,0% | 13,9% · 0,47 | 55% · 53% | −6,0% · +12,0% |
| **com break even a 300 pts** | **R\$ 34.095** · +27,3% | −14,5% | 15,1% · 0,87 | 50% · 61% | −6,0% · +12,7% |
| **risco 1%** | **R\$ 34.320** · +27,5% | −30,3% | 23,0% · 0,64 | 48% · 60% | −9,7% · +20,3% |
| **pura** | **R\$ 15.205** · +8,6% | −21,6% | 16,8% · −0,15 | 44% · 45% | −7,4% · +14,2% |
| **CDI** | **R\$ 18.463** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.638** · +9,2% | −22,3% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/explosao-da-bollinger_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,15 / 0,51** | −2,4% | +7,7% | +55,2% | −5,2% | +55,2% | +16,8% | **+180,7%** (+22,5% · R\$ 28.067) |
| **como no vídeo (alvo 1.000)** | −2,5% | +5,3% | +45,3% | +0,8% | +72,0% | +18,7% | **+206,9%** (+24,7% · R\$ 30.693) |
| **alvo 2.000** | −10,2% | +8,4% | +46,8% | +0,9% | +51,6% | +36,0% | **+197,1%** (+23,9% · R\$ 29.707) |
| **alvo 3.000, stop 200 (payoff 5 do vídeo)** | −10,5% | +20,9% | +33,2% | +2,3% | +39,1% | +25,0% | **+156,1%** (+20,3% · R\$ 25.608) |
| **alvo 600 (2 para 1)** | 0,0% | −0,2% | +30,5% | −2,5% | +72,3% | +11,8% | **+144,5%** (+19,2% · R\$ 24.452) |
| **com break even a 300 pts** | −0,2% | +6,3% | +45,6% | +4,3% | +79,1% | +18,2% | **+241,0%** (+27,3% · R\$ 34.095) |
| **risco 1%** | −4,0% | +2,8% | +78,6% | −18,4% | +95,5% | +22,0% | **+243,2%** (+27,5% · R\$ 34.320) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *CDI* | *alvo 3.000, stop 200 (payoff 5 do vídeo)* | *risco 1%* | *CDI* | *risco 1%* | *alvo 2.000* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

![Retorno por ano](setups/img/explosao-da-bollinger_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,15 / 0,51 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | −0,6% | −0,8% | +0,6% | −3,4% |
> | dez/2021 | −1,8% | −3,3% | +0,7% | +2,9% |
> | jan/2022 | +0,5% | +0,1% | +0,7% | +7,0% |
> | fev/2022 | −5,2% | −9,6% | +0,8% | +0,9% |
> | mar/2022 | +5,1% | +7,6% | +0,9% | +6,1% |
> | abr/2022 | −1,0% | −2,4% | +0,8% | −10,1% |
> | mai/2022 | −5,0% | −6,9% | +1,0% | +3,2% |
> | jun/2022 | +0,4% | −0,2% | +1,0% | −11,5% |
> | jul/2022 | −4,8% | −7,5% | +1,0% | +4,7% |
> | ago/2022 | +8,3% | +13,6% | +1,2% | +6,2% |
> | set/2022 | +1,0% | +0,8% | +1,1% | +0,5% |
> | out/2022 | −1,1% | −1,6% | +1,0% | +5,5% |
> | nov/2022 | +4,3% | +4,3% | +1,0% | −3,1% |
> | dez/2022 | +6,1% | +7,1% | +1,1% | −2,4% |
> | jan/2023 | +15,4% | +20,3% | +1,1% | +3,4% |
> | fev/2023 | +9,7% | +13,9% | +0,9% | −7,5% |
> | mar/2023 | −1,6% | −3,2% | +1,2% | −2,9% |
> | abr/2023 | +2,8% | +3,8% | +0,9% | +2,5% |
> | mai/2023 | +5,1% | +7,7% | +1,1% | +3,7% |
> | jun/2023 | +7,8% | +12,9% | +1,1% | +9,0% |
> | jul/2023 | +0,6% | +0,5% | +1,1% | +3,3% |
> | ago/2023 | +4,9% | +7,8% | +1,1% | −5,1% |
> | set/2023 | +0,7% | +0,6% | +1,0% | +0,7% |
> | out/2023 | −0,9% | −2,5% | +1,0% | −2,9% |
> | nov/2023 | +2,0% | +2,0% | +0,9% | +12,5% |
> | dez/2023 | −0,4% | −1,6% | +0,9% | +5,4% |
> | jan/2024 | −2,6% | −5,9% | +1,0% | −4,8% |
> | fev/2024 | +1,7% | +2,4% | +0,8% | +1,0% |
> | mar/2024 | +0,9% | +0,9% | +0,8% | −0,7% |
> | abr/2024 | +1,0% | +2,1% | +0,9% | −1,7% |
> | mai/2024 | −3,7% | −7,8% | +0,8% | −3,0% |
> | jun/2024 | −3,7% | −7,8% | +0,8% | +1,5% |
> | jul/2024 | −1,2% | −3,0% | +0,9% | +3,0% |
> | ago/2024 | +5,0% | +8,7% | +0,9% | +6,5% |
> | set/2024 | −0,0% | −0,5% | +0,8% | −3,1% |
> | out/2024 | −4,7% | −9,7% | +0,9% | −1,6% |
> | nov/2024 | −0,9% | −2,5% | +0,8% | −3,1% |
> | dez/2024 | +3,4% | +4,7% | +0,8% | −4,3% |
> | jan/2025 | +5,6% | +8,3% | +1,0% | +4,9% |
> | fev/2025 | +0,1% | −0,7% | +1,0% | −2,6% |
> | mar/2025 | +10,3% | +17,0% | +1,0% | +6,1% |
> | abr/2025 | +1,8% | +3,2% | +1,1% | +3,7% |
> | mai/2025 | +6,8% | +11,3% | +1,1% | +1,5% |
> | jun/2025 | +2,4% | +3,9% | +1,1% | +1,3% |
> | jul/2025 | +3,9% | +5,8% | +1,3% | −4,2% |
> | ago/2025 | +5,1% | +7,2% | +1,2% | +6,3% |
> | set/2025 | +0,1% | −0,8% | +1,2% | +3,4% |
> | out/2025 | +2,9% | +3,6% | +1,3% | +2,3% |
> | nov/2025 | +6,2% | +11,1% | +1,1% | +6,4% |
> | dez/2025 | +0,2% | +0,5% | +1,1% | +1,3% |
> | jan/2026 | −0,2% | −0,3% | +1,2% | +12,6% |
> | fev/2026 | −2,5% | −1,9% | +1,0% | +4,1% |
> | mar/2026 | −5,2% | −3,4% | +1,2% | −0,7% |
> | abr/2026 | +5,5% | +5,7% | +1,1% | −0,1% |
> | mai/2026 | +4,8% | +5,2% | +1,1% | −7,2% |
> | jun/2026 | −1,4% | −1,3% | +1,1% | −1,0% |
> | jul/2026 | +0,1% | +0,2% | +1,2% | +3,5% |
> | ago/2026 | +10,9% | +11,3% | +1,1% | −0,3% |
> | set/2026 | −3,9% | −2,6% | +1,1% | +5,0% |
> | out/2026 | +2,5% | +1,9% | +1,1% | −9,9% |
> | nov/2026 | +13,8% | +12,6% | +1,0% | +6,2% |
> | dez/2026 | −6,8% | −5,5% | +0,7% | −7,5% |
> | **Acumulado** | **+180,7%** | **+243,2%** | **+84,6%** | **+56,4%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,15 / 0,51** | +29% ao ano · queda −35% | +23% ao ano · queda −16% | +18% ao ano · queda −7% | +15% ao ano · queda −3% |
| **como no vídeo (alvo 1.000)** | +34% ao ano · queda −35% | +25% ao ano · queda −16% | +19% ao ano · queda −6% | +16% ao ano · queda −2% |
| **alvo 2.000** | +32% ao ano · queda −44% | +24% ao ano · queda −22% | +19% ao ano · queda −8% | +16% ao ano · queda −2% |
| **alvo 3.000, stop 200 (payoff 5 do vídeo)** | +25% ao ano · queda −33% | +20% ao ano · queda −14% | +17% ao ano · queda −6% | +15% ao ano · queda −2% |
| **alvo 600 (2 para 1)** | +24% ao ano · queda −30% | +19% ao ano · queda −13% | +16% ao ano · queda −5% | +15% ao ano · queda −2% |
| **com break even a 300 pts** | +40% ao ano · queda −32% | +27% ao ano · queda −15% | +20% ao ano · queda −5% | +17% ao ano · queda −2% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 18/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1267 operações, 34% de acerto e fator de lucro 1,20. O vídeo mostra: 2.700 operações · 32% de acerto · payoff 2,73 (desde 2015, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,07R por operação no treino (p 0,027) e +0,06R no teste (p 0,006). |
| **É sorte de parâmetro?** | 12 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (+0,02 a +0,15R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,07 → +0,06R · sem a média de 50: +0,07 → +0,05R · sem a média de 200: −0,02 → +0,02R · Bollinger desvio 2,5: +0,13 → +0,06R · o dia todo (9h–17h): +0,08 → +0,00R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,07 → +0,06R · 25 pts: +0,04 → +0,02R · 30 pts: +0,02 → +0,01R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,15 / 0,51 foi de −R\$ 2.392 por contrato (começou em nov/2021, recuperada em jan/2023); 19 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,15 / 0,51 + CDI ficou abaixo do CDI em 52% dos meses. O resultado aparece no ano.
- **Anos negativos:** 2021, 2022, 2024.
- **As compras carregam o setup:** compras +0,15R × vendas −0,01R por operação.
- **Acerto de ~29%:** a maioria das operações dá stop; sequências de stops são normais.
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
<summary><b>Ficha completa de Explosão da Bollinger</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.229 | 1.229 | 1.229 |
| Operações por ano | 239 | 239 | 239 |
| Taxa de acerto | 28,5% | 28,5% | 28,5% |
| Payoff (ganho médio ÷ perda média) | 2,79 | 2,79 | 2,79 |
| Expectativa por operação (em R) | 0,061 | 0,061 | 0,061 |
| Fator de lucro | 1,11 | 1,11 | 1,11 |
| Pontos no período | 24.482 | 24.482 | 24.482 |
| Lucro com 1 contrato fixo | R\$ 4.896 | R\$ 4.896 | R\$ 4.896 |
| Capital final | R\$ 179.589 | R\$ 179.589 | R\$ 261.514 |
| Múltiplo do capital | 1,80× | 1,80× | 2,62× |
| Rentabilidade ao ano | +12,1% | +12,1% | +20,5% |
| Pior queda do período | -36,6% | -36,6% | -61,7% |
| Pior queda dentro de um ano | -33,8% | -33,8% | -58,1% |
| Cauda — pior em 1 de 20 anos | -32,2% | -32,2% | -54,9% |
| Maior tempo sem novo topo (dias) | 640 | 640 | 645 |
| Meses positivos | 48% | 48% | 48% |
| Sharpe | 0,63 | 0,63 | 0,64 |
| Sortino | 1,37 | 1,37 | 1,41 |
| Pregões para dobrar o capital | — | — | 952 |
| Contratos na 1ª operação | 12 | 12 | 24 |
| Maior lote | 31 | 31 | 90 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
