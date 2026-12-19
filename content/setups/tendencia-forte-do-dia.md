---
title: Tendência Forte do Dia
date: 2026-12-18
tags: [setup, win]
---

**Entra a favor do dia que já mostrou força: preço do lado certo das 3 médias, bem longe da abertura e uma vela confirmando.**

✅ aprovado · Mini índice (WIN) · gráfico de 15 minutos · sinais da 1ª vela do dia até 17h00

🎬 **Vídeo de origem:** [Arthur 777 – "encontrei uma coisa absurda nos testes"](https://youtu.be/N4CJ9Yv8To8) · testado de forma independente nos nossos dados em 18/12/2026 · página gerada em 18/12/2026 21:49 BRT · [voltar para todos os setups](./)

> [!success] Em resumo: R\$ 100.000 aplicados em nov/2021 viraram
> - **R\$ 712.113** arriscando **1% do capital** por operação (+46% ao ano · pior queda −26% · cauda −33%)
> - **R\$ 3.053.499** arriscando **2% do capital** por operação (+94% ao ano · pior queda −48% · cauda −57%)
>
> - **R\$ 184.268** CDI (sem operar nada) — +13% ao ano, praticamente sem queda
> - **R\$ 197.252** Ibovespa comprado e parado (BOVA11) — +14% ao ano, pior queda −21%
>
> Contratos **inteiros** (mínimo 1, teto de 2000), 15 pts de custo já descontados de cada operação, sem imposto. As duas últimas linhas são as alternativas a operar: o dinheiro parado na renda fixa e comprado no índice.
>
> [Por que o risco por operação é a decisão que mais importa](../entender/suavidade) · [a trilha completa do método](../entender/)

> [!example] Ao vivo: desde 27/10/2026 (dias que nenhum vídeo viu)
> **35 operações** · acerto 29% · **+0,09R por operação** (no teste 2024 →: +0,12R) · líquido +598 pts (R\$ 120 por contrato)
>
> *Com poucas operações o número ainda diz pouco — fica confiável depois de algumas dezenas.*

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital contra CDI e Ibovespa](setups/img/tendencia-forte-do-dia_curva.png)

## Como o setup funciona

| | 🟢 Compra | 🔴 Venda |
|---|---|---|
| **1. Tendência** | a vela **fecha acima** das médias exponenciais de 9, 50 e 200 períodos | a vela **fecha abaixo** das três médias |
| **2. Força do dia** | o fechamento está **pelo menos 0,36 ATR acima** da abertura do dia (≈ 1.044 pts hoje) | o fechamento está **pelo menos 0,36 ATR abaixo** da abertura do dia |
| **3. Gatilho** | a vela **fecha acima da máxima** da vela anterior | a vela **fecha abaixo da mínima** da vela anterior |
| **Entrada** | compra **a mercado** na abertura da vela seguinte | vende a mercado na abertura da vela seguinte |
| **Stop** | **0,15 ATR** abaixo da entrada (≈ 435 pts hoje) | 0,15 ATR acima da entrada |
| **Alvo** | **3,75 × o stop** = 0,56 ATR (≈ 1.631 pts hoje) | o mesmo, para baixo |
| **Fim do dia** | se não bateu stop nem alvo, zera às 18h20 | igual |

### Ficha técnica da versão publicada

*O quadro acima descreve as regras como o vídeo as apresenta. Esta ficha traz os números que valem na versão publicada (**ATR 0,36 / 0,15 / 3,75×**), a mesma que a bateria testou em 18/12/2026. Os valores em pontos usam o ATR de 2.900 pts e o preço de 168.005 do último dado (18/12/2026 18:31) e mudam todo dia.*

| Item | Na versão publicada |
|---|---|
| **Ativo e gráfico** | Mini índice (WIN) · velas de 15 minutos |
| **Lados operados** | compra e venda |
| **Dias da semana** | todos os pregões |
| **Velas de sinal** | das 9h00 às 16h59 (horário de abertura da vela) |
| **Stop** | 0,150 ATR · ≈ 435 pts hoje |
| **Alvo** | 0,562 ATR · ≈ 1.631 pts hoje (3,8× o stop) |
| **Break even** | não usa |
| **Stop móvel** | não usa |
| **Saída no tempo** | se não bateu stop nem alvo, zera às 18h20 |
| **Operações** | uma de cada vez, sem limite por dia |
| **Custo considerado** | 15 pts por operação, já descontados de todo resultado |

- **Versão principal (escolhida só pelo treino): ATR 0,36 / 0,15 / 3,75×** — stop 0,150 ATR · alvo 0,562 ATR (3,8× o stop); hoje ≈ 435 pts de stop e 1.631 pts de alvo.
- **ATR** = quanto o índice costuma andar num dia: a média da distância entre a máxima e a mínima dos últimos 14 pregões (hoje ≈ 2.900 pts). Usar múltiplos do ATR em vez de pontos fixos faz o setup acompanhar o mercado quando ele fica mais calmo ou mais agitado.
- **Quantas operações:** sem limite por dia, mas uma de cada vez — enquanto o dia continuar forte, o setup entra de novo depois que a operação anterior termina.
- **A ordem das médias entre si não importa**, só o preço estar do mesmo lado das três.
- **A ideia:** em dia de tendência forte, cada nova vela de força tende a ter continuação.
- **De onde veio:** o vídeo usa 700 / 400 / 1.500 pontos fixos. Aqui esses valores viraram múltiplos do ATR (testado em 26/10/2026), porque 700 pontos era 0,7% do índice em 2021 e hoje é menos da metade.
- **Testado pela bateria padrão** (a mesma para todos os setups): réplica do vídeo, pontos/% × ATR, vizinhança, peça por peça, custo e comparação com o acaso. Veredito por regras fixas, refeito toda sexta à noite com os dados novos.

### As versões testadas

| Versão | Regra | Acerto · payoff | Treino → teste (pts/op) | Ao ano (+ CDI) | Pior queda (+ CDI) |
|---|---|---|---|---|---|
| **ATR 0,36 / 0,15 / 3,75×** (principal) | stop 0,150 ATR · alvo 0,562 ATR (3,8× o stop) | 34% · 2,26 | +42,9 → +34,7 | +43,6% | −16,1% |
| **ATR ≈ 400/400** | stop 0,210 ATR · alvo 0,210 ATR (1,0× o stop) | 54% · 0,93 | +27,1 → +16,4 | +35,4% | −12,1% |
| **pontos fixos 400/400** | stop 400 · alvo 400 pts | 54% · 0,93 | +20,8 → +11,5 | +31,2% | −14,0% |

## Estatísticas da operação (1 contrato, em pontos)

Cada operação já desconta **15 pontos de custo** (corretagem, emolumentos e escorregão). R\$ = pontos × R\$ 0,20 por contrato. **Treino** = nov/2021 a dez/2023 · **Teste** = 2024 até hoje.

### Versão ATR 0,36 / 0,15 / 3,75×

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 715 | 1.069 | 1.784 |
| Operações por mês | 26,5 | 29,7 | 28,3 |
| Taxa de acerto | 36,1% | 33,1% | 34,3% |
| Bateram o alvo / o stop / zeraram no fim do dia | 11% / 60% / 28% | 15% / 62% / 22% | 14% / 61% / 25% |
| Stop típico | 286 pts | 283 pts | 284 pts |
| Ganho médio · perda média | +654 · −302 pts | +777 · −333 pts | +725 · −321 pts |
| Payoff (ganho médio ÷ perda média) | 2,16 | 2,33 | 2,26 |
| Fator de lucro (total ganho ÷ total perdido) | 1,22 | 1,16 | 1,18 |
| Resultado médio por operação | +42,9 pts (+57,9 sem custo) | +34,7 pts (+49,7 sem custo) | +38,0 pts (+53,0 sem custo) |
| **Lucro líquido** | **+30.673 pts · R\$ 6.135** | **+37.132 pts · R\$ 7.426** | **+67.804 pts · R\$ 13.561** |
| Pior queda (drawdown) | −5.615 pts · −R\$ 1.123 | −9.728 pts · −R\$ 1.946 | −9.728 pts · −R\$ 1.946 |
| Maior sequência de perdas | 14 seguidas | 14 seguidas | 14 seguidas |
| Compras: acerto · lucro | 38% · +16.206 pts | 34% · +28.177 pts | 36% · +44.383 pts |
| Vendas: acerto · lucro | 34% · +14.466 pts | 32% · +8.955 pts | 33% · +23.422 pts |

### Versão ATR ≈ 400/400

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 1.008 | 1.482 | 2.490 |
| Operações por mês | 37,3 | 41,2 | 39,5 |
| Taxa de acerto | 55,2% | 53,8% | 54,4% |
| Bateram o alvo / o stop / zeraram no fim do dia | 47% / 38% / 15% | 48% / 40% / 13% | 48% / 39% / 13% |
| Stop típico | 402 pts | 394 pts | 398 pts |
| Ganho médio · perda média | +371 · −395 pts | +401 · −433 pts | +389 · −418 pts |
| Payoff (ganho médio ÷ perda média) | 0,94 | 0,93 | 0,93 |
| Fator de lucro (total ganho ÷ total perdido) | 1,15 | 1,08 | 1,11 |
| Resultado médio por operação | +27,1 pts (+42,1 sem custo) | +16,4 pts (+31,4 sem custo) | +20,7 pts (+35,7 sem custo) |
| **Lucro líquido** | **+27.313 pts · R\$ 5.463** | **+24.309 pts · R\$ 4.862** | **+51.622 pts · R\$ 10.324** |
| Pior queda (drawdown) | −7.824 pts · −R\$ 1.565 | −8.871 pts · −R\$ 1.774 | −8.871 pts · −R\$ 1.774 |
| Maior sequência de perdas | 8 seguidas | 8 seguidas | 8 seguidas |
| Compras: acerto · lucro | 56% · +13.972 pts | 55% · +15.180 pts | 55% · +29.152 pts |
| Vendas: acerto · lucro | 54% · +13.340 pts | 53% · +9.129 pts | 54% · +22.469 pts |

### Versão pontos fixos 400/400

| | Treino | Teste | Total |
|---|---|---|---|
| Operações | 1.126 | 1.717 | 2.843 |
| Operações por mês | 41,7 | 47,7 | 45,1 |
| Taxa de acerto | 54,4% | 53,3% | 53,7% |
| Bateram o alvo / o stop / zeraram no fim do dia | 48% / 40% / 13% | 48% / 42% / 10% | 48% / 41% / 11% |
| Stop típico | 400 pts | 400 pts | 400 pts |
| Ganho médio · perda média | +357 · −381 pts | +361 · −388 pts | +359 · −385 pts |
| Payoff (ganho médio ÷ perda média) | 0,94 | 0,93 | 0,93 |
| Fator de lucro (total ganho ÷ total perdido) | 1,12 | 1,06 | 1,09 |
| Resultado médio por operação | +20,8 pts (+35,8 sem custo) | +11,5 pts (+26,5 sem custo) | +15,2 pts (+30,2 sem custo) |
| **Lucro líquido** | **+23.430 pts · R\$ 4.686** | **+19.665 pts · R\$ 3.933** | **+43.095 pts · R\$ 8.619** |
| Pior queda (drawdown) | −8.935 pts · −R\$ 1.787 | −11.495 pts · −R\$ 2.299 | −11.495 pts · −R\$ 2.299 |
| Maior sequência de perdas | 8 seguidas | 10 seguidas | 10 seguidas |
| Compras: acerto · lucro | 56% · +13.850 pts | 54% · +15.285 pts | 55% · +29.135 pts |
| Vendas: acerto · lucro | 53% · +9.580 pts | 53% · +4.380 pts | 53% · +13.960 pts |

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
| **ATR 0,36 / 0,15 / 3,75×** | **R\$ 63.009** · +43,6% | −16,1% | 22,6% · 1,18 | 60% · 61% | −11,6% · +16,6% |
| **ATR ≈ 400/400** | **R\$ 46.660** · +35,4% | −12,1% | 20,4% · 1,00 | 58% · 56% | −8,5% · +14,0% |
| **pontos fixos 400/400** | **R\$ 39.733** · +31,2% | −14,0% | 19,4% · 0,87 | 53% · 50% | −12,5% · +16,5% |
| **risco 1%** | **R\$ 133.593** · +66,5% | −23,6% | 32,7% · 1,35 | 60% · 61% | −13,6% · +22,4% |
| **pura** | **R\$ 34.147** · +27,3% | −17,7% | 22,6% · 0,65 | 55% · 55% | −12,2% · +15,4% |
| **CDI** | **R\$ 18.463** · +12,8% | 0,0% | 0,1% · — | — · 45% | +0,6% · +1,3% |
| **Ibovespa** | **R\$ 15.638** · +9,2% | −22,3% | 18,8% · −0,08 | 55% · — | −11,5% · +12,6% |

![Quedas](setups/img/tendencia-forte-do-dia_queda.png)

### Ano a ano

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **ATR 0,36 / 0,15 / 3,75×** | −1,7% | +56,1% | +48,9% | +21,6% | +31,6% | +72,4% | **+530,1%** (+43,6% · R\$ 63.009) |
| **ATR ≈ 400/400** | +0,3% | +71,6% | +24,8% | +27,8% | +20,8% | +40,7% | **+366,6%** (+35,4% · R\$ 46.660) |
| **pontos fixos 400/400** | −6,7% | +64,2% | +29,4% | +29,6% | +11,4% | +38,9% | **+297,3%** (+31,2% · R\$ 39.733) |
| **risco 1%** | −2,9% | +90,3% | +75,9% | +31,5% | +61,0% | +94,1% | **+1235,9%** (+66,5% · R\$ 133.593) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *CDI* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* | *risco 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

![Retorno por ano](setups/img/tendencia-forte-do-dia_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ATR 0,36 / 0,15 / 3,75× | risco 1% | CDI | Ibovespa |
> |---|---|---|---|---|
> | nov/2021 | −2,9% | −3,9% | +0,6% | −3,4% |
> | dez/2021 | +1,2% | +1,1% | +0,7% | +2,9% |
> | jan/2022 | −0,3% | −0,6% | +0,7% | +7,0% |
> | fev/2022 | −1,1% | −2,5% | +0,8% | +0,9% |
> | mar/2022 | +8,7% | +14,1% | +0,9% | +6,1% |
> | abr/2022 | +4,8% | +8,2% | +0,8% | −10,1% |
> | mai/2022 | −1,2% | −2,5% | +1,0% | +3,2% |
> | jun/2022 | +3,3% | +4,9% | +1,0% | −11,5% |
> | jul/2022 | −0,6% | −1,1% | +1,0% | +4,7% |
> | ago/2022 | +12,6% | +22,4% | +1,2% | +6,2% |
> | set/2022 | +8,3% | +11,7% | +1,1% | +0,5% |
> | out/2022 | +4,1% | +5,3% | +1,0% | +5,5% |
> | nov/2022 | +0,3% | +0,4% | +1,0% | −3,1% |
> | dez/2022 | +7,6% | +8,9% | +1,1% | −2,4% |
> | jan/2023 | +13,8% | +17,9% | +1,1% | +3,4% |
> | fev/2023 | +7,4% | +11,1% | +0,9% | −7,5% |
> | mar/2023 | +3,1% | +4,6% | +1,2% | −2,9% |
> | abr/2023 | −2,0% | −3,5% | +0,9% | +2,5% |
> | mai/2023 | −2,2% | −4,6% | +1,1% | +3,7% |
> | jun/2023 | +10,0% | +17,7% | +1,1% | +9,0% |
> | jul/2023 | +4,8% | +7,7% | +1,1% | +3,3% |
> | ago/2023 | +2,1% | +3,1% | +1,1% | −5,1% |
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
> | fev/2025 | +4,3% | +6,8% | +1,0% | −2,6% |
> | mar/2025 | +8,2% | +12,9% | +1,0% | +6,1% |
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
> | abr/2026 | +4,9% | +5,8% | +1,1% | −0,1% |
> | mai/2026 | −3,7% | −4,0% | +1,1% | −7,2% |
> | jun/2026 | −0,5% | −0,5% | +1,1% | −1,0% |
> | jul/2026 | +13,5% | +16,5% | +1,2% | +3,5% |
> | ago/2026 | +9,9% | +11,3% | +1,1% | −0,3% |
> | set/2026 | +4,2% | +5,0% | +1,1% | +5,0% |
> | out/2026 | +16,6% | +15,3% | +1,1% | −9,9% |
> | nov/2026 | +6,6% | +7,7% | +1,0% | +6,2% |
> | dez/2026 | −11,6% | −9,3% | +0,7% | −7,5% |
> | **Acumulado** | **+530,1%** | **+1235,9%** | **+84,6%** | **+56,4%** |
>
> *As outras versões aparecem no ano a ano acima; o mês a mês é da versão principal.*

### E se o capital por contrato for outro?

| Versão (+ CDI) | R\$ 5.000 por contrato | R\$ 10.000 por contrato | R\$ 20.000 por contrato | R\$ 40.000 por contrato |
|---|---|---|---|---|
| **ATR 0,36 / 0,15 / 3,75×** | +74% ao ano · queda −32% | +44% ao ano · queda −16% | +28% ao ano · queda −7% | +20% ao ano · queda −3% |
| **ATR ≈ 400/400** | +56% ao ano · queda −26% | +35% ao ano · queda −12% | +24% ao ano · queda −5% | +19% ao ano · queda −2% |
| **pontos fixos 400/400** | +47% ao ano · queda −32% | +31% ao ano · queda −14% | +22% ao ano · queda −6% | +18% ao ano · queda −3% |

*Referência: CDI +13% ao ano · Ibovespa +9% ao ano, pior queda −22%.*

## O que os testes mostraram

*Testes de robustez rodados em 18/12/2026.*

| Pergunta | Resposta |
|---|---|
| **Bate com o vídeo?** | Na versão do vídeo, sem custo, nossos dados deram 1784 operações, 35% de acerto e fator de lucro 1,26. O vídeo mostra: fator de lucro 1,19 (pontos fixos 700/400/400). |
| **Ganha do acaso?** | Entradas quaisquer nos mesmos horários ficam perto de zero; o setup faz +0,15R por operação no treino (p 0,002) e +0,12R no teste (p 0,001). |
| **É sorte de parâmetro?** | 8 de 9 combinações de stop × alvo deram lucro no treino **e** no teste (−0,00 a +0,17R por operação). |
| **Cada condição importa?** | COMPLETO (versão principal): +0,15 → +0,12R · sem as médias: +0,05 → +0,09R · sem a distância da abertura: +0,06 → −0,00R · sem fechar além da vela anterior: +0,14 → +0,09R (treino → teste). |
| **Pontos, % ou ATR?** | O treino escolheu **ATR**. |
| **E se o custo for maior?** | 15 pts: +0,15 → +0,12R · 25 pts: +0,12 → +0,09R · 30 pts: +0,10 → +0,07R (treino → teste). |

## Riscos e cuidados

- **Fases ruins:** a pior queda da versão ATR 0,36 / 0,15 / 3,75× foi de −R\$ 1.946 por contrato (começou em mai/2026, recuperada em jul/2026); 14 perdas seguidas aconteceram no período.
- **Mês a mês é quase cara ou coroa:** a versão ATR 0,36 / 0,15 / 3,75× + CDI ficou abaixo do CDI em 40% dos meses. O resultado aparece no ano.
- **Anos negativos:** 2021.
- **As compras carregam o setup:** compras +0,18R × vendas +0,09R por operação.
- **Acerto de ~35%:** a maioria das operações dá stop; sequências de stops são normais.
- **Escolha entre 36 combinações:** a versão principal foi a melhor do treino numa grade de 36; as vizinhas também funcionam, mas é normal ela render um pouco menos daqui para frente.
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
<summary><b>Ficha completa de Tendência Forte do Dia</b></summary>

| Medida | Risco dividido | Risco 1% | Risco 2% |
|---|---|---|---|
| Operações | 1.784 | 1.784 | 1.784 |
| Operações por ano | 347 | 347 | 347 |
| Taxa de acerto | 34,3% | 34,3% | 34,3% |
| Payoff (ganho médio ÷ perda média) | 2,30 | 2,30 | 2,30 |
| Expectativa por operação (em R) | 0,126 | 0,126 | 0,126 |
| Fator de lucro | 1,20 | 1,20 | 1,20 |
| Pontos no período | 67.804 | 67.804 | 67.804 |
| Lucro com 1 contrato fixo | R\$ 13.561 | R\$ 13.561 | R\$ 13.561 |
| Capital final | R\$ 712.113 | R\$ 712.113 | R\$ 3.053.499 |
| Múltiplo do capital | 7,12× | 7,12× | 30,53× |
| Rentabilidade ao ano | +46,5% | +46,5% | +94,4% |
| Pior queda do período | -26,0% | -26,0% | -48,0% |
| Pior queda dentro de um ano | -26,0% | -26,0% | -48,0% |
| Cauda — pior em 1 de 20 anos | -33,1% | -33,1% | -56,9% |
| Maior tempo sem novo topo (dias) | 312 | 312 | 315 |
| Meses positivos | 59% | 59% | 59% |
| Sharpe | 1,35 | 1,35 | 1,34 |
| Sortino | 3,40 | 3,40 | 3,43 |
| Pregões para dobrar o capital | 320 | 320 | 232 |
| Contratos na 1ª operação | 12 | 12 | 24 |
| Maior lote | 85 | 85 | 801 |
| Operações no teto de contratos | 0% | 0% | 0% |

</details>

<!-- FICHA-COMPLETA-FIM -->
