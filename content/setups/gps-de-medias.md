---
title: GPS de Médias
date: 2026-12-17
tags: [setup, win]
---

**Quando as oito médias curtas estão enfileiradas e o preço rompe a banda de Bollinger, entra a favor com stop curto e alvo seis vezes maior.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · 10h–11h e 14h–16h

🎬 **Vídeo de origem:** [Arthur 777 – "criei um GPS BRUTAL de médias"](https://youtu.be/g0FJNSNubW8) · testado de forma independente nos nossos dados em 11/12/2026 · página gerada em 17/12/2026 18:44 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 683.525** arriscando **1% do capital** por operação (+45% ao ano · pior queda −25% · cauda −42%)
> - **R\$ 1.845.068** arriscando **2% do capital** por operação (+76% ao ano · pior queda −45% · cauda −68%)
>
> - **R\$ 184.174** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **36 operações** · acerto 22% · **+0,34R por operação** (no teste 2024 →: +0,17R) · líquido +4.490 pts (R\$ 898 por contrato)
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

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,10 / 1,29**), a mesma que a bateria testou em 11/12/2026. Os valores em pontos usam o ATR de 3.381 pts e o preço de 167.970 do último dado (17/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h00 às 11h00 e das 14h00 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,103 ATR · ≈ 348 pts hoje |
| **Alvo** | 1,286 ATR · ≈ 4.349 pts hoje (12,5× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,10 / 1,29** — stop 0,103 ATR · alvo 1,286 ATR (12,5× o stop); hoje ≈ 348 pts de stop e 4.349 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 3.381 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,10 / 1,29** (principal) | stop 0,103 ATR · alvo 1,286 ATR (12,5× o stop) | 23% · 4,16 | +53,7 → +32,2 | +35,6% | −15,3% |
| **como no vídeo (alvo 1.800)** | stop 300 · alvo 1.800 pts | 29% · 2,76 | +29,0 → +18,7 | +23,5% | −12,0% |
| **alvo 1.000** | stop 300 · alvo 1.000 pts | 31% · 2,35 | +14,5 → +12,2 | +18,9% | −12,0% |
| **alvo 2.500, stop 200** | stop 200 · alvo 2.500 pts | 21% · 4,25 | +42,7 → +14,3 | +26,9% | −14,1% |
| **com break even a 300 pts** | stop 300 · alvo 1.800 pts | 23% · 3,75 | +24,9 → +27,5 | +25,9% | −10,2% |
| **o dia todo (9h–17h)** | stop 300 · alvo 1.800 pts | 26% · 2,85 | +11,0 → −0,5 | +13,1% | −20,8% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,10 / 1,29

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 512 | 746 | 1.258 |
| Operações por mês | 19,0 | 20,7 | 20,0 |
| Taxa de acerto | 23,2% | 22,5% | 22,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 74% / 24% | 1% / 76% / 23% | 1% / 75% / 23% |
| Stop típico | 197 pts | 193 pts | 195 pts |
| Ganho médio · perda média | +944 · −216 pts | +969 · −240 pts | +958 · −230 pts |
| Payoff (ganho médio ÷ perda média) | 4,37 | 4,04 | 4,16 |
| Fator de lucro (total ganho ÷ total perdido) | 1,32 | 1,17 | 1,23 |
| Resultado médio por operação | +53,7 pts (+68,7 sem custo) | +32,2 pts (+47,2 sem custo) | +41,0 pts (+56,0 sem custo) |
| **Lucro líquido** | **+27.498 pts · R\$ 5.500** | **+24.028 pts · R\$ 4.806** | **+51.526 pts · R\$ 10.305** |
| Pior queda (drawdown) | −5.843 pts · −R\$ 1.169 | −8.974 pts · −R\$ 1.795 | −8.974 pts · −R\$ 1.795 |
| Maior sequência de perdas | 16 seguidas | 19 seguidas | 19 seguidas |
| Compras: acerto · lucro | 25% · +16.290 pts | 23% · +16.781 pts | 24% · +33.070 pts |
| Vendas: acerto · lucro | 21% · +11.208 pts | 22% · +7.248 pts | 22% · +18.456 pts |

### Versão como no vídeo (alvo 1.800)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 489 | 705 | 1.194 |
| Operações por mês | 18,1 | 19,6 | 19,0 |
| Taxa de acerto | 28,4% | 28,7% | 28,6% |
| Bateram o alvo / o stop / zeraram no fim do dia | 5% / 68% / 27% | 6% / 68% / 26% | 6% / 68% / 26% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +872 · −306 pts | +828 · −306 pts | +846 · −306 pts |
| Payoff (ganho médio ÷ perda média) | 2,85 | 2,70 | 2,76 |
| Fator de lucro (total ganho ÷ total perdido) | 1,13 | 1,09 | 1,11 |
| Resultado médio por operação | +29,0 pts (+44,0 sem custo) | +18,7 pts (+33,7 sem custo) | +23,0 pts (+38,0 sem custo) |
| **Lucro líquido** | **+14.195 pts · R\$ 2.839** | **+13.210 pts · R\$ 2.642** | **+27.405 pts · R\$ 5.481** |
| Pior queda (drawdown) | −9.340 pts · −R\$ 1.868 | −6.195 pts · −R\$ 1.239 | −9.340 pts · −R\$ 1.868 |
| Maior sequência de perdas | 14 seguidas | 18 seguidas | 18 seguidas |
| Compras: acerto · lucro | 31% · +11.835 pts | 32% · +17.545 pts | 32% · +29.380 pts |
| Vendas: acerto · lucro | 26% · +2.360 pts | 26% · −4.335 pts | 26% · −1.975 pts |

### Versão alvo 1.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 516 | 760 | 1.276 |
| Operações por mês | 19,1 | 21,1 | 20,3 |
| Taxa de acerto | 31,2% | 31,1% | 31,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 17% / 66% / 17% | 19% / 66% / 15% | 18% / 66% / 16% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +721 · −306 pts | +719 · −306 pts | +720 · −306 pts |
| Payoff (ganho médio ÷ perda média) | 2,36 | 2,35 | 2,35 |
| Fator de lucro (total ganho ÷ total perdido) | 1,07 | 1,06 | 1,06 |
| Resultado médio por operação | +14,5 pts (+29,5 sem custo) | +12,2 pts (+27,2 sem custo) | +13,1 pts (+28,1 sem custo) |
| **Lucro líquido** | **+7.505 pts · R\$ 1.501** | **+9.250 pts · R\$ 1.850** | **+16.755 pts · R\$ 3.351** |
| Pior queda (drawdown) | −9.225 pts · −R\$ 1.845 | −9.040 pts · −R\$ 1.808 | −9.225 pts · −R\$ 1.845 |
| Maior sequência de perdas | 14 seguidas | 15 seguidas | 15 seguidas |
| Compras: acerto · lucro | 34% · +10.215 pts | 36% · +18.825 pts | 35% · +29.040 pts |
| Vendas: acerto · lucro | 28% · −2.710 pts | 27% · −9.575 pts | 27% · −12.285 pts |

### Versão alvo 2.500, stop 200

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 533 | 777 | 1.310 |
| Operações por mês | 19,7 | 21,6 | 20,8 |
| Taxa de acerto | 21,8% | 21,1% | 21,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 2% / 76% / 23% | 2% / 78% / 20% | 2% / 77% / 21% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +953 · −210 pts | +864 · −213 pts | +901 · −212 pts |
| Payoff (ganho médio ÷ perda média) | 4,53 | 4,06 | 4,25 |
| Fator de lucro (total ganho ÷ total perdido) | 1,26 | 1,08 | 1,16 |
| Resultado médio por operação | +42,7 pts (+57,7 sem custo) | +14,3 pts (+29,3 sem custo) | +25,8 pts (+40,8 sem custo) |
| **Lucro líquido** | **+22.760 pts · R\$ 4.552** | **+11.100 pts · R\$ 2.220** | **+33.860 pts · R\$ 6.772** |
| Pior queda (drawdown) | −5.950 pts · −R\$ 1.190 | −9.190 pts · −R\$ 1.838 | −9.190 pts · −R\$ 1.838 |
| Maior sequência de perdas | 25 seguidas | 18 seguidas | 25 seguidas |
| Compras: acerto · lucro | 24% · +13.250 pts | 22% · +7.265 pts | 22% · +20.515 pts |
| Vendas: acerto · lucro | 20% · +9.510 pts | 21% · +3.835 pts | 20% · +13.345 pts |

### Versão com break even a 300 pts

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 494 | 714 | 1.208 |
| Operações por mês | 18,3 | 19,8 | 19,2 |
| Taxa de acerto | 23,3% | 23,4% | 23,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 5% / 59% / 20% | 5% / 57% / 20% | 5% / 58% / 20% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +925 · −248 pts | +899 · −239 pts | +909 · −242 pts |
| Payoff (ganho médio ÷ perda média) | 3,73 | 3,77 | 3,75 |
| Fator de lucro (total ganho ÷ total perdido) | 1,13 | 1,15 | 1,14 |
| Resultado médio por operação | +24,9 pts (+39,9 sem custo) | +27,5 pts (+42,5 sem custo) | +26,4 pts (+41,4 sem custo) |
| **Lucro líquido** | **+12.325 pts · R\$ 2.465** | **+19.625 pts · R\$ 3.925** | **+31.950 pts · R\$ 6.390** |
| Pior queda (drawdown) | −6.000 pts · −R\$ 1.200 | −6.670 pts · −R\$ 1.334 | −6.670 pts · −R\$ 1.334 |
| Maior sequência de perdas | 14 seguidas | 15 seguidas | 15 seguidas |
| Compras: acerto · lucro | 25% · +10.580 pts | 25% · +19.185 pts | 25% · +29.765 pts |
| Vendas: acerto · lucro | 21% · +1.745 pts | 22% · +440 pts | 22% · +2.185 pts |

### Versão o dia todo (9h–17h)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 932 | 1.368 | 2.300 |
| Operações por mês | 34,5 | 38,0 | 36,5 |
| Taxa de acerto | 28,2% | 25,0% | 26,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 5% / 68% / 27% | 6% / 72% / 22% | 6% / 70% / 24% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +819 · −307 pts | +916 · −306 pts | +874 · −306 pts |
| Payoff (ganho médio ÷ perda média) | 2,67 | 2,99 | 2,85 |
| Fator de lucro (total ganho ÷ total perdido) | 1,05 | 1,00 | 1,02 |
| Resultado médio por operação | +11,0 pts (+26,0 sem custo) | −0,5 pts (+14,5 sem custo) | +4,2 pts (+19,2 sem custo) |
| **Lucro líquido** | **+10.215 pts · R\$ 2.043** | **−630 pts · −R\$ 126** | **+9.585 pts · R\$ 1.917** |
| Pior queda (drawdown) | −13.385 pts · −R\$ 2.677 | −13.955 pts · −R\$ 2.791 | −13.955 pts · −R\$ 2.791 |
| Maior sequência de perdas | 17 seguidas | 19 seguidas | 19 seguidas |
| Compras: acerto · lucro | 30% · +12.590 pts | 28% · +20.955 pts | 29% · +33.545 pts |
| Vendas: acerto · lucro | 26% · −2.375 pts | 22% · −21.585 pts | 24% · −23.960 pts |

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
| **ATR 0,10 / 1,29** | **R\$ 46.928** · +35,6% | −15,3% | 19,7% · 1,03 | 65% · 58% | −7,9% · +12,6% |
| **como no vídeo (alvo 1.800)** | **R\$ 29.174** · +23,5% | −12,0% | 19,0% · 0,57 | 55% · 48% | −6,4% · +12,1% |
| **alvo 1.000** | **R\$ 24.080** · +18,9% | −12,0% | 16,6% · 0,40 | 52% · 48% | −4,1% · +12,0% |
| **alvo 2.500, stop 200** | **R\$ 33.533** · +26,9% | −14,1% | 17,9% · 0,75 | 55% · 53% | −4,8% · +10,8% |
| **com break even a 300 pts** | **R\$ 32.271** · +25,9% | −10,2% | 17,9% · 0,70 | 58% · 58% | −5,3% · +10,4% |
| **o dia todo (9h–17h)** | **R\$ 18.680** · +13,1% | −20,8% | 26,8% · 0,14 | 48% · 44% | −12,9% · +17,3% |
| **risco 1%** | **R\$ 129.543** · +65,6% | −23,3% | 41,0% · 1,13 | 65% · 63% | −11,4% · +26,2% |
| **pura** | **R\$ 25.442** · +20,2% | −16,5% | 19,7% · 0,42 | 56% · 50% | −8,4% · +11,3% |
| **CDI** | **R\$ 18.453** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.635** · +9,2% | −22,3% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/gps-de-medias_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,10 / 1,29** | −0,6% | +40,1% | +54,4% | +22,4% | +15,5% | +54,4% | **+369,3%** (+35,6% · R\$ 46.928) |
| **como no vídeo (alvo 1.800)** | −3,0% | +19,6% | +41,9% | +17,5% | +21,1% | +24,5% | **+191,7%** (+23,5% · R\$ 29.174) |
| **alvo 1.000** | +0,3% | +5,9% | +36,8% | +16,0% | +29,6% | +10,3% | **+140,8%** (+18,9% · R\$ 24.080) |
| **alvo 2.500, stop 200** | −5,0% | +33,7% | +54,1% | +14,8% | +16,2% | +28,5% | **+235,3%** (+26,9% · R\$ 33.533) |
| **com break even a 300 pts** | −1,3% | +26,8% | +27,2% | +24,5% | +32,3% | +23,2% | **+222,7%** (+25,9% · R\$ 32.271) |
| **o dia todo (9h–17h)** | −12,1% | +13,4% | +48,0% | +14,2% | +2,2% | +8,4% | **+86,8%** (+13,1% · R\$ 18.680) |
| **risco 1%** | −4,2% | +68,9% | +118,4% | +46,2% | +29,3% | +93,9% | **+1195,4%** (+65,6% · R\$ 129.543) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,5%** (+12,8% · R\$ 18.453) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,3%** (+9,2% · R\$ 15.635) |
| *Quem ganhou* | *CDI* | *risco 1%* | *risco 1%* | *risco 1%* | *Ibovespa* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 17/12/2026.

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
> | dez/2026 | −7,9% | −9,3% | +0,6% | −7,5% |
> | **Acumulado** | **+369,3%** | **+1195,4%** | **+84,5%** | **+56,3%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,10 / 1,29** | +57% ao ano · queda −29% | +36% ao ano · queda −15% | +24% ao ano · queda −7% | +19% ao ano · queda −3% |
| **como no vídeo (alvo 1.800)** | +31% ao ano · queda −29% | +23% ao ano · queda −12% | +19% ao ano · queda −5% | +16% ao ano · queda −2% |
| **alvo 1.000** | +22% ao ano · queda −28% | +19% ao ano · queda −12% | +16% ao ano · queda −5% | +15% ao ano · queda −2% |
| **alvo 2.500, stop 200** | +38% ao ano · queda −29% | +27% ao ano · queda −14% | +20% ao ano · queda −6% | +17% ao ano · queda −2% |
| **com break even a 300 pts** | +36% ao ano · queda −22% | +26% ao ano · queda −10% | +20% ao ano · queda −4% | +16% ao ano · queda −2% |
| **o dia todo (9h–17h)** | +6% ao ano · queda −43% | +13% ao ano · queda −21% | +14% ao ano · queda −9% | +14% ao ano · queda −4% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 11/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1188 operações, 29% de acerto e fator de lucro 1,19. O vídeo mostra: 2.374 operações · 27% de acerto · payoff 3,48 (desde 2015, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,25R por operação no treino (p 0,011) e +0,18R no teste (p 0,008). |
| **É sorte de parâmetro?** | 9 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (−0,02 a +0,25R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,25 → +0,18R · sem exigir o alinhamento das médias: +0,25 → +0,18R · sem exigir estar acima da nuvem: +0,25 → +0,18R · sem a Bollinger (só a nuvem): −0,03 → +0,01R · o dia todo (9h–17h): +0,11 → +0,04R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,25 → +0,18R · 25 pts: +0,20 → +0,13R · 30 pts: +0,17 → +0,11R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,10 / 1,29 foi de −R\$ 1.795 por contrato (começou em set/2026, recuperada em nov/2026); 19 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,10 / 1,29 + CDI ficou abaixo do CDI em 35% dos meses. O resultado aparece no ano.
- **Stop curto** (~195 pts): o custo e o escorregão pesam mais — veja "E se o custo for maior?".
- **Anos negativos:** 2021.
- **As compras carregam o setup:** compras +0,30R × vendas +0,13R por operação.
- **Acerto de ~23%:** a maioria das operações dá stop; sequências de stops são normais.
- **Poucos anos de dados** (desde out/2021) e **sem imposto** (day trade paga 20% sobre o lucro).

## Como o teste foi feito

- **Dados:** WIN\$N em velas de 1 minuto do MetaTrader 5, de 25/10/2021 a 17/12/2026, com os saltos das rolagens ajustados para os indicadores; resultados em **pontos reais** do contrato de cada época.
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
| Operações | 1.258 | 1.258 | 1.258 |
| Operações por ano | 245 | 245 | 245 |
| Taxa de acerto | 22,8% | 22,8% | 22,8% |
| Payoff (ganho médio ÷ perda média) | 4,22 | 4,22 | 4,22 |
| Expectativa por operação (em R) | 0,188 | 0,188 | 0,188 |
| Fator de lucro | 1,25 | 1,25 | 1,25 |
| Pontos no período | 51.526 | 51.526 | 51.526 |
| Lucro com 1 contrato fixo | R\$ 10.305 | R\$ 10.305 | R\$ 10.305 |
| Capital final | R\$ 683.525 | R\$ 683.525 | R\$ 1.845.068 |
| Múltiplo do capital | 6,84× | 6,84× | 18,45× |
| Rentabilidade ao ano | +45,3% | +45,3% | +76,3% |
| Pior queda do período | -24,5% | -24,5% | -44,9% |
| Pior queda dentro de um ano | -24,5% | -24,5% | -44,4% |
| Cauda — pior em 1 de 20 anos | -41,6% | -41,6% | -67,6% |
| Maior tempo sem novo topo (dias) | 304 | 304 | 306 |
| Meses positivos | 63% | 63% | 63% |
| Sharpe | 1,13 | 1,13 | 1,08 |
| Sortino | 4,78 | 4,78 | 4,59 |
| Pregões para dobrar o capital | 348 | 348 | 312 |
| Contratos na 1ª operação | 17 | 17 | 35 |
| Maior lote | 127 | 127 | 688 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
