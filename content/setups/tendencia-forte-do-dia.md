---
title: Tendência Forte do Dia
date: 2026-12-06
tags: [setup, win]
---

**Entra a favor do dia que já mostrou força: preço do lado certo das 3 médias, bem longe da abertura e uma vela confirmando.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · sinais da 1ª vela do dia até 17h00

🎬 **Vídeo de origem:** [Arthur 777 – "encontrei uma coisa absurda nos testes"](https://youtu.be/N4CJ9Yv8To8) · testado de forma independente nos nossos dados em 05/12/2026 · página gerada em 06/12/2026 11:05 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 823.339** arriscando **1% do capital** por operação (+51% ao ano · pior queda −26% · cauda −33%)
> - **R\$ 3.959.481** arriscando **2% do capital** por operação (+106% ao ano · pior queda −48% · cauda −58%)
>
> - **R\$ 183.335** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **26 operações** · acerto 38% · **+0,44R por operação** (no teste 2024 →: +0,13R) · líquido +5.697 pts (R\$ 1.139 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/tendencia-forte-do-dia_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Tendência** | a vela **fecha acima** das médias exponenciais de 9, 50 e 200 períodos | a vela **fecha abaixo** das três médias |
| **2. Força do dia** | o fechamento está **pelo menos 0,36 ATR acima** da abertura do dia (≈ 1.492 pts hoje) | o fechamento está **pelo menos 0,36 ATR abaixo** da abertura do dia |
| **3. Gatilho** | a vela **fecha acima da máxima** da vela anterior | a vela **fecha abaixo da mínima** da vela anterior |
| **Entrada** | compra **a mercado** na abertura da vela seguinte | vende a mercado na abertura da vela seguinte |
| **Stop** | **0,15 ATR** abaixo da entrada (≈ 622 pts hoje) | 0,15 ATR acima da entrada |
| **Alvo** | **3,75 × o stop** = 0,56 ATR (≈ 2.332 pts hoje) | o mesmo, para baixo |
| **Fim do dia** | se não bateu stop nem alvo, zera às 18h20 | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,36 / 0,15 / 3,75×**), a mesma que a bateria testou em 05/12/2026. Os valores em pontos usam o ATR de 4.146 pts e o preço de 170.965 do último dado (04/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 9h00 às 16h59 (horário de abertura da vela) |
| **Stop** | 0,150 ATR · ≈ 622 pts hoje |
| **Alvo** | 0,562 ATR · ≈ 2.332 pts hoje (3,8× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,36 / 0,15 / 3,75×** — stop 0,150 ATR · alvo 0,562 ATR (3,8× o stop); hoje ≈ 622 pts de stop e 2.332 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 4.146 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Quantas operações:** sem limite por dia, mas uma de cada vez — enquanto o dia continuar forte, o setup entra de novo depois que a operação anterior termina.
- **A ordem das médias entre si não importa**, só o preço estar do mesmo lado das três.
- **A ideia:** em dia de tendência forte, cada nova vela de força tende a ter continuação.
- **De onde veio:** o vídeo usa 700 / 400 / 1.500 pontos fixos. Aqui esses valores viraram múltiplos do ATR (testado em 26/10/2026), porque 700 pontos era 0,7% do índice em 2021 e hoje é menos da metade.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,36 / 0,15 / 3,75×** (principal) | stop 0,150 ATR · alvo 0,562 ATR (3,8× o stop) | 35% · 2,28 | +44,6 → +40,8 | +48,2% | −16,1% |
| **ATR ≈ 400/400** | stop 0,210 ATR · alvo 0,210 ATR (1,0× o stop) | 55% · 0,93 | +27,7 → +20,2 | +39,2% | −12,8% |
| **pontos fixos 400/400** | stop 400 · alvo 400 pts | 55% · 0,94 | +24,0 → +19,5 | +40,5% | −13,4% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,36 / 0,15 / 3,75×

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 715 | 1.062 | 1.777 |
| Operações por mês | 26,5 | 29,5 | 28,2 |
| Taxa de acerto | 36,1% | 33,5% | 34,6% |
| Bateram o alvo / o stop / zeraram no fim do dia | 12% / 60% / 28% | 16% / 62% / 22% | 14% / 61% / 24% |
| Stop típico | 286 pts | 282 pts | 284 pts |
| Ganho médio · perda média | +659 · −302 pts | +777 · −330 pts | +727 · −319 pts |
| Payoff (ganho médio ÷ perda média) | 2,18 | 2,35 | 2,28 |
| Fator de lucro (total ganho ÷ total perdido) | 1,23 | 1,19 | 1,20 |
| Resultado médio por operação | +44,6 pts (+59,6 sem custo) | +40,8 pts (+55,8 sem custo) | +42,3 pts (+57,3 sem custo) |
| **Lucro líquido** | **+31.898 pts · R\$ 6.380** | **+43.339 pts · R\$ 8.668** | **+75.237 pts · R\$ 15.047** |
| Pior queda (drawdown) | −5.514 pts · −R\$ 1.103 | −9.728 pts · −R\$ 1.946 | −9.728 pts · −R\$ 1.946 |
| Maior sequência de perdas | 14 seguidas | 14 seguidas | 14 seguidas |
| Compras: acerto · lucro | 38% · +16.421 pts | 34% · +29.229 pts | 36% · +45.650 pts |
| Vendas: acerto · lucro | 34% · +15.477 pts | 33% · +14.110 pts | 33% · +29.587 pts |

### Versão ATR ≈ 400/400

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 1.014 | 1.494 | 2.508 |
| Operações por mês | 37,6 | 41,5 | 39,8 |
| Taxa de acerto | 55,3% | 54,3% | 54,7% |
| Bateram o alvo / o stop / zeraram no fim do dia | 47% / 38% / 15% | 48% / 39% / 13% | 48% / 39% / 13% |
| Stop típico | 402 pts | 394 pts | 398 pts |
| Ganho médio · perda média | +370 · −396 pts | +401 · −431 pts | +388 · −417 pts |
| Payoff (ganho médio ÷ perda média) | 0,93 | 0,93 | 0,93 |
| Fator de lucro (total ganho ÷ total perdido) | 1,16 | 1,10 | 1,12 |
| Resultado médio por operação | +27,7 pts (+42,7 sem custo) | +20,2 pts (+35,2 sem custo) | +23,2 pts (+38,2 sem custo) |
| **Lucro líquido** | **+28.091 pts · R\$ 5.618** | **+30.216 pts · R\$ 6.043** | **+58.307 pts · R\$ 11.661** |
| Pior queda (drawdown) | −8.238 pts · −R\$ 1.648 | −8.516 pts · −R\$ 1.703 | −8.516 pts · −R\$ 1.703 |
| Maior sequência de perdas | 8 seguidas | 8 seguidas | 8 seguidas |
| Compras: acerto · lucro | 56% · +14.763 pts | 55% · +17.752 pts | 55% · +32.515 pts |
| Vendas: acerto · lucro | 55% · +13.328 pts | 54% · +12.464 pts | 54% · +25.792 pts |

### Versão pontos fixos 400/400

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 1.131 | 1.690 | 2.821 |
| Operações por mês | 41,9 | 46,9 | 44,8 |
| Taxa de acerto | 54,8% | 54,3% | 54,5% |
| Bateram o alvo / o stop / zeraram no fim do dia | 48% / 39% / 13% | 49% / 41% / 10% | 49% / 40% / 11% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +357 · −380 pts | +361 · −387 pts | +359 · −384 pts |
| Payoff (ganho médio ÷ perda média) | 0,94 | 0,93 | 0,94 |
| Fator de lucro (total ganho ÷ total perdido) | 1,14 | 1,11 | 1,12 |
| Resultado médio por operação | +24,0 pts (+39,0 sem custo) | +19,5 pts (+34,5 sem custo) | +21,3 pts (+36,3 sem custo) |
| **Lucro líquido** | **+27.155 pts · R\$ 5.431** | **+32.920 pts · R\$ 6.584** | **+60.075 pts · R\$ 12.015** |
| Pior queda (drawdown) | −8.935 pts · −R\$ 1.787 | −10.310 pts · −R\$ 2.062 | −10.310 pts · −R\$ 2.062 |
| Maior sequência de perdas | 8 seguidas | 10 seguidas | 10 seguidas |
| Compras: acerto · lucro | 56% · +14.665 pts | 55% · +20.530 pts | 55% · +35.195 pts |
| Vendas: acerto · lucro | 54% · +12.490 pts | 54% · +12.390 pts | 54% · +24.880 pts |

![Pontos acumulados com 1 contrato](setups/img/tendencia-forte-do-dia_pontos.png)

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
| **ATR 0,36 / 0,15 / 3,75×** | **R\$ 72.747** · +48,2% | −16,1% | 22,7% · 1,32 | 60% · 63% | −7,4% · +16,6% |
| **ATR ≈ 400/400** | **R\$ 53.023** · +39,2% | −12,8% | 20,5% · 1,13 | 58% · 56% | −7,2% · +14,0% |
| **pontos fixos 400/400** | **R\$ 55.523** · +40,5% | −13,4% | 19,5% · 1,22 | 58% · 56% | −6,3% · +16,5% |
| **risco 1%** | **R\$ 153.587** · +71,9% | −23,6% | 32,8% · 1,44 | 60% · 63% | −13,6% · +22,4% |
| **pura** | **R\$ 39.628** · +31,4% | −17,7% | 22,7% · 0,78 | 56% · 56% | −8,2% · +15,4% |
| **CDI** | **R\$ 18.369** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,2% · +1,3% |
| **Ibovespa** | **R\$ 16.133** · +9,9% | −21,5% | 18,8% · −0,04 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/tendencia-forte-do-dia_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,36 / 0,15 / 3,75×** | −1,7% | +58,4% | +50,3% | +21,6% | +32,2% | +93,4% | **+627,5%** (+48,2% · R\$ 72.747) |
| **ATR ≈ 400/400** | +0,3% | +72,5% | +26,0% | +29,5% | +22,2% | +53,7% | **+430,2%** (+39,2% · R\$ 53.023) |
| **pontos fixos 400/400** | −5,2% | +68,7% | +33,5% | +31,5% | +19,8% | +64,9% | **+455,2%** (+40,5% · R\$ 55.523) |
| **risco 1%** | −2,9% | +94,7% | +78,7% | +31,5% | +62,2% | +113,1% | **+1435,9%** (+71,9% · R\$ 153.587) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +12,9% | **+83,7%** (+12,8% · R\$ 18.369) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +5,7% | **+61,3%** (+9,9% · R\$ 16.133) |
| *Quem ganhou* | *CDI* | *risco 1%* | *risco 1%* | *pontos fixos 400/400* | *risco 1%* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 04/12/2026.

![Retorno por ano](setups/img/tendencia-forte-do-dia_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,36 / 0,15 / 3,75× | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | −2,9% | −3,9% | +0,6% | −3,4% |
> | dez/2021 | +1,2% | +1,1% | +0,7% | +2,9% |
> | jan/2022 | −0,1% | −0,2% | +0,7% | +7,0% |
> | fev/2022 | −1,1% | −2,5% | +0,8% | +0,9% |
> | mar/2022 | +10,1% | +16,3% | +0,9% | +6,1% |
> | abr/2022 | +4,8% | +8,2% | +0,8% | −10,1% |
> | mai/2022 | −1,2% | −2,5% | +1,0% | +3,2% |
> | jun/2022 | +3,3% | +4,9% | +1,0% | −11,5% |
> | jul/2022 | −0,6% | −1,1% | +1,0% | +4,7% |
> | ago/2022 | +12,6% | +22,4% | +1,2% | +6,2% |
> | set/2022 | +8,3% | +11,7% | +1,1% | +0,5% |
> | out/2022 | +4,1% | +5,3% | +1,0% | +5,5% |
> | nov/2022 | +0,3% | +0,4% | +1,0% | −3,1% |
> | dez/2022 | +7,6% | +8,9% | +1,1% | −2,4% |
> | jan/2023 | +14,1% | +18,3% | +1,1% | +3,4% |
> | fev/2023 | +7,4% | +11,1% | +0,9% | −7,5% |
> | mar/2023 | +3,1% | +4,6% | +1,2% | −2,9% |
> | abr/2023 | −2,0% | −3,5% | +0,9% | +2,5% |
> | mai/2023 | −2,2% | −4,6% | +1,1% | +3,7% |
> | jun/2023 | +10,0% | +17,7% | +1,1% | +9,0% |
> | jul/2023 | +4,8% | +7,7% | +1,1% | +3,3% |
> | ago/2023 | +2,9% | +4,4% | +1,1% | −5,1% |
> | set/2023 | +0,4% | +0,3% | +1,0% | +0,7% |
> | out/2023 | +0,5% | 0,0% | +1,0% | −2,9% |
> | nov/2023 | +2,7% | +4,0% | +0,9% | +12,5% |
> | dez/2023 | +1,1% | +2,3% | +0,9% | +5,4% |
> | jan/2024 | +5,6% | +9,7% | +1,0% | −4,8% |
> | fev/2024 | +9,9% | +18,8% | +0,8% | +1,0% |
> | mar/2024 | +1,7% | +2,9% | +0,8% | −0,7% |
> | abr/2024 | −7,4% | −13,6% | +0,9% | −1,7% |
> | mai/2024 | −0,3% | −1,1% | +0,8% | −3,0% |
> | jun/2024 | −0,1% | −0,9% | +0,8% | +1,5% |
> | jul/2024 | −1,1% | −2,5% | +0,9% | +3,0% |
> | ago/2024 | +2,7% | +5,4% | +0,9% | +6,5% |
> | set/2024 | +4,8% | +8,8% | +0,8% | −3,1% |
> | out/2024 | −2,5% | −6,1% | +0,9% | −1,6% |
> | nov/2024 | +0,1% | −0,7% | +0,8% | −3,1% |
> | dez/2024 | +7,4% | +11,1% | +0,8% | −4,3% |
> | jan/2025 | +11,9% | +21,4% | +1,0% | +4,9% |
> | fev/2025 | +4,5% | +7,2% | +1,0% | −2,6% |
> | mar/2025 | +8,4% | +13,2% | +1,0% | +6,1% |
> | abr/2025 | −6,7% | −9,0% | +1,1% | +3,7% |
> | mai/2025 | +5,4% | +10,3% | +1,1% | +1,5% |
> | jun/2025 | −4,5% | −7,0% | +1,1% | +1,3% |
> | jul/2025 | −0,9% | −2,3% | +1,3% | −4,2% |
> | ago/2025 | +6,9% | +10,2% | +1,2% | +6,3% |
> | set/2025 | −2,4% | −5,1% | +1,2% | +3,4% |
> | out/2025 | −2,9% | −6,2% | +1,3% | +2,3% |
> | nov/2025 | +7,8% | +14,5% | +1,1% | +6,4% |
> | dez/2025 | +2,5% | +7,5% | +1,1% | +1,3% |
> | jan/2026 | +11,3% | +16,8% | +1,2% | +12,6% |
> | fev/2026 | −6,6% | −5,4% | +1,0% | +4,1% |
> | mar/2026 | +15,3% | +13,4% | +1,2% | −0,7% |
> | abr/2026 | +5,8% | +6,6% | +1,1% | −0,1% |
> | mai/2026 | −2,8% | −3,1% | +1,1% | −7,2% |
> | jun/2026 | −0,5% | −0,5% | +1,1% | −1,0% |
> | jul/2026 | +13,5% | +16,5% | +1,2% | +3,5% |
> | ago/2026 | +9,9% | +11,3% | +1,1% | −0,3% |
> | set/2026 | +4,2% | +5,0% | +1,1% | +5,0% |
> | out/2026 | +16,6% | +15,3% | +1,1% | −9,9% |
> | nov/2026 | +6,6% | +7,7% | +1,0% | +6,2% |
> | dez/2026 | −2,5% | −2,0% | +0,2% | −4,5% |
> | **Acumulado** | **+627,5%** | **+1435,9%** | **+83,7%** | **+61,3%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,36 / 0,15 / 3,75×** | +85% ao ano · queda −32% | +48% ao ano · queda −16% | +30% ao ano · queda −7% | +21% ao ano · queda −3% |
| **ATR ≈ 400/400** | +65% ao ano · queda −26% | +39% ao ano · queda −13% | +26% ao ano · queda −6% | +19% ao ano · queda −2% |
| **pontos fixos 400/400** | +69% ao ano · queda −28% | +40% ao ano · queda −13% | +26% ao ano · queda −6% | +20% ao ano · queda −2% |

*Referência: CDI +13% ao ano · Ibovespa +10% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 05/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1777 operações, 35% de acerto e fator de lucro 1,29. O vídeo mostra: fator de lucro 1,19 (pontos fixos 700/400/400). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,16R por operação no treino (p 0,002) e +0,13R no teste (p 0,000). |
| **É sorte de parâmetro?** | 8 de 9 combinações de stop × alvo deram lucro no treino **e** no teste (−0,00 a +0,18R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,16 → +0,13R · sem as médias: +0,06 → +0,10R · sem a distância da abertura: +0,06 → +0,00R · sem fechar além da vela anterior: +0,14 → +0,10R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,16 → +0,13R · 25 pts: +0,12 → +0,10R · 30 pts: +0,11 → +0,08R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,36 / 0,15 / 3,75× foi de −R\$ 1.946 por contrato (começou em mai/2026, recuperada em jul/2026); 14 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,36 / 0,15 / 3,75× + CDI ficou abaixo do CDI em 40% dos meses. O resultado aparece no ano.
- **Anos negativos:** 2021.
- **Acerto de ~35%:** a maioria das operações dá stop; sequências de stops são normais.
- **Escolha entre 36 combinações:** a versão principal foi a melhor do treino numa grade de 36; as vizinhas também funcionam, mas é normal ela render um pouco menos daqui para frente.
- **Poucos anos de dados** (desde out/2021) e **sem imposto** (day trade paga 20% sobre o lucro).

## Como o teste foi feito

- **Dados:** WIN\$N em velas de 1 minuto do MetaTrader 5, de 25/10/2021 a 04/12/2026, com os saltos das rolagens ajustados para os indicadores; resultados em **pontos reais** do contrato de cada época.
- **Execução realista:** cada operação acompanhada minuto a minuto; stop e alvo no mesmo minuto contam como **stop**; se o preço abriu além do stop, a saída foi no preço da abertura.
- **Custo:** 15 pontos por operação. **CDI:** série diária do Banco Central. **Ibovespa:** fechamento diário, comprado o período todo.
- **Os parâmetros vieram prontos do vídeo**; o período de 2024 em diante serviu como prova.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*

<!-- FICHA-COMPLETA-INICIO -->

## Todas as medidas

Os três modos de risco lado a lado. **dividido** é 1% repartido entre os setups da carteira; **1%** e **2%** são por operação, independentemente de quantos setups você opera.


<details>
<summary><b>Ficha completa de Tendência Forte do Dia</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.777 | 1.777 | 1.777 |
| Operações por ano | 348 | 348 | 348 |
| Taxa de acerto | 34,6% | 34,6% | 34,6% |
| Payoff (ganho médio ÷ perda média) | 2,30 | 2,30 | 2,30 |
| Expectativa por operação (em R) | 0,135 | 0,135 | 0,135 |
| Fator de lucro | 1,21 | 1,21 | 1,21 |
| Pontos no período | 75.237 | 75.237 | 75.237 |
| Lucro com 1 contrato fixo | R\$ 15.047 | R\$ 15.047 | R\$ 15.047 |
| Capital final | R\$ 823.339 | R\$ 823.339 | R\$ 3.959.481 |
| Múltiplo do capital | 8,23× | 8,23× | 39,59× |
| Rentabilidade ao ano | +51,1% | +51,1% | +105,5% |
| Pior queda do período | -25,9% | -25,9% | -48,1% |
| Pior queda dentro de um ano | -25,9% | -25,9% | -48,1% |
| Cauda — pior em 1 de 20 anos | -33,3% | -33,3% | -57,6% |
| Maior tempo sem novo topo (dias) | 312 | 312 | 315 |
| Meses positivos | 59% | 59% | 59% |
| Sharpe | 1,44 | 1,44 | 1,42 |
| Sortino | 3,65 | 3,65 | 3,66 |
| Pregões para dobrar o capital | 319 | 319 | 227 |
| Contratos na 1ª operação | 12 | 12 | 24 |
| Maior lote | 90 | 90 | 881 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
