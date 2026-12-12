---
title: Rompimento da Bollinger
date: 2026-12-11
tags: [setup, win]
---

**Três velas (a favor, contra, a favor) e a última rompe a banda de Bollinger a favor das médias de 50 e 200: stop curto e alvo 6× maior.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · velas das 10h15 às 11h00 e das 14h00 às 17h30

🎬 **Vídeo de origem:** [Arthur 777 – "isso apareceu nos meus testes no mini índice"](https://youtu.be/2l5k3OyC7eQ) · testado de forma independente nos nossos dados em 11/12/2026 · página gerada em 11/12/2026 21:33 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 433.627** arriscando **1% do capital** por operação (+33% ao ano · pior queda −9% · cauda −14%)
> - **R\$ 1.614.090** arriscando **2% do capital** por operação (+72% ao ano · pior queda −19% · cauda −26%)
>
> - **R\$ 183.801** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **5 operações** · acerto 20% · **+0,35R por operação** (no teste 2024 →: +0,82R) · líquido +126 pts (R\$ 25 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/rompimento-da-bollinger_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Padrão** | 3 velas: **positiva, negativa, positiva** | 3 velas: **negativa, positiva, negativa** |
| **2. Rompimento** | a última **fecha acima da banda superior** da Bollinger (20, desvio 2) | a última **fecha abaixo da banda inferior** |
| **3. Tendência** | fecha **acima** das médias exponenciais de 50 e 200 | fecha **abaixo** das duas médias |
| **Entrada** | compra a mercado na abertura da vela seguinte | vende a mercado na abertura da vela seguinte |
| **Stop · alvo** | 0,15% · 0,90% do preço | 0,15% · 0,90% do preço |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,09 / 0,52**), a mesma que a bateria testou em 11/12/2026. Os valores em pontos usam o ATR de 4.131 pts e o preço de 165.595 do último dado (11/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h15 às 11h00 e das 14h00 às 17h30 (horário de abertura da vela) |
| **Stop** | 0,086 ATR · ≈ 357 pts hoje |
| **Alvo** | 0,518 ATR · ≈ 2.141 pts hoje (6,0× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,09 / 0,52** — stop 0,086 ATR · alvo 0,518 ATR (6,0× o stop); hoje ≈ 357 pts de stop e 2.141 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 4.131 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Uma operação de cada vez.** Se não bateu stop nem alvo, zera às 18h20.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,09 / 0,52** (principal) | stop 0,086 ATR · alvo 0,518 ATR (6,0× o stop) | 36% · 3,17 | +73,0 → +125,1 | +25,3% | −3,6% |
| **como no vídeo (até 17h30)** | stop 0,15% · alvo 0,90% do preço | 37% · 3,16 | +55,5 → +149,1 | +26,0% | −3,4% |
| **tarde só até 17h00** | stop 0,15% · alvo 0,90% do preço | 36% · 3,20 | +53,1 → +147,9 | +24,8% | −3,6% |
| **stop 0,10% (vídeo)** | stop 0,10% · alvo 0,90% do preço | 28% · 4,81 | +34,4 → +128,3 | +23,6% | −2,9% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,09 / 0,52

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 112 | 152 | 264 |
| Operações por mês | 4,1 | 4,2 | 4,2 |
| Taxa de acerto | 39,3% | 34,2% | 36,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 9% / 56% / 35% | 22% / 64% / 14% | 17% / 61% / 23% |
| Stop típico | 166 pts | 169 pts | 167 pts |
| Ganho médio · perda média | +464 · −180 pts | +773 · −212 pts | +632 · −199 pts |
| Payoff (ganho médio ÷ perda média) | 2,58 | 3,65 | 3,17 |
| Fator de lucro (total ganho ÷ total perdido) | 1,67 | 1,90 | 1,81 |
| Resultado médio por operação | +73,0 pts (+88,0 sem custo) | +125,1 pts (+140,1 sem custo) | +103,0 pts (+118,0 sem custo) |
| **Lucro líquido** | **+8.177 pts · R\$ 1.635** | **+19.014 pts · R\$ 3.803** | **+27.191 pts · R\$ 5.438** |
| Pior queda (drawdown) | −1.561 pts · −R\$ 312 | −2.939 pts · −R\$ 588 | −2.939 pts · −R\$ 588 |
| Maior sequência de perdas | 7 seguidas | 9 seguidas | 9 seguidas |
| Compras: acerto · lucro | 42% · +4.791 pts | 43% · +14.466 pts | 43% · +19.257 pts |
| Vendas: acerto · lucro | 36% · +3.386 pts | 27% · +4.548 pts | 30% · +7.933 pts |

### Versão como no vídeo (até 17h30)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 113 | 150 | 263 |
| Operações por mês | 4,2 | 4,2 | 4,2 |
| Taxa de acerto | 36,3% | 36,7% | 36,5% |
| Bateram o alvo / o stop / zeraram no fim do dia | 11% / 60% / 29% | 16% / 61% / 23% | 14% / 60% / 26% |
| Stop típico | 168 pts | 204 pts | 188 pts |
| Ganho médio · perda média | +463 · −177 pts | +815 · −236 pts | +665 · −211 pts |
| Payoff (ganho médio ÷ perda média) | 2,62 | 3,45 | 3,16 |
| Fator de lucro (total ganho ÷ total perdido) | 1,49 | 2,00 | 1,81 |
| Resultado médio por operação | +55,5 pts (+70,5 sem custo) | +149,1 pts (+164,1 sem custo) | +108,9 pts (+123,9 sem custo) |
| **Lucro líquido** | **+6.269 pts · R\$ 1.254** | **+22.368 pts · R\$ 4.474** | **+28.637 pts · R\$ 5.727** |
| Pior queda (drawdown) | −1.786 pts · −R\$ 357 | −2.732 pts · −R\$ 546 | −2.732 pts · −R\$ 546 |
| Maior sequência de perdas | 11 seguidas | 9 seguidas | 11 seguidas |
| Compras: acerto · lucro | 40% · +3.478 pts | 47% · +16.692 pts | 44% · +20.170 pts |
| Vendas: acerto · lucro | 33% · +2.790 pts | 28% · +5.676 pts | 30% · +8.467 pts |

### Versão tarde só até 17h00

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 102 | 141 | 243 |
| Operações por mês | 3,8 | 3,9 | 3,9 |
| Taxa de acerto | 33,3% | 37,6% | 35,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 12% / 66% / 23% | 16% / 61% / 23% | 14% / 63% / 23% |
| Stop típico | 168 pts | 204 pts | 189 pts |
| Ganho médio · perda média | +524 · −182 pts | +792 · −240 pts | +688 · −215 pts |
| Payoff (ganho médio ÷ perda média) | 2,87 | 3,30 | 3,20 |
| Fator de lucro (total ganho ÷ total perdido) | 1,44 | 1,99 | 1,78 |
| Resultado médio por operação | +53,1 pts (+68,1 sem custo) | +147,9 pts (+162,9 sem custo) | +108,1 pts (+123,1 sem custo) |
| **Lucro líquido** | **+5.412 pts · R\$ 1.082** | **+20.859 pts · R\$ 4.172** | **+26.271 pts · R\$ 5.254** |
| Pior queda (drawdown) | −1.696 pts · −R\$ 339 | −3.539 pts · −R\$ 708 | −3.539 pts · −R\$ 708 |
| Maior sequência de perdas | 10 seguidas | 12 seguidas | 12 seguidas |
| Compras: acerto · lucro | 37% · +2.838 pts | 46% · +15.119 pts | 42% · +17.957 pts |
| Vendas: acerto · lucro | 30% · +2.574 pts | 30% · +5.740 pts | 30% · +8.314 pts |

### Versão stop 0,10% (vídeo)

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 116 | 153 | 269 |
| Operações por mês | 4,3 | 4,2 | 4,3 |
| Taxa de acerto | 25,9% | 28,8% | 27,5% |
| Bateram o alvo / o stop / zeraram no fim do dia | 9% / 73% / 18% | 14% / 69% / 17% | 12% / 71% / 17% |
| Stop típico | 112 pts | 136 pts | 125 pts |
| Ganho médio · perda média | +493 · −125 pts | +852 · −164 pts | +706 · −147 pts |
| Payoff (ganho médio ÷ perda média) | 3,93 | 5,20 | 4,81 |
| Fator de lucro (total ganho ÷ total perdido) | 1,37 | 2,10 | 1,82 |
| Resultado médio por operação | +34,4 pts (+49,4 sem custo) | +128,3 pts (+143,3 sem custo) | +87,8 pts (+102,8 sem custo) |
| **Lucro líquido** | **+3.995 pts · R\$ 799** | **+19.632 pts · R\$ 3.926** | **+23.627 pts · R\$ 4.725** |
| Pior queda (drawdown) | −1.296 pts · −R\$ 259 | −3.743 pts · −R\$ 749 | −3.743 pts · −R\$ 749 |
| Maior sequência de perdas | 11 seguidas | 15 seguidas | 15 seguidas |
| Compras: acerto · lucro | 29% · +2.661 pts | 38% · +14.922 pts | 34% · +17.584 pts |
| Vendas: acerto · lucro | 23% · +1.333 pts | 21% · +4.710 pts | 22% · +6.043 pts |

![Pontos acumulados com 1 contrato](setups/img/rompimento-da-bollinger_pontos.png)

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
| **ATR 0,09 / 0,52** | **R\$ 31.339** · +25,3% | −3,6% | 6,9% · 1,56 | 65% · 52% | −1,8% · +9,5% |
| **como no vídeo (até 17h30)** | **R\$ 32.188** · +26,0% | −3,4% | 7,5% · 1,51 | 61% · 52% | −1,2% · +9,7% |
| **tarde só até 17h00** | **R\$ 30.726** · +24,8% | −3,6% | 7,3% · 1,43 | 61% · 53% | −1,2% · +9,7% |
| **stop 0,10% (vídeo)** | **R\$ 29.204** · +23,6% | −2,9% | 6,7% · 1,40 | 58% · 55% | −1,9% · +10,0% |
| **risco 1%** | **R\$ 81.681** · +51,4% | −6,9% | 17,4% · 1,78 | 66% · 63% | −3,9% · +21,6% |
| **pura** | **R\$ 17.022** · +11,1% | −5,6% | 6,9% · −0,19 | 44% · 42% | −2,5% · +8,4% |
| **CDI** | **R\$ 18.416** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,4% · +1,3% |
| **Ibovespa** | **R\$ 15.649** · +9,2% | −21,5% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/rompimento-da-bollinger_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,09 / 0,52** | +4,0% | +18,2% | +22,8% | +23,1% | +40,2% | +20,3% | **+213,4%** (+25,3% · R\$ 31.339) |
| **como no vídeo (até 17h30)** | +3,3% | +16,8% | +20,4% | +29,2% | +42,6% | +20,3% | **+221,9%** (+26,0% · R\$ 32.188) |
| **tarde só até 17h00** | +3,3% | +16,2% | +19,0% | +30,2% | +41,3% | +16,9% | **+207,3%** (+24,8% · R\$ 30.726) |
| **stop 0,10% (vídeo)** | +1,7% | +16,4% | +17,3% | +26,7% | +42,2% | +16,7% | **+192,0%** (+23,6% · R\$ 29.204) |
| **risco 1%** | +6,4% | +30,1% | +40,6% | +56,8% | +108,7% | +28,2% | **+716,8%** (+51,4% · R\$ 81.681) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,2% | **+84,2%** (+12,8% · R\$ 18.416) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,5% | **+56,5%** (+9,2% · R\$ 15.649) |
| *Quem ganhou* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 11/12/2026.

![Retorno por ano](setups/img/rompimento-da-bollinger_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,09 / 0,52 | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | +2,8% | +5,1% | +0,6% | −3,4% |
> | dez/2021 | +1,1% | +1,2% | +0,7% | +2,9% |
> | jan/2022 | +2,0% | +4,8% | +0,7% | +7,0% |
> | fev/2022 | +0,5% | −0,1% | +0,8% | +0,9% |
> | mar/2022 | +3,3% | +6,3% | +0,9% | +6,1% |
> | abr/2022 | +3,2% | +8,2% | +0,8% | −10,1% |
> | mai/2022 | +0,2% | −1,0% | +1,0% | +3,2% |
> | jun/2022 | +0,7% | +0,2% | +1,0% | −11,5% |
> | jul/2022 | +0,5% | +0,3% | +1,0% | +4,7% |
> | ago/2022 | +3,6% | +8,0% | +1,2% | +6,2% |
> | set/2022 | +0,3% | −0,9% | +1,1% | +0,5% |
> | out/2022 | +1,7% | +2,4% | +1,0% | +5,5% |
> | nov/2022 | +2,4% | +3,3% | +1,0% | −3,1% |
> | dez/2022 | −1,4% | −3,9% | +1,1% | −2,4% |
> | jan/2023 | +5,7% | +12,1% | +1,1% | +3,4% |
> | fev/2023 | +1,6% | +2,6% | +0,9% | −7,5% |
> | mar/2023 | +0,8% | −0,1% | +1,2% | −2,9% |
> | abr/2023 | −0,6% | −3,1% | +0,9% | +2,5% |
> | mai/2023 | +0,5% | −0,8% | +1,1% | +3,7% |
> | jun/2023 | +4,9% | +12,5% | +1,1% | +9,0% |
> | jul/2023 | +2,0% | +4,0% | +1,1% | +3,3% |
> | ago/2023 | +0,5% | −0,8% | +1,1% | −5,1% |
> | set/2023 | +3,6% | +10,0% | +1,0% | +0,7% |
> | out/2023 | +0,6% | −0,2% | +1,0% | −2,9% |
> | nov/2023 | +1,6% | +3,1% | +0,9% | +12,5% |
> | dez/2023 | −0,3% | −3,1% | +0,9% | +5,4% |
> | jan/2024 | +3,6% | +9,7% | +1,0% | −4,8% |
> | fev/2024 | +1,2% | +3,0% | +0,8% | +1,0% |
> | mar/2024 | 0,0% | −2,2% | +0,8% | −0,7% |
> | abr/2024 | +2,2% | +4,3% | +0,9% | −1,7% |
> | mai/2024 | +1,0% | +1,3% | +0,8% | −3,0% |
> | jun/2024 | +1,0% | +1,9% | +0,8% | +1,5% |
> | jul/2024 | +1,1% | +2,0% | +0,9% | +3,0% |
> | ago/2024 | +3,2% | +9,5% | +0,9% | +6,5% |
> | set/2024 | +1,9% | +4,1% | +0,8% | −3,1% |
> | out/2024 | +2,1% | +5,1% | +0,9% | −1,6% |
> | nov/2024 | +1,9% | +4,1% | +0,8% | −3,1% |
> | dez/2024 | +1,9% | +3,7% | +0,8% | −4,3% |
> | jan/2025 | +2,9% | +6,8% | +1,0% | +4,9% |
> | fev/2025 | +2,0% | +3,9% | +1,0% | −2,6% |
> | mar/2025 | +6,0% | +15,8% | +1,0% | +6,1% |
> | abr/2025 | −0,8% | −2,9% | +1,1% | +3,7% |
> | mai/2025 | +4,6% | +11,2% | +1,1% | +1,5% |
> | jun/2025 | +1,1% | +1,3% | +1,1% | +1,3% |
> | jul/2025 | +2,3% | +4,3% | +1,3% | −4,2% |
> | ago/2025 | +8,5% | +21,6% | +1,2% | +6,3% |
> | set/2025 | +1,3% | +1,7% | +1,2% | +3,4% |
> | out/2025 | +3,2% | +6,7% | +1,3% | +2,3% |
> | nov/2025 | +3,0% | +6,5% | +1,1% | +6,4% |
> | dez/2025 | +0,6% | +1,3% | +1,1% | +1,3% |
> | jan/2026 | +5,8% | +11,4% | +1,2% | +12,6% |
> | fev/2026 | +0,1% | −0,4% | +1,0% | +4,1% |
> | mar/2026 | +0,5% | +0,2% | +1,2% | −0,7% |
> | abr/2026 | +9,5% | +14,4% | +1,1% | −0,1% |
> | mai/2026 | −0,9% | −2,4% | +1,1% | −7,2% |
> | jun/2026 | −0,9% | −2,9% | +1,1% | −1,0% |
> | jul/2026 | +0,2% | −0,8% | +1,2% | +3,5% |
> | ago/2026 | +3,1% | +4,7% | +1,1% | −0,3% |
> | set/2026 | +1,2% | +1,6% | +1,1% | +5,0% |
> | out/2026 | −1,0% | −1,9% | +1,1% | −9,9% |
> | nov/2026 | +3,4% | +5,6% | +1,0% | +6,2% |
> | dez/2026 | −1,8% | −2,6% | +0,4% | −7,4% |
> | **Acumulado** | **+213,4%** | **+716,8%** | **+84,2%** | **+56,5%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,09 / 0,52** | +39% ao ano · queda −9% | +25% ao ano · queda −4% | +19% ao ano · queda −1% | +16% ao ano · queda −0% |
| **como no vídeo (até 17h30)** | +40% ao ano · queda −8% | +26% ao ano · queda −3% | +19% ao ano · queda −1% | +16% ao ano · queda −0% |
| **tarde só até 17h00** | +37% ao ano · queda −10% | +25% ao ano · queda −4% | +19% ao ano · queda −1% | +16% ao ano · queda −0% |
| **stop 0,10% (vídeo)** | +35% ao ano · queda −8% | +24% ao ano · queda −3% | +18% ao ano · queda −1% | +15% ao ano · queda −0% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 11/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 263 operações, 37% de acerto e fator de lucro 2,00. O vídeo mostra: 197 operações · 36% de acerto · fator de lucro 4,19 (desde 2022, sem custo). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,43R por operação no treino (p 0,008) e +0,82R no teste (p 0,000). |
| **É sorte de parâmetro?** | 16 de 16 combinações de stop × alvo deram lucro no treino **e** no teste (+0,09 a +0,83R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,43 → +0,82R · acompanhando o horário de verão dos EUA (janela segue Nova York): +0,37 → +0,62R · sem o padrão de 3 velas (só a última a favor): +0,23 → +0,17R · sem a Bollinger: +0,11 → +0,12R · sem a média de 50: +0,43 → +0,79R · sem a média de 200: +0,29 → +0,70R · sem as duas médias: +0,25 → +0,60R · sem o horário (velas das 9h15 às 17h30): +0,33 → +0,22R · Bollinger desvio 1,5: +0,21 → +0,53R · Bollinger desvio 2,5: +0,29 → +1,55R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,43 → +0,82R · 25 pts: +0,37 → +0,76R · 30 pts: +0,34 → +0,73R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,09 / 0,52 foi de −R\$ 588 por contrato (começou em abr/2026, ainda não recuperada); 9 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,09 / 0,52 + CDI ficou abaixo do CDI em 35% dos meses. O resultado aparece no ano.
- **Stop curto** (~167 pts): o custo e o escorregão pesam mais — veja "E se o custo for maior?".
- **Opera pouco** (~4,2 operações por mês): os números têm mais incerteza.
- **As compras carregam o setup:** compras +0,90R × vendas +0,42R por operação.
- **Acerto de ~37%:** a maioria das operações dá stop; sequências de stops são normais.
- **Poucos anos de dados** (desde out/2021) e **sem imposto** (day trade paga 20% sobre o lucro).

## Como o teste foi feito

- **Dados:** WIN\$N em velas de 1 minuto do MetaTrader 5, de 25/10/2021 a 11/12/2026, com os saltos das rolagens ajustados para os indicadores; resultados em **pontos reais** do contrato de cada época.
- **Execução realista:** cada operação acompanhada minuto a minuto; stop e alvo no mesmo minuto contam como **stop**; se o preço abriu além do stop, a saída foi no preço da abertura.
- **Custo:** 15 pontos por operação. **CDI:** série diária do Banco Central. **Ibovespa:** fechamento diário, comprado o período todo.
- **Os parâmetros vieram prontos do vídeo**; o período de 2024 em diante serviu como prova.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*

<!-- FICHA-COMPLETA-INICIO -->

## Todas as medidas

Os três modos de risco lado a lado. **dividido** é 1% repartido entre os setups da carteira; **1%** e **2%** são por operação, independentemente de quantos setups você opera.


<details>
<summary><b>Ficha completa de Rompimento da Bollinger</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 264 | 264 | 264 |
| Operações por ano | 52 | 52 | 52 |
| Taxa de acerto | 36,4% | 36,4% | 36,4% |
| Payoff (ganho médio ÷ perda média) | 3,42 | 3,42 | 3,42 |
| Expectativa por operação (em R) | 0,593 | 0,593 | 0,593 |
| Fator de lucro | 1,96 | 1,96 | 1,96 |
| Pontos no período | 27.191 | 27.191 | 27.191 |
| Lucro com 1 contrato fixo | R\$ 5.438 | R\$ 5.438 | R\$ 5.438 |
| Capital final | R\$ 433.627 | R\$ 433.627 | R\$ 1.614.090 |
| Múltiplo do capital | 4,34× | 4,34× | 16,14× |
| Rentabilidade ao ano | +33,1% | +33,1% | +72,1% |
| Pior queda do período | -9,2% | -9,2% | -19,2% |
| Pior queda dentro de um ano | -9,2% | -9,2% | -19,2% |
| Cauda — pior em 1 de 20 anos | -14,1% | -14,1% | -26,3% |
| Maior tempo sem novo topo (dias) | 220 | 220 | 220 |
| Meses positivos | 65% | 65% | 65% |
| Sharpe | 1,77 | 1,77 | 1,76 |
| Sortino | 6,45 | 6,45 | 6,46 |
| Pregões para dobrar o capital | 748 | 748 | 430 |
| Contratos na 1ª operação | 20 | 20 | 41 |
| Maior lote | 117 | 117 | 800 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
