---
title: Primeira Vela de 80 Minutos
date: 2026-12-10
tags: [setup, win]
---

**Se a primeira vela de 80 minutos do dia fecha forte (quase sem sombra contra), entra a favor às 10h20 com alvo longo, break even e stop móvel.**

🟡 promissor · dia escolhido pelo autor · Mini índice (WIN) · gráfico de 80 minutos · só a primeira vela do dia (9h00–10h20)

🎬 **Vídeo de origem:** [Arthur 777 – "encontrei algo muito estranho no mini índice"](https://youtu.be/UFLCVkzcghU) · testado de forma independente nos nossos dados em 05/12/2026 · página gerada em 10/12/2026 18:44 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 391.890** arriscando **1% do capital** por operação (+31% ao ano · pior queda −18% · cauda −22%)
> - **R\$ 1.253.852** arriscando **2% do capital** por operação (+64% ao ano · pior queda −34% · cauda −39%)
>
> - **R\$ 183.707** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **14 operações** · acerto 29% · **+0,70R por operação** (no teste 2024 →: +0,47R) · líquido +5.836 pts (R\$ 1.167 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/primeira-vela-80-min_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Primeira vela** | a vela das 9h00 (80 min) **fecha positiva** | a vela das 9h00 **fecha negativa** |
| **2. Força** | **sombra superior** de no máximo 300 pts (em ATR aqui) | **sombra inferior** de no máximo 300 pts |
| **Entrada** | compra a mercado às 10h20 | vende a mercado às 10h20 |
| **Stop · alvo** | 600 · 2.500 pts no vídeo → em ATR aqui | igual |
| **Break even** | quando uma vela de 80 min fecha no lucro, o stop vai para o preço de entrada | igual |
| **Stop móvel** | depois de uma vela fechar com 300+ pts de lucro, stop na mínima de cada vela que fecha | na máxima de cada vela que fecha |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,15 / 1,28**), a mesma que a bateria testou em 05/12/2026. Os valores em pontos usam o ATR de 4.121 pts e o preço de 165.600 do último dado (10/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de M80 |
| **Lados operados** | compra e venda |
| **Dias da semana** | só terça, quarta, quinta |
| **Velas de sinal** | a vela das 9h00 (horário de abertura da vela) |
| **Stop** | 0,154 ATR · ≈ 635 pts hoje |
| **Alvo** | 1,285 ATR · ≈ 5.294 pts hoje (8,3× o stop) |
| **Break even** | qualquer vela que feche no lucro leva o stop para o preço de entrada (gatilho em zero) |
| **Stop móvel** | a partir de 0,771 ATR · ≈ 3.176 pts hoje de lucro o stop passa a acompanhar as velas |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Sombra da vela usada no filtro** | 300 pts no vídeo = 0,154 ATR · ≈ 635 pts hoje |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,15 / 1,28** — stop 0,154 ATR · alvo 1,285 ATR (8,3× o stop); hoje ≈ 635 pts de stop e 5.294 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 4.121 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,15 / 1,28** (principal) | stop 0,154 ATR · alvo 1,285 ATR (8,3× o stop) | 22% · 5,23 | +41,9 → +134,9 | +33,8% | −12,8% |
| **como no vídeo: ter–qui, pontos fixos** | stop 600 · alvo 2.500 pts | 35% · 2,29 | −1,1 → +96,9 | +23,2% | −14,4% |
| **ter–qui, sombra em ATR** | stop 600 · alvo 2.500 pts | 34% · 2,41 | −19,8 → +125,6 | +25,9% | −16,9% |
| **todos os dias, sombra em ATR** | stop 600 · alvo 2.500 pts | 33% · 2,30 | −4,5 → +64,1 | +23,7% | −21,1% |
| **1ª configuração (stop 300 · móvel 1.500), ter–qui, ATR** | stop 300 · alvo 2.500 pts | 22% · 5,37 | +51,6 → +123,3 | +33,4% | −9,0% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,15 / 1,28

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 208 | 278 | 486 |
| Operações por mês | 7,7 | 7,7 | 7,7 |
| Taxa de acerto | 19,2% | 23,7% | 21,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 2% / 63% / 14% | 3% / 55% / 18% | 2% / 59% / 16% |
| Stop típico | 300 pts | 292 pts | 296 pts |
| Ganho médio · perda média | +1.311 · −260 pts | +1.433 · −269 pts | +1.387 · −265 pts |
| Payoff (ganho médio ÷ perda média) | 5,04 | 5,32 | 5,23 |
| Fator de lucro (total ganho ÷ total perdido) | 1,20 | 1,66 | 1,46 |
| Resultado médio por operação | +41,9 pts (+56,9 sem custo) | +134,9 pts (+149,9 sem custo) | +95,1 pts (+110,1 sem custo) |
| **Lucro líquido** | **+8.716 pts · R\$ 1.743** | **+37.489 pts · R\$ 7.498** | **+46.205 pts · R\$ 9.241** |
| Pior queda (drawdown) | −8.323 pts · −R\$ 1.665 | −8.159 pts · −R\$ 1.632 | −8.323 pts · −R\$ 1.665 |
| Maior sequência de perdas | 19 seguidas | 19 seguidas | 19 seguidas |
| Compras: acerto · lucro | 21% · +8.696 pts | 23% · +13.712 pts | 22% · +22.407 pts |
| Vendas: acerto · lucro | 17% · +20 pts | 25% · +23.777 pts | 22% · +23.797 pts |

### Versão como no vídeo: ter–qui, pontos fixos

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 206 | 259 | 465 |
| Operações por mês | 7,6 | 7,2 | 7,4 |
| Taxa de acerto | 32,5% | 36,3% | 34,6% |
| Bateram o alvo / o stop / zeraram no fim do dia | 3% / 44% / 1% | 3% / 37% / 7% | 3% / 40% / 5% |
| Stop típico | 600 pts | 600 pts | 600 pts |
| Ganho médio · perda média | +834 · −403 pts | +915 · −369 pts | +881 · −385 pts |
| Payoff (ganho médio ÷ perda média) | 2,07 | 2,48 | 2,29 |
| Fator de lucro (total ganho ÷ total perdido) | 1,00 | 1,41 | 1,21 |
| Resultado médio por operação | −1,1 pts (+13,9 sem custo) | +96,9 pts (+111,9 sem custo) | +53,4 pts (+68,4 sem custo) |
| **Lucro líquido** | **−235 pts · −R\$ 47** | **+25.085 pts · R\$ 5.017** | **+24.850 pts · R\$ 4.970** |
| Pior queda (drawdown) | −11.090 pts · −R\$ 2.218 | −6.225 pts · −R\$ 1.245 | −11.090 pts · −R\$ 2.218 |
| Maior sequência de perdas | 11 seguidas | 15 seguidas | 15 seguidas |
| Compras: acerto · lucro | 33% · −1.580 pts | 34% · +10.465 pts | 33% · +8.885 pts |
| Vendas: acerto · lucro | 32% · +1.345 pts | 39% · +14.620 pts | 36% · +15.965 pts |

### Versão ter–qui, sombra em ATR

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 208 | 278 | 486 |
| Operações por mês | 7,7 | 7,7 | 7,7 |
| Taxa de acerto | 30,3% | 36,7% | 34,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 2% / 46% / 2% | 4% / 40% / 7% | 3% / 42% / 5% |
| Stop típico | 600 pts | 600 pts | 600 pts |
| Ganho médio · perda média | +874 · −408 pts | +1.023 · −395 pts | +966 · −401 pts |
| Payoff (ganho médio ÷ perda média) | 2,14 | 2,59 | 2,41 |
| Fator de lucro (total ganho ÷ total perdido) | 0,93 | 1,50 | 1,24 |
| Resultado médio por operação | −19,8 pts (−4,8 sem custo) | +125,6 pts (+140,6 sem custo) | +63,4 pts (+78,4 sem custo) |
| **Lucro líquido** | **−4.120 pts · −R\$ 824** | **+34.915 pts · R\$ 6.983** | **+30.795 pts · R\$ 6.159** |
| Pior queda (drawdown) | −12.555 pts · −R\$ 2.511 | −6.015 pts · −R\$ 1.203 | −12.555 pts · −R\$ 2.511 |
| Maior sequência de perdas | 14 seguidas | 11 seguidas | 14 seguidas |
| Compras: acerto · lucro | 31% · −3.345 pts | 36% · +14.560 pts | 34% · +11.215 pts |
| Vendas: acerto · lucro | 30% · −775 pts | 37% · +20.355 pts | 34% · +19.580 pts |

### Versão todos os dias, sombra em ATR

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 349 | 465 | 814 |
| Operações por mês | 12,9 | 12,9 | 12,9 |
| Taxa de acerto | 31,2% | 34,2% | 32,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 3% / 45% / 4% | 3% / 43% / 7% | 3% / 44% / 6% |
| Stop típico | 600 pts | 600 pts | 600 pts |
| Ganho médio · perda média | +883 · −407 pts | +969 · −406 pts | +934 · −407 pts |
| Payoff (ganho médio ÷ perda média) | 2,17 | 2,39 | 2,30 |
| Fator de lucro (total ganho ÷ total perdido) | 0,98 | 1,24 | 1,13 |
| Resultado médio por operação | −4,5 pts (+10,5 sem custo) | +64,1 pts (+79,1 sem custo) | +34,7 pts (+49,7 sem custo) |
| **Lucro líquido** | **−1.555 pts · −R\$ 311** | **+29.820 pts · R\$ 5.964** | **+28.265 pts · R\$ 5.653** |
| Pior queda (drawdown) | −11.440 pts · −R\$ 2.288 | −15.235 pts · −R\$ 3.047 | −15.235 pts · −R\$ 3.047 |
| Maior sequência de perdas | 12 seguidas | 16 seguidas | 16 seguidas |
| Compras: acerto · lucro | 31% · −5.110 pts | 36% · +16.960 pts | 34% · +11.850 pts |
| Vendas: acerto · lucro | 31% · +3.555 pts | 33% · +12.860 pts | 32% · +16.415 pts |

### Versão 1ª configuração (stop 300 · móvel 1.500), ter–qui, ATR

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 208 | 278 | 486 |
| Operações por mês | 7,7 | 7,7 | 7,7 |
| Taxa de acerto | 19,7% | 23,0% | 21,6% |
| Bateram o alvo / o stop / zeraram no fim do dia | 2% / 62% / 14% | 4% / 59% / 16% | 3% / 60% / 15% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +1.274 · −249 pts | +1.355 · −245 pts | +1.323 · −246 pts |
| Payoff (ganho médio ÷ perda média) | 5,13 | 5,53 | 5,37 |
| Fator de lucro (total ganho ÷ total perdido) | 1,26 | 1,65 | 1,48 |
| Resultado médio por operação | +51,6 pts (+66,6 sem custo) | +123,3 pts (+138,3 sem custo) | +92,6 pts (+107,6 sem custo) |
| **Lucro líquido** | **+10.725 pts · R\$ 2.145** | **+34.285 pts · R\$ 6.857** | **+45.010 pts · R\$ 9.002** |
| Pior queda (drawdown) | −7.015 pts · −R\$ 1.403 | −4.595 pts · −R\$ 919 | −7.015 pts · −R\$ 1.403 |
| Maior sequência de perdas | 19 seguidas | 14 seguidas | 19 seguidas |
| Compras: acerto · lucro | 21% · +9.130 pts | 21% · +13.850 pts | 21% · +22.980 pts |
| Vendas: acerto · lucro | 18% · +1.595 pts | 25% · +20.435 pts | 22% · +22.030 pts |

![Pontos acumulados com 1 contrato](setups/img/primeira-vela-80-min_pontos.png)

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
| **ATR 0,15 / 1,28** | **R\$ 43.632** · +33,8% | −12,8% | 15,6% · 1,17 | 63% · 60% | −4,0% · +13,8% |
| **como no vídeo: ter–qui, pontos fixos** | **R\$ 28.740** · +23,2% | −14,4% | 14,4% · 0,68 | 50% · 52% | −6,3% · +10,1% |
| **ter–qui, sombra em ATR** | **R\$ 32.054** · +25,9% | −16,9% | 15,6% · 0,78 | 56% · 52% | −6,3% · +13,2% |
| **todos os dias, sombra em ATR** | **R\$ 29.391** · +23,7% | −21,1% | 19,7% · 0,57 | 52% · 53% | −10,4% · +15,5% |
| **1ª configuração (stop 300 · móvel 1.500), ter–qui, ATR** | **R\$ 43.014** · +33,4% | −9,0% | 14,3% · 1,24 | 61% · 58% | −3,9% · +13,5% |
| **risco 1%** | **R\$ 73.567** · +48,4% | −13,6% | 22,5% · 1,33 | 65% · 68% | −6,8% · +17,3% |
| **pura** | **R\$ 23.714** · +18,6% | −15,6% | 15,6% · 0,40 | 52% · 48% | −5,0% · +12,7% |
| **CDI** | **R\$ 18.406** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,4% · +1,3% |
| **Ibovespa** | **R\$ 15.686** · +9,3% | −21,5% | 18,8% · −0,07 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/primeira-vela-80-min_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,15 / 1,28** | +7,7% | +9,1% | +27,7% | +37,8% | +46,7% | +43,9% | **+336,3%** (+33,8% · R\$ 43.632) |
| **como no vídeo: ter–qui, pontos fixos** | +9,8% | −0,2% | +14,3% | +32,8% | +39,4% | +24,0% | **+187,4%** (+23,2% · R\$ 28.740) |
| **ter–qui, sombra em ATR** | +1,6% | −0,4% | +14,3% | +32,9% | +47,4% | +41,3% | **+220,5%** (+25,9% · R\$ 32.054) |
| **todos os dias, sombra em ATR** | −1,4% | +3,2% | +18,0% | +32,0% | +54,7% | +20,0% | **+193,9%** (+23,7% · R\$ 29.391) |
| **1ª configuração (stop 300 · móvel 1.500), ter–qui, ATR** | +6,5% | +14,7% | +27,8% | +29,8% | +44,5% | +46,7% | **+330,1%** (+33,4% · R\$ 43.014) |
| **risco 1%** | +10,2% | +7,2% | +36,6% | +73,1% | +77,3% | +48,6% | **+635,7%** (+48,4% · R\$ 73.567) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,2% | **+84,1%** (+12,8% · R\$ 18.406) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,8% | **+56,9%** (+9,3% · R\$ 15.686) |
| *Quem ganhou* | *risco 1%* | *1ª configuração (stop 300 · móvel 1.500), ter–qui, ATR* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 10/12/2026.

![Retorno por ano](setups/img/primeira-vela-80-min_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,15 / 1,28 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | +1,9% | +2,2% | +0,6% | −3,4% |
> | dez/2021 | +5,6% | +7,8% | +0,7% | +2,9% |
> | jan/2022 | +2,1% | +3,2% | +0,7% | +7,0% |
> | fev/2022 | −0,0% | −0,8% | +0,8% | +0,9% |
> | mar/2022 | −3,1% | −5,0% | +0,9% | +6,1% |
> | abr/2022 | −0,9% | −2,2% | +0,8% | −10,1% |
> | mai/2022 | +13,8% | +17,3% | +1,0% | +3,2% |
> | jun/2022 | −4,0% | −6,6% | +1,0% | −11,5% |
> | jul/2022 | −0,2% | −1,6% | +1,0% | +4,7% |
> | ago/2022 | +6,7% | +10,8% | +1,2% | +6,2% |
> | set/2022 | −1,0% | −1,9% | +1,1% | +0,5% |
> | out/2022 | −2,9% | −4,0% | +1,0% | +5,5% |
> | nov/2022 | −3,1% | −3,0% | +1,0% | −3,1% |
> | dez/2022 | +2,8% | +3,3% | +1,1% | −2,4% |
> | jan/2023 | +4,3% | +5,1% | +1,1% | +3,4% |
> | fev/2023 | +1,3% | +1,4% | +0,9% | −7,5% |
> | mar/2023 | +1,7% | +1,8% | +1,2% | −2,9% |
> | abr/2023 | −0,7% | −1,3% | +0,9% | +2,5% |
> | mai/2023 | +4,3% | +6,8% | +1,1% | +3,7% |
> | jun/2023 | +3,0% | +4,7% | +1,1% | +9,0% |
> | jul/2023 | +5,8% | +9,2% | +1,1% | +3,3% |
> | ago/2023 | −3,6% | −6,8% | +1,1% | −5,1% |
> | set/2023 | −0,8% | −2,2% | +1,0% | +0,7% |
> | out/2023 | +1,2% | +1,2% | +1,0% | −2,9% |
> | nov/2023 | +9,6% | +15,9% | +0,9% | +12,5% |
> | dez/2023 | −0,7% | −2,4% | +0,9% | +5,4% |
> | jan/2024 | +7,5% | +14,6% | +1,0% | −4,8% |
> | fev/2024 | +1,8% | +2,9% | +0,8% | +1,0% |
> | mar/2024 | +0,8% | +0,6% | +0,8% | −0,7% |
> | abr/2024 | +2,8% | +3,8% | +0,9% | −1,7% |
> | mai/2024 | +4,6% | +8,9% | +0,8% | −3,0% |
> | jun/2024 | +1,5% | +3,1% | +0,8% | +1,5% |
> | jul/2024 | +3,6% | +8,6% | +0,9% | +3,0% |
> | ago/2024 | +6,2% | +11,5% | +0,9% | +6,5% |
> | set/2024 | +0,8% | +1,4% | +0,8% | −3,1% |
> | out/2024 | −1,7% | −4,2% | +0,9% | −1,6% |
> | nov/2024 | +2,5% | +3,3% | +0,8% | −3,1% |
> | dez/2024 | +2,2% | +3,1% | +0,8% | −4,3% |
> | jan/2025 | +6,4% | +10,2% | +1,0% | +4,9% |
> | fev/2025 | +2,1% | +2,9% | +1,0% | −2,6% |
> | mar/2025 | +5,2% | +8,0% | +1,0% | +6,1% |
> | abr/2025 | +1,7% | +2,6% | +1,1% | +3,7% |
> | mai/2025 | +5,9% | +9,8% | +1,1% | +1,5% |
> | jun/2025 | +0,2% | +0,1% | +1,1% | +1,3% |
> | jul/2025 | +2,5% | +3,0% | +1,3% | −4,2% |
> | ago/2025 | +6,8% | +9,7% | +1,2% | +6,3% |
> | set/2025 | +2,9% | +4,0% | +1,2% | +3,4% |
> | out/2025 | +1,4% | +1,3% | +1,3% | +2,3% |
> | nov/2025 | +5,5% | +8,8% | +1,1% | +6,4% |
> | dez/2025 | −1,2% | −0,9% | +1,1% | +1,3% |
> | jan/2026 | +5,6% | +8,1% | +1,2% | +12,6% |
> | fev/2026 | +13,8% | +11,6% | +1,0% | +4,1% |
> | mar/2026 | −1,7% | −1,0% | +1,2% | −0,7% |
> | abr/2026 | +5,1% | +5,9% | +1,1% | −0,1% |
> | mai/2026 | −1,8% | −2,0% | +1,1% | −7,2% |
> | jun/2026 | −0,4% | −0,5% | +1,1% | −1,0% |
> | jul/2026 | +10,1% | +12,2% | +1,2% | +3,5% |
> | ago/2026 | +4,8% | +4,9% | +1,1% | −0,3% |
> | set/2026 | −3,5% | −3,0% | +1,1% | +5,0% |
> | out/2026 | −2,9% | −2,4% | +1,1% | −9,9% |
> | nov/2026 | −2,7% | −2,1% | +1,0% | +6,2% |
> | dez/2026 | +12,6% | +10,5% | +0,4% | −7,2% |
> | **Acumulado** | **+336,3%** | **+635,7%** | **+84,1%** | **+56,9%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,15 / 1,28** | +55% ao ano · queda −26% | +34% ao ano · queda −13% | +23% ao ano · queda −5% | +18% ao ano · queda −2% |
| **como no vídeo: ter–qui, pontos fixos** | +32% ao ano · queda −32% | +23% ao ano · queda −14% | +18% ao ano · queda −5% | +16% ao ano · queda −1% |
| **ter–qui, sombra em ATR** | +37% ao ano · queda −36% | +26% ao ano · queda −17% | +20% ao ano · queda −6% | +16% ao ano · queda −1% |
| **todos os dias, sombra em ATR** | +31% ao ano · queda −44% | +24% ao ano · queda −21% | +19% ao ano · queda −9% | +16% ao ano · queda −3% |
| **1ª configuração (stop 300 · móvel 1.500), ter–qui, ATR** | +55% ao ano · queda −20% | +33% ao ano · queda −9% | +23% ao ano · queda −3% | +18% ao ano · queda −1% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 05/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 465 operações, 35% de acerto e fator de lucro 1,28. O vídeo mostra: stop 300: 677 operações, 21% de acerto, payoff 5,65; stop 600: fator de lucro 1,61, 27% de acerto (2018–2026, só terça a quinta, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,14R por operação no treino (p 0,329) e +0,47R no teste (p 0,001). |
| **É sorte de parâmetro?** | 7 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (−0,04 a +0,47R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,14 → +0,47R · sem o filtro da sombra: +0,03 → +0,33R · sombra máxima de 150: +0,56 → +0,40R · sombra máxima de 500: +0,07 → +0,36R · todos os dias da semana: +0,09 → +0,22R · sem break even: +0,14 → +0,47R · sem stop móvel: +0,15 → +0,45R · sem break even e sem stop móvel: +0,15 → +0,45R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,14 → +0,47R · 25 pts: +0,10 → +0,44R · 30 pts: +0,09 → +0,42R (treino → teste). |

### O que falta para virar ✅ aprovado

*Conta da bateria de 05/12/2026, refeita toda sexta à noite com os dados novos. Para subir de nível a regra exige passar com folga, para o veredito não mudar toda semana por oscilação.*

| Exigência | Hoje | Precisa | Situação |
|---|---|---|---|
| Resultado no treino (2021–2023) | +0,14R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no treino | p 0,329 | p abaixo de 0,08 | ❌ não cumpre |
| Resultado no teste (2024 em diante) | +0,47R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no teste | p abaixo de 0,001 | p abaixo de 0,04 | ✅ cumpre |
| Parâmetros vizinhos que ganham | 7 de 12 | pelo menos 8 de 12 | ❌ não cumpre |

*p = chance de entradas ao acaso, nos mesmos horários, renderem igual ou mais que o setup.*

**Por regra, este setup fica no máximo como promissor**, porque o dia da semana (terça a quinta) foi escolhido pelo autor do vídeo olhando o mesmo período que usamos. Só dados novos, fora desse período, podem mudar isso: é o que a segunda porta, logo abaixo, mede.

**A segunda porta: o resultado ao vivo.** Desde 03/12/2026 cada operação nova deste setup conta para uma aprovação que não depende do treino. A regra foi fixada antes de existir o dado: resultado positivo depois do custo, pelo menos 50 operações, p abaixo de 0,04 contra o acaso, e a mesma vizinhança da tabela acima. Quem passa recebe o selo **aprovado, confirmado ao vivo**.

| Exigência ao vivo | Hoje | Precisa | Situação |
|---|---|---|---|
| Operações desde 03/12/2026 | 3 | pelo menos 50 | ❌ ainda não |
| Resultado ao vivo | −0,05R por operação | acima de zero | ❌ ainda não |
| Ganha do acaso ao vivo | p 1,000 | p abaixo de 0,04 | ❌ ainda não |

*Operações e resultado são contados todo dia, até a última operação registrada (10/12/2026 10:20); o p é medido na bateria semanal, de sexta à noite (a última foi em 05/12/2026). Se a versão principal do setup mudar, a contagem recomeça. Poucas operações não provam nada: por isso o mínimo é alto e o prazo é de meses. O risco é de quem opera.*

**O que o tiraria do site:** chance de sorte no teste acima de 0,12 (hoje abaixo de 0,001), resultado do teste negativo, ou menos da metade dos vizinhos ganhando (hoje 7 de 12).

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,15 / 1,28 foi de −R\$ 1.665 por contrato (começou em mai/2022, recuperada em jul/2023); 19 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,15 / 1,28 + CDI ficou abaixo do CDI em 37% dos meses. O resultado aparece no ano.
- **Dia da semana escolhido pelo autor (terça a quinta):** o vídeo testou todos os dias no mesmo período que usamos e mostrou o que deu certo — pode ser sorte. Por regra, fica no máximo como promissor e **fora da carteira recomendada** até os dados novos confirmarem.
- **Anos negativos:** 2022.
- **Acerto de ~22%:** a maioria das operações dá stop; sequências de stops são normais.
- **Poucos anos de dados** (desde out/2021) e **sem imposto** (day trade paga 20% sobre o lucro).

## Como o teste foi feito

- **Dados:** WIN\$N em velas de 1 minuto do MetaTrader 5, de 25/10/2021 a 10/12/2026, com os saltos das rolagens ajustados para os indicadores; resultados em **pontos reais** do contrato de cada época.
- **Execução realista:** cada operação acompanhada minuto a minuto; stop e alvo no mesmo minuto contam como **stop**; se o preço abriu além do stop, a saída foi no preço da abertura.
- **Custo:** 15 pontos por operação. **CDI:** série diária do Banco Central. **Ibovespa:** fechamento diário, comprado o período todo.
- **Os parâmetros vieram prontos do vídeo**; o período de 2024 em diante serviu como prova.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*

<!-- FICHA-COMPLETA-INICIO -->

## Todas as medidas

Os três modos de risco lado a lado. **dividido** é 1% repartido entre os setups da carteira; **1%** e **2%** são por operação, independentemente de quantos setups você opera.


<details>
<summary><b>Ficha completa de Primeira Vela de 80 Minutos</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 486 | 486 | 486 |
| Operações por ano | 95 | 95 | 95 |
| Taxa de acerto | 21,8% | 21,8% | 21,8% |
| Payoff (ganho médio ÷ perda média) | 5,46 | 5,46 | 5,46 |
| Expectativa por operação (em R) | 0,311 | 0,311 | 0,311 |
| Fator de lucro | 1,52 | 1,52 | 1,52 |
| Pontos no período | 46.205 | 46.205 | 46.205 |
| Lucro com 1 contrato fixo | R\$ 9.241 | R\$ 9.241 | R\$ 9.241 |
| Capital final | R\$ 391.890 | R\$ 391.890 | R\$ 1.253.852 |
| Múltiplo do capital | 3,92× | 3,92× | 12,54× |
| Rentabilidade ao ano | +30,6% | +30,6% | +63,8% |
| Pior queda do período | -18,0% | -18,0% | -34,0% |
| Pior queda dentro de um ano | -18,0% | -18,0% | -34,0% |
| Cauda — pior em 1 de 20 anos | -21,7% | -21,7% | -39,4% |
| Maior tempo sem novo topo (dias) | 435 | 435 | 435 |
| Meses positivos | 65% | 65% | 63% |
| Sharpe | 1,33 | 1,33 | 1,33 |
| Sortino | 4,58 | 4,58 | 4,57 |
| Pregões para dobrar o capital | 710 | 710 | 595 |
| Contratos na 1ª operação | 12 | 12 | 24 |
| Maior lote | 55 | 55 | 280 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
