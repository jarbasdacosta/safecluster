---
title: Reversão com as Duas Médias
date: 2026-12-09
tags: [setup, win]
---

**Quando as médias de 50 e 200 dizem que a tendência de fundo é de queda, vende a vela negativa que fechou ACIMA da máxima de ontem — entra contra o movimento do momento, apostando que ele volta para a direção do fundo.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · sinais das 9h às 12h

🎬 **Vídeo de origem:** [Arthur 777 – "duas médias móveis bizarras no day trade"](https://youtu.be/yRx4xexriLY) · testado de forma independente nos nossos dados em 05/12/2026 · página gerada em 09/12/2026 18:44 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 521.347** arriscando **1% do capital** por operação (+38% ao ano · pior queda −15% · cauda −17%)
> - **R\$ 2.022.779** arriscando **2% do capital** por operação (+80% ao ano · pior queda −28% · cauda −30%)
>
> - **R\$ 183.614** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **7 operações** · acerto 29% · **+3,00R por operação** (no teste 2024 →: +1,24R) · líquido +3.145 pts (R\$ 629 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/reversao-duas-medias_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **0. Qual lado** | **não se opera a compra**: medida sem vantagem (-0,03 R/op no treino, 20% de acerto) | **só venda** |
| **1. Regime das médias** | — | a média exponencial de **50** fechamentos está **abaixo** da de **200** |
| **2. Gatilho** | — | vela **negativa** cujo **fechamento** fica **acima da máxima do dia anterior** (a vela fica fora da linha de ontem, não volta para dentro dela) |
| **3. Horário** | — | o sinal vale só das **9h às 12h** |
| **Entrada** | — | ordem de **venda stop na mínima** da vela do gatilho, executada se a vela seguinte romper esse preço |
| **Stop · alvo** | — | **200** e **1.500** pontos |
| **Quantas por dia** | — | **sem limite** (uma posição por vez) |
| **Fim do dia** | — | se não bateu stop nem alvo, zera às 18h20 |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**só vendas · stop 150 · alvo 2.000**), a mesma que a bateria testou em 05/12/2026. Os valores em pontos usam o ATR de 4.165 pts e o preço de 168.570 do último dado (09/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | **só venda** |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 9h00 às 12h00 (horário de abertura da vela) |
| **Stop** | 150 pts (fixo) |
| **Alvo** | 2.000 pts (fixo) (13,3× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): só vendas · stop 150 · alvo 2.000** — stop 150 · alvo 2.000 pts; hoje ≈ 150 pts de stop e 2.000 pts de alvo.
- **Onde está a vantagem:** em vender a reversão dentro de um regime de queda. Em 155 operações desde 2021 o setup entregou +185,6 pontos líquidos por operação, com todos os anos positivos, e ganhou do acaso com folga nos dois períodos (p 0,001 no treino e p 0,000 no teste).
- **O que NÃO fazer:** operar a perna de compra deste mesmo padrão. Comprar a vela positiva que fecha abaixo da mínima de ontem, com a média de 50 acima da de 200, deu -0,031 R/op no treino e 20% de acerto — é ruído, não é vantagem. A assimetria é grande demais para ser acaso de amostra: a venda rende trinta vezes mais que a compra na mesma janela, com as mesmas regras espelhadas.
- **Acerta pouco de propósito:** 29% das operações dão certo. O que paga a conta é o tamanho do acerto, alvo de 1.500 contra stop de 200 pontos — payoff de 5,9. Quem não suportar sete erros seguidos não consegue operar este setup, mesmo ele sendo lucrativo na medição.
- **Duas regras do vídeo foram medidas e descartadas:** o limite de 3 operações por dia custou resultado nos dois períodos, e o stop literalmente na estrutura da vela (que é o que o autor descreve em palavras) ficou pior que o stop fixo, porque sobe para 492 pontos em média.
- **Por que 200 e não 150:** na vizinhança, stop 150 mede ainda melhor (+1,219 no treino). Foi publicado 200 porque stop curto depende mais da suposição de execução no preço exato — preferimos errar para o lado conservador.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **só vendas · stop 150 · alvo 2.000** (principal) | stop 150 · alvo 2.000 pts | 22% · 8,33 | +179,2 → +186,0 | +26,7% | −2,6% |
| **só vendas · stop 200 · alvo 1.500 · sem limite** | stop 200 · alvo 1.500 pts | 29% · 5,41 | +190,1 → +175,5 | +26,0% | −2,4% |
| **os dois lados, como no vídeo (400/1.000, 3 por dia)** | stop 400 · alvo 1.000 pts | 39% · 2,06 | +82,2 → +71,1 | +21,5% | −5,9% |
| **os dois lados · stop 200 · alvo 1.500** | stop 200 · alvo 1.500 pts | 24% · 4,82 | +100,2 → +74,9 | +23,9% | −4,5% |
| **só vendas · com o limite de 3 por dia** | stop 200 · alvo 1.500 pts | 28% · 5,18 | +169,9 → +146,0 | +22,8% | −2,3% |
| **só vendas · entrada a mercado** | stop 200 · alvo 1.500 pts | 26% · 5,16 | +174,5 → +80,9 | +25,0% | −3,4% |
| **ATR 0,08 / 1,03** | stop 0,077 ATR · alvo 1,029 ATR (13,3× o stop) | 22% · 7,21 | +137,8 → +160,8 | +23,7% | −2,7% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão só vendas · stop 150 · alvo 2.000

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 87 | 78 | 165 |
| Operações por mês | 3,2 | 2,2 | 2,6 |
| Taxa de acerto | 19,5% | 25,6% | 22,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 10% / 80% / 9% | 9% / 74% / 17% | 10% / 78% / 13% |
| Stop típico | 150 pts | 150 pts | 150 pts |
| Ganho médio · perda média | +1.609 · −168 pts | +1.206 · −166 pts | +1.391 · −167 pts |
| Payoff (ganho médio ÷ perda média) | 9,58 | 7,28 | 8,33 |
| Fator de lucro (total ganho ÷ total perdido) | 2,33 | 2,51 | 2,41 |
| Resultado médio por operação | +179,2 pts (+194,2 sem custo) | +186,0 pts (+201,0 sem custo) | +182,4 pts (+197,4 sem custo) |
| **Lucro líquido** | **+15.590 pts · R\$ 3.118** | **+14.505 pts · R\$ 2.901** | **+30.095 pts · R\$ 6.019** |
| Pior queda (drawdown) | −2.510 pts · −R\$ 502 | −1.520 pts · −R\$ 304 | −2.970 pts · −R\$ 594 |
| Maior sequência de perdas | 15 seguidas | 9 seguidas | 18 seguidas |
| Compras: acerto · lucro | nan% · +0 pts | nan% · +0 pts | nan% · +0 pts |
| Vendas: acerto · lucro | 20% · +15.590 pts | 26% · +14.505 pts | 22% · +30.095 pts |

### Versão só vendas · stop 200 · alvo 1.500 · sem limite

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 81 | 75 | 156 |
| Operações por mês | 3,0 | 2,1 | 2,5 |
| Taxa de acerto | 27,2% | 30,7% | 28,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 21% / 73% / 6% | 17% / 69% / 13% | 19% / 71% / 10% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +1.279 · −216 pts | +1.058 · −215 pts | +1.166 · −216 pts |
| Payoff (ganho médio ÷ perda média) | 5,92 | 4,92 | 5,41 |
| Fator de lucro (total ganho ÷ total perdido) | 2,21 | 2,18 | 2,19 |
| Resultado médio por operação | +190,1 pts (+205,1 sem custo) | +175,5 pts (+190,5 sem custo) | +183,1 pts (+198,1 sem custo) |
| **Lucro líquido** | **+15.400 pts · R\$ 3.080** | **+13.160 pts · R\$ 2.632** | **+28.560 pts · R\$ 5.712** |
| Pior queda (drawdown) | −2.580 pts · −R\$ 516 | −1.935 pts · −R\$ 387 | −2.580 pts · −R\$ 516 |
| Maior sequência de perdas | 12 seguidas | 9 seguidas | 12 seguidas |
| Compras: acerto · lucro | nan% · +0 pts | nan% · +0 pts | nan% · +0 pts |
| Vendas: acerto · lucro | 27% · +15.400 pts | 31% · +13.160 pts | 29% · +28.560 pts |

### Versão os dois lados, como no vídeo (400/1.000, 3 por dia)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 110 | 151 | 261 |
| Operações por mês | 4,1 | 4,2 | 4,1 |
| Taxa de acerto | 38,2% | 39,1% | 38,7% |
| Bateram o alvo / o stop / zeraram no fim do dia | 31% / 60% / 9% | 29% / 60% / 11% | 30% / 60% / 10% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +874 · −407 pts | +819 · −409 pts | +842 · −408 pts |
| Payoff (ganho médio ÷ perda média) | 2,15 | 2,00 | 2,06 |
| Fator de lucro (total ganho ÷ total perdido) | 1,33 | 1,29 | 1,30 |
| Resultado médio por operação | +82,2 pts (+97,2 sem custo) | +71,1 pts (+86,1 sem custo) | +75,8 pts (+90,8 sem custo) |
| **Lucro líquido** | **+9.045 pts · R\$ 1.809** | **+10.740 pts · R\$ 2.148** | **+19.785 pts · R\$ 3.957** |
| Pior queda (drawdown) | −4.255 pts · −R\$ 851 | −3.785 pts · −R\$ 757 | −5.810 pts · −R\$ 1.162 |
| Maior sequência de perdas | 10 seguidas | 6 seguidas | 10 seguidas |
| Compras: acerto · lucro | 32% · −855 pts | 37% · +4.555 pts | 35% · +3.700 pts |
| Vendas: acerto · lucro | 43% · +9.900 pts | 42% · +6.185 pts | 42% · +16.085 pts |

### Versão os dois lados · stop 200 · alvo 1.500

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 125 | 162 | 287 |
| Operações por mês | 4,6 | 4,5 | 4,6 |
| Taxa de acerto | 22,4% | 25,3% | 24,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 15% / 77% / 8% | 9% / 75% / 16% | 12% / 76% / 13% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +1.192 · −215 pts | +933 · −216 pts | +1.038 · −215 pts |
| Payoff (ganho médio ÷ perda média) | 5,55 | 4,32 | 4,82 |
| Fator de lucro (total ganho ÷ total perdido) | 1,60 | 1,47 | 1,53 |
| Resultado médio por operação | +100,2 pts (+115,2 sem custo) | +74,9 pts (+89,9 sem custo) | +86,0 pts (+101,0 sem custo) |
| **Lucro líquido** | **+12.530 pts · R\$ 2.506** | **+12.140 pts · R\$ 2.428** | **+24.670 pts · R\$ 4.934** |
| Pior queda (drawdown) | −4.770 pts · −R\$ 954 | −3.620 pts · −R\$ 724 | −5.480 pts · −R\$ 1.096 |
| Maior sequência de perdas | 22 seguidas | 10 seguidas | 22 seguidas |
| Compras: acerto · lucro | 17% · +295 pts | 22% · +2.360 pts | 20% · +2.655 pts |
| Vendas: acerto · lucro | 26% · +12.235 pts | 30% · +9.780 pts | 28% · +22.015 pts |

### Versão só vendas · com o limite de 3 por dia

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 72 | 67 | 139 |
| Operações por mês | 2,7 | 1,9 | 2,2 |
| Taxa de acerto | 26,4% | 29,9% | 28,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 19% / 74% / 7% | 15% / 70% / 15% | 17% / 72% / 11% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +1.247 · −216 pts | +994 · −215 pts | +1.117 · −216 pts |
| Payoff (ganho médio ÷ perda média) | 5,77 | 4,62 | 5,18 |
| Fator de lucro (total ganho ÷ total perdido) | 2,07 | 1,97 | 2,02 |
| Resultado médio por operação | +169,9 pts (+184,9 sem custo) | +146,0 pts (+161,0 sem custo) | +158,4 pts (+173,4 sem custo) |
| **Lucro líquido** | **+12.235 pts · R\$ 2.447** | **+9.780 pts · R\$ 1.956** | **+22.015 pts · R\$ 4.403** |
| Pior queda (drawdown) | −3.050 pts · −R\$ 610 | −1.720 pts · −R\$ 344 | −3.050 pts · −R\$ 610 |
| Maior sequência de perdas | 14 seguidas | 8 seguidas | 14 seguidas |
| Compras: acerto · lucro | nan% · +0 pts | nan% · +0 pts | nan% · +0 pts |
| Vendas: acerto · lucro | 26% · +12.235 pts | 30% · +9.780 pts | 28% · +22.015 pts |

### Versão só vendas · entrada a mercado

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 106 | 102 | 208 |
| Operações por mês | 3,9 | 2,8 | 3,3 |
| Taxa de acerto | 26,4% | 25,5% | 26,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 19% / 74% / 8% | 12% / 75% / 14% | 15% / 74% / 11% |
| Stop típico | 200 pts | 200 pts | 200 pts |
| Ganho médio · perda média | +1.260 · −215 pts | +946 · −215 pts | +1.109 · −215 pts |
| Payoff (ganho médio ÷ perda média) | 5,86 | 4,40 | 5,16 |
| Fator de lucro (total ganho ÷ total perdido) | 2,10 | 1,50 | 1,81 |
| Resultado médio por operação | +174,5 pts (+189,5 sem custo) | +80,9 pts (+95,9 sem custo) | +128,6 pts (+143,6 sem custo) |
| **Lucro líquido** | **+18.500 pts · R\$ 3.700** | **+8.250 pts · R\$ 1.650** | **+26.750 pts · R\$ 5.350** |
| Pior queda (drawdown) | −2.650 pts · −R\$ 530 | −2.795 pts · −R\$ 559 | −2.965 pts · −R\$ 593 |
| Maior sequência de perdas | 11 seguidas | 13 seguidas | 13 seguidas |
| Compras: acerto · lucro | nan% · +0 pts | nan% · +0 pts | nan% · +0 pts |
| Vendas: acerto · lucro | 26% · +18.500 pts | 25% · +8.250 pts | 26% · +26.750 pts |

### Versão ATR 0,08 / 1,03

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 85 | 77 | 162 |
| Operações por mês | 3,1 | 2,1 | 2,6 |
| Taxa de acerto | 18,8% | 26,0% | 22,2% |
| Bateram o alvo / o stop / zeraram no fim do dia | 11% / 81% / 8% | 3% / 74% / 23% | 7% / 78% / 15% |
| Stop típico | 152 pts | 142 pts | 148 pts |
| Ganho médio · perda média | +1.512 · −181 pts | +1.132 · −180 pts | +1.301 · −180 pts |
| Payoff (ganho médio ÷ perda média) | 8,36 | 6,29 | 7,21 |
| Fator de lucro (total ganho ÷ total perdido) | 1,94 | 2,21 | 2,06 |
| Resultado médio por operação | +137,8 pts (+152,8 sem custo) | +160,8 pts (+175,8 sem custo) | +148,7 pts (+163,7 sem custo) |
| **Lucro líquido** | **+11.715 pts · R\$ 2.343** | **+12.379 pts · R\$ 2.476** | **+24.095 pts · R\$ 4.819** |
| Pior queda (drawdown) | −3.182 pts · −R\$ 636 | −1.381 pts · −R\$ 276 | −3.182 pts · −R\$ 636 |
| Maior sequência de perdas | 15 seguidas | 9 seguidas | 18 seguidas |
| Compras: acerto · lucro | nan% · +0 pts | nan% · +0 pts | nan% · +0 pts |
| Vendas: acerto · lucro | 19% · +11.715 pts | 26% · +12.379 pts | 22% · +24.095 pts |

![Pontos acumulados com 1 contrato](setups/img/reversao-duas-medias_pontos.png)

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
| **só vendas · stop 150 · alvo 2.000** | **R\$ 33.028** · +26,7% | −2,6% | 8,1% · 1,46 | 44% · 53% | −1,4% · +11,3% |
| **só vendas · stop 200 · alvo 1.500 · sem limite** | **R\$ 32.132** · +26,0% | −2,4% | 7,3% · 1,55 | 48% · 50% | −1,1% · +9,2% |
| **os dois lados, como no vídeo (400/1.000, 3 por dia)** | **R\$ 26.782** · +21,5% | −5,9% | 8,9% · 0,88 | 58% · 47% | −3,1% · +9,3% |
| **os dois lados · stop 200 · alvo 1.500** | **R\$ 29.525** · +23,9% | −4,5% | 9,0% · 1,09 | 48% · 48% | −2,8% · +10,5% |
| **só vendas · com o limite de 3 por dia** | **R\$ 28.236** · +22,8% | −2,3% | 6,8% · 1,27 | 39% · 47% | −1,1% · +9,2% |
| **só vendas · entrada a mercado** | **R\$ 30.921** · +25,0% | −3,4% | 7,9% · 1,35 | 50% · 55% | −1,2% · +8,8% |
| **ATR 0,08 / 1,03** | **R\$ 29.324** · +23,7% | −2,7% | 7,9% · 1,21 | 42% · 53% | −1,4% · +11,7% |
| **risco 1%** | **R\$ 98.516** · +57,2% | −10,7% | 24,6% · 1,46 | 44% · 58% | −6,1% · +34,4% |
| **pura** | **R\$ 17.957** · +12,3% | −5,2% | 8,1% · −0,02 | 35% · 48% | −2,4% · +10,3% |
| **CDI** | **R\$ 18.397** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,3% · +1,3% |
| **Ibovespa** | **R\$ 15.927** · +9,6% | −21,5% | 18,8% · −0,06 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/reversao-duas-medias_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **só vendas · stop 150 · alvo 2.000** | +0,5% | +33,7% | +29,4% | +23,3% | +19,8% | +28,6% | **+230,3%** (+26,7% · R\$ 33.028) |
| **só vendas · stop 200 · alvo 1.500 · sem limite** | +2,1% | +36,8% | +24,4% | +21,2% | +17,8% | +29,6% | **+221,3%** (+26,0% · R\$ 32.132) |
| **os dois lados, como no vídeo (400/1.000, 3 por dia)** | +0,5% | +25,6% | +20,9% | +27,0% | +20,1% | +15,0% | **+167,8%** (+21,5% · R\$ 26.782) |
| **os dois lados · stop 200 · alvo 1.500** | −0,1% | +31,3% | +24,7% | +29,3% | +18,6% | +17,7% | **+195,2%** (+23,9% · R\$ 29.525) |
| **só vendas · com o limite de 3 por dia** | +2,1% | +30,6% | +22,4% | +18,2% | +15,4% | +26,9% | **+182,4%** (+22,8% · R\$ 28.236) |
| **só vendas · entrada a mercado** | +2,0% | +43,1% | +26,4% | +21,4% | +15,0% | +20,0% | **+209,2%** (+25,0% · R\$ 30.921) |
| **ATR 0,08 / 1,03** | +0,5% | +23,9% | +29,4% | +16,8% | +19,6% | +30,2% | **+193,2%** (+23,7% · R\$ 29.324) |
| **risco 1%** | −1,1% | +84,7% | +66,7% | +51,4% | +30,9% | +63,4% | **+885,2%** (+57,2% · R\$ 98.516) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,1% | **+84,0%** (+12,8% · R\$ 18.397) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +4,3% | **+59,3%** (+9,6% · R\$ 15.927) |
| *Quem ganhou* | *só vendas · stop 200 · alvo 1.500 · sem limite* | *risco 1%* | *risco 1%* | *risco 1%* | *Ibovespa* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 09/12/2026.

![Retorno por ano](setups/img/reversao-duas-medias_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | só vendas · stop 150 · alvo 2.000 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | +0,8% | +1,2% | +0,6% | −3,4% |
> | dez/2021 | −0,3% | −2,3% | +0,7% | +2,9% |
> | jan/2022 | +4,7% | +12,8% | +0,7% | +7,0% |
> | fev/2022 | +4,0% | +10,5% | +0,8% | +0,9% |
> | mar/2022 | −0,4% | −3,1% | +0,9% | +6,1% |
> | abr/2022 | +7,9% | +22,9% | +0,8% | −10,1% |
> | mai/2022 | +1,0% | +1,0% | +1,0% | +3,2% |
> | jun/2022 | +3,6% | +8,7% | +1,0% | −11,5% |
> | jul/2022 | −1,4% | −6,1% | +1,0% | +4,7% |
> | ago/2022 | +0,5% | −0,9% | +1,2% | +6,2% |
> | set/2022 | +2,2% | +4,3% | +1,1% | +0,5% |
> | out/2022 | +3,8% | +9,4% | +1,0% | +5,5% |
> | nov/2022 | +2,9% | +6,5% | +1,0% | −3,1% |
> | dez/2022 | +0,7% | +0,1% | +1,1% | −2,4% |
> | jan/2023 | +0,5% | −0,9% | +1,1% | +3,4% |
> | fev/2023 | +11,3% | +34,4% | +0,9% | −7,5% |
> | mar/2023 | +0,2% | −1,8% | +1,2% | −2,9% |
> | abr/2023 | +1,1% | +1,4% | +0,9% | +2,5% |
> | mai/2023 | +1,5% | +2,2% | +1,1% | +3,7% |
> | jun/2023 | +8,9% | +25,6% | +1,1% | +9,0% |
> | jul/2023 | +2,6% | +5,4% | +1,1% | +3,3% |
> | ago/2023 | +0,1% | −1,9% | +1,1% | −5,1% |
> | set/2023 | −0,7% | −4,0% | +1,0% | +0,7% |
> | out/2023 | +0,3% | −1,0% | +1,0% | −2,9% |
> | nov/2023 | +0,3% | −1,1% | +0,9% | +12,5% |
> | dez/2023 | +0,9% | +0,9% | +0,9% | +5,4% |
> | jan/2024 | +3,0% | +7,0% | +1,0% | −4,8% |
> | fev/2024 | +0,5% | −0,2% | +0,8% | +1,0% |
> | mar/2024 | +0,2% | −1,2% | +0,8% | −0,7% |
> | abr/2024 | +0,2% | −1,1% | +0,9% | −1,7% |
> | mai/2024 | +5,8% | +16,3% | +0,8% | −3,0% |
> | jun/2024 | +4,4% | +11,8% | +0,8% | +1,5% |
> | jul/2024 | +0,2% | −1,1% | +0,9% | +3,0% |
> | ago/2024 | −0,1% | −2,2% | +0,9% | +6,5% |
> | set/2024 | +3,0% | +7,3% | +0,8% | −3,1% |
> | out/2024 | +3,2% | +7,9% | +0,9% | −1,6% |
> | nov/2024 | +0,8% | +0,8% | +0,8% | −3,1% |
> | dez/2024 | +0,2% | −1,2% | +0,8% | −4,3% |
> | jan/2025 | 0,0% | −2,0% | +1,0% | +4,9% |
> | fev/2025 | +0,7% | −0,0% | +1,0% | −2,6% |
> | mar/2025 | −0,0% | −2,1% | +1,0% | +6,1% |
> | abr/2025 | +1,1% | +1,1% | +1,1% | +3,7% |
> | mai/2025 | +2,9% | +6,5% | +1,1% | +1,5% |
> | jun/2025 | +2,3% | +4,7% | +1,1% | +1,3% |
> | jul/2025 | +2,2% | +4,0% | +1,3% | −4,2% |
> | ago/2025 | +4,5% | +11,1% | +1,2% | +6,3% |
> | set/2025 | +0,9% | +0,2% | +1,2% | +3,4% |
> | out/2025 | +2,3% | +4,4% | +1,3% | +2,3% |
> | nov/2025 | +0,7% | 0,0% | +1,1% | +6,4% |
> | dez/2025 | +0,8% | +0,1% | +1,1% | +1,3% |
> | jan/2026 | +1,2% | +1,2% | +1,2% | +12,6% |
> | fev/2026 | +1,0% | +1,0% | +1,0% | +4,1% |
> | mar/2026 | −0,4% | −3,8% | +1,2% | −0,7% |
> | abr/2026 | +1,1% | +1,1% | +1,1% | −0,1% |
> | mai/2026 | +4,1% | +10,0% | +1,1% | −7,2% |
> | jun/2026 | +0,1% | −1,9% | +1,1% | −1,0% |
> | jul/2026 | +0,5% | −0,8% | +1,2% | +3,5% |
> | ago/2026 | +4,7% | +12,0% | +1,1% | −0,3% |
> | set/2026 | +4,8% | +12,2% | +1,1% | +5,0% |
> | out/2026 | +1,1% | +1,1% | +1,1% | −9,9% |
> | nov/2026 | +7,7% | +21,7% | +1,0% | +6,2% |
> | dez/2026 | −0,0% | −0,7% | +0,3% | −5,7% |
> | **Acumulado** | **+230,3%** | **+885,2%** | **+84,0%** | **+59,3%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **só vendas · stop 150 · alvo 2.000** | +41% ao ano · queda −6% | +27% ao ano · queda −3% | +20% ao ano · queda −1% | +16% ao ano · queda −0% |
| **só vendas · stop 200 · alvo 1.500 · sem limite** | +40% ao ano · queda −6% | +26% ao ano · queda −2% | +19% ao ano · queda −1% | +16% ao ano · queda −0% |
| **os dois lados, como no vídeo (400/1.000, 3 por dia)** | +30% ao ano · queda −14% | +22% ao ano · queda −6% | +17% ao ano · queda −2% | +15% ao ano · queda −1% |
| **os dois lados · stop 200 · alvo 1.500** | +35% ao ano · queda −13% | +24% ao ano · queda −4% | +18% ao ano · queda −1% | +16% ao ano · queda −1% |
| **só vendas · com o limite de 3 por dia** | +33% ao ano · queda −7% | +23% ao ano · queda −2% | +18% ao ano · queda −1% | +15% ao ano · queda −0% |
| **só vendas · entrada a mercado** | +38% ao ano · queda −9% | +25% ao ano · queda −3% | +19% ao ano · queda −1% | +16% ao ano · queda −0% |
| **ATR 0,08 / 1,03** | +35% ao ano · queda −6% | +24% ao ano · queda −3% | +18% ao ano · queda −1% | +16% ao ano · queda −0% |

*Referência: CDI +13% ao ano · Ibovespa +10% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 05/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 155 operações, 29% de acerto e fator de lucro 2,41. O vídeo mostra: 289 operações · payoff 2,31 · fator de lucro 1,69 · pior queda 7,83% (desde 10/12/2021, sem custo, operando os dois lados). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +1,19R por operação no treino (p 0,000) e +1,27R no teste (p 0,001). |
| **É sorte de parâmetro?** | 16 de 16 combinações de stop × alvo deram lucro no treino **e** no teste (+0,37 a +1,29R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +1,19 → +1,27R · sem o filtro das médias 50/200: +0,29 → +0,24R · sem exigir a cor da vela: +0,91 → +0,34R · entrada a mercado: +0,77 → +0,74R · com o limite de 3 por dia: +1,11 → +1,26R · os dois lados: +0,71 → +0,36R · só compras (a perna descartada): −0,02 → −0,20R · o dia todo, até 17h: +0,50 → +0,49R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu manter como no vídeo. |
| **E se o custo for maior?** | 15 pts: +1,19 → +1,27R · 25 pts: +1,13 → +1,20R · 30 pts: +1,09 → +1,17R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão só vendas · stop 150 · alvo 2.000 foi de −R\$ 594 por contrato (começou em jul/2023, recuperada em mai/2024); 18 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão só vendas · stop 150 · alvo 2.000 + CDI ficou abaixo do CDI em 56% dos meses. O resultado aparece no ano.
- **Stop curto** (~150 pts): o custo e o escorregão pesam mais — veja "E se o custo for maior?".
- **Opera pouco** (~2,6 operações por mês): os números têm mais incerteza.
- **Anos negativos:** 2021.
- **Acerto de ~23%:** a maioria das operações dá stop; sequências de stops são normais.
- **Amostra pequena:** 155 operações em cinco anos, cerca de 2,5 por mês. Com 29% de acerto, o intervalo em torno do resultado é largo; o que dá confiança é o teste contra 6.000 sorteios de entradas ao acaso nos mesmos horários, não o tamanho da amostra.
- **A escolha da versão só de venda** foi tomada depois de um relatório que já mostrava o período de teste. A assimetria já aparecia no treino sozinho (vendas +0,850 contra compras +0,028), mas quem lê precisa saber que essa decisão não foi cega.
- **Stop curto é mais sensível à execução:** o motor supõe stop e alvo executados no preço exato, e conta como stop quando os dois acontecem no mesmo minuto. Com stop de 200 pontos, deslizamento de poucos pontos por operação já consome parte da vantagem — o teste G mostra o que sobra com 25 e 30 pontos de custo.
- **O vídeo não desconta custo** nos 289 trades dele, e opera os dois lados.
- **Poucos anos de dados** (desde out/2021) e **sem imposto** (day trade paga 20% sobre o lucro).

## Como o teste foi feito

- **Dados:** WIN\$N em velas de 1 minuto do MetaTrader 5, de 25/10/2021 a 09/12/2026, com os saltos das rolagens ajustados para os indicadores; resultados em **pontos reais** do contrato de cada época.
- **Execução realista:** cada operação acompanhada minuto a minuto; stop e alvo no mesmo minuto contam como **stop**; se o preço abriu além do stop, a saída foi no preço da abertura.
- **Custo:** 15 pontos por operação. **CDI:** série diária do Banco Central. **Ibovespa:** fechamento diário, comprado o período todo.
- **Os parâmetros vieram prontos do vídeo**; o período de 2024 em diante serviu como prova.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*

<!-- FICHA-COMPLETA-INICIO -->

## Todas as medidas

Os três modos de risco lado a lado. **dividido** é 1% repartido entre os setups da carteira; **1%** e **2%** são por operação, independentemente de quantos setups você opera.


<details>
<summary><b>Ficha completa de Reversão com as Duas Médias</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 165 | 165 | 165 |
| Operações por ano | 32 | 32 | 32 |
| Taxa de acerto | 22,4% | 22,4% | 22,4% |
| Payoff (ganho médio ÷ perda média) | 8,33 | 8,33 | 8,33 |
| Expectativa por operação (em R) | 1,105 | 1,105 | 1,105 |
| Fator de lucro | 2,41 | 2,41 | 2,41 |
| Pontos no período | 30.095 | 30.095 | 30.095 |
| Lucro com 1 contrato fixo | R\$ 6.019 | R\$ 6.019 | R\$ 6.019 |
| Capital final | R\$ 521.347 | R\$ 521.347 | R\$ 2.022.779 |
| Múltiplo do capital | 5,21× | 5,21× | 20,23× |
| Rentabilidade ao ano | +38,1% | +38,1% | +79,9% |
| Pior queda do período | -14,8% | -14,8% | -27,7% |
| Pior queda dentro de um ano | -12,3% | -12,3% | -23,3% |
| Cauda — pior em 1 de 20 anos | -16,6% | -16,6% | -30,5% |
| Maior tempo sem novo topo (dias) | 336 | 336 | 336 |
| Meses positivos | 43% | 43% | 43% |
| Sharpe | 1,46 | 1,46 | 1,44 |
| Sortino | 3,09 | 3,09 | 3,06 |
| Pregões para dobrar o capital | 331 | 331 | 149 |
| Contratos na 1ª operação | 30 | 30 | 60 |
| Maior lote | 159 | 159 | 1.253 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
