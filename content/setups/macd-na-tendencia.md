---
title: MACD na Tendência
date: 2026-12-16
tags: [setup, win]
---

**Dia já forte (longe da abertura e além do extremo de ontem) com o MACD subindo a favor: entra com break even.**

🟡 promissor · Mini índice (WIN) · gráfico de 15 minutos · velas das 9h00 às 11h30 e das 14h00 às 16h00

🎬 **Vídeo de origem:** [Arthur 777 – "parecia uma coincidência, mas não era"](https://youtu.be/eHvY4bvS95c) · testado de forma independente nos nossos dados em 11/12/2026 · página gerada em 16/12/2026 18:44 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 282.343** arriscando **1% do capital** por operação (+22% ao ano · pior queda −12% · cauda −23%)
> - **R\$ 686.163** arriscando **2% do capital** por operação (+45% ao ano · pior queda −24% · cauda −41%)
>
> - **R\$ 184.081** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **27 operações** · acerto 19% · **+0,00R por operação** (no teste 2024 →: +0,16R) · líquido +315 pts (R\$ 63 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/macd-na-tendencia_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Vela a favor** | vela **positiva** | vela **negativa** |
| **2. Força do dia** | fecha **pelo menos 700 pts acima** da abertura do dia (em ATR aqui) | fecha **pelo menos 700 pts abaixo** da abertura |
| **3. MACD** | histograma **acima de zero** e **subindo** | histograma **abaixo de zero** e **caindo** |
| **4. Dia anterior** | fecha **acima da máxima** do dia anterior | fecha **abaixo da mínima** do dia anterior |
| **Entrada** | compra a mercado na abertura da vela seguinte | vende a mercado na abertura da vela seguinte |
| **Stop · alvo** | 400 · 1.500 pts no vídeo → em ATR aqui | igual |
| **Break even** | stop no preço de entrada quando uma vela fecha com 100+ pts de lucro (sem stop móvel: no treino ele atrapalhou) | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,21 / 1,03**), a mesma que a bateria testou em 11/12/2026. Os valores em pontos usam o ATR de 3.913 pts e o preço de 166.600 do último dado (16/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 9h00 às 11h30 e das 14h00 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,206 ATR · ≈ 805 pts hoje |
| **Alvo** | 1,029 ATR · ≈ 4.026 pts hoje (5,0× o stop) |
| **Break even** | vela fechando com lucro de 0,051 ATR · ≈ 201 pts hoje leva o stop para o preço de entrada |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Distância exigida pelo filtro** | 700 pts no vídeo = 0,360 ATR · ≈ 1.409 pts hoje |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,21 / 1,03** — stop 0,206 ATR · alvo 1,029 ATR (5,0× o stop); hoje ≈ 805 pts de stop e 4.026 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 3.913 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,21 / 1,03** (principal) | stop 0,206 ATR · alvo 1,029 ATR (5,0× o stop) | 22% · 4,41 | +22,3 → +55,0 | +29,7% | −16,7% |
| **como no vídeo: pontos fixos, com stop móvel** | stop 400 · alvo 1.500 pts | 29% · 2,91 | +18,6 → +43,4 | +28,8% | −13,0% |
| **distância em ATR, sem stop móvel** | stop 400 · alvo 1.500 pts | 22% · 4,46 | +26,1 → +55,0 | +32,0% | −11,7% |
| **alvo 400 · stop 400 (vídeo), ATR, sem stop móvel** | stop 400 · alvo 400 pts | 44% · 1,45 | +15,7 → +19,5 | +23,2% | −10,4% |
| **alvo 2.000 (vídeo), ATR, sem stop móvel** | stop 400 · alvo 2.000 pts | 21% · 4,78 | +29,8 → +53,1 | +31,5% | −12,5% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,21 / 1,03

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 351 | 570 | 921 |
| Operações por mês | 13,0 | 15,8 | 14,6 |
| Taxa de acerto | 21,4% | 22,3% | 21,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 2% / 35% / 20% | 5% / 35% / 19% | 4% / 35% / 20% |
| Stop típico | 394 pts | 389 pts | 392 pts |
| Ganho médio · perda média | +869 · −208 pts | +1.089 · −241 pts | +1.007 · −229 pts |
| Payoff (ganho médio ÷ perda média) | 4,18 | 4,51 | 4,41 |
| Fator de lucro (total ganho ÷ total perdido) | 1,14 | 1,29 | 1,24 |
| Resultado médio por operação | +22,3 pts (+37,3 sem custo) | +55,0 pts (+70,0 sem custo) | +42,6 pts (+57,6 sem custo) |
| **Lucro líquido** | **+7.832 pts · R\$ 1.566** | **+31.364 pts · R\$ 6.273** | **+39.196 pts · R\$ 7.839** |
| Pior queda (drawdown) | −5.855 pts · −R\$ 1.171 | −9.799 pts · −R\$ 1.960 | −9.799 pts · −R\$ 1.960 |
| Maior sequência de perdas | 16 seguidas | 17 seguidas | 17 seguidas |
| Compras: acerto · lucro | 26% · +6.493 pts | 25% · +20.559 pts | 25% · +27.052 pts |
| Vendas: acerto · lucro | 17% · +1.339 pts | 20% · +10.805 pts | 19% · +12.145 pts |

### Versão como no vídeo: pontos fixos, com stop móvel

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 377 | 666 | 1.043 |
| Operações por mês | 14,0 | 18,5 | 16,6 |
| Taxa de acerto | 31,0% | 28,5% | 29,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 3% / 37% / 7% | 6% / 37% / 6% | 5% / 37% / 7% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +574 · −232 pts | +712 · −224 pts | +660 · −226 pts |
| Payoff (ganho médio ÷ perda média) | 2,48 | 3,19 | 2,91 |
| Fator de lucro (total ganho ÷ total perdido) | 1,12 | 1,27 | 1,22 |
| Resultado médio por operação | +18,6 pts (+33,6 sem custo) | +43,4 pts (+58,4 sem custo) | +34,4 pts (+49,4 sem custo) |
| **Lucro líquido** | **+7.015 pts · R\$ 1.403** | **+28.895 pts · R\$ 5.779** | **+35.910 pts · R\$ 7.182** |
| Pior queda (drawdown) | −3.775 pts · −R\$ 755 | −7.740 pts · −R\$ 1.548 | −7.740 pts · −R\$ 1.548 |
| Maior sequência de perdas | 14 seguidas | 18 seguidas | 18 seguidas |
| Compras: acerto · lucro | 34% · +4.330 pts | 32% · +27.705 pts | 33% · +32.035 pts |
| Vendas: acerto · lucro | 28% · +2.685 pts | 26% · +1.190 pts | 27% · +3.875 pts |

### Versão distância em ATR, sem stop móvel

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 354 | 617 | 971 |
| Operações por mês | 13,1 | 17,1 | 15,4 |
| Taxa de acerto | 21,8% | 22,5% | 22,2% |
| Bateram o alvo / o stop / zeraram no fim do dia | 5% / 35% / 18% | 10% / 38% / 14% | 8% / 37% / 15% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +822 · −195 pts | +983 · −215 pts | +925 · −208 pts |
| Payoff (ganho médio ÷ perda média) | 4,21 | 4,57 | 4,46 |
| Fator de lucro (total ganho ÷ total perdido) | 1,17 | 1,33 | 1,28 |
| Resultado médio por operação | +26,1 pts (+41,1 sem custo) | +55,0 pts (+70,0 sem custo) | +44,4 pts (+59,4 sem custo) |
| **Lucro líquido** | **+9.225 pts · R\$ 1.845** | **+33.905 pts · R\$ 6.781** | **+43.130 pts · R\$ 8.626** |
| Pior queda (drawdown) | −4.020 pts · −R\$ 804 | −6.995 pts · −R\$ 1.399 | −6.995 pts · −R\$ 1.399 |
| Maior sequência de perdas | 18 seguidas | 23 seguidas | 23 seguidas |
| Compras: acerto · lucro | 26% · +7.565 pts | 26% · +31.105 pts | 26% · +38.670 pts |
| Vendas: acerto · lucro | 17% · +1.660 pts | 20% · +2.800 pts | 19% · +4.460 pts |

### Versão alvo 400 · stop 400 (vídeo), ATR, sem stop móvel

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 495 | 843 | 1.338 |
| Operações por mês | 18,3 | 23,4 | 21,2 |
| Taxa de acerto | 42,2% | 44,5% | 43,6% |
| Bateram o alvo / o stop / zeraram no fim do dia | 40% / 33% / 4% | 43% / 34% / 3% | 42% / 34% / 4% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +372 · −244 pts | +374 · −265 pts | +373 · −257 pts |
| Payoff (ganho médio ÷ perda média) | 1,52 | 1,41 | 1,45 |
| Fator de lucro (total ganho ÷ total perdido) | 1,11 | 1,13 | 1,12 |
| Resultado médio por operação | +15,7 pts (+30,7 sem custo) | +19,5 pts (+34,5 sem custo) | +18,1 pts (+33,1 sem custo) |
| **Lucro líquido** | **+7.765 pts · R\$ 1.553** | **+16.415 pts · R\$ 3.283** | **+24.180 pts · R\$ 4.836** |
| Pior queda (drawdown) | −4.810 pts · −R\$ 962 | −6.260 pts · −R\$ 1.252 | −6.260 pts · −R\$ 1.252 |
| Maior sequência de perdas | 9 seguidas | 11 seguidas | 11 seguidas |
| Compras: acerto · lucro | 43% · +4.180 pts | 47% · +15.655 pts | 46% · +19.835 pts |
| Vendas: acerto · lucro | 41% · +3.585 pts | 42% · +760 pts | 42% · +4.345 pts |

### Versão alvo 2.000 (vídeo), ATR, sem stop móvel

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 350 | 604 | 954 |
| Operações por mês | 13,0 | 16,8 | 15,1 |
| Taxa de acerto | 21,1% | 21,0% | 21,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 2% / 34% / 20% | 6% / 38% / 16% | 5% / 37% / 18% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +856 · −192 pts | +1.045 · −211 pts | +975 · −204 pts |
| Payoff (ganho médio ÷ perda média) | 4,47 | 4,95 | 4,78 |
| Fator de lucro (total ganho ÷ total perdido) | 1,20 | 1,32 | 1,28 |
| Resultado médio por operação | +29,8 pts (+44,8 sem custo) | +53,1 pts (+68,1 sem custo) | +44,5 pts (+59,5 sem custo) |
| **Lucro líquido** | **+10.435 pts · R\$ 2.087** | **+32.050 pts · R\$ 6.410** | **+42.485 pts · R\$ 8.497** |
| Pior queda (drawdown) | −3.870 pts · −R\$ 774 | −8.035 pts · −R\$ 1.607 | −8.035 pts · −R\$ 1.607 |
| Maior sequência de perdas | 20 seguidas | 24 seguidas | 24 seguidas |
| Compras: acerto · lucro | 25% · +7.805 pts | 24% · +30.035 pts | 24% · +37.840 pts |
| Vendas: acerto · lucro | 17% · +2.630 pts | 19% · +2.015 pts | 18% · +4.645 pts |

![Pontos acumulados com 1 contrato](setups/img/macd-na-tendencia_pontos.png)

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
| **ATR 0,21 / 1,03** | **R\$ 37.413** · +29,7% | −16,7% | 17,5% · 0,88 | 63% · 55% | −7,1% · +13,1% |
| **como no vídeo: pontos fixos, com stop móvel** | **R\$ 36.078** · +28,8% | −13,0% | 14,8% · 0,96 | 53% · 55% | −3,1% · +13,6% |
| **distância em ATR, sem stop móvel** | **R\$ 40.867** · +32,0% | −11,7% | 16,3% · 1,04 | 65% · 58% | −4,8% · +13,8% |
| **alvo 400 · stop 400 (vídeo), ATR, sem stop móvel** | **R\$ 28.850** · +23,2% | −10,4% | 11,9% · 0,80 | 61% · 58% | −5,2% · +11,2% |
| **alvo 2.000 (vídeo), ATR, sem stop móvel** | **R\$ 40.197** · +31,5% | −12,5% | 16,8% · 1,00 | 68% · 60% | −6,8% · +13,9% |
| **risco 1%** | **R\$ 53.503** · +39,2% | −10,5% | 18,7% · 1,21 | 65% · 60% | −5,3% · +15,3% |
| **pura** | **R\$ 20.291** · +15,0% | −18,2% | 17,5% · 0,19 | 50% · 50% | −8,1% · +11,8% |
| **CDI** | **R\$ 18.444** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.501** · +9,0% | −22,3% | 18,8% · −0,09 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/macd-na-tendencia_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,21 / 1,03** | −2,9% | +20,7% | +25,7% | +36,6% | +40,1% | +32,7% | **+274,1%** (+29,7% · R\$ 37.413) |
| **como no vídeo: pontos fixos, com stop móvel** | +2,9% | +12,7% | +26,7% | +19,0% | +56,2% | +32,1% | **+260,8%** (+28,8% · R\$ 36.078) |
| **distância em ATR, sem stop móvel** | −1,0% | +17,4% | +30,7% | +35,7% | +47,4% | +34,6% | **+308,7%** (+32,0% · R\$ 40.867) |
| **alvo 400 · stop 400 (vídeo), ATR, sem stop móvel** | +0,6% | +21,0% | +22,0% | +21,5% | +27,0% | +25,8% | **+188,5%** (+23,2% · R\$ 28.850) |
| **alvo 2.000 (vídeo), ATR, sem stop móvel** | −3,1% | +23,9% | +29,4% | +34,2% | +48,9% | +29,5% | **+302,0%** (+31,5% · R\$ 40.197) |
| **risco 1%** | −2,8% | +27,8% | +30,3% | +51,6% | +60,7% | +35,7% | **+435,0%** (+39,2% · R\$ 53.503) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,4% | **+84,4%** (+12,8% · R\$ 18.444) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +1,5% | **+55,0%** (+9,0% · R\$ 15.501) |
| *Quem ganhou* | *como no vídeo: pontos fixos, com stop móvel* | *risco 1%* | *distância em ATR, sem stop móvel* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 16/12/2026.

![Retorno por ano](setups/img/macd-na-tendencia_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,21 / 1,03 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | −0,3% | −0,3% | +0,6% | −3,4% |
> | dez/2021 | −2,6% | −2,5% | +0,7% | +2,9% |
> | jan/2022 | +3,0% | +3,8% | +0,7% | +7,0% |
> | fev/2022 | −1,9% | −2,7% | +0,8% | +0,9% |
> | mar/2022 | +5,7% | +6,7% | +0,9% | +6,1% |
> | abr/2022 | +1,9% | +2,1% | +0,8% | −10,1% |
> | mai/2022 | −0,2% | −0,4% | +1,0% | +3,2% |
> | jun/2022 | +0,9% | +0,8% | +1,0% | −11,5% |
> | jul/2022 | +1,3% | +1,9% | +1,0% | +4,7% |
> | ago/2022 | +5,2% | +6,5% | +1,2% | +6,2% |
> | set/2022 | +7,2% | +7,8% | +1,1% | +0,5% |
> | out/2022 | +1,6% | +1,9% | +1,0% | +5,5% |
> | nov/2022 | −6,0% | −4,3% | +1,0% | −3,1% |
> | dez/2022 | +1,0% | +1,4% | +1,1% | −2,4% |
> | jan/2023 | +4,5% | +4,5% | +1,1% | +3,4% |
> | fev/2023 | −0,5% | −0,6% | +0,9% | −7,5% |
> | mar/2023 | +5,9% | +6,8% | +1,2% | −2,9% |
> | abr/2023 | −4,4% | −5,2% | +0,9% | +2,5% |
> | mai/2023 | +2,8% | +3,1% | +1,1% | +3,7% |
> | jun/2023 | +2,1% | +2,3% | +1,1% | +9,0% |
> | jul/2023 | +5,1% | +6,2% | +1,1% | +3,3% |
> | ago/2023 | −0,1% | −0,3% | +1,1% | −5,1% |
> | set/2023 | +0,5% | +0,5% | +1,0% | +0,7% |
> | out/2023 | +2,6% | +3,5% | +1,0% | −2,9% |
> | nov/2023 | +3,6% | +4,4% | +0,9% | +12,5% |
> | dez/2023 | +1,6% | +2,2% | +0,9% | +5,4% |
> | jan/2024 | +0,4% | +0,3% | +1,0% | −4,8% |
> | fev/2024 | +9,9% | +13,8% | +0,8% | +1,0% |
> | mar/2024 | −0,7% | −1,7% | +0,8% | −0,7% |
> | abr/2024 | −1,0% | −1,4% | +0,9% | −1,7% |
> | mai/2024 | −1,5% | −2,1% | +0,8% | −3,0% |
> | jun/2024 | +4,0% | +6,0% | +0,8% | +1,5% |
> | jul/2024 | −0,7% | −1,0% | +0,9% | +3,0% |
> | ago/2024 | +5,8% | +8,3% | +0,9% | +6,5% |
> | set/2024 | +2,2% | +3,3% | +0,8% | −3,1% |
> | out/2024 | +3,6% | +5,0% | +0,9% | −1,6% |
> | nov/2024 | +3,2% | +4,9% | +0,8% | −3,1% |
> | dez/2024 | +7,1% | +8,2% | +0,8% | −4,3% |
> | jan/2025 | +9,0% | +12,1% | +1,0% | +4,9% |
> | fev/2025 | +4,1% | +5,0% | +1,0% | −2,6% |
> | mar/2025 | +2,4% | +2,8% | +1,0% | +6,1% |
> | abr/2025 | −7,1% | −5,3% | +1,1% | +3,7% |
> | mai/2025 | +4,0% | +5,2% | +1,1% | +1,5% |
> | jun/2025 | +0,6% | +1,0% | +1,1% | +1,3% |
> | jul/2025 | +2,1% | +2,6% | +1,3% | −4,2% |
> | ago/2025 | +13,1% | +15,3% | +1,2% | +6,3% |
> | set/2025 | −3,3% | −4,5% | +1,2% | +3,4% |
> | out/2025 | +1,7% | +1,7% | +1,3% | +2,3% |
> | nov/2025 | +7,6% | +10,5% | +1,1% | +6,4% |
> | dez/2025 | +1,5% | +3,8% | +1,1% | +1,3% |
> | jan/2026 | +10,5% | +11,1% | +1,2% | +12,6% |
> | fev/2026 | +3,1% | +2,2% | +1,0% | +4,1% |
> | mar/2026 | +9,2% | +6,4% | +1,2% | −0,7% |
> | abr/2026 | +1,4% | +2,2% | +1,1% | −0,1% |
> | mai/2026 | +3,6% | +3,2% | +1,1% | −7,2% |
> | jun/2026 | −3,2% | −2,5% | +1,1% | −1,0% |
> | jul/2026 | +6,1% | +6,1% | +1,2% | +3,5% |
> | ago/2026 | +5,1% | +4,5% | +1,1% | −0,3% |
> | set/2026 | −2,3% | −0,4% | +1,1% | +5,0% |
> | out/2026 | −2,4% | −0,5% | +1,1% | −9,9% |
> | nov/2026 | +2,9% | +1,7% | +1,0% | +6,2% |
> | dez/2026 | −4,2% | −2,2% | +0,6% | −8,3% |
> | **Acumulado** | **+274,1%** | **+435,0%** | **+84,4%** | **+55,0%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,21 / 1,03** | +45% ao ano · queda −33% | +30% ao ano · queda −17% | +21% ao ano · queda −8% | +17% ao ano · queda −3% |
| **como no vídeo: pontos fixos, com stop móvel** | +44% ao ano · queda −26% | +29% ao ano · queda −13% | +21% ao ano · queda −6% | +17% ao ano · queda −2% |
| **distância em ATR, sem stop móvel** | +50% ao ano · queda −24% | +32% ao ano · queda −12% | +22% ao ano · queda −5% | +18% ao ano · queda −2% |
| **alvo 400 · stop 400 (vídeo), ATR, sem stop móvel** | +33% ao ano · queda −21% | +23% ao ano · queda −10% | +18% ao ano · queda −5% | +15% ao ano · queda −2% |
| **alvo 2.000 (vídeo), ATR, sem stop móvel** | +49% ao ano · queda −25% | +32% ao ano · queda −12% | +22% ao ano · queda −6% | +18% ao ano · queda −2% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 11/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1038 operações, 29% de acerto e fator de lucro 1,34. O vídeo mostra: 1.329 operações · 30% de acerto · fator de lucro 1,40 · payoff 1,92 (desde 2021, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,08R por operação no treino (p 0,117) e +0,17R no teste (p 0,000). |
| **É sorte de parâmetro?** | 12 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (+0,05 a +0,17R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,08 → +0,17R · sem o MACD: +0,08 → +0,10R · MACD linha em vez do histograma: +0,08 → +0,14R · sem 'MACD subindo': +0,07 → +0,14R · sem a máxima/mínima do dia anterior: +0,02 → +0,08R · sem a distância da abertura: +0,08 → +0,08R · sem o horário (velas das 9h00 às 17h00): +0,06 → +0,12R · sem break even: +0,03 → +0,15R · COM stop móvel (como no vídeo): +0,05 → +0,11R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,08 → +0,17R · 25 pts: +0,05 → +0,14R · 30 pts: +0,04 → +0,13R (treino → teste). |

### O que falta para virar ✅ aprovado

*Conta da bateria de 11/12/2026, refeita toda sexta à noite com os dados novos. Para subir de nível a regra exige passar com folga, para o veredito não mudar toda semana por oscilação.*

| Exigência | Hoje | Precisa | Situação |
|---|---|---|---|
| Resultado no treino (2021–2023) | +0,08R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no treino | p 0,117 | p abaixo de 0,08 | ❌ não cumpre |
| Resultado no teste (2024 em diante) | +0,17R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no teste | p abaixo de 0,001 | p abaixo de 0,04 | ✅ cumpre |
| Parâmetros vizinhos que ganham | 12 de 12 | pelo menos 8 de 12 | ✅ cumpre |

*p = chance de entradas ao acaso, nos mesmos horários, renderem igual ou mais que o setup.*

**Pela porta original, este setup não vira aprovado.** O que o barra é o treino (2021–2023), que não recebe dado novo: nenhum pregão futuro muda o resultado dele. Já o p do treino é medido por sorteio, mas desde 03/12/2026 cada bloco tem semente própria e 180 mil entradas sorteadas: com o treino igual, o p sai igual de uma bateria para outra, e o veredito pelo treino não muda sozinho. A promoção continua exigindo folga. O caminho que não depende do treino é a segunda porta, logo abaixo. O teste, que é a parte que cresce a cada pregão, ele já cumpre.

Leitura: fraco no treino e forte no teste é o contrário do setup ajustado demais ao passado, mas a regra existe para não promover ninguém por um período só. Quem opera um promissor assim aposta que o teste continua valendo — o risco é de quem opera.

**A segunda porta: o resultado ao vivo.** Desde 03/12/2026 cada operação nova deste setup conta para uma aprovação que não depende do treino. A regra foi fixada antes de existir o dado: resultado positivo depois do custo, pelo menos 50 operações, p abaixo de 0,04 contra o acaso, e a mesma vizinhança da tabela acima. Quem passa recebe o selo **aprovado, confirmado ao vivo**.

| Exigência ao vivo | Hoje | Precisa | Situação |
|---|---|---|---|
| Operações desde 03/12/2026 | 4 | pelo menos 50 | ❌ ainda não |
| Resultado ao vivo | −0,52R por operação | acima de zero | ❌ ainda não |
| Ganha do acaso ao vivo | p 0,840 | p abaixo de 0,04 | ❌ ainda não |

*Operações e resultado são contados todo dia, até a última operação registrada (14/12/2026 14:45); o p é medido na bateria semanal, de sexta à noite (a última foi em 11/12/2026). Se a versão principal do setup mudar, a contagem recomeça. Poucas operações não provam nada: por isso o mínimo é alto e o prazo é de meses. O risco é de quem opera.*

**O que o tiraria do site:** chance de sorte no teste acima de 0,12 (hoje abaixo de 0,001), resultado do teste negativo, ou menos da metade dos vizinhos ganhando (hoje 12 de 12).

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,21 / 1,03 foi de −R\$ 1.960 por contrato (começou em set/2026, ainda não recuperada); 17 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,21 / 1,03 + CDI ficou abaixo do CDI em 37% dos meses. O resultado aparece no ano.
- **Anos negativos:** 2021.
- **As compras carregam o setup:** compras +0,19R × vendas +0,08R por operação.
- **Acerto de ~22%:** a maioria das operações dá stop; sequências de stops são normais.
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
<summary><b>Ficha completa de MACD na Tendência</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 921 | 921 | 921 |
| Operações por ano | 179 | 179 | 179 |
| Taxa de acerto | 21,9% | 21,9% | 21,9% |
| Payoff (ganho médio ÷ perda média) | 4,74 | 4,74 | 4,74 |
| Expectativa por operação (em R) | 0,125 | 0,125 | 0,125 |
| Fator de lucro | 1,33 | 1,33 | 1,33 |
| Pontos no período | 39.196 | 39.196 | 39.196 |
| Lucro com 1 contrato fixo | R\$ 7.839 | R\$ 7.839 | R\$ 7.839 |
| Capital final | R\$ 282.343 | R\$ 282.343 | R\$ 686.163 |
| Múltiplo do capital | 2,82× | 2,82× | 6,86× |
| Rentabilidade ao ano | +22,4% | +22,4% | +45,5% |
| Pior queda do período | -12,4% | -12,4% | -23,8% |
| Pior queda dentro de um ano | -12,4% | -12,4% | -23,8% |
| Cauda — pior em 1 de 20 anos | -22,5% | -22,5% | -40,8% |
| Maior tempo sem novo topo (dias) | 279 | 279 | 347 |
| Meses positivos | 67% | 67% | 63% |
| Sharpe | 1,22 | 1,22 | 1,21 |
| Sortino | 2,25 | 2,25 | 2,24 |
| Pregões para dobrar o capital | 838 | 838 | 710 |
| Contratos na 1ª operação | 9 | 9 | 18 |
| Maior lote | 33 | 33 | 150 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
