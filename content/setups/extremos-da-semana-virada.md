---
title: Extremos da Semana (virada de mão)
date: 2026-12-18
tags: [setup, win]
---

**Abre dentro da faixa da semana anterior, põe ordem nos dois extremos e, se o rompimento falhar e bater o stop, vira a mão na hora apostando na reversão.**

🟡 promissor · Mini índice (WIN) · gráfico de 15 minutos · ordens válidas até as 15h

🎬 **Vídeo de origem:** [Arthur 777 – "STOP?! Virada de mão! payoff alto no mini índice"](https://youtu.be/p20GbzQCJlc) · testado de forma independente nos nossos dados em 18/12/2026 · página gerada em 18/12/2026 21:49 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 201.415** arriscando **1% do capital** por operação (+15% ao ano · pior queda −23% · cauda −25%)
> - **R\$ 335.832** arriscando **2% do capital** por operação (+27% ao ano · pior queda −44% · cauda −45%)
>
> - **R\$ 184.268** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **12 operações** · acerto 25% · **−0,28R por operação** (no teste 2024 →: +0,18R) · líquido −1.885 pts (−R\$ 377 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/extremos-da-semana-virada_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Faixa** | a **abertura do dia** tem de ficar **entre** a máxima e a mínima da semana anterior | igual |
| **2. Ordens** | compra parada na **máxima da semana anterior** | venda parada na **mínima da semana anterior** |
| **3. Validade** | as ordens valem até as **15h**; depois são canceladas | igual |
| **Alvo · stop** | 2.000 · 400 pts no vídeo → em ATR aqui | igual |
| **Virada de mão** | stop atingido → entra **na venda** no preço do stop, mesmo alvo e stop | stop atingido → entra **na compra** |
| **Limite** | **uma** virada por dia; se o stop da virada bater, para | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,21 / 1,54**), a mesma que a bateria testou em 18/12/2026. Os valores em pontos usam o ATR de 2.900 pts e o preço de 168.005 do último dado (18/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 9h00 às 15h00 (horário de abertura da vela) |
| **Stop** | 0,206 ATR · ≈ 597 pts hoje |
| **Alvo** | 1,544 ATR · ≈ 4.476 pts hoje (7,5× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma entrada por dia e, se der stop, uma virada de mão |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,21 / 1,54** — stop 0,206 ATR · alvo 1,544 ATR (7,5× o stop); hoje ≈ 597 pts de stop e 4.476 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 2.900 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,21 / 1,54** (principal) | stop 0,206 ATR · alvo 1,544 ATR (7,5× o stop) | 36% · 2,13 | +28,5 → +64,0 | +24,6% | −27,1% |
| **como no vídeo (alvo 2.000, stop 400)** | stop 400 · alvo 2.000 pts | 32% · 2,21 | +2,4 → +25,1 | +15,7% | −23,5% |
| **alvo 1.000** | stop 400 · alvo 1.000 pts | 34% · 1,83 | −10,5 → −8,4 | +9,4% | −23,3% |
| **alvo 3.000** | stop 400 · alvo 3.000 pts | 32% · 2,27 | +20,9 → +25,7 | +17,8% | −25,4% |
| **alvo 4.000, stop 600** | stop 600 · alvo 4.000 pts | 42% · 1,57 | +29,0 → +61,3 | +23,3% | −24,1% |
| **sem virada de mão (só o rompimento)** | stop 400 · alvo 2.000 pts | 34% · 2,16 | +8,9 → +44,4 | +17,0% | −15,1% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,21 / 1,54

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 250 | 347 | 597 |
| Operações por mês | 9,3 | 9,6 | 9,5 |
| Taxa de acerto | 34,8% | 36,0% | 35,5% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 40% / 20% | 1% / 37% / 26% | 1% / 38% / 23% |
| Stop típico | 396 pts | 406 pts | 400 pts |
| Ganho médio · perda média | +876 · −424 pts | +1.000 · −463 pts | +949 · −446 pts |
| Payoff (ganho médio ÷ perda média) | 2,07 | 2,16 | 2,13 |
| Fator de lucro (total ganho ÷ total perdido) | 1,10 | 1,22 | 1,17 |
| Resultado médio por operação | +28,5 pts (+43,5 sem custo) | +64,0 pts (+79,0 sem custo) | +49,2 pts (+64,2 sem custo) |
| **Lucro líquido** | **+7.134 pts · R\$ 1.427** | **+22.214 pts · R\$ 4.443** | **+29.347 pts · R\$ 5.869** |
| Pior queda (drawdown) | −11.389 pts · −R\$ 2.278 | −17.178 pts · −R\$ 3.436 | −17.178 pts · −R\$ 3.436 |
| Maior sequência de perdas | 13 seguidas | 16 seguidas | 16 seguidas |
| Compras: acerto · lucro | 38% · +9.263 pts | 34% · +4.477 pts | 35% · +13.741 pts |
| Vendas: acerto · lucro | 32% · −2.130 pts | 39% · +17.736 pts | 36% · +15.606 pts |

### Versão como no vídeo (alvo 2.000, stop 400)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 257 | 358 | 615 |
| Operações por mês | 9,5 | 9,9 | 9,8 |
| Taxa de acerto | 32,7% | 32,1% | 32,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 3% / 40% / 18% | 4% / 39% / 19% | 4% / 39% / 18% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +849 · −409 pts | +941 · −409 pts | +902 · −409 pts |
| Payoff (ganho médio ÷ perda média) | 2,08 | 2,30 | 2,21 |
| Fator de lucro (total ganho ÷ total perdido) | 1,01 | 1,09 | 1,06 |
| Resultado médio por operação | +2,4 pts (+17,4 sem custo) | +25,1 pts (+40,1 sem custo) | +15,6 pts (+30,6 sem custo) |
| **Lucro líquido** | **+615 pts · R\$ 123** | **+8.976 pts · R\$ 1.795** | **+9.592 pts · R\$ 1.918** |
| Pior queda (drawdown) | −10.114 pts · −R\$ 2.023 | −15.070 pts · −R\$ 3.014 | −15.070 pts · −R\$ 3.014 |
| Maior sequência de perdas | 13 seguidas | 25 seguidas | 25 seguidas |
| Compras: acerto · lucro | 36% · +5.342 pts | 32% · +4.780 pts | 34% · +10.122 pts |
| Vendas: acerto · lucro | 30% · −4.726 pts | 32% · +4.196 pts | 31% · −531 pts |

### Versão alvo 1.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 253 | 350 | 603 |
| Operações por mês | 9,4 | 9,7 | 9,6 |
| Taxa de acerto | 34,4% | 34,6% | 34,5% |
| Bateram o alvo / o stop / zeraram no fim do dia | 13% / 39% / 10% | 16% / 37% / 10% | 14% / 38% / 10% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +753 · −411 pts | +755 · −412 pts | +754 · −411 pts |
| Payoff (ganho médio ÷ perda média) | 1,83 | 1,83 | 1,83 |
| Fator de lucro (total ganho ÷ total perdido) | 0,96 | 0,97 | 0,97 |
| Resultado médio por operação | −10,5 pts (+4,5 sem custo) | −8,4 pts (+6,6 sem custo) | −9,3 pts (+5,7 sem custo) |
| **Lucro líquido** | **−2.657 pts · −R\$ 531** | **−2.955 pts · −R\$ 591** | **−5.611 pts · −R\$ 1.122** |
| Pior queda (drawdown) | −10.599 pts · −R\$ 2.120 | −17.935 pts · −R\$ 3.587 | −17.935 pts · −R\$ 3.587 |
| Maior sequência de perdas | 9 seguidas | 17 seguidas | 17 seguidas |
| Compras: acerto · lucro | 37% · +1.087 pts | 35% · −2.780 pts | 36% · −1.693 pts |
| Vendas: acerto · lucro | 31% · −3.744 pts | 34% · −175 pts | 33% · −3.918 pts |

### Versão alvo 3.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 257 | 359 | 616 |
| Operações por mês | 9,5 | 10,0 | 9,8 |
| Taxa de acerto | 32,7% | 32,0% | 32,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 40% / 19% | 1% / 39% / 21% | 1% / 39% / 20% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +906 · −409 pts | +947 · −409 pts | +929 · −409 pts |
| Payoff (ganho médio ÷ perda média) | 2,22 | 2,32 | 2,27 |
| Fator de lucro (total ganho ÷ total perdido) | 1,08 | 1,09 | 1,09 |
| Resultado médio por operação | +20,9 pts (+35,9 sem custo) | +25,7 pts (+40,7 sem custo) | +23,7 pts (+38,7 sem custo) |
| **Lucro líquido** | **+5.370 pts · R\$ 1.074** | **+9.216 pts · R\$ 1.843** | **+14.586 pts · R\$ 2.917** |
| Pior queda (drawdown) | −9.240 pts · −R\$ 1.848 | −16.355 pts · −R\$ 3.271 | −16.355 pts · −R\$ 3.271 |
| Maior sequência de perdas | 13 seguidas | 25 seguidas | 25 seguidas |
| Compras: acerto · lucro | 36% · +8.887 pts | 32% · +2.560 pts | 33% · +11.446 pts |
| Vendas: acerto · lucro | 30% · −3.516 pts | 32% · +6.656 pts | 31% · +3.140 pts |

### Versão alvo 4.000, stop 600

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 234 | 327 | 561 |
| Operações por mês | 8,7 | 9,1 | 8,9 |
| Taxa de acerto | 43,2% | 41,6% | 42,2% |
| Bateram o alvo / o stop / zeraram no fim do dia | 0% / 34% / 32% | 1% / 33% / 34% | 1% / 33% / 33% |
| Stop típico | 600 pts | 600 pts | 600 pts |
| Ganho médio · perda média | +788 · −547 pts | +920 · −550 pts | +864 · −549 pts |
| Payoff (ganho médio ÷ perda média) | 1,44 | 1,67 | 1,57 |
| Fator de lucro (total ganho ÷ total perdido) | 1,09 | 1,19 | 1,15 |
| Resultado médio por operação | +29,0 pts (+44,0 sem custo) | +61,3 pts (+76,3 sem custo) | +47,8 pts (+62,8 sem custo) |
| **Lucro líquido** | **+6.783 pts · R\$ 1.357** | **+20.058 pts · R\$ 4.012** | **+26.841 pts · R\$ 5.368** |
| Pior queda (drawdown) | −13.166 pts · −R\$ 2.633 | −15.234 pts · −R\$ 3.047 | −15.234 pts · −R\$ 3.047 |
| Maior sequência de perdas | 8 seguidas | 11 seguidas | 11 seguidas |
| Compras: acerto · lucro | 44% · +9.476 pts | 39% · +3.680 pts | 41% · +13.156 pts |
| Vendas: acerto · lucro | 42% · −2.693 pts | 45% · +16.378 pts | 44% · +13.684 pts |

### Versão sem virada de mão (só o rompimento)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 155 | 220 | 375 |
| Operações por mês | 5,7 | 6,1 | 6,0 |
| Taxa de acerto | 32,9% | 34,5% | 33,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 5% / 66% / 29% | 6% / 63% / 31% | 6% / 64% / 30% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +875 · −416 pts | +922 · −419 pts | +903 · −417 pts |
| Payoff (ganho médio ÷ perda média) | 2,10 | 2,20 | 2,16 |
| Fator de lucro (total ganho ÷ total perdido) | 1,03 | 1,16 | 1,11 |
| Resultado médio por operação | +8,9 pts (+23,9 sem custo) | +44,4 pts (+59,4 sem custo) | +29,7 pts (+44,7 sem custo) |
| **Lucro líquido** | **+1.375 pts · R\$ 275** | **+9.769 pts · R\$ 1.954** | **+11.144 pts · R\$ 2.229** |
| Pior queda (drawdown) | −7.878 pts · −R\$ 1.576 | −9.985 pts · −R\$ 1.997 | −9.985 pts · −R\$ 1.997 |
| Maior sequência de perdas | 9 seguidas | 22 seguidas | 22 seguidas |
| Compras: acerto · lucro | 41% · +7.815 pts | 38% · +11.726 pts | 39% · +19.541 pts |
| Vendas: acerto · lucro | 26% · −6.440 pts | 32% · −1.957 pts | 29% · −8.397 pts |

![Pontos acumulados com 1 contrato](setups/img/extremos-da-semana-virada_pontos.png)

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
| **ATR 0,21 / 1,54** | **R\$ 30.622** · +24,6% | −27,1% | 17,9% · 0,64 | 61% · 55% | −10,8% · +18,2% |
| **como no vídeo (alvo 2.000, stop 400)** | **R\$ 20.983** · +15,7% | −23,5% | 15,9% · 0,24 | 56% · 58% | −8,9% · +15,4% |
| **alvo 1.000** | **R\$ 15.780** · +9,4% | −23,3% | 13,3% · −0,17 | 52% · 50% | −6,9% · +10,4% |
| **alvo 3.000** | **R\$ 23.011** · +17,8% | −25,4% | 16,9% · 0,34 | 53% · 60% | −8,9% · +16,9% |
| **alvo 4.000, stop 600** | **R\$ 29.014** · +23,3% | −24,1% | 18,4% · 0,58 | 50% · 52% | −10,0% · +12,7% |
| **sem virada de mão (só o rompimento)** | **R\$ 22.181** · +17,0% | −15,1% | 12,5% · 0,35 | 50% · 50% | −5,7% · +10,6% |
| **risco 1%** | **R\$ 37.664** · +29,8% | −18,4% | 19,8% · 0,81 | 61% · 58% | −10,2% · +22,6% |
| **pura** | **R\$ 16.589** · +10,5% | −29,7% | 17,9% · −0,03 | 53% · 47% | −11,8% · +17,1% |
| **CDI** | **R\$ 18.463** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.638** · +9,2% | −22,3% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/extremos-da-semana-virada_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,21 / 1,54** | +6,1% | +28,5% | +5,7% | +29,5% | +26,8% | +29,5% | **+206,2%** (+24,6% · R\$ 30.622) |
| **como no vídeo (alvo 2.000, stop 400)** | −0,7% | +24,4% | +2,8% | +23,9% | +34,9% | −1,2% | **+109,8%** (+15,7% · R\$ 20.983) |
| **alvo 1.000** | +0,2% | +15,3% | +3,7% | +15,6% | +32,4% | −13,9% | **+57,8%** (+9,4% · R\$ 15.780) |
| **alvo 3.000** | −0,7% | +33,0% | +5,3% | +26,1% | +37,3% | −4,4% | **+130,1%** (+17,8% · R\$ 23.011) |
| **alvo 4.000, stop 600** | +4,0% | +36,2% | +0,9% | +39,7% | +20,3% | +20,7% | **+190,1%** (+23,3% · R\$ 29.014) |
| **sem virada de mão (só o rompimento)** | −3,0% | +27,9% | +4,9% | +28,5% | +31,0% | +1,2% | **+121,8%** (+17,0% · R\$ 22.181) |
| **risco 1%** | +5,5% | +42,6% | +0,9% | +39,3% | +35,4% | +31,5% | **+276,6%** (+29,8% · R\$ 37.664) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *ATR 0,21 / 1,54* | *risco 1%* | *Ibovespa* | *alvo 4.000, stop 600* | *alvo 3.000* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

![Retorno por ano](setups/img/extremos-da-semana-virada_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,21 / 1,54 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | +3,3% | +3,1% | +0,6% | −3,4% |
> | dez/2021 | +2,7% | +2,4% | +0,7% | +2,9% |
> | jan/2022 | +2,5% | +3,2% | +0,7% | +7,0% |
> | fev/2022 | +0,4% | +0,9% | +0,8% | +0,9% |
> | mar/2022 | +13,1% | +16,0% | +0,9% | +6,1% |
> | abr/2022 | −1,2% | −2,1% | +0,8% | −10,1% |
> | mai/2022 | +4,4% | +5,4% | +1,0% | +3,2% |
> | jun/2022 | +2,4% | +2,5% | +1,0% | −11,5% |
> | jul/2022 | +2,0% | +2,8% | +1,0% | +4,7% |
> | ago/2022 | +9,5% | +13,0% | +1,2% | +6,2% |
> | set/2022 | −2,8% | −2,9% | +1,1% | +0,5% |
> | out/2022 | +5,7% | +5,5% | +1,0% | +5,5% |
> | nov/2022 | −5,9% | −3,8% | +1,0% | −3,1% |
> | dez/2022 | −3,1% | −2,5% | +1,1% | −2,4% |
> | jan/2023 | +2,5% | +2,4% | +1,1% | +3,4% |
> | fev/2023 | −5,4% | −6,3% | +0,9% | −7,5% |
> | mar/2023 | −0,6% | −1,1% | +1,2% | −2,9% |
> | abr/2023 | +5,2% | +5,9% | +0,9% | +2,5% |
> | mai/2023 | +4,8% | +5,2% | +1,1% | +3,7% |
> | jun/2023 | +2,0% | +2,3% | +1,1% | +9,0% |
> | jul/2023 | −1,2% | −1,8% | +1,1% | +3,3% |
> | ago/2023 | −0,0% | −0,2% | +1,1% | −5,1% |
> | set/2023 | −0,5% | −1,2% | +1,0% | +0,7% |
> | out/2023 | −4,6% | −6,9% | +1,0% | −2,9% |
> | nov/2023 | +6,2% | +7,4% | +0,9% | +12,5% |
> | dez/2023 | −2,1% | −3,5% | +0,9% | +5,4% |
> | jan/2024 | +2,8% | +3,5% | +1,0% | −4,8% |
> | fev/2024 | +6,4% | +8,4% | +0,8% | +1,0% |
> | mar/2024 | −0,3% | −1,1% | +0,8% | −0,7% |
> | abr/2024 | +2,5% | +3,9% | +0,9% | −1,7% |
> | mai/2024 | +5,5% | +8,6% | +0,8% | −3,0% |
> | jun/2024 | +1,2% | +0,7% | +0,8% | +1,5% |
> | jul/2024 | −0,3% | +0,1% | +0,9% | +3,0% |
> | ago/2024 | +8,5% | +12,6% | +0,9% | +6,5% |
> | set/2024 | +1,9% | +2,2% | +0,8% | −3,1% |
> | out/2024 | +0,2% | −0,4% | +0,9% | −1,6% |
> | nov/2024 | −4,1% | −5,8% | +0,8% | −3,1% |
> | dez/2024 | +2,4% | +2,2% | +0,8% | −4,3% |
> | jan/2025 | −7,9% | −10,2% | +1,0% | +4,9% |
> | fev/2025 | +7,8% | +9,9% | +1,0% | −2,6% |
> | mar/2025 | +18,2% | +22,6% | +1,0% | +6,1% |
> | abr/2025 | −9,0% | −8,0% | +1,1% | +3,7% |
> | mai/2025 | +2,7% | +3,6% | +1,1% | +1,5% |
> | jun/2025 | +2,1% | +2,8% | +1,1% | +1,3% |
> | jul/2025 | −4,9% | −6,1% | +1,3% | −4,2% |
> | ago/2025 | +9,9% | +11,3% | +1,2% | +6,3% |
> | set/2025 | −5,1% | −6,8% | +1,2% | +3,4% |
> | out/2025 | +3,3% | +3,8% | +1,3% | +2,3% |
> | nov/2025 | +5,2% | +6,8% | +1,1% | +6,4% |
> | dez/2025 | +5,0% | +5,8% | +1,1% | +1,3% |
> | jan/2026 | +11,4% | +11,4% | +1,2% | +12,6% |
> | fev/2026 | +2,9% | +2,1% | +1,0% | +4,1% |
> | mar/2026 | +6,0% | +4,0% | +1,2% | −0,7% |
> | abr/2026 | +12,4% | +10,0% | +1,1% | −0,1% |
> | mai/2026 | +5,9% | +5,1% | +1,1% | −7,2% |
> | jun/2026 | +7,6% | +6,7% | +1,1% | −1,0% |
> | jul/2026 | +1,7% | +1,4% | +1,2% | +3,5% |
> | ago/2026 | +4,9% | +4,3% | +1,1% | −0,3% |
> | set/2026 | −10,8% | −7,2% | +1,1% | +5,0% |
> | out/2026 | −10,3% | −6,4% | +1,1% | −9,9% |
> | nov/2026 | −2,0% | −1,8% | +1,0% | +6,2% |
> | dez/2026 | −0,6% | −0,0% | +0,7% | −7,5% |
> | **Acumulado** | **+206,2%** | **+276,6%** | **+84,6%** | **+56,4%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,21 / 1,54** | +33% ao ano · queda −50% | +25% ao ano · queda −27% | +19% ao ano · queda −13% | +16% ao ano · queda −5% |
| **como no vídeo (alvo 2.000, stop 400)** | +16% ao ano · queda −44% | +16% ao ano · queda −24% | +15% ao ano · queda −11% | +14% ao ano · queda −4% |
| **alvo 1.000** | +4% ao ano · queda −48% | +9% ao ano · queda −23% | +11% ao ano · queda −9% | +12% ao ano · queda −3% |
| **alvo 3.000** | +20% ao ano · queda −47% | +18% ao ano · queda −25% | +16% ao ano · queda −12% | +14% ao ano · queda −4% |
| **alvo 4.000, stop 600** | +30% ao ano · queda −45% | +23% ao ano · queda −24% | +18% ao ano · queda −11% | +16% ao ano · queda −5% |
| **sem virada de mão (só o rompimento)** | +19% ao ano · queda −31% | +17% ao ano · queda −15% | +15% ao ano · queda −6% | +14% ao ano · queda −1% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 18/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 615 operações, 32% de acerto e fator de lucro 1,11. O vídeo mostra: 896 operações · 33% de acerto · payoff 2,67 (desde 2015, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,09R por operação no treino (p 0,181) e +0,18R no teste (p 0,009). |
| **É sorte de parâmetro?** | 12 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (+0,00 a +0,18R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,09 → +0,18R · sem virada de mão: +0,11 → +0,25R · sem exigir abertura dentro da faixa: +0,03 → +0,11R · ordens válidas até 12h: +0,14 → +0,18R · ordens válidas o dia todo: +0,10 → +0,19R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,09 → +0,18R · 25 pts: +0,06 → +0,16R · 30 pts: +0,05 → +0,15R (treino → teste). |

### O que falta para virar ✅ aprovado

*Conta da bateria de 18/12/2026, refeita toda sexta à noite com os dados novos. Para subir de nível a regra exige passar com folga, para o veredito não mudar toda semana por oscilação.*

| Exigência | Hoje | Precisa | Situação |
|---|---|---|---|
| Resultado no treino (2021–2023) | +0,09R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no treino | p 0,181 | p abaixo de 0,08 | ❌ não cumpre |
| Resultado no teste (2024 em diante) | +0,18R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no teste | p 0,009 | p abaixo de 0,04 | ✅ cumpre |
| Parâmetros vizinhos que ganham | 12 de 12 | pelo menos 8 de 12 | ✅ cumpre |

*p = chance de entradas ao acaso, nos mesmos horários, renderem igual ou mais que o setup.*

**Pela porta original, este setup não vira aprovado.** O que o barra é o treino (2021–2023), que não recebe dado novo: nenhum pregão futuro muda o resultado dele. Já o p do treino é medido por sorteio, mas desde 03/12/2026 cada bloco tem semente própria e 180 mil entradas sorteadas: com o treino igual, o p sai igual de uma bateria para outra, e o veredito pelo treino não muda sozinho. A promoção continua exigindo folga. O caminho que não depende do treino é a segunda porta, logo abaixo. O teste, que é a parte que cresce a cada pregão, ele já cumpre.

Leitura: fraco no treino e forte no teste é o contrário do setup ajustado demais ao passado, mas a regra existe para não promover ninguém por um período só. Quem opera um promissor assim aposta que o teste continua valendo — o risco é de quem opera.

**A segunda porta: o resultado ao vivo.** Desde 03/12/2026 cada operação nova deste setup conta para uma aprovação que não depende do treino. A regra foi fixada antes de existir o dado: resultado positivo depois do custo, pelo menos 50 operações, p abaixo de 0,04 contra o acaso, e a mesma vizinhança da tabela acima. Quem passa recebe o selo **aprovado, confirmado ao vivo**.

| Exigência ao vivo | Hoje | Precisa | Situação |
|---|---|---|---|
| Operações desde 03/12/2026 | 3 | pelo menos 50 | ❌ ainda não |
| Resultado ao vivo | −0,22R por operação | acima de zero | ❌ ainda não |
| Ganha do acaso ao vivo | p 0,547 | p abaixo de 0,04 | ❌ ainda não |

*Operações e resultado são contados todo dia, até a última operação registrada (14/12/2026 09:03); o p é medido na bateria semanal, de sexta à noite (a última foi em 18/12/2026). Se a versão principal do setup mudar, a contagem recomeça. Poucas operações não provam nada: por isso o mínimo é alto e o prazo é de meses. O risco é de quem opera.*

**O que o tiraria do site:** chance de sorte no teste acima de 0,12 (hoje 0,009), resultado do teste negativo, ou menos da metade dos vizinhos ganhando (hoje 12 de 12).

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,21 / 1,54 foi de −R\$ 3.436 por contrato (começou em ago/2026, ainda não recuperada); 16 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,21 / 1,54 + CDI ficou abaixo do CDI em 39% dos meses. O resultado aparece no ano.
- **Anos negativos:** 2023.
- **Acerto de ~36%:** a maioria das operações dá stop; sequências de stops são normais.
- ('A virada de mão SUBTRAI valor nos nossos dados', 'O vídeo apresenta a virada de mão como o ajuste que fez a estratégia funcionar. Nos nossos dados ela faz o contrário: a peça **sem virada de mão** rende **+0,109R no treino e +0,261R no teste** contra **+0,085R e +0,199R** da versão completa, com 364 operações em vez de 585 — as ~221 entradas de virada são negativas no agregado. A vantagem do setup está no **rompimento** dos extremos da semana, não na reversão.')
- ('Por que então o setup continua com a virada', 'Porque tirá-la agora seria escolher pelo resultado do teste, que é exatamente o que este site não faz. A versão publicada é a do vídeo, e a peça acima fica registrada como indício. Se os dados AO VIVO confirmarem, a troca se faz com dados que ninguém viu — aí ela vale. (Detalhe técnico: a versão principal é escolhida pelo treino com os valores em PONTOS do vídeo e só depois o stop e o alvo viram ATR; sob a saída em ATR que acabou sendo usada, o treino também prefere a versão sem virada. A comparação estrutural e a saída usada não coincidem — é limitação da bateria, não do setup.)')
- ('É rompimento, não reversão', 'Foi testado procurando um setup de REVERSÃO para descorrelacionar a carteira, e acabou sendo rompimento. Ele serve de aposta nova porque ficou em família própria (os extremos da SEMANA, decididos na abertura, são mecanismo diferente dos rompimentos intradiários), mas não é o diversificador contra-tendência que faltava.')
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
<summary><b>Ficha completa de Extremos da Semana (virada de mão)</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 597 | 597 | 597 |
| Operações por ano | 116 | 116 | 116 |
| Taxa de acerto | 35,5% | 35,5% | 35,5% |
| Payoff (ganho médio ÷ perda média) | 2,21 | 2,21 | 2,21 |
| Expectativa por operação (em R) | 0,136 | 0,136 | 0,136 |
| Fator de lucro | 1,22 | 1,22 | 1,22 |
| Pontos no período | 29.347 | 29.347 | 29.347 |
| Lucro com 1 contrato fixo | R\$ 5.869 | R\$ 5.869 | R\$ 5.869 |
| Capital final | R\$ 201.415 | R\$ 201.415 | R\$ 335.832 |
| Múltiplo do capital | 2,01× | 2,01× | 3,36× |
| Rentabilidade ao ano | +14,6% | +14,6% | +26,6% |
| Pior queda do período | -23,1% | -23,1% | -43,7% |
| Pior queda dentro de um ano | -20,8% | -20,8% | -38,2% |
| Cauda — pior em 1 de 20 anos | -25,4% | -25,4% | -44,7% |
| Maior tempo sem novo topo (dias) | 711 | 711 | 721 |
| Meses positivos | 62% | 62% | 62% |
| Sharpe | 0,81 | 0,81 | 0,80 |
| Sortino | 1,41 | 1,41 | 1,40 |
| Pregões para dobrar o capital | 1.109 | 1.109 | 204 |
| Contratos na 1ª operação | 9 | 9 | 18 |
| Maior lote | 26 | 26 | 95 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
