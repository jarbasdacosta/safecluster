---
title: Pullback no 50% do dia
date: 2026-12-10
tags: [setup, win]
---

**Na primeira hora e meia, se o dia já subiu bem e a vela corrige até a metade do range do dia e fecha positiva acima das médias, entra a favor da tendência com stop móvel.**

🟡 promissor · Mini índice (WIN) · gráfico de 15 minutos · das 10h às 11h30

🎬 **Vídeo de origem:** [usei a retração de fibo e achei um padrão bizarro](https://youtu.be/krHN5ziozlA) · testado de forma independente nos nossos dados em 05/12/2026 · página gerada em 10/12/2026 18:44 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 116.533** arriscando **1% do capital** por operação (+3% ao ano · pior queda −4% · cauda −7%)
> - **R\$ 135.150** arriscando **2% do capital** por operação (+6% ao ano · pior queda −9% · cauda −13%)
>
> - **R\$ 183.707** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **3 operações** · acerto 33% · **+0,01R por operação** (no teste 2024 →: +0,06R) · líquido +868 pts (R\$ 174 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/fibo-50-do-dia_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Médias** | fechamento **acima** das médias de **5** e de **200** | fechamento **abaixo** das duas |
| **2. Retração** | a vela **toca a linha de 50%** do range do dia e **fecha acima** dela | toca a linha e **fecha abaixo** dela |
| **3. Cor da vela** | vela **positiva** | vela **negativa** |
| **4. Força do dia** | fechamento pelo menos **700 pts acima** da abertura do dia (em ATR aqui) | pelo menos **700 pts abaixo** |
| **5. Horário** | só as velas das **10h às 11h30** | igual |
| **Entrada** | **a mercado** na abertura da vela seguinte | igual |
| **Alvo · stop** | 2.500 · 1.500 pts no vídeo → em ATR aqui | igual |
| **Break even · stop móvel** | **300 pts** de lucro trazem o stop para a entrada; de **1.000 pts** em diante o stop segue a mínima de cada vela | igual, pela máxima |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,57 / 1,29**), a mesma que a bateria testou em 05/12/2026. Os valores em pontos usam o ATR de 4.121 pts e o preço de 165.600 do último dado (10/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h00 às 11h30 (horário de abertura da vela) |
| **Stop** | 0,566 ATR · ≈ 2.332 pts hoje |
| **Alvo** | 1,286 ATR · ≈ 5.300 pts hoje (2,3× o stop) |
| **Break even** | vela fechando com lucro de 0,154 ATR · ≈ 636 pts hoje leva o stop para o preço de entrada |
| **Stop móvel** | a partir de 0,515 ATR · ≈ 2.120 pts hoje de lucro o stop passa a acompanhar as velas |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 17h14 |
| **Distância exigida pelo filtro** | 700 pts no vídeo = 0,360 ATR · ≈ 1.484 pts hoje |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,57 / 1,29** — stop 0,566 ATR · alvo 1,286 ATR (2,3× o stop); hoje ≈ 2.332 pts de stop e 5.300 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 4.121 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 17h14.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,57 / 1,29** (principal) | stop 0,566 ATR · alvo 1,286 ATR (2,3× o stop) | 42% · 1,82 | +154,0 → +38,8 | +20,7% | −12,6% |
| **como no vídeo: pontos fixos** | stop 1.500 · alvo 2.500 pts | 41% · 1,88 | +74,8 → +88,9 | +21,8% | −10,5% |
| **distância da abertura em ATR** | stop 1.500 · alvo 2.500 pts | 42% · 1,80 | +117,5 → +70,2 | +21,4% | −11,6% |
| **sem stop móvel (só break even)** | stop 1.500 · alvo 2.500 pts | 38% · 2,11 | +139,6 → +53,0 | +21,1% | −15,0% |
| **sem break even nem stop móvel** | stop 1.500 · alvo 2.500 pts | 53% · 1,00 | +107,0 → +20,9 | +17,4% | −18,3% |
| **stop 1.100 (variação do vídeo)** | stop 1.100 · alvo 2.500 pts | 42% · 1,87 | +115,2 → +80,0 | +22,1% | −12,9% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,57 / 1,29

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 88 | 140 | 228 |
| Operações por mês | 3,3 | 3,9 | 3,6 |
| Taxa de acerto | 47,7% | 37,9% | 41,7% |
| Bateram o alvo / o stop / zeraram no fim do dia | 0% / 16% / 33% | 0% / 17% / 28% | 0% / 17% / 30% |
| Stop típico | 1.075 pts | 1.084 pts | 1.077 pts |
| Ganho médio · perda média | +745 · −386 pts | +961 · −523 pts | +865 · −475 pts |
| Payoff (ganho médio ÷ perda média) | 1,93 | 1,84 | 1,82 |
| Fator de lucro (total ganho ÷ total perdido) | 1,76 | 1,12 | 1,30 |
| Resultado médio por operação | +154,0 pts (+169,0 sem custo) | +38,8 pts (+53,8 sem custo) | +83,3 pts (+98,3 sem custo) |
| **Lucro líquido** | **+13.554 pts · R\$ 2.711** | **+5.433 pts · R\$ 1.087** | **+18.988 pts · R\$ 3.798** |
| Pior queda (drawdown) | −4.567 pts · −R\$ 913 | −8.608 pts · −R\$ 1.722 | −8.608 pts · −R\$ 1.722 |
| Maior sequência de perdas | 6 seguidas | 6 seguidas | 6 seguidas |
| Compras: acerto · lucro | 53% · +6.997 pts | 45% · +7.474 pts | 48% · +14.471 pts |
| Vendas: acerto · lucro | 41% · +6.557 pts | 30% · −2.040 pts | 34% · +4.517 pts |

### Versão como no vídeo: pontos fixos

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 99 | 158 | 257 |
| Operações por mês | 3,7 | 4,4 | 4,1 |
| Taxa de acerto | 41,4% | 40,5% | 40,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 10% / 36% | 3% / 15% / 27% | 2% / 13% / 31% |
| Stop típico | 1.500 pts | 1.500 pts | 1.500 pts |
| Ganho médio · perda média | +768 · −415 pts | +972 · −513 pts | +893 · −475 pts |
| Payoff (ganho médio ÷ perda média) | 1,85 | 1,90 | 1,88 |
| Fator de lucro (total ganho ÷ total perdido) | 1,31 | 1,29 | 1,30 |
| Resultado médio por operação | +74,8 pts (+89,8 sem custo) | +88,9 pts (+103,9 sem custo) | +83,5 pts (+98,5 sem custo) |
| **Lucro líquido** | **+7.405 pts · R\$ 1.481** | **+14.050 pts · R\$ 2.810** | **+21.455 pts · R\$ 4.291** |
| Pior queda (drawdown) | −4.885 pts · −R\$ 977 | −7.730 pts · −R\$ 1.546 | −7.730 pts · −R\$ 1.546 |
| Maior sequência de perdas | 6 seguidas | 9 seguidas | 9 seguidas |
| Compras: acerto · lucro | 49% · +5.140 pts | 48% · +11.585 pts | 49% · +16.725 pts |
| Vendas: acerto · lucro | 32% · +2.265 pts | 33% · +2.465 pts | 33% · +4.730 pts |

### Versão distância da abertura em ATR

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 88 | 141 | 229 |
| Operações por mês | 3,3 | 3,9 | 3,6 |
| Taxa de acerto | 44,3% | 41,1% | 42,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 7% / 39% | 2% / 15% / 31% | 2% / 12% / 34% |
| Stop típico | 1.500 pts | 1.500 pts | 1.500 pts |
| Ganho médio · perda média | +736 · −375 pts | +932 · −532 pts | +853 · −473 pts |
| Payoff (ganho médio ÷ perda média) | 1,96 | 1,75 | 1,80 |
| Fator de lucro (total ganho ÷ total perdido) | 1,56 | 1,22 | 1,32 |
| Resultado médio por operação | +117,5 pts (+132,5 sem custo) | +70,2 pts (+85,2 sem custo) | +88,4 pts (+103,4 sem custo) |
| **Lucro líquido** | **+10.340 pts · R\$ 2.068** | **+9.895 pts · R\$ 1.979** | **+20.235 pts · R\$ 4.047** |
| Pior queda (drawdown) | −4.560 pts · −R\$ 912 | −7.960 pts · −R\$ 1.592 | −7.960 pts · −R\$ 1.592 |
| Maior sequência de perdas | 6 seguidas | 9 seguidas | 9 seguidas |
| Compras: acerto · lucro | 49% · +5.415 pts | 48% · +8.980 pts | 48% · +14.395 pts |
| Vendas: acerto · lucro | 38% · +4.925 pts | 34% · +915 pts | 36% · +5.840 pts |

### Versão sem stop móvel (só break even)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 88 | 141 | 229 |
| Operações por mês | 3,3 | 3,9 | 3,6 |
| Taxa de acerto | 39,8% | 37,6% | 38,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 3% / 7% / 52% | 4% / 15% / 49% | 3% / 12% / 50% |
| Stop típico | 1.500 pts | 1.500 pts | 1.500 pts |
| Ganho médio · perda média | +877 · −347 pts | +975 · −502 pts | +936 · −444 pts |
| Payoff (ganho médio ÷ perda média) | 2,52 | 1,94 | 2,11 |
| Fator de lucro (total ganho ÷ total perdido) | 1,67 | 1,17 | 1,32 |
| Resultado médio por operação | +139,6 pts (+154,6 sem custo) | +53,0 pts (+68,0 sem custo) | +86,3 pts (+101,3 sem custo) |
| **Lucro líquido** | **+12.285 pts · R\$ 2.457** | **+7.470 pts · R\$ 1.494** | **+19.755 pts · R\$ 3.951** |
| Pior queda (drawdown) | −4.560 pts · −R\$ 912 | −10.730 pts · −R\$ 2.146 | −10.730 pts · −R\$ 2.146 |
| Maior sequência de perdas | 7 seguidas | 9 seguidas | 9 seguidas |
| Compras: acerto · lucro | 45% · +6.255 pts | 41% · +4.525 pts | 43% · +10.780 pts |
| Vendas: acerto · lucro | 33% · +6.030 pts | 34% · +2.945 pts | 34% · +8.975 pts |

### Versão sem break even nem stop móvel

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 88 | 141 | 229 |
| Operações por mês | 3,3 | 3,9 | 3,6 |
| Taxa de acerto | 59,1% | 49,6% | 53,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 3% / 11% / 85% | 4% / 16% / 80% | 3% / 14% / 82% |
| Stop típico | 1.500 pts | 1.500 pts | 1.500 pts |
| Ganho médio · perda média | +759 · −834 pts | +863 · −809 pts | +819 · −818 pts |
| Payoff (ganho médio ÷ perda média) | 0,91 | 1,07 | 1,00 |
| Fator de lucro (total ganho ÷ total perdido) | 1,31 | 1,05 | 1,14 |
| Resultado médio por operação | +107,0 pts (+122,0 sem custo) | +20,9 pts (+35,9 sem custo) | +54,0 pts (+69,0 sem custo) |
| **Lucro líquido** | **+9.415 pts · R\$ 1.883** | **+2.950 pts · R\$ 590** | **+12.365 pts · R\$ 2.473** |
| Pior queda (drawdown) | −8.305 pts · −R\$ 1.661 | −12.130 pts · −R\$ 2.426 | −12.130 pts · −R\$ 2.426 |
| Maior sequência de perdas | 5 seguidas | 5 seguidas | 5 seguidas |
| Compras: acerto · lucro | 61% · +6.160 pts | 55% · +2.730 pts | 57% · +8.890 pts |
| Vendas: acerto · lucro | 56% · +3.255 pts | 44% · +220 pts | 49% · +3.475 pts |

### Versão stop 1.100 (variação do vídeo)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 88 | 143 | 231 |
| Operações por mês | 3,3 | 4,0 | 3,7 |
| Taxa de acerto | 44,3% | 40,6% | 42,0% |
| Bateram o alvo / o stop / zeraram no fim do dia | 1% / 17% / 28% | 2% / 22% / 26% | 2% / 20% / 27% |
| Stop típico | 1.100 pts | 1.100 pts | 1.100 pts |
| Ganho médio · perda média | +736 · −379 pts | +932 · −501 pts | +853 · −456 pts |
| Payoff (ganho médio ÷ perda média) | 1,94 | 1,86 | 1,87 |
| Fator de lucro (total ganho ÷ total perdido) | 1,55 | 1,27 | 1,35 |
| Resultado médio por operação | +115,2 pts (+130,2 sem custo) | +80,0 pts (+95,0 sem custo) | +93,4 pts (+108,4 sem custo) |
| **Lucro líquido** | **+10.140 pts · R\$ 2.028** | **+11.435 pts · R\$ 2.287** | **+21.575 pts · R\$ 4.315** |
| Pior queda (drawdown) | −3.920 pts · −R\$ 784 | −8.560 pts · −R\$ 1.712 | −8.560 pts · −R\$ 1.712 |
| Maior sequência de perdas | 6 seguidas | 10 seguidas | 10 seguidas |
| Compras: acerto · lucro | 49% · +4.885 pts | 48% · +13.365 pts | 48% · +18.250 pts |
| Vendas: acerto · lucro | 38% · +5.255 pts | 33% · −1.930 pts | 35% · +3.325 pts |

![Pontos acumulados com 1 contrato](setups/img/fibo-50-do-dia_pontos.png)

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
| **ATR 0,57 / 1,29** | **R\$ 25.929** · +20,7% | −12,6% | 12,1% · 0,62 | 53% · 56% | −7,9% · +9,7% |
| **como no vídeo: pontos fixos** | **R\$ 27.136** · +21,8% | −10,5% | 12,7% · 0,67 | 55% · 52% | −7,9% · +7,5% |
| **distância da abertura em ATR** | **R\$ 26.659** · +21,4% | −11,6% | 11,6% · 0,69 | 56% · 52% | −7,9% · +10,3% |
| **sem stop móvel (só break even)** | **R\$ 26.309** · +21,1% | −15,0% | 12,2% · 0,64 | 48% · 48% | −7,9% · +11,4% |
| **sem break even nem stop móvel** | **R\$ 22.521** · +17,4% | −18,3% | 13,4% · 0,36 | 55% · 52% | −10,7% · +11,4% |
| **stop 1.100 (variação do vídeo)** | **R\$ 27.447** · +22,1% | −12,9% | 11,2% · 0,76 | 55% · 52% | −5,6% · +10,3% |
| **risco 1%** | **R\$ 21.630** · +16,5% | −3,3% | 4,5% · 0,73 | 53% · 47% | −2,9% · +4,8% |
| **pura** | **R\$ 14.089** · +7,0% | −16,6% | 12,1% · −0,38 | 48% · 45% | −8,8% · +8,6% |
| **CDI** | **R\$ 18.406** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,4% · +1,3% |
| **Ibovespa** | **R\$ 15.686** · +9,3% | −21,5% | 18,8% · −0,07 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/fibo-50-do-dia_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,57 / 1,29** | +3,5% | +46,3% | +10,2% | +14,2% | +28,7% | +5,7% | **+159,3%** (+20,7% · R\$ 25.929) |
| **como no vídeo: pontos fixos** | +5,0% | +26,5% | +10,7% | +22,0% | +26,7% | +19,3% | **+171,4%** (+21,8% · R\$ 27.136) |
| **distância da abertura em ATR** | +3,5% | +39,3% | +8,5% | +27,4% | +24,8% | +7,2% | **+166,6%** (+21,4% · R\$ 26.659) |
| **sem stop móvel (só break even)** | +1,3% | +49,4% | +7,3% | +25,2% | +30,8% | −1,0% | **+163,1%** (+21,1% · R\$ 26.309) |
| **sem break even nem stop móvel** | 0,0% | +52,0% | +0,4% | +17,7% | +29,7% | −3,3% | **+125,2%** (+17,4% · R\$ 22.521) |
| **stop 1.100 (variação do vídeo)** | +3,5% | +40,8% | +6,9% | +24,1% | +29,2% | +9,8% | **+174,5%** (+22,1% · R\$ 27.447) |
| **risco 1%** | +2,0% | +23,6% | +11,4% | +13,0% | +21,9% | +11,7% | **+116,3%** (+16,5% · R\$ 21.630) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,2% | **+84,1%** (+12,8% · R\$ 18.406) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,8% | **+56,9%** (+9,3% · R\$ 15.686) |
| *Quem ganhou* | *como no vídeo: pontos fixos* | *sem break even nem stop móvel* | *Ibovespa* | *distância da abertura em ATR* | *Ibovespa* | *como no vídeo: pontos fixos* | *stop 1.100 (variação do vídeo)* |

\* ano parcial: os dados vão de 01/11/2021 a 10/12/2026.

![Retorno por ano](setups/img/fibo-50-do-dia_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,57 / 1,29 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | +0,6% | +0,6% | +0,6% | −3,4% |
> | dez/2021 | +2,9% | +1,5% | +0,7% | +2,9% |
> | jan/2022 | +0,6% | +0,7% | +0,7% | +7,0% |
> | fev/2022 | −0,7% | 0,0% | +0,8% | +0,9% |
> | mar/2022 | +4,1% | +2,1% | +0,9% | +6,1% |
> | abr/2022 | +4,7% | +2,8% | +0,8% | −10,1% |
> | mai/2022 | +3,4% | +1,9% | +1,0% | +3,2% |
> | jun/2022 | +5,4% | +3,0% | +1,0% | −11,5% |
> | jul/2022 | −7,9% | −2,9% | +1,0% | +4,7% |
> | ago/2022 | +6,4% | +3,7% | +1,2% | +6,2% |
> | set/2022 | −0,3% | +0,6% | +1,1% | +0,5% |
> | out/2022 | +5,6% | +2,7% | +1,0% | +5,5% |
> | nov/2022 | +9,0% | +3,1% | +1,0% | −3,1% |
> | dez/2022 | +9,7% | +3,9% | +1,1% | −2,4% |
> | jan/2023 | +0,5% | +0,9% | +1,1% | +3,4% |
> | fev/2023 | +0,9% | +0,9% | +0,9% | −7,5% |
> | mar/2023 | +3,5% | +2,2% | +1,2% | −2,9% |
> | abr/2023 | −1,8% | −0,2% | +0,9% | +2,5% |
> | mai/2023 | −3,6% | −1,1% | +1,1% | +3,7% |
> | jun/2023 | +2,4% | +1,7% | +1,1% | +9,0% |
> | jul/2023 | +5,9% | +3,4% | +1,1% | +3,3% |
> | ago/2023 | +3,4% | +2,2% | +1,1% | −5,1% |
> | set/2023 | −0,2% | +0,3% | +1,0% | +0,7% |
> | out/2023 | −2,2% | −0,7% | +1,0% | −2,9% |
> | nov/2023 | +3,5% | +2,2% | +0,9% | +12,5% |
> | dez/2023 | −2,0% | −0,8% | +0,9% | +5,4% |
> | jan/2024 | +2,3% | +1,7% | +1,0% | −4,8% |
> | fev/2024 | +4,5% | +2,7% | +0,8% | +1,0% |
> | mar/2024 | +1,8% | +1,4% | +0,8% | −0,7% |
> | abr/2024 | +2,1% | +1,9% | +0,9% | −1,7% |
> | mai/2024 | −1,6% | −0,6% | +0,8% | −3,0% |
> | jun/2024 | +0,1% | +0,4% | +0,8% | +1,5% |
> | jul/2024 | −0,9% | +0,2% | +0,9% | +3,0% |
> | ago/2024 | +0,4% | +0,4% | +0,9% | +6,5% |
> | set/2024 | +0,8% | +0,8% | +0,8% | −3,1% |
> | out/2024 | −0,9% | −0,1% | +0,9% | −1,6% |
> | nov/2024 | +3,8% | +2,5% | +0,8% | −3,1% |
> | dez/2024 | +1,1% | +0,9% | +0,8% | −4,3% |
> | jan/2025 | +2,4% | +1,5% | +1,0% | +4,9% |
> | fev/2025 | +0,9% | +1,0% | +1,0% | −2,6% |
> | mar/2025 | +7,5% | +4,0% | +1,0% | +6,1% |
> | abr/2025 | +0,4% | +0,9% | +1,1% | +3,7% |
> | mai/2025 | +2,7% | +2,0% | +1,1% | +1,5% |
> | jun/2025 | −3,5% | −0,9% | +1,1% | +1,3% |
> | jul/2025 | +3,1% | +2,2% | +1,3% | −4,2% |
> | ago/2025 | +4,1% | +2,5% | +1,2% | +6,3% |
> | set/2025 | −1,8% | −0,3% | +1,2% | +3,4% |
> | out/2025 | +1,8% | +1,5% | +1,3% | +2,3% |
> | nov/2025 | +8,0% | +4,8% | +1,1% | +6,4% |
> | dez/2025 | +0,4% | +0,9% | +1,1% | +1,3% |
> | jan/2026 | +4,9% | +2,3% | +1,2% | +12,6% |
> | fev/2026 | −1,5% | +0,5% | +1,0% | +4,1% |
> | mar/2026 | +3,6% | +2,1% | +1,2% | −0,7% |
> | abr/2026 | +3,9% | +1,8% | +1,1% | −0,1% |
> | mai/2026 | −2,5% | +0,1% | +1,1% | −7,2% |
> | jun/2026 | +1,8% | +1,3% | +1,1% | −1,0% |
> | jul/2026 | −3,5% | −0,3% | +1,2% | +3,5% |
> | ago/2026 | −4,8% | −0,6% | +1,1% | −0,3% |
> | set/2026 | +5,5% | +2,7% | +1,1% | +5,0% |
> | out/2026 | +2,5% | +1,3% | +1,1% | −9,9% |
> | nov/2026 | −2,2% | −0,0% | +1,0% | +6,2% |
> | dez/2026 | −1,5% | −0,0% | +0,4% | −7,2% |
> | **Acumulado** | **+159,3%** | **+116,3%** | **+84,1%** | **+56,9%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,57 / 1,29** | +27% ao ano · queda −28% | +21% ao ano · queda −13% | +17% ao ano · queda −5% | +15% ao ano · queda −2% |
| **como no vídeo: pontos fixos** | +29% ao ano · queda −25% | +22% ao ano · queda −11% | +17% ao ano · queda −4% | +15% ao ano · queda −2% |
| **distância da abertura em ATR** | +29% ao ano · queda −26% | +21% ao ano · queda −12% | +17% ao ano · queda −4% | +15% ao ano · queda −2% |
| **sem stop móvel (só break even)** | +28% ao ano · queda −33% | +21% ao ano · queda −15% | +17% ao ano · queda −5% | +15% ao ano · queda −2% |
| **sem break even nem stop móvel** | +20% ao ano · queda −37% | +17% ao ano · queda −18% | +15% ao ano · queda −8% | +14% ao ano · queda −2% |
| **stop 1.100 (variação do vídeo)** | +30% ao ano · queda −27% | +22% ao ano · queda −13% | +18% ao ano · queda −5% | +15% ao ano · queda −2% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 05/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 255 operações, 41% de acerto e fator de lucro 1,37. O vídeo mostra: 424 operações · ~76% de acerto · fator de lucro 1,59 · pior queda 8% (desde 2021, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,10R por operação no treino (p 0,068) e +0,06R no teste (p 0,095). |
| **É sorte de parâmetro?** | 12 de 12 combinações de stop × alvo deram lucro no treino **e** no teste (+0,04 a +0,11R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,10 → +0,06R · sem as médias: +0,10 → +0,03R · sem exigir a cor da vela: +0,10 → +0,06R · sem exigir o toque na linha de 50%: +0,04 → +0,02R · sem a força do dia (distância 0): +0,02 → +0,02R · sem break even nem stop móvel: +0,08 → +0,04R · o dia todo (9h–16h): +0,03 → +0,07R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,10 → +0,06R · 25 pts: +0,10 → +0,05R · 30 pts: +0,09 → +0,05R (treino → teste). |

### O que falta para virar ✅ aprovado

*Conta da bateria de 05/12/2026, refeita toda sexta à noite com os dados novos. Para subir de nível a regra exige passar com folga, para o veredito não mudar toda semana por oscilação.*

| Exigência | Hoje | Precisa | Situação |
|---|---|---|---|
| Resultado no treino (2021–2023) | +0,10R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no treino | p 0,068 | p abaixo de 0,08 | ✅ cumpre |
| Resultado no teste (2024 em diante) | +0,06R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no teste | p 0,095 | p abaixo de 0,04 | ❌ não cumpre |
| Parâmetros vizinhos que ganham | 12 de 12 | pelo menos 8 de 12 | ✅ cumpre |

*p = chance de entradas ao acaso, nos mesmos horários, renderem igual ou mais que o setup.*

**Depende de mais operações no teste.** Mantido o resultado médio de hoje (+0,06R por operação), faltam cerca de **111 operações** — uns **29 meses** no ritmo de 3,9 por mês.

É estimativa, não promessa: se as próximas operações vierem mais fracas, o prazo aumenta ou o setup cai. O risco é de quem opera.

**A segunda porta: o resultado ao vivo.** Desde 03/12/2026 cada operação nova deste setup conta para uma aprovação que não depende do treino. A regra foi fixada antes de existir o dado: resultado positivo depois do custo, pelo menos 50 operações, p abaixo de 0,04 contra o acaso, e a mesma vizinhança da tabela acima. Quem passa recebe o selo **aprovado, confirmado ao vivo**.

| Exigência ao vivo | Hoje | Precisa | Situação |
|---|---|---|---|
| Operações desde 03/12/2026 | 1 | pelo menos 50 | ❌ ainda não |
| Resultado ao vivo | −0,38R por operação | acima de zero | ❌ ainda não |
| Ganha do acaso ao vivo | ainda sem medida | p abaixo de 0,04 | ❌ ainda não |

*Operações e resultado são contados todo dia, até a última operação registrada (08/12/2026 10:30); o p é medido na bateria semanal, de sexta à noite (a última foi em 05/12/2026). Se a versão principal do setup mudar, a contagem recomeça. Poucas operações não provam nada: por isso o mínimo é alto e o prazo é de meses. O risco é de quem opera.*

**O que o tiraria do site:** chance de sorte no teste acima de 0,12 (hoje 0,095), resultado do teste negativo, ou menos da metade dos vizinhos ganhando (hoje 12 de 12).

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,57 / 1,29 foi de −R\$ 1.722 por contrato (começou em mai/2026, ainda não recuperada); 6 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,57 / 1,29 + CDI ficou abaixo do CDI em 47% dos meses. O resultado aparece no ano.
- **Opera pouco** (~3,6 operações por mês): os números têm mais incerteza.
- **Rendeu menos no teste:** +0,10R → +0,06R por operação.
- **Anos negativos:** 2023, 2026.
- **As compras carregam o setup:** compras +0,11R × vendas +0,04R por operação.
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
<summary><b>Ficha completa de Pullback no 50% do dia</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 228 | 228 | 228 |
| Operações por ano | 45 | 45 | 45 |
| Taxa de acerto | 41,7% | 41,7% | 41,7% |
| Payoff (ganho médio ÷ perda média) | 1,87 | 1,87 | 1,87 |
| Expectativa por operação (em R) | 0,073 | 0,073 | 0,073 |
| Fator de lucro | 1,34 | 1,34 | 1,34 |
| Pontos no período | 18.988 | 18.988 | 18.988 |
| Lucro com 1 contrato fixo | R\$ 3.798 | R\$ 3.798 | R\$ 3.798 |
| Capital final | R\$ 116.533 | R\$ 116.533 | R\$ 135.150 |
| Múltiplo do capital | 1,17× | 1,17× | 1,35× |
| Rentabilidade ao ano | +3,0% | +3,0% | +6,1% |
| Pior queda do período | -4,4% | -4,4% | -9,0% |
| Pior queda dentro de um ano | -4,4% | -4,4% | -9,0% |
| Cauda — pior em 1 de 20 anos | -6,5% | -6,5% | -12,8% |
| Maior tempo sem novo topo (dias) | 326 | 326 | 326 |
| Meses positivos | 52% | 52% | 52% |
| Sharpe | 0,78 | 0,78 | 0,75 |
| Sortino | 0,51 | 0,51 | 0,49 |
| Contratos na 1ª operação | 3 | 3 | 6 |
| Maior lote | 8 | 8 | 17 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
