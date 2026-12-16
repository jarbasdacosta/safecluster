---
title: Donchian com Médias
date: 2026-12-16
tags: [setup, win]
---

**Quando o preço faz máxima de 20 velas com as três médias alinhadas abaixo, entra atrás da tendência: perde pouco muitas vezes e ganha muito de vez em quando.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · das 10h às 16h

🎬 **Vídeo de origem:** [Arthur 777 – "perde quase sempre, mas quando acerta paga tudo"](https://youtu.be/11F3W1gsnGM) · testado de forma independente nos nossos dados em 11/12/2026 · página gerada em 16/12/2026 18:44 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 1.133.171** arriscando **1% do capital** por operação (+60% ao ano · pior queda −26% · cauda −36%)
> - **R\$ 4.623.035** arriscando **2% do capital** por operação (+111% ao ano · pior queda −47% · cauda −61%)
>
> - **R\$ 184.081** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **35 operações** · acerto 23% · **+0,37R por operação** (no teste 2024 →: +0,23R) · líquido +4.376 pts (R\$ 875 por contrato)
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

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,10 / 1,29**), a mesma que a bateria testou em 11/12/2026. Os valores em pontos usam o ATR de 3.913 pts e o preço de 166.600 do último dado (16/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h00 às 16h00 (horário de abertura da vela) |
| **Stop** | 0,103 ATR · ≈ 403 pts hoje |
| **Alvo** | 1,286 ATR · ≈ 5.033 pts hoje (12,5× o stop) |
| **Break even** | vela fechando com lucro de 0,154 ATR · ≈ 604 pts hoje leva o stop para o preço de entrada |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,10 / 1,29** — stop 0,103 ATR · alvo 1,286 ATR (12,5× o stop); hoje ≈ 403 pts de stop e 5.033 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 3.913 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,10 / 1,29** (principal) | stop 0,103 ATR · alvo 1,286 ATR (12,5× o stop) | 20% · 5,31 | +45,6 → +47,6 | +41,9% | −10,5% |
| **como no vídeo (alvo 100, break even 300)** | stop 300 · alvo 100 pts | 77% · 0,27 | −9,6 → −3,0 | +5,7% | −12,2% |
| **alvo 1.000** | stop 300 · alvo 1.000 pts | 28% · 3,10 | +34,4 → +37,4 | +36,1% | −11,7% |
| **alvo 2.500, stop 200 (payoff 5 do vídeo)** | stop 200 · alvo 2.500 pts | 19% · 5,66 | +46,2 → +51,5 | +45,5% | −11,4% |
| **sem break even** | stop 300 · alvo 100 pts | 77% · 0,27 | −9,6 → −3,0 | +5,7% | −12,2% |
| **canal de 40 períodos** | stop 300 · alvo 100 pts | 78% · 0,27 | −6,1 → −0,1 | +10,0% | −8,3% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,10 / 1,29

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 577 | 768 | 1.345 |
| Operações por mês | 21,4 | 21,3 | 21,3 |
| Taxa de acerto | 20,3% | 19,1% | 19,6% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 67% / 20% | 2% / 66% / 18% | 1% / 66% / 19% |
| Stop típico | 197 pts | 193 pts | 195 pts |
| Ganho médio · perda média | +969 · −189 pts | +1.101 · −202 pts | +1.042 · −196 pts |
| Payoff (ganho médio ÷ perda média) | 5,12 | 5,46 | 5,31 |
| Fator de lucro (total ganho ÷ total perdido) | 1,30 | 1,29 | 1,30 |
| Resultado médio por operação | +45,6 pts (+60,6 sem custo) | +47,6 pts (+62,6 sem custo) | +46,7 pts (+61,7 sem custo) |
| **Lucro líquido** | **+26.291 pts · R\$ 5.258** | **+36.566 pts · R\$ 7.313** | **+62.857 pts · R\$ 12.571** |
| Pior queda (drawdown) | −6.545 pts · −R\$ 1.309 | −5.291 pts · −R\$ 1.058 | −6.545 pts · −R\$ 1.309 |
| Maior sequência de perdas | 22 seguidas | 20 seguidas | 22 seguidas |
| Compras: acerto · lucro | 25% · +25.065 pts | 19% · +20.733 pts | 22% · +45.797 pts |
| Vendas: acerto · lucro | 16% · +1.226 pts | 19% · +15.833 pts | 18% · +17.059 pts |

### Versão como no vídeo (alvo 100, break even 300)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 1.151 | 1.568 | 2.719 |
| Operações por mês | 42,6 | 43,6 | 43,2 |
| Taxa de acerto | 76,3% | 77,8% | 77,2% |
| Bateram o alvo / o stop / zeraram no fim do dia | 76% / 24% / 0% | 78% / 22% / 1% | 77% / 23% / 0% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +85 · −314 pts | +85 · −311 pts | +85 · −312 pts |
| Payoff (ganho médio ÷ perda média) | 0,27 | 0,27 | 0,27 |
| Fator de lucro (total ganho ÷ total perdido) | 0,87 | 0,96 | 0,92 |
| Resultado médio por operação | −9,6 pts (+5,4 sem custo) | −3,0 pts (+12,0 sem custo) | −5,8 pts (+9,2 sem custo) |
| **Lucro líquido** | **−11.005 pts · −R\$ 2.201** | **−4.700 pts · −R\$ 940** | **−15.705 pts · −R\$ 3.141** |
| Pior queda (drawdown) | −12.250 pts · −R\$ 2.450 | −7.150 pts · −R\$ 1.430 | −18.900 pts · −R\$ 3.780 |
| Maior sequência de perdas | 5 seguidas | 5 seguidas | 5 seguidas |
| Compras: acerto · lucro | 76% · −6.110 pts | 78% · −1.400 pts | 77% · −7.510 pts |
| Vendas: acerto · lucro | 77% · −4.895 pts | 78% · −3.300 pts | 77% · −8.195 pts |

### Versão alvo 1.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 608 | 812 | 1.420 |
| Operações por mês | 22,5 | 22,6 | 22,5 |
| Taxa de acerto | 27,8% | 28,1% | 28,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 17% / 56% / 13% | 17% / 54% / 13% | 17% / 55% / 13% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +773 · −250 pts | +753 · −242 pts | +762 · −245 pts |
| Payoff (ganho médio ÷ perda média) | 3,09 | 3,11 | 3,10 |
| Fator de lucro (total ganho ÷ total perdido) | 1,19 | 1,21 | 1,20 |
| Resultado médio por operação | +34,4 pts (+49,4 sem custo) | +37,4 pts (+52,4 sem custo) | +36,1 pts (+51,1 sem custo) |
| **Lucro líquido** | **+20.940 pts · R\$ 4.188** | **+30.355 pts · R\$ 6.071** | **+51.295 pts · R\$ 10.259** |
| Pior queda (drawdown) | −7.705 pts · −R\$ 1.541 | −6.910 pts · −R\$ 1.382 | −7.705 pts · −R\$ 1.541 |
| Maior sequência de perdas | 11 seguidas | 19 seguidas | 19 seguidas |
| Compras: acerto · lucro | 31% · +14.585 pts | 30% · +24.020 pts | 30% · +38.605 pts |
| Vendas: acerto · lucro | 25% · +6.355 pts | 26% · +6.335 pts | 26% · +12.690 pts |

### Versão alvo 2.500, stop 200 (payoff 5 do vídeo)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 597 | 798 | 1.395 |
| Operações por mês | 22,1 | 22,2 | 22,1 |
| Taxa de acerto | 19,6% | 18,8% | 19,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 66% / 20% | 2% / 66% / 17% | 2% / 66% / 18% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +973 · −180 pts | +1.046 · −179 pts | +1.014 · −179 pts |
| Payoff (ganho médio ÷ perda média) | 5,42 | 5,85 | 5,66 |
| Fator de lucro (total ganho ÷ total perdido) | 1,32 | 1,35 | 1,34 |
| Resultado médio por operação | +46,2 pts (+61,2 sem custo) | +51,5 pts (+66,5 sem custo) | +49,2 pts (+64,2 sem custo) |
| **Lucro líquido** | **+27.605 pts · R\$ 5.521** | **+41.085 pts · R\$ 8.217** | **+68.690 pts · R\$ 13.738** |
| Pior queda (drawdown) | −7.220 pts · −R\$ 1.444 | −6.010 pts · −R\$ 1.202 | −7.220 pts · −R\$ 1.444 |
| Maior sequência de perdas | 24 seguidas | 23 seguidas | 24 seguidas |
| Compras: acerto · lucro | 23% · +22.380 pts | 18% · +20.010 pts | 20% · +42.390 pts |
| Vendas: acerto · lucro | 17% · +5.225 pts | 19% · +21.075 pts | 18% · +26.300 pts |

### Versão sem break even

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 1.151 | 1.568 | 2.719 |
| Operações por mês | 42,6 | 43,6 | 43,2 |
| Taxa de acerto | 76,3% | 77,8% | 77,2% |
| Bateram o alvo / o stop / zeraram no fim do dia | 76% / 24% / 0% | 78% / 22% / 1% | 77% / 23% / 0% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +85 · −314 pts | +85 · −311 pts | +85 · −312 pts |
| Payoff (ganho médio ÷ perda média) | 0,27 | 0,27 | 0,27 |
| Fator de lucro (total ganho ÷ total perdido) | 0,87 | 0,96 | 0,92 |
| Resultado médio por operação | −9,6 pts (+5,4 sem custo) | −3,0 pts (+12,0 sem custo) | −5,8 pts (+9,2 sem custo) |
| **Lucro líquido** | **−11.005 pts · −R\$ 2.201** | **−4.700 pts · −R\$ 940** | **−15.705 pts · −R\$ 3.141** |
| Pior queda (drawdown) | −12.250 pts · −R\$ 2.450 | −7.150 pts · −R\$ 1.430 | −18.900 pts · −R\$ 3.780 |
| Maior sequência de perdas | 5 seguidas | 5 seguidas | 5 seguidas |
| Compras: acerto · lucro | 76% · −6.110 pts | 78% · −1.400 pts | 77% · −7.510 pts |
| Vendas: acerto · lucro | 77% · −4.895 pts | 78% · −3.300 pts | 77% · −8.195 pts |

### Versão canal de 40 períodos

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 936 | 1.295 | 2.231 |
| Operações por mês | 34,7 | 36,0 | 35,4 |
| Taxa de acerto | 77,1% | 78,5% | 77,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 77% / 23% / 0% | 78% / 21% / 1% | 78% / 22% / 0% |
| Stop típico | 300 pts | 300 pts | 300 pts |
| Ganho médio · perda média | +85 · −314 pts | +85 · −311 pts | +85 · −312 pts |
| Payoff (ganho médio ÷ perda média) | 0,27 | 0,27 | 0,27 |
| Fator de lucro (total ganho ÷ total perdido) | 0,91 | 1,00 | 0,96 |
| Resultado médio por operação | −6,1 pts (+8,9 sem custo) | −0,1 pts (+14,9 sem custo) | −2,6 pts (+12,4 sem custo) |
| **Lucro líquido** | **−5.755 pts · −R\$ 1.151** | **−150 pts · −R\$ 30** | **−5.905 pts · −R\$ 1.181** |
| Pior queda (drawdown) | −6.890 pts · −R\$ 1.378 | −4.735 pts · −R\$ 947 | −10.955 pts · −R\$ 2.191 |
| Maior sequência de perdas | 4 seguidas | 4 seguidas | 4 seguidas |
| Compras: acerto · lucro | 76% · −5.460 pts | 78% · −210 pts | 77% · −5.670 pts |
| Vendas: acerto · lucro | 79% · −295 pts | 79% · +60 pts | 79% · −235 pts |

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
| **ATR 0,10 / 1,29** | **R\$ 59.069** · +41,9% | −10,5% | 19,2% · 1,29 | 66% · 58% | −5,4% · +16,8% |
| **como no vídeo (alvo 100, break even 300)** | **R\$ 13.275** · +5,7% | −12,2% | 7,7% · −0,81 | 37% · 44% | −3,0% · +6,2% |
| **alvo 1.000** | **R\$ 47.846** · +36,1% | −11,7% | 16,9% · 1,19 | 63% · 66% | −5,2% · +12,7% |
| **alvo 2.500, stop 200 (payoff 5 do vídeo)** | **R\$ 67.069** · +45,5% | −11,4% | 18,1% · 1,50 | 66% · 55% | −5,4% · +17,8% |
| **sem break even** | **R\$ 13.275** · +5,7% | −12,2% | 7,7% · −0,81 | 37% · 44% | −3,0% · +6,2% |
| **canal de 40 períodos** | **R\$ 16.194** · +10,0% | −8,3% | 6,9% · −0,34 | 44% · 44% | −2,2% · +5,3% |
| **risco 1%** | **R\$ 213.277** · +82,7% | −23,6% | 40,2% · 1,39 | 66% · 66% | −11,4% · +44,8% |
| **pura** | **R\$ 32.044** · +25,8% | −12,5% | 19,2% · 0,66 | 60% · 56% | −6,4% · +15,4% |
| **CDI** | **R\$ 18.444** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.501** · +9,0% | −22,3% | 18,8% · −0,09 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/donchian-com-medias_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,10 / 1,29** | −6,9% | +74,2% | +29,5% | +17,2% | +46,7% | +63,5% | **+490,7%** (+41,9% · R\$ 59.069) |
| **como no vídeo (alvo 100, break even 300)** | +0,2% | +0,1% | +2,3% | +2,0% | +16,7% | +8,7% | **+32,7%** (+5,7% · R\$ 13.275) |
| **alvo 1.000** | −2,2% | +60,3% | +21,0% | +18,3% | +52,7% | +39,6% | **+378,5%** (+36,1% · R\$ 47.846) |
| **alvo 2.500, stop 200 (payoff 5 do vídeo)** | −9,5% | +79,2% | +33,1% | +16,1% | +46,2% | +83,0% | **+570,7%** (+45,5% · R\$ 67.069) |
| **sem break even** | +0,2% | +0,1% | +2,3% | +2,0% | +16,7% | +8,7% | **+32,7%** (+5,7% · R\$ 13.275) |
| **canal de 40 períodos** | −0,7% | +11,2% | +3,3% | +11,0% | +15,7% | +10,6% | **+61,9%** (+10,0% · R\$ 16.194) |
| **risco 1%** | −14,9% | +173,6% | +51,8% | +25,9% | +129,6% | +108,7% | **+2032,8%** (+82,7% · R\$ 213.277) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,4% | **+84,4%** (+12,8% · R\$ 18.444) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +1,5% | **+55,0%** (+9,0% · R\$ 15.501) |
| *Quem ganhou* | *CDI* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 16/12/2026.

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
> | dez/2026 | −4,9% | −5,7% | +0,6% | −8,3% |
> | **Acumulado** | **+490,7%** | **+2032,8%** | **+84,4%** | **+55,0%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,10 / 1,29** | +72% ao ano · queda −22% | +42% ao ano · queda −10% | +27% ao ano · queda −5% | +20% ao ano · queda −2% |
| **como no vídeo (alvo 100, break even 300)** | −1% ao ano · queda −38% | +6% ao ano · queda −12% | +9% ao ano · queda −3% | +11% ao ano · queda −1% |
| **alvo 1.000** | +60% ao ano · queda −24% | +36% ao ano · queda −12% | +24% ao ano · queda −5% | +19% ao ano · queda −2% |
| **alvo 2.500, stop 200 (payoff 5 do vídeo)** | +82% ao ano · queda −24% | +45% ao ano · queda −11% | +29% ao ano · queda −5% | +21% ao ano · queda −2% |
| **sem break even** | −1% ao ano · queda −38% | +6% ao ano · queda −12% | +9% ao ano · queda −3% | +11% ao ano · queda −1% |
| **canal de 40 períodos** | +7% ao ano · queda −23% | +10% ao ano · queda −8% | +11% ao ano · queda −2% | +12% ao ano · queda −1% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 11/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 2714 operações, 77% de acerto e fator de lucro 1,14. O vídeo mostra: 2.908 operações · 24% de acerto · payoff 3,46 (desde 2015, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,22R por operação no treino (p 0,005) e +0,24R no teste (p 0,000). |
| **É sorte de parâmetro?** | 9 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (−0,06 a +0,24R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,22 → +0,24R · sem as três médias: +0,12 → +0,12R · canal de 10 períodos: +0,22 → +0,16R · sem break even: +0,20 → +0,24R · o dia todo (9h–17h): +0,16 → +0,17R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,22 → +0,24R · 25 pts: +0,17 → +0,19R · 30 pts: +0,15 → +0,16R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,10 / 1,29 foi de −R\$ 1.309 por contrato (começou em dez/2021, recuperada em ago/2022); 22 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,10 / 1,29 + CDI ficou abaixo do CDI em 34% dos meses. O resultado aparece no ano.
- **Stop curto** (~195 pts): o custo e o escorregão pesam mais — veja "E se o custo for maior?".
- **Anos negativos:** 2021.
- **As compras carregam o setup:** compras +0,37R × vendas +0,10R por operação.
- **Acerto de ~20%:** a maioria das operações dá stop; sequências de stops são normais.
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
<summary><b>Ficha completa de Donchian com Médias</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.345 | 1.345 | 1.345 |
| Operações por ano | 262 | 262 | 262 |
| Taxa de acerto | 19,6% | 19,6% | 19,6% |
| Payoff (ganho médio ÷ perda média) | 5,38 | 5,38 | 5,38 |
| Expectativa por operação (em R) | 0,212 | 0,212 | 0,212 |
| Fator de lucro | 1,31 | 1,31 | 1,31 |
| Pontos no período | 62.857 | 62.857 | 62.857 |
| Lucro com 1 contrato fixo | R\$ 12.571 | R\$ 12.571 | R\$ 12.571 |
| Capital final | R\$ 1.133.171 | R\$ 1.133.171 | R\$ 4.623.035 |
| Múltiplo do capital | 11,33× | 11,33× | 46,23× |
| Rentabilidade ao ano | +60,4% | +60,4% | +110,9% |
| Pior queda do período | -26,0% | -26,0% | -46,6% |
| Pior queda dentro de um ano | -26,0% | -26,0% | -46,6% |
| Cauda — pior em 1 de 20 anos | -36,2% | -36,2% | -60,5% |
| Maior tempo sem novo topo (dias) | 272 | 272 | 312 |
| Meses positivos | 65% | 65% | 63% |
| Sharpe | 1,40 | 1,40 | 1,32 |
| Sortino | 4,32 | 4,32 | 4,08 |
| Pregões para dobrar o capital | 279 | 279 | 231 |
| Contratos na 1ª operação | 17 | 17 | 35 |
| Maior lote | 187 | 187 | 1.577 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
