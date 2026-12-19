---
title: ADX da Manhã
date: 2026-12-18
tags: [setup, win]
---

**Aposta curta e barata no começo da tendência das 10h às 11h: vela a favor com o ADX subindo, stop pequeno e alvo bem longo.**

🟡 promissor · Mini índice (WIN) · gráfico de 15 minutos · só as velas das 10h00, 10h15, 10h30, 10h45 e 11h00

🎬 **Vídeo de origem:** [Arthur 777 – "esse indicador é bizarro no mini índice"](https://youtu.be/D9mwdxexECE) · testado de forma independente nos nossos dados em 18/12/2026 · página gerada em 18/12/2026 21:49 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 531.458** arriscando **1% do capital** por operação (+38% ao ano · pior queda −40% · cauda −53%)
> - **R\$ 892.142** arriscando **2% do capital** por operação (+53% ao ano · pior queda −71% · cauda −80%)
>
> - **R\$ 184.268** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **56 operações** · acerto 11% · **−0,05R por operação** (no teste 2024 →: +0,20R) · líquido −249 pts (−R\$ 50 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/adx-da-manha_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Horário** | a vela começa entre 10h00 e 11h00 | igual |
| **2. Vela a favor** | a vela é **positiva** (fecha acima da abertura) | a vela é **negativa** (fecha abaixo da abertura) |
| **3. ADX(9, média 9)** | o ADX está **subindo** (maior que na vela anterior) | o ADX está **subindo** também — o ADX mede a força do movimento, não a direção |
| **4. Filtro** | a vela tem **no máximo 0,89% do preço** de tamanho (≈ 1.495 pts hoje; evita dias de volatilidade anormal) | igual |
| **Entrada** | compra **a mercado** na abertura da vela seguinte | vende a mercado na abertura da vela seguinte |
| **Stop** | **0,15%** abaixo da entrada (≈ 252 pts hoje) | 0,15% acima da entrada |
| **Alvo** | **1,30%** acima da entrada (≈ 2.184 pts hoje) | 1,30% abaixo da entrada |
| **Fim do dia** | se não bateu stop nem alvo, zera às 18h20 | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**filtro 0,89%**), a mesma que a bateria testou em 18/12/2026. Os valores em pontos usam o ATR de 2.900 pts e o preço de 168.005 do último dado (18/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 10h00 às 11h00 (horário de abertura da vela) |
| **Stop** | 0,15% do preço · ≈ 252 pts hoje |
| **Alvo** | 1,30% do preço · ≈ 2.184 pts hoje (8,7× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): filtro 0,89%** — stop 0,15% · alvo 1,30% do preço; hoje ≈ 252 pts de stop e 2.184 pts de alvo.
- **Uma operação de cada vez.** Se tomar stop cedo, pode entrar de novo numa vela seguinte ainda dentro da janela das 10h às 11h.
- **Acerta pouco e ganha muito quando acerta:** cerca de 1 em cada 5 operações dá lucro, mas o ganho médio é 5 a 6 vezes a perda média.
- **Sem condução do trade** (sem stop no zero a zero), exatamente como no vídeo.
- **De onde veio:** no vídeo o filtro é de 1.000 pontos fixos e a venda é com o ADX descendo. Aqui o filtro virou 0,89% do preço (com o índice subindo, os 1.000 pts barravam cada vez mais velas normais) e a venda usa o ADX subindo (escolhidos no treino, testados em 26/10/2026).
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **filtro 0,89%** (principal) | stop 0,15% · alvo 1,30% do preço | 18% · 5,25 | +7,7 → +44,3 | +35,6% | −15,4% |
| **como no vídeo** | stop 0,15% · alvo 1,30% do preço | 18% · 5,22 | +6,0 → +35,9 | +30,4% | −15,8% |
| **ATR 0,09 / 0,75** | stop 0,086 ATR · alvo 0,749 ATR (8,7× o stop) | 17% · 5,70 | +11,0 → +39,1 | +35,2% | −17,4% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão filtro 0,89%

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 818 | 1.023 | 1.841 |
| Operações por mês | 30,3 | 28,4 | 29,2 |
| Taxa de acerto | 15,0% | 20,5% | 18,1% |
| Bateram o alvo / o stop / zeraram no fim do dia | 8% / 84% / 8% | 6% / 79% / 15% | 7% / 81% / 12% |
| Stop típico | 167 pts | 210 pts | 190 pts |
| Ganho médio · perda média | +1.082 · −182 pts | +1.155 · −243 pts | +1.128 · −215 pts |
| Payoff (ganho médio ÷ perda média) | 5,93 | 4,76 | 5,25 |
| Fator de lucro (total ganho ÷ total perdido) | 1,05 | 1,23 | 1,16 |
| Resultado médio por operação | +7,7 pts (+22,7 sem custo) | +44,3 pts (+59,3 sem custo) | +28,0 pts (+43,0 sem custo) |
| **Lucro líquido** | **+6.299 pts · R\$ 1.260** | **+45.311 pts · R\$ 9.062** | **+51.609 pts · R\$ 10.322** |
| Pior queda (drawdown) | −8.296 pts · −R\$ 1.659 | −9.419 pts · −R\$ 1.884 | −9.419 pts · −R\$ 1.884 |
| Maior sequência de perdas | 24 seguidas | 21 seguidas | 24 seguidas |
| Compras: acerto · lucro | 14% · −1.114 pts | 19% · +13.787 pts | 17% · +12.672 pts |
| Vendas: acerto · lucro | 16% · +7.413 pts | 22% · +31.524 pts | 19% · +38.937 pts |

### Versão como no vídeo

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 923 | 1.093 | 2.016 |
| Operações por mês | 34,2 | 30,4 | 32,0 |
| Taxa de acerto | 14,7% | 20,3% | 17,8% |
| Bateram o alvo / o stop / zeraram no fim do dia | 8% / 84% / 7% | 6% / 79% / 15% | 7% / 81% / 12% |
| Stop típico | 168 pts | 207 pts | 190 pts |
| Ganho médio · perda média | +1.097 · −183 pts | +1.107 · −237 pts | +1.103 · −211 pts |
| Payoff (ganho médio ÷ perda média) | 6,01 | 4,67 | 5,22 |
| Fator de lucro (total ganho ÷ total perdido) | 1,04 | 1,19 | 1,13 |
| Resultado médio por operação | +6,0 pts (+21,0 sem custo) | +35,9 pts (+50,9 sem custo) | +22,2 pts (+37,2 sem custo) |
| **Lucro líquido** | **+5.561 pts · R\$ 1.112** | **+39.254 pts · R\$ 7.851** | **+44.815 pts · R\$ 8.963** |
| Pior queda (drawdown) | −11.066 pts · −R\$ 2.213 | −8.016 pts · −R\$ 1.603 | −11.066 pts · −R\$ 2.213 |
| Maior sequência de perdas | 32 seguidas | 30 seguidas | 32 seguidas |
| Compras: acerto · lucro | 14% · −4.004 pts | 21% · +28.219 pts | 18% · +24.215 pts |
| Vendas: acerto · lucro | 15% · +9.565 pts | 19% · +11.035 pts | 18% · +20.600 pts |

### Versão ATR 0,09 / 0,75

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 788 | 1.107 | 1.895 |
| Operações por mês | 29,2 | 30,8 | 30,1 |
| Taxa de acerto | 15,4% | 18,1% | 16,9% |
| Bateram o alvo / o stop / zeraram no fim do dia | 7% / 84% / 9% | 9% / 82% / 9% | 8% / 83% / 9% |
| Stop típico | 166 pts | 166 pts | 166 pts |
| Ganho médio · perda média | +1.112 · −189 pts | +1.180 · −212 pts | +1.154 · −202 pts |
| Payoff (ganho médio ÷ perda média) | 5,89 | 5,56 | 5,70 |
| Fator de lucro (total ganho ÷ total perdido) | 1,07 | 1,22 | 1,16 |
| Resultado médio por operação | +11,0 pts (+26,0 sem custo) | +39,1 pts (+54,1 sem custo) | +27,4 pts (+42,4 sem custo) |
| **Lucro líquido** | **+8.659 pts · R\$ 1.732** | **+43.329 pts · R\$ 8.666** | **+51.988 pts · R\$ 10.398** |
| Pior queda (drawdown) | −9.822 pts · −R\$ 1.964 | −11.443 pts · −R\$ 2.289 | −11.443 pts · −R\$ 2.289 |
| Maior sequência de perdas | 24 seguidas | 18 seguidas | 24 seguidas |
| Compras: acerto · lucro | 15% · +1.299 pts | 18% · +17.099 pts | 16% · +18.397 pts |
| Vendas: acerto · lucro | 16% · +7.361 pts | 18% · +26.230 pts | 17% · +33.591 pts |

![Pontos acumulados com 1 contrato](setups/img/adx-da-manha_pontos.png)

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
| **filtro 0,89%** | **R\$ 47.054** · +35,6% | −15,4% | 21,6% · 0,96 | 63% · 60% | −10,0% · +23,4% |
| **como no vídeo** | **R\$ 38.498** · +30,4% | −15,8% | 22,2% · 0,76 | 60% · 56% | −7,4% · +15,6% |
| **ATR 0,09 / 0,75** | **R\$ 46.355** · +35,2% | −17,4% | 21,8% · 0,94 | 60% · 61% | −10,4% · +31,3% |
| **risco 1%** | **R\$ 107.613** · +59,6% | −33,0% | 49,1% · 0,95 | 60% · 63% | −20,8% · +38,5% |
| **pura** | **R\$ 25.496** · +20,2% | −17,2% | 21,6% · 0,40 | 55% · 52% | −10,9% · +22,1% |
| **CDI** | **R\$ 18.463** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.638** · +9,2% | −22,3% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/adx-da-manha_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **filtro 0,89%** | +2,1% | +29,8% | +8,2% | +36,5% | +66,6% | +44,2% | **+370,5%** (+35,6% · R\$ 47.054) |
| **como no vídeo** | −2,8% | +26,8% | +7,7% | +62,7% | +41,5% | +26,0% | **+285,0%** (+30,4% · R\$ 38.498) |
| **ATR 0,09 / 0,75** | −7,2% | +24,5% | +26,9% | +29,3% | +61,1% | +51,7% | **+363,6%** (+35,2% · R\$ 46.355) |
| **risco 1%** | +2,0% | +51,0% | −1,4% | +71,5% | +164,2% | +56,3% | **+976,1%** (+59,6% · R\$ 107.613) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *filtro 0,89%* | *risco 1%* | *ATR 0,09 / 0,75* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

![Retorno por ano](setups/img/adx-da-manha_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | filtro 0,89% | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | +1,3% | +2,1% | +0,6% | −3,4% |
> | dez/2021 | +0,8% | −0,0% | +0,7% | +2,9% |
> | jan/2022 | +2,7% | +5,7% | +0,7% | +7,0% |
> | fev/2022 | −1,1% | −4,6% | +0,8% | +0,9% |
> | mar/2022 | +4,5% | +10,4% | +0,9% | +6,1% |
> | abr/2022 | −4,1% | −12,3% | +0,8% | −10,1% |
> | mai/2022 | +6,6% | +16,7% | +1,0% | +3,2% |
> | jun/2022 | −1,2% | −5,5% | +1,0% | −11,5% |
> | jul/2022 | −2,9% | −11,1% | +1,0% | +4,7% |
> | ago/2022 | +12,3% | +32,9% | +1,2% | +6,2% |
> | set/2022 | −1,7% | −7,1% | +1,1% | +0,5% |
> | out/2022 | +6,3% | +14,5% | +1,0% | +5,5% |
> | nov/2022 | −1,0% | −5,2% | +1,0% | −3,1% |
> | dez/2022 | +7,2% | +17,7% | +1,1% | −2,4% |
> | jan/2023 | −0,1% | −2,8% | +1,1% | +3,4% |
> | fev/2023 | +7,9% | +20,2% | +0,9% | −7,5% |
> | mar/2023 | −2,9% | −11,3% | +1,2% | −2,9% |
> | abr/2023 | +7,4% | +20,2% | +0,9% | +2,5% |
> | mai/2023 | +3,9% | +8,6% | +1,1% | +3,7% |
> | jun/2023 | −7,8% | −20,8% | +1,1% | +9,0% |
> | jul/2023 | +3,2% | +5,8% | +1,1% | +3,3% |
> | ago/2023 | +0,6% | −0,7% | +1,1% | −5,1% |
> | set/2023 | −1,6% | −5,5% | +1,0% | +0,7% |
> | out/2023 | +1,0% | +0,7% | +1,0% | −2,9% |
> | nov/2023 | +3,4% | +7,3% | +0,9% | +12,5% |
> | dez/2023 | −5,7% | −14,2% | +0,9% | +5,4% |
> | jan/2024 | +10,5% | +24,2% | +1,0% | −4,8% |
> | fev/2024 | +7,2% | +16,0% | +0,8% | +1,0% |
> | mar/2024 | −5,6% | −14,1% | +0,8% | −0,7% |
> | abr/2024 | +3,2% | +6,2% | +0,9% | −1,7% |
> | mai/2024 | −4,0% | −10,5% | +0,8% | −3,0% |
> | jun/2024 | −0,9% | −3,9% | +0,8% | +1,5% |
> | jul/2024 | −1,9% | −6,0% | +0,9% | +3,0% |
> | ago/2024 | +4,7% | +9,3% | +0,9% | +6,5% |
> | set/2024 | +2,2% | +3,4% | +0,8% | −3,1% |
> | out/2024 | +6,2% | +13,3% | +0,9% | −1,6% |
> | nov/2024 | +2,3% | +3,8% | +0,8% | −3,1% |
> | dez/2024 | +9,0% | +21,3% | +0,8% | −4,3% |
> | jan/2025 | +8,6% | +19,5% | +1,0% | +4,9% |
> | fev/2025 | +5,5% | +11,8% | +1,0% | −2,6% |
> | mar/2025 | +7,3% | +16,4% | +1,0% | +6,1% |
> | abr/2025 | +0,7% | +0,4% | +1,1% | +3,7% |
> | mai/2025 | +10,5% | +22,7% | +1,1% | +1,5% |
> | jun/2025 | +2,0% | +2,5% | +1,1% | +1,3% |
> | jul/2025 | +4,5% | +7,9% | +1,3% | −4,2% |
> | ago/2025 | +8,2% | +17,5% | +1,2% | +6,3% |
> | set/2025 | +3,8% | +6,4% | +1,2% | +3,4% |
> | out/2025 | +5,1% | +8,9% | +1,3% | +2,3% |
> | nov/2025 | +7,3% | +13,4% | +1,1% | +6,4% |
> | dez/2025 | −9,7% | −19,1% | +1,1% | +1,3% |
> | jan/2026 | +7,3% | +12,6% | +1,2% | +12,6% |
> | fev/2026 | −10,0% | −16,9% | +1,0% | +4,1% |
> | mar/2026 | +1,9% | +2,0% | +1,2% | −0,7% |
> | abr/2026 | +23,4% | +38,5% | +1,1% | −0,1% |
> | mai/2026 | −1,8% | −4,5% | +1,1% | −7,2% |
> | jun/2026 | −2,9% | −6,5% | +1,1% | −1,0% |
> | jul/2026 | −0,1% | −1,6% | +1,2% | +3,5% |
> | ago/2026 | +1,9% | +2,1% | +1,1% | −0,3% |
> | set/2026 | +16,4% | +27,8% | +1,1% | +5,0% |
> | out/2026 | +5,3% | +7,0% | +1,1% | −9,9% |
> | nov/2026 | +6,1% | +9,4% | +1,0% | +6,2% |
> | dez/2026 | −5,9% | −12,0% | +0,7% | −7,5% |
> | **Acumulado** | **+370,5%** | **+976,1%** | **+84,6%** | **+56,4%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **filtro 0,89%** | +56% ao ano · queda −30% | +36% ao ano · queda −15% | +24% ao ano · queda −7% | +19% ao ano · queda −3% |
| **como no vídeo** | +44% ao ano · queda −33% | +30% ao ano · queda −16% | +22% ao ano · queda −6% | +18% ao ano · queda −3% |
| **ATR 0,09 / 0,75** | +55% ao ano · queda −35% | +35% ao ano · queda −17% | +24% ao ano · queda −8% | +19% ao ano · queda −3% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 18/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1841 operações, 18% de acerto e fator de lucro 1,26. O vídeo mostra: 1.940 operações (nossos dados: 1.960). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,05R por operação no treino (p 0,270) e +0,20R no teste (p 0,014). |
| **É sorte de parâmetro?** | 9 de 9 combinações de stop × alvo deram lucro no treino **e** no teste (+0,02 a +0,34R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,05 → +0,20R · sem o ADX: +0,02 → +0,05R · sem o filtro do tamanho da vela: +0,03 → +0,22R · venda com o ADX descendo: +0,05 → +0,18R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu manter como no vídeo. |
| **E se o custo for maior?** | 15 pts: +0,05 → +0,20R · 25 pts: −0,01 → +0,16R · 30 pts: −0,04 → +0,13R (treino → teste). |

### O que falta para virar ✅ aprovado

*Conta da bateria de 18/12/2026, refeita toda sexta à noite com os dados novos. Para subir de nível a regra exige passar com folga, para o veredito não mudar toda semana por oscilação.*

| Exigência | Hoje | Precisa | Situação |
|---|---|---|---|
| Resultado no treino (2021–2023) | +0,05R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no treino | p 0,270 | p abaixo de 0,08 | ❌ não cumpre |
| Resultado no teste (2024 em diante) | +0,20R por operação | acima de zero | ✅ cumpre |
| Ganha do acaso no teste | p 0,014 | p abaixo de 0,04 | ✅ cumpre |
| Parâmetros vizinhos que ganham | 9 de 9 | pelo menos 6 de 9 | ✅ cumpre |

*p = chance de entradas ao acaso, nos mesmos horários, renderem igual ou mais que o setup.*

**Pela porta original, este setup não vira aprovado.** O que o barra é o treino (2021–2023), que não recebe dado novo: nenhum pregão futuro muda o resultado dele. Já o p do treino é medido por sorteio, mas desde 03/12/2026 cada bloco tem semente própria e 180 mil entradas sorteadas: com o treino igual, o p sai igual de uma bateria para outra, e o veredito pelo treino não muda sozinho. A promoção continua exigindo folga. O caminho que não depende do treino é a segunda porta, logo abaixo. O teste, que é a parte que cresce a cada pregão, ele já cumpre.

Leitura: fraco no treino e forte no teste é o contrário do setup ajustado demais ao passado, mas a regra existe para não promover ninguém por um período só. Quem opera um promissor assim aposta que o teste continua valendo — o risco é de quem opera.

**A segunda porta: o resultado ao vivo.** Desde 03/12/2026 cada operação nova deste setup conta para uma aprovação que não depende do treino. A regra foi fixada antes de existir o dado: resultado positivo depois do custo, pelo menos 50 operações, p abaixo de 0,04 contra o acaso, e a mesma vizinhança da tabela acima. Quem passa recebe o selo **aprovado, confirmado ao vivo**.

| Exigência ao vivo | Hoje | Precisa | Situação |
|---|---|---|---|
| Operações desde 03/12/2026 | 19 | pelo menos 50 | ❌ ainda não |
| Resultado ao vivo | −1,06R por operação | acima de zero | ❌ ainda não |
| Ganha do acaso ao vivo | p 0,981 | p abaixo de 0,04 | ❌ ainda não |

*Operações e resultado são contados todo dia, até a última operação registrada (18/12/2026 11:00); o p é medido na bateria semanal, de sexta à noite (a última foi em 18/12/2026). Se a versão principal do setup mudar, a contagem recomeça. Poucas operações não provam nada: por isso o mínimo é alto e o prazo é de meses. O risco é de quem opera.*

**O que o tiraria do site:** chance de sorte no teste acima de 0,12 (hoje 0,014), resultado do teste negativo, ou menos da metade dos vizinhos ganhando (hoje 9 de 9).

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão filtro 0,89% foi de −R\$ 1.884 por contrato (começou em nov/2025, recuperada em abr/2026); 24 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão filtro 0,89% + CDI ficou abaixo do CDI em 37% dos meses. O resultado aparece no ano.
- **Stop curto** (~190 pts): o custo e o escorregão pesam mais — veja "E se o custo for maior?".
- **Anos negativos:** 2021, 2023.
- **As vendas carregam o setup:** compras +0,08R × vendas +0,18R por operação.
- **Acerto de ~18%:** a maioria das operações dá stop; sequências de stops são normais.
- **Treino fraco:** em 2021–2023 o setup ganhou só ~10 pts por operação e não bateu o acaso; com custo de 25 pts já seria zero. Quase todo o lucro veio de 2024–2025.
- **Acerto de ~18%:** sequências longas de stops são normais neste setup.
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
<summary><b>Ficha completa de ADX da Manhã</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.841 | 1.841 | 1.841 |
| Operações por ano | 358 | 358 | 358 |
| Taxa de acerto | 18,1% | 18,1% | 18,1% |
| Payoff (ganho médio ÷ perda média) | 5,22 | 5,22 | 5,22 |
| Expectativa por operação (em R) | 0,125 | 0,125 | 0,125 |
| Fator de lucro | 1,15 | 1,15 | 1,15 |
| Pontos no período | 51.609 | 51.609 | 51.609 |
| Lucro com 1 contrato fixo | R\$ 10.322 | R\$ 10.322 | R\$ 10.322 |
| Capital final | R\$ 531.458 | R\$ 531.458 | R\$ 892.142 |
| Múltiplo do capital | 5,31× | 5,31× | 8,92× |
| Rentabilidade ao ano | +38,4% | +38,4% | +53,0% |
| Pior queda do período | -40,1% | -40,1% | -70,6% |
| Pior queda dentro de um ano | -37,3% | -37,3% | -64,7% |
| Cauda — pior em 1 de 20 anos | -53,3% | -53,3% | -79,9% |
| Maior tempo sem novo topo (dias) | 629 | 629 | 640 |
| Meses positivos | 63% | 63% | 63% |
| Sharpe | 0,93 | 0,93 | 0,91 |
| Sortino | 3,02 | 3,02 | 3,01 |
| Pregões para dobrar o capital | 810 | 810 | 375 |
| Contratos na 1ª operação | 28 | 28 | 56 |
| Maior lote | 119 | 119 | 493 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
