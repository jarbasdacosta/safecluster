---
title: Donchian com Médias
date: 2026-12-18
tags: [setup, win]
---

**Quando o preço faz máxima de 20 velas com as três médias alinhadas abaixo, entra atrás da tendência: perde pouco muitas vezes e ganha muito de vez em quando.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · das 10h às 16h

🎬 **Vídeo de origem:** [Arthur 777 – "perde quase sempre, mas quando acerta paga tudo"](https://youtu.be/11F3W1gsnGM) · testado de forma independente nos nossos dados em 18/12/2026 · página gerada em 18/12/2026 21:49 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 1.088.599** arriscando **1% do capital** por operação (+59% ao ano · pior queda −26% · cauda −39%)
> - **R\$ 4.247.779** arriscando **2% do capital** por operação (+107% ao ano · pior queda −47% · cauda −64%)
>
> - **R\$ 184.268** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **39 operações** · acerto 21% · **+0,22R por operação** (no teste 2024 →: +0,23R) · líquido +2.974 pts (R\$ 595 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/donchian-com-medias_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Canal** | a vela fecha **acima da máxima das 20 velas anteriores** | fecha **abaixo da mínima das 20 anteriores** |
| **2. Médias** | fecha **acima** das médias exponenciais de 20, 50 e 200 | fecha **abaixo** das três |
| **3. Horário** | só das **10h às 16h** | igual |
| **Entrada** | **a mercado** na abertura da vela seguinte | igual |
| **Alvo · stop** | 100 · 300 pts no vídeo → em ATR aqui | igual |
| **Break even** | vela fechando com **300 pts** de lucro move o stop para a entrada | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,10 / 1,29**), a mesma que a bateria testou em 18/12/2026. Os valores em pontos usam o ATR de 2.900 pts e o preço de 168.005 do último dado (18/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h00 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,103 ATR · ≈ 298 pts hoje |
| **Alvo** | 1,286 ATR · ≈ 3.730 pts hoje (12,5× o stop) |
| **Break even** | vela fechando com lucro de 0,154 ATR · ≈ 448 pts hoje leva o stop para o preço de entrada |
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
| **ATR 0,10 / 1,29** (principal) | stop 0,103 ATR · alvo 1,286 ATR (12,5× o stop) | 20% · 5,29 | +45,6 → +45,5 | +41,1% | −10,5% |
| **como no vídeo (alvo 100, break even 300)** | stop 300 · alvo 100 pts | 76% · 0,27 | −10,8 → −7,5 | +2,3% | −14,7% |
| **alvo 1.000** | stop 300 · alvo 1.000 pts | 28% · 3,08 | +34,9 → +32,2 | +34,1% | −11,7% |
| **alvo 2.500, stop 200 (payoff 5 do vídeo)** | stop 200 · alvo 2.500 pts | 19% · 5,66 | +46,6 → +50,2 | +45,1% | −11,4% |
| **sem break even** | stop 300 · alvo 100 pts | 76% · 0,27 | −10,8 → −7,5 | +2,3% | −14,7% |
| **canal de 40 períodos** | stop 300 · alvo 100 pts | 77% · 0,27 | −7,2 → −4,2 | +7,3% | −10,8% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,10 / 1,29

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 577 | 772 | 1.349 |
| Operações por mês | 21,4 | 21,4 | 21,4 |
| Taxa de acerto | 20,3% | 19,0% | 19,6% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 67% / 20% | 2% / 66% / 18% | 1% / 66% / 19% |
| Stop típico | 197 pts | 193 pts | 195 pts |
| Ganho médio · perda média | +969 · −189 pts | +1.101 · −203 pts | +1.042 · −197 pts |
| Payoff (ganho médio ÷ perda média) | 5,12 | 5,43 | 5,29 |
| Fator de lucro (total ganho ÷ total perdido) | 1,30 | 1,28 | 1,29 |
| Resultado médio por operação | +45,6 pts (+60,6 sem custo) | +45,5 pts (+60,5 sem custo) | +45,6 pts (+60,6 sem custo) |
| **Lucro líquido** | **+26.291 pts · R\$ 5.258** | **+35.164 pts · R\$ 7.033** | **+61.455 pts · R\$ 12.291** |
| Pior queda (drawdown) | −6.545 pts · −R\$ 1.309 | −5.291 pts · −R\$ 1.058 | −6.545 pts · −R\$ 1.309 |
| Maior sequência de perdas | 22 seguidas | 20 seguidas | 22 seguidas |
| Compras: acerto · lucro | 25% · +25.065 pts | 19% · +19.644 pts | 21% · +44.709 pts |
| Vendas: acerto · lucro | 16% · +1.226 pts | 19% · +15.520 pts | 18% · +16.746 pts |

### Versão como no vídeo (alvo 100, break even 300)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 1.149 | 1.567 | 2.716 |
| Operações por mês | 42,6 | 43,5 | 43,1 |
| Taxa de acerto | 76,0% | 76,6% | 76,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 76% / 24% / 0% | 77% / 23% / 1% | 76% / 23% / 0% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +85 · −314 pts | +85 · −311 pts | +85 · −312 pts |
| Payoff (ganho médio ÷ perda média) | 0,27 | 0,27 | 0,27 |
| Fator de lucro (total ganho ÷ total perdido) | 0,86 | 0,90 | 0,88 |
| Resultado médio por operação | −10,8 pts (+4,2 sem custo) | −7,5 pts (+7,5 sem custo) | −8,9 pts (+6,1 sem custo) |
| **Lucro líquido** | **−12.375 pts · −R\$ 2.475** | **−11.680 pts · −R\$ 2.336** | **−24.055 pts · −R\$ 4.811** |
| Pior queda (drawdown) | −13.620 pts · −R\$ 2.724 | −12.265 pts · −R\$ 2.453 | −25.385 pts · −R\$ 5.077 |
| Maior sequência de perdas | 5 seguidas | 5 seguidas | 5 seguidas |
| Compras: acerto · lucro | 76% · −6.680 pts | 77% · −3.230 pts | 77% · −9.910 pts |
| Vendas: acerto · lucro | 76% · −5.695 pts | 76% · −8.450 pts | 76% · −14.145 pts |

### Versão alvo 1.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 608 | 816 | 1.424 |
| Operações por mês | 22,5 | 22,7 | 22,6 |
| Taxa de acerto | 27,8% | 27,8% | 27,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 17% / 56% / 13% | 17% / 54% / 13% | 17% / 55% / 13% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +773 · −249 pts | +745 · −243 pts | +757 · −245 pts |
| Payoff (ganho médio ÷ perda média) | 3,10 | 3,07 | 3,08 |
| Fator de lucro (total ganho ÷ total perdido) | 1,19 | 1,18 | 1,19 |
| Resultado médio por operação | +34,9 pts (+49,9 sem custo) | +32,2 pts (+47,2 sem custo) | +33,4 pts (+48,4 sem custo) |
| **Lucro líquido** | **+21.240 pts · R\$ 4.248** | **+26.260 pts · R\$ 5.252** | **+47.500 pts · R\$ 9.500** |
| Pior queda (drawdown) | −7.705 pts · −R\$ 1.541 | −7.260 pts · −R\$ 1.452 | −7.705 pts · −R\$ 1.541 |
| Maior sequência de perdas | 11 seguidas | 19 seguidas | 19 seguidas |
| Compras: acerto · lucro | 31% · +14.885 pts | 30% · +21.575 pts | 30% · +36.460 pts |
| Vendas: acerto · lucro | 25% · +6.355 pts | 26% · +4.685 pts | 26% · +11.040 pts |

### Versão alvo 2.500, stop 200 (payoff 5 do vídeo)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 597 | 802 | 1.399 |
| Operações por mês | 22,1 | 22,3 | 22,2 |
| Taxa de acerto | 19,6% | 18,7% | 19,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 65% / 20% | 2% / 67% / 17% | 2% / 66% / 18% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +973 · −179 pts | +1.046 · −179 pts | +1.014 · −179 pts |
| Payoff (ganho médio ÷ perda média) | 5,43 | 5,85 | 5,66 |
| Fator de lucro (total ganho ÷ total perdido) | 1,32 | 1,34 | 1,34 |
| Resultado médio por operação | +46,6 pts (+61,6 sem custo) | +50,2 pts (+65,2 sem custo) | +48,6 pts (+63,6 sem custo) |
| **Lucro líquido** | **+27.805 pts · R\$ 5.561** | **+40.225 pts · R\$ 8.045** | **+68.030 pts · R\$ 13.606** |
| Pior queda (drawdown) | −7.220 pts · −R\$ 1.444 | −6.010 pts · −R\$ 1.202 | −7.220 pts · −R\$ 1.444 |
| Maior sequência de perdas | 24 seguidas | 23 seguidas | 24 seguidas |
| Compras: acerto · lucro | 23% · +22.580 pts | 18% · +19.365 pts | 20% · +41.945 pts |
| Vendas: acerto · lucro | 17% · +5.225 pts | 19% · +20.860 pts | 18% · +26.085 pts |

### Versão sem break even

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 1.149 | 1.567 | 2.716 |
| Operações por mês | 42,6 | 43,5 | 43,1 |
| Taxa de acerto | 76,0% | 76,6% | 76,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 76% / 24% / 0% | 77% / 23% / 1% | 76% / 23% / 0% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +85 · −314 pts | +85 · −311 pts | +85 · −312 pts |
| Payoff (ganho médio ÷ perda média) | 0,27 | 0,27 | 0,27 |
| Fator de lucro (total ganho ÷ total perdido) | 0,86 | 0,90 | 0,88 |
| Resultado médio por operação | −10,8 pts (+4,2 sem custo) | −7,5 pts (+7,5 sem custo) | −8,9 pts (+6,1 sem custo) |
| **Lucro líquido** | **−12.375 pts · −R\$ 2.475** | **−11.680 pts · −R\$ 2.336** | **−24.055 pts · −R\$ 4.811** |
| Pior queda (drawdown) | −13.620 pts · −R\$ 2.724 | −12.265 pts · −R\$ 2.453 | −25.385 pts · −R\$ 5.077 |
| Maior sequência de perdas | 5 seguidas | 5 seguidas | 5 seguidas |
| Compras: acerto · lucro | 76% · −6.680 pts | 77% · −3.230 pts | 77% · −9.910 pts |
| Vendas: acerto · lucro | 76% · −5.695 pts | 76% · −8.450 pts | 76% · −14.145 pts |

### Versão canal de 40 períodos

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 934 | 1.295 | 2.229 |
| Operações por mês | 34,6 | 36,0 | 35,4 |
| Taxa de acerto | 76,9% | 77,5% | 77,2% |
| Bateram o alvo / o stop / zeraram no fim do dia | 77% / 23% / 0% | 77% / 22% / 1% | 77% / 22% / 0% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +85 · −314 pts | +85 · −310 pts | +85 · −312 pts |
| Payoff (ganho médio ÷ perda média) | 0,27 | 0,27 | 0,27 |
| Fator de lucro (total ganho ÷ total perdido) | 0,90 | 0,94 | 0,92 |
| Resultado médio por operação | −7,2 pts (+7,8 sem custo) | −4,2 pts (+10,8 sem custo) | −5,5 pts (+9,5 sem custo) |
| **Lucro líquido** | **−6.725 pts · −R\$ 1.345** | **−5.445 pts · −R\$ 1.089** | **−12.170 pts · −R\$ 2.434** |
| Pior queda (drawdown) | −7.860 pts · −R\$ 1.572 | −7.700 pts · −R\$ 1.540 | −13.390 pts · −R\$ 2.678 |
| Maior sequência de perdas | 4 seguidas | 4 seguidas | 4 seguidas |
| Compras: acerto · lucro | 75% · −6.030 pts | 78% · −1.240 pts | 77% · −7.270 pts |
| Vendas: acerto · lucro | 78% · −695 pts | 77% · −4.205 pts | 77% · −4.900 pts |

![Pontos acumulados com 1 contrato](setups/img/donchian-com-medias_pontos.png)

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
| **ATR 0,10 / 1,29** | **R\$ 57.479** · +41,1% | −10,5% | 19,3% · 1,26 | 66% · 56% | −7,5% · +16,8% |
| **como no vídeo (alvo 100, break even 300)** | **R\$ 11.240** · +2,3% | −14,7% | 7,8% · −1,22 | 31% · 39% | −3,4% · +6,2% |
| **alvo 1.000** | **R\$ 44.435** · +34,1% | −11,7% | 16,8% · 1,11 | 63% · 65% | −5,2% · +12,7% |
| **alvo 2.500, stop 200 (payoff 5 do vídeo)** | **R\$ 66.252** · +45,1% | −11,4% | 18,1% · 1,48 | 66% · 56% | −5,4% · +17,8% |
| **sem break even** | **R\$ 11.240** · +2,3% | −14,7% | 7,8% · −1,22 | 31% · 39% | −3,4% · +6,2% |
| **canal de 40 períodos** | **R\$ 14.300** · +7,3% | −10,8% | 6,9% · −0,69 | 37% · 40% | −2,5% · +5,3% |
| **risco 1%** | **R\$ 205.021** · +81,2% | −23,6% | 40,2% · 1,37 | 66% · 65% | −11,4% · +44,8% |
| **pura** | **R\$ 31.150** · +25,0% | −12,5% | 19,3% · 0,63 | 60% · 55% | −8,1% · +15,4% |
| **CDI** | **R\$ 18.463** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.638** · +9,2% | −22,3% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/donchian-com-medias_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,10 / 1,29** | −6,9% | +74,2% | +29,5% | +17,2% | +46,7% | +59,1% | **+474,8%** (+41,1% · R\$ 57.479) |
| **como no vídeo (alvo 100, break even 300)** | +0,2% | −0,9% | +0,4% | −1,9% | +12,5% | +2,1% | **+12,4%** (+2,3% · R\$ 11.240) |
| **alvo 1.000** | −2,2% | +61,3% | +21,0% | +15,3% | +51,6% | +33,2% | **+344,3%** (+34,1% · R\$ 44.435) |
| **alvo 2.500, stop 200 (payoff 5 do vídeo)** | −9,5% | +79,9% | +33,1% | +16,1% | +46,2% | +80,0% | **+562,5%** (+45,1% · R\$ 66.252) |
| **sem break even** | +0,2% | −0,9% | +0,4% | −1,9% | +12,5% | +2,1% | **+12,4%** (+2,3% · R\$ 11.240) |
| **canal de 40 períodos** | −0,7% | +10,1% | +2,3% | +6,9% | +12,3% | +6,4% | **+43,0%** (+7,3% · R\$ 14.300) |
| **risco 1%** | −14,9% | +173,6% | +51,8% | +25,9% | +129,6% | +100,6% | **+1950,2%** (+81,2% · R\$ 205.021) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *CDI* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

![Retorno por ano](setups/img/donchian-com-medias_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,10 / 1,29 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | −1,8% | −3,9% | +0,6% | −3,4% |
> | dez/2021 | −5,1% | −11,4% | +0,7% | +2,9% |
> | jan/2022 | +3,7% | +8,4% | +0,7% | +7,0% |
> | fev/2022 | −3,8% | −10,9% | +0,8% | +0,9% |
> | mar/2022 | +6,5% | +12,4% | +0,9% | +6,1% |
> | abr/2022 | +5,0% | +10,8% | +0,8% | −10,1% |
> | mai/2022 | −1,6% | −4,4% | +1,0% | +3,2% |
> | jun/2022 | +2,6% | +3,5% | +1,0% | −11,5% |
> | jul/2022 | −1,6% | −5,0% | +1,0% | +4,7% |
> | ago/2022 | +16,8% | +44,8% | +1,2% | +6,2% |
> | set/2022 | +10,9% | +22,6% | +1,1% | +0,5% |
> | out/2022 | +7,3% | +13,6% | +1,0% | +5,5% |
> | nov/2022 | +4,8% | +6,2% | +1,0% | −3,1% |
> | dez/2022 | +7,8% | +13,0% | +1,1% | −2,4% |
> | jan/2023 | +2,8% | +3,8% | +1,1% | +3,4% |
> | fev/2023 | +3,2% | +5,6% | +0,9% | −7,5% |
> | mar/2023 | +2,7% | +4,5% | +1,2% | −2,9% |
> | abr/2023 | −0,1% | −1,4% | +0,9% | +2,5% |
> | mai/2023 | +7,7% | +17,3% | +1,1% | +3,7% |
> | jun/2023 | +3,7% | +7,5% | +1,1% | +9,0% |
> | jul/2023 | −1,7% | −5,4% | +1,1% | +3,3% |
> | ago/2023 | −1,8% | −6,1% | +1,1% | −5,1% |
> | set/2023 | −0,4% | −3,3% | +1,0% | +0,7% |
> | out/2023 | +0,3% | −1,4% | +1,0% | −2,9% |
> | nov/2023 | +6,7% | +14,0% | +0,9% | +12,5% |
> | dez/2023 | +3,7% | +10,4% | +0,9% | +5,4% |
> | jan/2024 | −0,1% | −2,5% | +1,0% | −4,8% |
> | fev/2024 | +4,0% | +9,3% | +0,8% | +1,0% |
> | mar/2024 | +2,2% | +4,9% | +0,8% | −0,7% |
> | abr/2024 | −3,4% | −9,2% | +0,9% | −1,7% |
> | mai/2024 | +0,5% | +0,4% | +0,8% | −3,0% |
> | jun/2024 | +1,4% | +2,5% | +0,8% | +1,5% |
> | jul/2024 | −0,7% | −2,6% | +0,9% | +3,0% |
> | ago/2024 | +2,8% | +6,1% | +0,9% | +6,5% |
> | set/2024 | −1,2% | −5,0% | +0,8% | −3,1% |
> | out/2024 | +0,1% | −0,9% | +0,9% | −1,6% |
> | nov/2024 | +2,4% | +4,7% | +0,8% | −3,1% |
> | dez/2024 | +8,4% | +18,3% | +0,8% | −4,3% |
> | jan/2025 | +7,3% | +18,6% | +1,0% | +4,9% |
> | fev/2025 | +4,9% | +10,7% | +1,0% | −2,6% |
> | mar/2025 | +5,3% | +12,1% | +1,0% | +6,1% |
> | abr/2025 | −5,4% | −10,1% | +1,1% | +3,7% |
> | mai/2025 | +8,2% | +19,0% | +1,1% | +1,5% |
> | jun/2025 | +0,5% | +0,3% | +1,1% | +1,3% |
> | jul/2025 | +2,4% | +4,4% | +1,3% | −4,2% |
> | ago/2025 | +4,6% | +8,8% | +1,2% | +6,3% |
> | set/2025 | +1,4% | +1,3% | +1,2% | +3,4% |
> | out/2025 | +0,8% | −0,3% | +1,3% | +2,3% |
> | nov/2025 | +5,8% | +14,2% | +1,1% | +6,4% |
> | dez/2025 | +3,8% | +10,9% | +1,1% | +1,3% |
> | jan/2026 | +6,0% | +11,2% | +1,2% | +12,6% |
> | fev/2026 | +2,4% | +2,5% | +1,0% | +4,1% |
> | mar/2026 | +4,0% | +4,6% | +1,2% | −0,7% |
> | abr/2026 | +2,8% | +4,9% | +1,1% | −0,1% |
> | mai/2026 | +4,9% | +7,7% | +1,1% | −7,2% |
> | jun/2026 | +1,5% | +2,0% | +1,1% | −1,0% |
> | jul/2026 | +13,2% | +22,9% | +1,2% | +3,5% |
> | ago/2026 | +4,9% | +7,0% | +1,1% | −0,3% |
> | set/2026 | −0,5% | −0,6% | +1,1% | +5,0% |
> | out/2026 | +6,0% | +7,4% | +1,1% | −9,9% |
> | nov/2026 | +11,1% | +14,8% | +1,0% | +6,2% |
> | dez/2026 | −7,5% | −9,4% | +0,7% | −7,5% |
> | **Acumulado** | **+474,8%** | **+1950,2%** | **+84,6%** | **+56,4%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,10 / 1,29** | +70% ao ano · queda −22% | +41% ao ano · queda −10% | +27% ao ano · queda −5% | +20% ao ano · queda −2% |
| **como no vídeo (alvo 100, break even 300)** | −8% ao ano · queda −45% | +2% ao ano · queda −15% | +8% ao ano · queda −4% | +10% ao ano · queda −1% |
| **alvo 1.000** | +55% ao ano · queda −24% | +34% ao ano · queda −12% | +23% ao ano · queda −5% | +18% ao ano · queda −2% |
| **alvo 2.500, stop 200 (payoff 5 do vídeo)** | +81% ao ano · queda −24% | +45% ao ano · queda −11% | +28% ao ano · queda −5% | +20% ao ano · queda −2% |
| **sem break even** | −8% ao ano · queda −45% | +2% ao ano · queda −15% | +8% ao ano · queda −4% | +10% ao ano · queda −1% |
| **canal de 40 períodos** | +2% ao ano · queda −28% | +7% ao ano · queda −11% | +10% ao ano · queda −2% | +11% ao ano · queda −1% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 18/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 2716 operações, 76% de acerto e fator de lucro 1,09. O vídeo mostra: 2.908 operações · 24% de acerto · payoff 3,46 (desde 2015, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,22R por operação no treino (p 0,004) e +0,23R no teste (p 0,000). |
| **É sorte de parâmetro?** | 9 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (−0,07 a +0,23R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,22 → +0,23R · sem as três médias: +0,12 → +0,11R · canal de 10 períodos: +0,22 → +0,15R · sem break even: +0,20 → +0,22R · o dia todo (9h–17h): +0,16 → +0,16R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,22 → +0,23R · 25 pts: +0,17 → +0,18R · 30 pts: +0,15 → +0,15R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,10 / 1,29 foi de −R\$ 1.309 por contrato (começou em dez/2021, recuperada em ago/2022); 22 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,10 / 1,29 + CDI ficou abaixo do CDI em 34% dos meses. O resultado aparece no ano.
- **Stop curto** (~195 pts): o custo e o escorregão pesam mais — veja "E se o custo for maior?".
- **Anos negativos:** 2021.
- **As compras carregam o setup:** compras +0,37R × vendas +0,10R por operação.
- **Acerto de ~20%:** a maioria das operações dá stop; sequências de stops são normais.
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
<summary><b>Ficha completa de Donchian com Médias</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.349 | 1.349 | 1.349 |
| Operações por ano | 262 | 262 | 262 |
| Taxa de acerto | 19,6% | 19,6% | 19,6% |
| Payoff (ganho médio ÷ perda média) | 5,38 | 5,38 | 5,38 |
| Expectativa por operação (em R) | 0,208 | 0,208 | 0,208 |
| Fator de lucro | 1,31 | 1,31 | 1,31 |
| Pontos no período | 61.455 | 61.455 | 61.455 |
| Lucro com 1 contrato fixo | R\$ 12.291 | R\$ 12.291 | R\$ 12.291 |
| Capital final | R\$ 1.088.599 | R\$ 1.088.599 | R\$ 4.247.779 |
| Múltiplo do capital | 10,89× | 10,89× | 42,48× |
| Rentabilidade ao ano | +59,1% | +59,1% | +107,2% |
| Pior queda do período | -26,0% | -26,0% | -46,6% |
| Pior queda dentro de um ano | -26,0% | -26,0% | -46,6% |
| Cauda — pior em 1 de 20 anos | -39,1% | -39,1% | -64,2% |
| Maior tempo sem novo topo (dias) | 272 | 272 | 312 |
| Meses positivos | 65% | 65% | 63% |
| Sharpe | 1,38 | 1,38 | 1,30 |
| Sortino | 4,25 | 4,25 | 4,00 |
| Pregões para dobrar o capital | 279 | 279 | 231 |
| Contratos na 1ª operação | 17 | 17 | 35 |
| Maior lote | 187 | 187 | 1.577 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
