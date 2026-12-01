---
title: Carteira de setups
date: 2026-12-01
tags: [setup, carteira]
---

**O que acontece quando os setups aprovados são operados juntos? A carteira divide o capital igualmente entre eles e testa todas as combinações, sempre comparando com o CDI e com o Ibovespa comprado.**

*Página gerada em 01/12/2026 20:22 BRT · dados de 01/11/2021 a 01/12/2026 · [voltar para todos os setups](./)*

> [!success] Em resumo: com R\$ 10.000, operando os 17 setups juntos (capital dividido igualmente, capital no CDI)
> - **R\$ 41.323** (+33% ao ano · pior queda −12% · Sharpe 1,25)
> - CDI: **R\$ 18.341** (+13% ao ano) · Ibovespa: **R\$ 16.545** (+11% ao ano · pior queda −22%)
> - **Combinação recomendada (melhor equilíbrio entre retorno, queda e estabilidade): IFR de Tendência + Pullback na Média + Rompimento da Bollinger** — R\$ 39.102, +31% ao ano, pior queda −3%. **Arriscando 1% por operação: R\$ 1.152.081, +157% ao ano, pior queda −17%** (veja o tamanho de posição).
> - **Dobrando o risco (2% dividido em vez de 1%): R\$ 314.950, +98% ao ano, pior queda −11%** — contra +51% ao ano e queda −5% com 1%. O site continua recomendando 1%; o 2% está aí só para você ver os números.
> - **Ao vivo desde 27/10/2026** (dias que nenhum vídeo viu), a recomendada com 1% dividido: **+1,6%** em 24 pregões.

> [!warning] Leia antes
> Resultado passado, em backtest, não garante resultado futuro. É um estudo educacional, **não é recomendação de investimento**. Day trade com mini índice é alavancado: dá para perder mais do que o capital da conta.

![Curva de capital da carteira](setups/img/carteira_curva.png)

> [!tip] Esta curva usa contratos fracionários
> Ela é a régua certa para calibrar risco, e tem uma propriedade que convém saber: **nunca zera**, porque sempre sobra uma fração de contrato para arriscar. A conta que você executaria não tem essa saída, e o teto de contratos trava a posição bem antes do fim desta curva.
> 
> **[Veja as duas no mesmo eixo](lote-inteiro)** — com o capital final de cada uma e quantas operações bateram no teto.

## Ranking dos setups

Cada setup sozinho, na versão principal, com o capital no CDI.

**Nota de cada critério**

| Setup | Sharpe | Retorno ÷ queda | Dias no vermelho | Teste ÷ treino · meses > CDI | Correlação · op./mês |
|---|---|---|---|---|---|
| **1º** [IFR](ifr-de-tendencia) ·TEN | 1,52 | 2,9 | 69 d | 150% · 69% | 0,25 · 12,5 |
| **2º** [Bollinger](rompimento-da-bollinger) ·TEN | 1,64 | 2,1 | 84 d | 150% · 65% | 0,24 · 4,1 |
| **3º** [Donchian](donchian-com-medias) ·TEN | 1,36 | 2,2 | 188 d | 114% · 66% | 0,28 · 21,1 |
| **4º** [Pôr do sol](por-do-sol) ·POR | 1,29 | 0,7 | 328 d | 150% · 66% | −0,08 · 8,0 |
| **5º** [ADX](adx-da-manha) ·ADX | 1,10 | 1,4 | 198 d | 150% · 65% | 0,21 · 28,9 |
| **6º** [1ª vela 80](primeira-vela-80-min) ·VEL | 1,14 | 1,2 | 298 d | 150% · 63% | 0,16 · 7,7 |
| **7º** [MACD](macd-na-tendencia) ·TEN | 0,95 | 0,9 | 256 d | 150% · 65% | 0,28 · 14,5 |
| **8º** [Tendência](tendencia-forte-do-dia) ·TEN | 1,34 | 1,8 | 206 d | 95% · 60% | 0,31 · 28,1 |
| **9º** [GPS médias](gps-de-medias) ·TEN | 1,13 | 1,4 | 205 d | 72% · 65% | 0,25 · 19,8 |
| **10º** [Pullback](pullback-na-media) ·PUL | 1,19 | 1,8 | 204 d | 29% · 60% | −0,03 · 4,9 |
| **11º** [BB explosão](explosao-da-bollinger) ·TEN | 0,86 | 0,7 | 273 d | 150% · 58% | 0,28 · 19,3 |
| **12º** [Onda](vai-na-onda) ·OND | 0,83 | 0,7 | 471 d | 150% · 58% | 0,15 · 19,1 |
| **13º** [Extremos sem](extremos-da-semana-virada) ·EXT | 0,66 | 0,4 | 545 d | 150% · 61% | 0,19 · 9,4 |
| **14º** [VWAP](bandas-de-vwap) ·TEN | 0,49 | 0,2 | 511 d | 150% · 56% | 0,33 · 25,1 |
| **15º** [Quinta](primeira-vela-de-quinta) ·QUI | 0,77 | 0,4 | 199 d | 47% · 48% | −0,07 · 1,8 |
| **16º** [Fibo 50%](fibo-50-do-dia) ·FIB | 0,65 | 0,4 | 223 d | 30% · 53% | 0,19 · 3,6 |
| **17º** [Rompe 200](rompe-media-200) ·ROM | 0,40 | 0,2 | 207 d | 17% · 44% | 0,15 · 3,3 |

**Resultado: 1 contrato por R\$ 10 mil × arriscando 1% por operação**

| Setup | Ao ano (1 contrato) | Ao ano (risco 1%) | Pior queda (1 contrato) | Pior queda (risco 1%) | Ao vivo desde 27/10 |
|---|---|---|---|---|---|
| **1º** [IFR](ifr-de-tendencia) | +41% | **+64%** | −9% | **−11%** | 22 op · −0,24R |
| **2º** [Bollinger](rompimento-da-bollinger) | +26% | **+53%** | −6% | **−7%** | 2 op · +2,44R |
| **3º** [Donchian](donchian-com-medias) | +44% | **+86%** | −12% | **−24%** | 22 op · +0,89R |
| **4º** [Pôr do sol](por-do-sol) | +17% | **+20%** | −6% | **−3%** | 10 op · +0,33R |
| **5º** [ADX](adx-da-manha) | +40% | **+70%** | −17% | **−31%** | 35 op · +0,56R |
| **6º** [1ª vela 80](primeira-vela-80-min) | +33% | **+48%** | −16% | **−14%** | 10 op · +0,70R |
| **7º** [MACD](macd-na-tendencia) | +31% | **+40%** | −18% | **−11%** | 22 op · +0,14R |
| **8º** [Tendência](tendencia-forte-do-dia) | +49% | **+73%** | −18% | **−24%** | 22 op · +0,62R |
| **9º** [GPS médias](gps-de-medias) | +38% | **+70%** | −17% | **−23%** | 23 op · +0,99R |
| **10º** [Pullback](pullback-na-media) | +26% | **+32%** | −6% | **−9%** | 4 op · +0,49R |
| **11º** [BB explosão](explosao-da-bollinger) | +29% | **+43%** | −20% | **−33%** | 17 op · +1,45R |
| **12º** [Onda](vai-na-onda) | +34% | **+43%** | −26% | **−20%** | 20 op · +0,58R |
| **13º** [Extremos sem](extremos-da-semana-virada) | +25% | **+30%** | −28% | **−18%** | 9 op · −0,31R |
| **14º** [VWAP](bandas-de-vwap) | +21% | **+26%** | −31% | **−20%** | 30 op · −0,11R |
| **15º** [Quinta](primeira-vela-de-quinta) | +16% | **+18%** | −8% | **−3%** | 3 op · −0,36R |
| **16º** [Fibo 50%](fibo-50-do-dia) | +21% | **+17%** | −17% | **−3%** | 2 op · +0,20R |
| **17º** [Rompe 200](rompe-media-200) | +17% | **+20%** | −17% | **−10%** | 1 op · −1,02R |

- **IFR de Tendência:** entra na força medida pelo IFR · 10h–11h e 14h–16h
- **Rompimento da Bollinger:** rompimento da banda de Bollinger a favor da tendência · 10h15–11h e 14h–17h30
- **Donchian com Médias:** rompimento de canal a favor da tendência · 10h às 16h
- **Pôr do Sol (17h45):** scalp no fim do pregão, a favor do dia · 17h50 às 18h10
- **ADX da Manhã:** pega o começo da tendência (ADX subindo), stop curto · 10h–11h
- **Primeira Vela de 80 Minutos:** força da primeira vela do dia, alvo longo com stop móvel · entra 10h20
- **MACD na Tendência:** tendência do dia confirmada pelo MACD, com break even · 9h–11h30 e 14h–16h
- **Tendência Forte do Dia:** segue a tendência já formada (rompimento longe da abertura) · o dia todo, até 17h
- **GPS de Médias:** tendência com alvo longo e stop curto · 10h–11h e 14h–16h
- **Pullback na Média:** entra na volta da correção até a média · 10h30–12h30 e 14h45–15h45
- **Explosão da Bollinger:** rompimento de volatilidade a favor da tendência · 10h às 16h (zera às 17h)
- **Vai na Onda:** segue o fluxo: 3 velas a favor renovando o extremo do dia com volume · 9h45–16h
- **Extremos da Semana (virada de mão):** rompimento dos extremos da semana com reversão no stop · abertura até 15h (ordens); posição zera às 18h20
- **Bandas de VWAP:** rompimento da banda de VWAP a favor da média de 200 · 10h às 16h
- **Primeira Vela de Quinta:** rompimento da primeira vela do dia (dia da semana escolhido) · 9h15
- **Pullback no 50% do dia:** pullback na metade do range do dia, a favor da tendência · 10h às 11h30
- **Rompimento da Média de 200:** rompimento de média longa com alvo longo · 9h às 16h

*Correlação = com os outros setups (baixa é bom para a carteira). Como o ranking é feito: cada setup ganha uma posição em 4 critérios — **Sharpe** (retorno acima do CDI por oscilação), **retorno acima do CDI ÷ pior queda** (quanto rende para cada 1% de queda que você aguenta), **teste ÷ treino** (quanto do resultado por operação de 2021–2023 se manteve em 2024 em diante; 100% = manteve tudo) e **meses acima do CDI**. Vale a média das 4 posições. Correlação baixa com os outros é bom para a carteira, mas não entra na nota de cada setup.*

### Taxa de acerto, payoff e expectativa

As 5 melhores combinações e cada setup, vistos por operação em vez de por ano. [Ver todas as operações, uma a uma](operacoes).

| | Operações · acerto | Ganho · perda média | Payoff | Expectativa (pts · R) | Lucro total (pts · R\$) |
|---|---|---|---|---|---|
| ⭐ **Recomendada** (IFR + Pullback + Bollinger) | 1358 · 34,4% | +758 · 268 pts | 2,83 | **84,9 pts** · +0,33 R | 115.324 pts · R\$ 23.065 |
| **2ª** (Pullback + Bollinger) | 568 · 37,5% | +686 · 253 pts | 2,71 | **99,2 pts** · +0,43 R | 56.323 pts · R\$ 11.265 |
| **3ª** (IFR + Pullback + Rompe 200 + Bollinger) | 1564 · 35,0% | +763 · 288 pts | 2,65 | **79,6 pts** · +0,31 R | 124.533 pts · R\$ 24.907 |
| **4ª** (Fibo 50% + IFR + Pullback + Bollinger) | 1585 · 35,5% | +776 · 294 pts | 2,64 | **85,3 pts** · +0,30 R | 135.217 pts · R\$ 27.043 |
| **5ª** (Fibo 50% + Pullback + Bollinger) | 795 · 38,7% | +741 · 312 pts | 2,37 | **95,9 pts** · +0,33 R | 76.216 pts · R\$ 15.243 |
| [ADX](adx-da-manha) | 1820 · 18,4% | +1.129 · 214 pts | 5,27 | **32,4 pts** · +0,14 R | 58.943 pts · R\$ 11.789 |
| [VWAP](bandas-de-vwap) | 1581 · 25,1% | +718 · 222 pts | 3,24 | **14,1 pts** · +0,04 R | 22.323 pts · R\$ 4.465 |
| [Donchian](donchian-com-medias) | 1332 · 19,7% | +1.042 · 195 pts | 5,34 | **49,3 pts** · +0,22 R | 65.606 pts · R\$ 13.121 |
| [BB explosão](explosao-da-bollinger) | 1218 · 26,1% | +753 · 225 pts | 3,35 | **30,3 pts** · +0,12 R | 36.911 pts · R\$ 7.382 |
| [Extremos sem](extremos-da-semana-virada) | 594 · 35,5% | +948 · 444 pts | 2,13 | **50,4 pts** · +0,14 R | 29.911 pts · R\$ 5.982 |
| [Fibo 50%](fibo-50-do-dia) | 227 · 41,9% | +865 · 472 pts | 1,83 | **87,6 pts** · +0,08 R | 19.893 pts · R\$ 3.979 |
| [GPS médias](gps-de-medias) | 1245 · 23,1% | +956 · 228 pts | 4,19 | **44,9 pts** · +0,20 R | 55.900 pts · R\$ 11.180 |
| [IFR](ifr-de-tendencia) | 790 · 32,2% | +818 · 277 pts | 2,95 | **74,7 pts** · +0,26 R | 59.001 pts · R\$ 11.800 |
| [MACD](macd-na-tendencia) | 916 · 22,1% | +1.007 · 227 pts | 4,45 | **45,6 pts** · +0,13 R | 41.773 pts · R\$ 8.355 |
| [Pôr do sol](por-do-sol) | 507 · 53,6% | +124 · 101 pts | 1,23 | **19,6 pts** · +0,07 R | 9.929 pts · R\$ 1.986 |
| [1ª vela 80](primeira-vela-80-min) | 482 · 21,6% | +1.384 · 263 pts | 5,26 | **92,3 pts** · +0,31 R | 44.476 pts · R\$ 8.895 |
| [Quinta](primeira-vela-de-quinta) | 111 · 63,1% | +398 · 481 pts | 0,83 | **73,5 pts** · +0,21 R | 8.161 pts · R\$ 1.632 |
| [Pullback](pullback-na-media) | 307 · 38,1% | +731 · 303 pts | 2,42 | **91,3 pts** · +0,28 R | 28.029 pts · R\$ 5.606 |
| [Rompe 200](rompe-media-200) | 206 · 38,8% | +793 · 431 pts | 1,84 | **44,7 pts** · +0,16 R | 9.208 pts · R\$ 1.842 |
| [Bollinger](rompimento-da-bollinger) | 261 · 36,8% | +632 · 196 pts | 3,22 | **108,4 pts** · +0,61 R | 28.294 pts · R\$ 5.659 |
| [Tendência](tendencia-forte-do-dia) | 1773 · 34,6% | +728 · 319 pts | 2,28 | **43,2 pts** · +0,14 R | 76.563 pts · R\$ 15.313 |
| [Onda](vai-na-onda) | 1202 · 35,5% | +900 · 432 pts | 2,08 | **41,2 pts** · +0,11 R | 49.526 pts · R\$ 9.905 |
| Todos os 17 juntos | 14572 · 28,4% | +819 · 263 pts | 3,11 | **44,2 pts** · +0,16 R | 644.446 pts · R\$ 128.889 |

*Taxa de acerto = operações no lucro ÷ total. Payoff = ganho médio ÷ perda média. **Expectativa matemática** = quanto a operação rende em média (acerto × ganho médio − erro × perda média); em **R** é o mesmo em múltiplos do risco (stop + custo), que é o que o tamanho de 1% usa. Lucro total em pontos, já com o custo de 15 pontos por operação.*

## Qual combinação escolher

Não existe uma única "melhor": depende de quanto de queda você aguenta. As três de cima respondem a três perguntas diferentes — e vale reparar que a de maior retorno costuma ser a de maior queda, porque é a mesma coisa vista de dois lados.

| Perfil | Combinação | **⭐ 1% por setup: ao ano · queda** | ⭐ 1% dividido: ao ano · queda | 1 contrato: ao ano · queda | Sharpe treino → teste |
|---|---|---|---|---|---|
| ⭐ **Equilíbrio** (recomendada) | IFR + Pullback + Bollinger | **+157% · −17,1%** | +51% · −5,1% | +31% · −2,6% | 2,34 → 2,03 |
| 📈 Maior retorno | Tendência | **+73% · −23,6%** | +73% · −23,6% | +49% · −16,1% | 1,58 → 1,23 |
| 🛡️ Menor queda | Pôr do sol + Pullback + Bollinger | **+91% · −9,1%** | +35% · −2,5% | +23% · −1,6% | 2,30 → 1,98 |

*R\$ 10 mil viraram, na recomendada: R\$ 39.102 com 1 contrato por R\$ 10 mil · R\$ 79.321 com 1% dividido entre os setups · **R\$ 1.152.081 arriscando 1% por setup**. Nomes: Tendência = Tendência Forte do Dia · ADX = ADX da Manhã · IFR = IFR de Tendência · Pullback = Pullback na Média · VWAP = Bandas de VWAP · Donchian = Donchian com Médias · BB explosão = Explosão da Bollinger · Extremos sem = Extremos da Semana (virada de mão) · Fibo 50% = Pullback no 50% do dia · GPS médias = GPS de Médias · MACD = MACD na Tendência · Pôr do sol = Pôr do Sol (17h45) · 1ª vela 80 = Primeira Vela de 80 Minutos · Quinta = Primeira Vela de Quinta · Rompe 200 = Rompimento da Média de 200 · Bollinger = Rompimento da Bollinger · Onda = Vai na Onda.*

### As 5 melhores combinações, lado a lado

A recomendada é a 1ª, mas a diferença para as outras quatro costuma ser pequena, e o que separa uma da outra quase nunca é o retorno. Esta tabela existe para você poder discordar da nota com dados na mão: se duas rendem praticamente o mesmo e uma delas tem metade da pior queda, metade da sequência de perdas e mais margem por operação, é ela que vale a pena — e aumentar um pouco a posição recupera a diferença de retorno com folga. O contrário não funciona: não existe como diminuir a queda de uma carteira ruim sem diminuir o retorno junto.

| | 1ª ⭐ | 2ª | 3ª | 4ª | 5ª |
|---|---|---|---|---|---|
| **Setups** | IFR ·TEN + Pullback ·PUL + Bollinger ·TEN | Pullback ·PUL + Bollinger ·TEN | IFR ·TEN + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Bollinger ·TEN | Fibo 50% ·FIB + Pullback ·PUL + Bollinger ·TEN |
| **Nota de sobrevivência** (0 a 10) | **7,34** | **7,04** | **6,97** | **6,74** | **6,71** |
| ├ retorno ÷ queda (treino) · peso 2 | 7,0 · nota 7,0 | 5,7 · nota 5,7 | 5,9 · nota 5,9 | 6,0 · nota 6,0 | 5,1 · nota 5,1 |
| ├ expectativa por operação (treino) · peso 2 | +0,32 R · nota 6,4 | +0,44 R · nota 8,9 | +0,31 R · nota 6,2 | +0,29 R · nota 5,8 | +0,35 R · nota 7,0 |
| ├ dias no vermelho (treino) · peso 1 | 34 d · nota 8,6 | 57 d · nota 6,3 | 34 d · nota 8,6 | 37 d · nota 8,3 | 38 d · nota 8,2 |
| └ pior 60 dias (treino) · peso 1 | −1,4% · nota 8,6 | −3,1% · nota 6,9 | −0,9% · nota 9,1 | −1,4% · nota 8,6 | −2,1% · nota 7,9 |
| **Queda de 1 em 20** · 1% dividido (o tamanho recomendado) | **−12%** | **−13%** | **−10%** | **−9%** | **−9%** |
| **Queda de 1 em 20** · 1% por operação (o corte) | **−32%** | **−24%** | **−34%** | **−34%** | **−24%** |
| Operações · acerto | 1.358 · 34,4% | 568 · 37,5% | 1.564 · 35,0% | 1.585 · 35,5% | 795 · 38,7% |
| Ganho médio · perda média | +758 · −268 pts | +686 · −253 pts | +763 · −288 pts | +776 · −294 pts | +741 · −312 pts |
| Payoff · fator de lucro | 2,83 · 1,48 | 2,71 · 1,63 | 2,65 · 1,43 | 2,64 · 1,45 | 2,37 · 1,50 |
| **Expectativa** (pts · R) | **84,9 pts · +0,33 R** | **99,2 pts · +0,43 R** | **79,6 pts · +0,31 R** | **85,3 pts · +0,30 R** | **95,9 pts · +0,33 R** |
| Maior sequência de perdas | 15 seguidas | 10 seguidas | 13 seguidas | 19 seguidas | 12 seguidas |
| **Lucro** (pts · R\$, 1 contrato) | **115.324 · R\$ 23.065** | **56.323 · R\$ 11.265** | **124.533 · R\$ 24.907** | **135.217 · R\$ 27.043** | **76.216 · R\$ 15.243** |
| Pior queda em pontos (1 contrato) | −7.326 pts · −R\$ 1.465 | −3.439 pts · −R\$ 688 | −10.610 pts · −R\$ 2.122 | −11.493 pts · −R\$ 2.299 | −9.021 pts · −R\$ 1.804 |
| **1% dividido:** ao ano · queda | **+51% · −5,1%** | **+43% · −4,0%** | **+43% · −4,5%** | **+42% · −3,7%** | **+34% · −3,1%** |
| 1% por setup: ao ano · queda | +157% · −17,1% | +79% · −8,6% | +170% · −21,4% | +164% · −19,4% | +85% · −10,4% |
| 1 contrato: ao ano · queda | +31% · −2,6% | +26% · −2,1% | +27% · −3,1% | +29% · −3,7% | +25% · −3,0% |
| Tempo abaixo do topo (1% dividido) | 43 pregões | 68 pregões | 45 pregões | 47 pregões | 60 pregões |
| Pior 60 dias (período todo) | +0,7% | −1,1% | +0,5% | +0,4% | −0,7% |
| Sharpe: treino → teste | 2,34 → 2,03 | 2,24 → 1,67 | 2,29 → 1,77 | 2,43 → 1,72 | 2,40 → 1,24 |
| Sharpe · risco/retorno (período todo) | 2,14 · 7,0 | 1,92 · 6,2 | 1,96 · 4,7 | 1,98 · 4,3 | 1,68 · 3,9 |
| Pior ano · correlação média | +22% · 0,01 | +17% · −0,14 | +19% · 0,12 | +20% · 0,10 | +16% · 0,02 |
| **R\$ 10.000 viraram** (1% dividido) | **R\$ 79.321** | **R\$ 60.509** | **R\$ 60.001** | **R\$ 57.758** | **R\$ 43.256** |

*Referência no mesmo período: CDI +13% ao ano · Ibovespa comprado +11% ao ano com pior queda −22%. **Expectativa** = quanto cada operação rende em média (acerto × ganho médio − erro × perda média); em **R** é o mesmo em múltiplos do risco (stop + custo). **Risco/retorno** = retorno acima do CDI ÷ pior queda, no período todo. **Tempo abaixo do topo** = o maior número de pregões seguidos sem recuperar o valor mais alto já atingido — é o que de fato cansa quem opera. Operações, payoff, expectativa e lucro são das operações dos setups da combinação, com 15 pts de custo; as linhas de ao ano e queda usam o capital no CDI.*

> [!info]- Quando a carteira recomendada mudou (clique para abrir)
> | Desde | Combinação | Setups | Nota | Medida pelo critério |
> |---|---|---|---|---|
> | 07/11/2026 | IFR + Pullback + Bollinger | 3 | 7,34 | 4 medidas · eficiência e margem com peso 2 |
> | 07/11/2026 | Extremos sem + IFR + Pullback + Bollinger + Tendência | 5 | 7,42 | 3 medidas em escala fixa (sem expectativa nem ruína) |
> | 06/11/2026 | IFR + Pullback + Bollinger | 3 | — | posição no ranking das combinações |
>
> *Cada nota foi medida pelo critério em vigor naquele dia, por isso linhas de critérios diferentes não se comparam diretamente: a carteira de 5 setups, que valia 7,42 pela régua de três medidas, vale 6,40 pela de quatro — foi justamente por isso que ela deixou de ser a recomendada.*
>
> *A recomendada só troca quando os números dela mudam. Antes de 07/11/2026 a nota era a média das POSIÇÕES no ranking das combinações, então ela podia trocar sozinha quando um setup novo era aprovado e milhares de combinações entravam no conjunto — foi o que aconteceu naquele dia, ao aprovar o 17º setup (as combinações passaram de 6.884 para 9.401). Com a nota em escala fixa isso não acontece mais.*

### Quanto risco cada uma carrega

A tabela acima mostra cada combinação no tamanho de posição dela. Esta aqui nivela todas no **mesmo risco por operação** — 1% do capital em cada entrada — e pergunta uma coisa só: com o mesmo risco, qual é a que mais machuca quando a sorte vira? É a tabela para olhar quem carrega risco de ruína, e não quem rendeu mais.

| # | Combinação | Ao ano · R\$ 10.000 viram | Pior queda real · dias no vermelho | Sorteio: típica · 1 em 20 | Pior sequência |
|---|---|---|---|---|---|
| 1 | IFR ·TEN + Pullback ·PUL + Bollinger ·TEN ⭐ | +157% · R\$ 1.152.081 | −17,1% · 59 d | −22% · **−32%** | 15 seguidas |
| 2 | Pullback ·PUL + Bollinger ·TEN | +79% · R\$ 187.462 | −8,6% · 68 d | −16% · **−24%** | 10 seguidas |
| 3 | IFR ·TEN + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | +170% · R\$ 1.492.143 | −21,4% · 68 d | −23% · **−34%** | 13 seguidas |
| 4 | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Bollinger ·TEN | +164% · R\$ 1.327.379 | −19,4% · 61 d | −22% · **−34%** | 19 seguidas |
| 5 | Fibo 50% ·FIB + Pullback ·PUL + Bollinger ·TEN | +85% · R\$ 219.067 | −10,4% · 70 d | −16% · **−24%** | 12 seguidas |
| 6 | Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | +90% · R\$ 249.472 | −16,3% · 78 d | −18% · **−27%** | 13 seguidas |
| 7 | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Bollinger ·TEN | +173% · R\$ 1.579.939 | −17,2% · 59 d | −22% · **−31%** | 14 seguidas |
| 8 | IFR ·TEN + Pullback ·PUL + Rompe 200 ·ROM | +103% · R\$ 351.349 | −15,3% · 102 d | −25% · **−37%** | 15 seguidas |
| 9 | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | +178% · R\$ 1.713.923 | −23,7% · 68 d | −23% · **−33%** | 15 seguidas |
| 10 | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | +188% · R\$ 2.041.933 | −21,5% · 61 d | −22% · **−33%** | 14 seguidas |
| 11 | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | +206% · R\$ 2.779.360 | −25,1% · 60 d | −27% · **−39%** | 19 seguidas |
| 12 | Pullback ·PUL + Rompe 200 ·ROM | +40% · R\$ 54.973 | −19,7% · 108 d | −18% · **−29%** | 17 seguidas |
| 13 | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Bollinger ·TEN | +206% · R\$ 2.781.542 | −25,7% · 61 d | −24% · **−34%** | 20 seguidas |
| 14 | IFR ·TEN + Bollinger ·TEN | +119% · R\$ 521.847 | −16,6% · 61 d | −21% · **−32%** | 20 seguidas |
| 15 | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | +221% · R\$ 3.539.170 | −29,7% · 68 d | −25% · **−36%** | 20 seguidas |
| 16 | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Rompe 200 ·ROM | +109% · R\$ 405.886 | −17,4% · 110 d | −24% · **−36%** | 20 seguidas |
| 17 | Fibo 50% ·FIB + IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Bollinger ·TEN | +181% · R\$ 1.820.274 | −19,5% · 61 d | −21% · **−32%** | 15 seguidas |
| 18 | IFR ·TEN + Pullback ·PUL | +92% · R\$ 269.705 | −12,9% · 72 d | −23% · **−34%** | 11 seguidas |
| 19 | Fibo 50% ·FIB + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | +95% · R\$ 290.612 | −16,3% · 84 d | −18% · **−27%** | 13 seguidas |
| 20 | Pôr do sol ·POR + Pullback ·PUL + Bollinger ·TEN | +91% · R\$ 258.926 | −9,1% · 68 d | −15% · **−23%** | 10 seguidas |

*Todas as linhas arriscam **1% do capital em cada operação**. em cada setup — não é o tamanho recomendado (que é 1% dividido entre os setups da carteira). e sim o nivelamento que torna o risco comparável: com o mesmo risco por operação. carteira com mais setups fica com mais risco aberto ao mesmo tempo. e é isso que a coluna de queda mostra. **Pior queda real** = o que de fato aconteceu. que foi um sorteio só. **Sorteio** = as mesmas operações em outra ordem. 1.000 vezes: a típica é a mediana e a de 1 em 20 é o percentil 5 — de cada 20 histórias. uma foi pior que aquilo. **Dimensione pela coluna de 1 em 20**. não pela queda real. **Pior sequência** = o maior número de operações perdedoras seguidas.*


**1% × 2% do capital: o que muda**

| Risco total | Por operação | Ao ano | Pior queda | Dias no vermelho | Pior 60 dias | R\$ 10.000 viraram |
|---|---|---|---|---|---|---|
| **1% (recomendado)** | 0,33% | +51% | −5% | 43 d | +1% | R\$ 79.321 |
| 2% (o dobro) | 0,67% | +98% | −11% | 55 d | −2% | R\$ 314.950 |

*Dobrar o risco quase dobra o retorno e quase dobra a queda, mas **não encurta o tempo no vermelho** — esse depende da sequência de acertos e erros, não do tamanho. A validação andando para frente (recalibrando de 6 em 6 meses só com o passado) indicou que esta carteira suporta algo perto de 2%, mas com apenas 7 semestres fora da amostra e nenhum estouro observado a amostra é pequena: zero estouros em 3,5 anos é compatível com uma chance real bem maior que zero. Por isso a recomendação segue 1%.*
### Por que a recomendada é IFR + Pullback + Bollinger

Ela tirou a maior **nota de sobrevivência**: 7,34 de 10, contra 7,04 da segunda colocada (Pullback + Bollinger). O que isso quer dizer, medida por medida, tudo no treino (até 2023) e sem o CDI na conta de risco — o CDI pinga todo dia, preenche as quedas pequenas e esconde a diferença entre as carteiras:

- **Eficiência:** rende 7,0 vezes ao ano o tamanho da sua pior queda. É a medida que impede uma carteira de ganhar a disputa rendendo um pouco mais e arriscando muito mais — diferença de retorno se resolve com o tamanho da posição, diferença de queda não.
- **Margem:** cada operação rende em média +0,32 R, ou seja, 32% do que arrisca. É a gordura entre o setup e o zero: com margem curta, um custo um pouco maior ou um ano mais fraco já viram prejuízo.
- **Sequência:** passou no máximo 34 pregões seguidos abaixo do topo anterior, e o pior trimestre de toda a série custou −1,4%.
- **Má sorte normal:** em 1.000 histórias alternativas — as mesmas operações em outra ordem — a queda que aparece em 1 de cada 20 é de −12% no tamanho recomendado. e de −32% se cada operação arriscar 1% sozinha. É por esses números que se dimensiona a posição. não pela queda que de fato aconteceu.
- **Fora do treino**, em dados que não participaram de escolha nenhuma, ela entregou +52% ao ano com 1% dividido (Sharpe 2,03).

A correlação média entre os setups dela é 0,01: eles ganham e perdem em momentos diferentes, e é isso que segura a queda. Acrescentar qualquer um dos outros 14 setups aprovados piora a nota dela — a tabela das combinações mostra onde cada mistura fica. A recomendação considera só combinações de **2 ou mais setups**: diversificar protege contra um setup que pare de funcionar, coisa que o backtest não consegue prever. Setups que dependem de um **dia da semana escolhido pelo autor do vídeo** (1ª vela 80, Quinta) ficam fora dos três perfis até os dados novos confirmarem — eles aparecem na tabela abaixo, com ⚠️, mas não são recomendados.

> [!info]- O que cada medida de risco quer dizer (clique para abrir)
> Todas olham a mesma carteira por ângulos diferentes, e nenhuma sozinha conta a história.
> - **Pior queda (drawdown):** a maior distância entre o ponto mais alto que o capital já atingiu e o fundo que veio depois. É o pior momento que alguém teria atravessado seguindo a carteira — e é por ela que se escolhe o tamanho da posição.
> - **Dias no vermelho:** quantos pregões seguidos a carteira passou **abaixo** daquele topo anterior antes de recuperá-lo. Duas carteiras podem cair os mesmos 5%: uma recupera em duas semanas, a outra leva seis meses. A segunda é muito mais difícil de aguentar.
> - **Pior janela de 60 dias:** o resultado somado dos 60 pregões seguidos mais feios de toda a série, caiam onde caírem no calendário — não são os últimos 60 dias. Responde "qual foi o pior trimestre que isso já deu?".
> - **Expectativa por operação (R):** quanto cada operação rende, em média, em múltiplos do que ela arrisca (stop mais custo). +0,30 R quer dizer que, repetida muitas vezes, cada operação devolve 30% do risco que correu. É a margem que separa o setup do zero a zero.
> - **Retorno ÷ queda:** quanto a carteira rende por ano para cada 1% de queda que exige. É a medida de eficiência: render mais arriscando mais não é mérito, porque qualquer um faz isso aumentando a posição.
> - **Queda de 1 história em 20:** a pior queda no percentil 5 de milhares de reembaralhamentos dos mesmos dias. A ordem real foi um sorteio só; esta coluna mostra o azar que chega uma vez em vinte, e é o número pelo qual se deve planejar.
> - **Sharpe:** retorno acima do CDI dividido pela oscilação. Útil, mas trata oscilação para cima e para baixo como a mesma coisa, e não enxerga sequência — por isso deixou de ser o critério de escolha.

## Todas as combinações

Cada linha divide R\$ 10.000 igualmente entre os setups da combinação (1 contrato para cada R\$ 10.000 dentro de cada setup), com o capital aplicado no CDI. A ordem é a **nota de sobrevivência**, de 0 a 10.

A pergunta que a nota tenta responder não é *qual rendeu mais*. É **qual tem mais chance de ainda estar de pé daqui a alguns anos** — porque o que tira alguém do jogo não é um dia ruim, é uma sequência ruim, e porque uma carteira que rende o mesmo arriscando o dobro não é equivalente: é pior. Quatro medidas, todas calculadas **só no treino** (até 2023) e **sem o CDI** na conta de risco, cada uma numa régua fixa:

| Medida | Peso | Nota 0 | Nota 10 | Para que serve |
|---|---|---|---|---|
| **Retorno ÷ pior queda** | 2 | 0,0× | 10,0× | **eficiência**: quanto rende por ano para cada 1% de queda que você precisa aguentar. Render 30% caindo 3% é melhor do que render 40% caindo 10% — e o tamanho da posição resolve a diferença de retorno, o de queda não |
| **Expectativa por operação** | 2 | +0,00 R | +0,50 R | **margem**: quanto cada operação rende, em média, em múltiplos do que ela arrisca. É a gordura que separa o setup do zero — com pouca margem, um aumento de custo ou uma piora discreta já viram prejuízo |
| Dias seguidos no vermelho | 1 | 120 pregões | 20 pregões | **sequência**: o maior tempo que a carteira passou abaixo do seu melhor momento sem recuperar. É o que cansa e faz desistir |
| Pior janela de 60 pregões | 1 | −10% | 0% | **o pior trimestre**: o resultado acumulado dos 60 pregões seguidos mais feios de toda a série, caiam onde caírem no calendário |

**Por que eficiência e margem pesam o dobro.** Entre as carteiras boas, as duas últimas medidas são quase iguais: todas passam de 34 a 44 pregões no vermelho e perdem de 0,3% a 1,4% no pior trimestre. Com peso igual, uma diferença de um ponto percentual num trimestre específico de 2011 — que é ruído, não qualidade — decidia a carteira sozinha. Foi o que aconteceu em 07/11/2026: a carteira eleita perdia da segunda colocada em sete das nove medidas e ganhou só por essa. As duas primeiras, ao contrário, separam de verdade.

**E há um corte antes da nota.** Entre as 40 melhores. cada uma passa por 1.000 histórias alternativas — as mesmas operações. reembaralhadas — e quem perde mais que −40% em 1 de cada 20 dessas histórias fica fora da recomendação. por melhor que seja a média. Esse teste é feito com **1% em cada operação**. e não com o 1% dividido do tamanho recomendado: dividido. todas as candidatas ficam entre −9% e −13% e o corte não separaria nada; nivelando por operação. a diferença entre elas aparece inteira. A ordem real dos acontecimentos foi um sorteio só. e planejar com ela é planejar com a sorte que se teve.

A régua é **fixa**: a nota de uma combinação não depende de quais outras existem, então a recomendada só troca quando os números dela mudam. Até 06/11/2026 a nota era a média das *posições* no ranking, e bastava um setup novo ser aprovado — trazendo milhares de combinações para o conjunto — para a recomendada mudar sem que nada nela tivesse piorado.

Das **9.401** combinações possíveis. a tabela mostra as **30 melhores**.

| # · nota | Combinação | **⭐ 1% por setup: ao ano · queda** | ⭐ 1% dividido: ao ano · queda | Sobrevivência no treino: ret÷queda · dias no vermelho · pior 60 d | Pior ano · correlação |
|---|---|---|---|---|---|
| 1 · **7,50** | Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+87% · −8,2%** | +34% · −2,4% | 7,0 · 57 d · −1,8% | +17% · −0,04 |
| 2 · **7,47** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+169% · −17,1%** | +42% · −3,5% | 7,2 · 34 d · −0,8% | +20% · −0,01 |
| 3 · **7,34** | IFR ·TEN + Pullback ·PUL + Bollinger ·TEN ⭐ | **+157% · −17,1%** | +51% · −5,1% | 7,0 · 34 d · −1,4% | +22% · 0,01 |
| 4 · **7,08** | Quinta ·QUI + Pullback ·PUL + Rompe 200 ·ROM ⚠️ | **+47% · −19,8%** | +24% · −6,2% | 5,0 · 36 d · −0,5% | +13% · 0,10 |
| 5 · **7,04** | Pullback ·PUL + Bollinger ·TEN | **+79% · −8,6%** | +43% · −4,0% | 5,7 · 57 d · −3,1% | +17% · −0,14 |
| 6 · **7,01** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN ⚠️ | **+183% · −21,4%** | +38% · −3,0% | 6,1 · 34 d · −0,9% | +18% · 0,07 |
| 7 · **6,97** | IFR ·TEN + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | **+170% · −21,4%** | +43% · −4,5% | 5,9 · 34 d · −0,9% | +19% · 0,12 |
| 8 · **6,88** | Fibo 50% ·FIB + IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+176% · −19,4%** | +37% · −2,8% | 6,2 · 37 d · −1,0% | +19% · 0,06 |
| 9 · **6,87** | Fibo 50% ·FIB + Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+93% · −10,5%** | +30% · −2,2% | 5,5 · 38 d · −1,6% | +16% · 0,03 |
| 10 · **6,87** | IFR ·TEN + 1ª vela 80 ·VEL + Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+243% · −20,5%** | +44% · −3,3% | 6,7 · 40 d · −1,0% | +23% · −0,00 |
| 11 · **6,83** | IFR ·TEN + Pôr do sol ·POR + Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+186% · −17,3%** | +38% · −2,5% | 7,0 · 39 d · −0,9% | +20% · −0,01 |
| 12 · **6,81** | GPS médias ·TEN + IFR ·TEN + Quinta ·QUI + Pullback ·PUL ⚠️ | **+183% · −28,0%** | +47% · −5,6% | 6,9 · 39 d · −1,8% | +20% · 0,00 |
| 13 · **6,80** | Quinta ·QUI + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN ⚠️ | **+98% · −16,5%** | +31% · −3,3% | 5,4 · 53 d · −1,6% | +15% · 0,04 |
| 14 · **6,74** | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Bollinger ·TEN | **+164% · −19,4%** | +42% · −3,7% | 6,0 · 37 d · −1,4% | +20% · 0,10 |
| 15 · **6,71** | Fibo 50% ·FIB + Pullback ·PUL + Bollinger ·TEN | **+85% · −10,4%** | +34% · −3,1% | 5,1 · 38 d · −2,1% | +16% · 0,02 |
| 16 · **6,69** | Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | **+90% · −16,3%** | +35% · −4,8% | 5,1 · 57 d · −1,8% | +15% · 0,06 |
| 17 · **6,69** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Rompe 200 ·ROM ⚠️ | **+112% · −15,6%** | +34% · −3,3% | 6,0 · 54 d · +0,1% | +17% · 0,08 |
| 18 · **6,67** | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Bollinger ·TEN | **+173% · −17,2%** | +43% · −3,5% | 6,7 · 39 d · −1,3% | +21% · −0,04 |
| 19 · **6,67** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL ⚠️ | **+101% · −12,8%** | +38% · −3,5% | 6,9 · 60 d · −1,7% | +19% · −0,06 |
| 20 · **6,59** | IFR ·TEN + Pullback ·PUL + Rompe 200 ·ROM | **+103% · −15,3%** | +39% · −4,4% | 5,7 · 54 d · −0,2% | +17% · 0,19 |
| 21 · **6,59** | IFR ·TEN + Quinta ·QUI + Bollinger ·TEN ⚠️ | **+130% · −17,4%** | +45% · −4,8% | 6,3 · 37 d · −2,2% | +22% · 0,07 |
| 22 · **6,56** | GPS médias ·TEN + IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Rompe 200 ·ROM ⚠️ | **+195% · −30,6%** | +42% · −5,2% | 6,1 · 39 d · −1,5% | +18% · 0,10 |
| 23 · **6,54** | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | **+178% · −23,7%** | +37% · −3,6% | 5,2 · 34 d · −1,2% | +18% · 0,13 |
| 24 · **6,50** | IFR ·TEN + 1ª vela 80 ·VEL + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+228% · −20,4%** | +51% · −4,4% | 6,5 · 54 d · −1,5% | +25% · 0,04 |
| 25 · **6,45** | IFR ·TEN + MACD ·TEN + Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+220% · −25,8%** | +42% · −4,1% | 6,1 · 37 d · −1,1% | +23% · 0,07 |
| 26 · **6,45** | Quinta ·QUI + Pullback ·PUL ⚠️ | **+39% · −9,3%** | +25% · −4,2% | 6,2 · 105 d · −2,4% | +14% · −0,03 |
| 27 · **6,44** | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | **+188% · −21,5%** | +38% · −3,2% | 5,7 · 34 d · −1,1% | +19% · 0,04 |
| 28 · **6,42** | GPS médias ·TEN + IFR ·TEN + Pôr do sol ·POR + Quinta ·QUI + Pullback ·PUL ⚠️ | **+200% · −24,7%** | +42% · −4,0% | 6,5 · 39 d · −1,8% | +20% · −0,02 |
| 29 · **6,41** | IFR ·TEN + Pôr do sol ·POR + 1ª vela 80 ·VEL + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+249% · −20,5%** | +44% · −3,2% | 6,3 · 40 d · −1,0% | +22% · 0,01 |
| 30 · **6,41** | GPS médias ·TEN + IFR ·TEN + MACD ·TEN + Quinta ·QUI + Pullback ·PUL ⚠️ | **+227% · −32,6%** | +46% · −6,1% | 6,5 · 37 d · −1,5% | +23% · 0,06 |
| | *CDI* | *+13% · 0%* | — | — | — |
| | *Ibovespa comprado* | *+11% · −21,5%* | — | — | — |

**A melhor de cada tamanho** — quanto muda acrescentar mais um setup à carteira:

| Setups | Melhor combinação desse tamanho | 1% dividido: ao ano · queda | Dias no vermelho | Pior 60 dias |
|---|---|---|---|---|
| 1 | Pullback ·PUL | +32% · −9,1% | 137 d | −5,5% |
| 2 | Pullback ·PUL + Bollinger ·TEN | +43% · −4,0% | 57 d | −3,1% |
| 3 | Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN | +34% · −2,4% | 57 d | −1,8% |
| 4 | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN | +42% · −3,5% | 34 d | −0,8% |
| 5 | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Rompe 200 ·ROM + Bollinger ·TEN | +38% · −3,0% | 34 d | −0,9% |

**As 9.401 combinações completas** ficam fora da página. numa planilha: [**planilha (.xlsx)**](setups/combinacoes.xlsx) (2.018 KB). Lá os números são numéricos de verdade, então dá para ordenar e filtrar por qualquer coluna — coisa que a lista na página não permitia. Ela saiu daqui porque deixava a página pesada demais para abrir.

*⚠️ = tem setup com dia da semana escolhido pelo autor do vídeo (fora da recomendação). O resultado com 1 contrato por R\$ 10 mil de cada combinação está na planilha. Correlação = média entre os setups da combinação. **Retorno ÷ queda, dias no vermelho e pior 60 dias** são medidos no TREINO (até 2023) e **sem o CDI**: é com eles que a recomendada é escolhida, e o CDI pingando todo dia preencheria as quedas pequenas e esconderia a diferença entre as combinações. Retorno ÷ queda de 2 = rendeu por ano o dobro da pior queda. **1% dividido** = 1% de risco repartido entre os setups (0,5% cada com 2, 0,33% com 3, 0,25% com 4): o mesmo risco total em todas as linhas, a comparação mais justa entre combinações. **1% por setup** = cada setup arrisca 1% do capital total em cada operação (veja abaixo) — com mais setups, mais risco aberto ao mesmo tempo, por isso as combinações grandes rendem e caem mais.*

## Os setups se ajudam?

Setups que ganham e perdem em **momentos diferentes** se completam: um segura a carteira enquanto o outro atravessa uma fase ruim. A correlação mede isso (1 = andam juntos, 0 = independentes, negativo = opostos).

![Correlação mensal entre os setups](setups/img/carteira_correlacao.png)

*Correlação do resultado mensal, medido com risco de 1% do capital por operação em cada setup — é como a carteira é operada, e é a mesma definição usada nos estudos.*

**Famílias (a sigla ·XXX ao lado de cada setup)**

| Sigla | Setups da família | Correlação média dentro dela |
|---|---|---|
| **·TEN** ⚠️ | VWAP, Donchian, BB explosão, GPS médias, IFR, MACD, Bollinger, Tendência | 0,45 |
| **·ADX** | ADX | — |
| **·EXT** | Extremos sem | — |
| **·VEL** | 1ª vela 80 | — |
| **·QUI** | Quinta | — |
| **·PUL** | Pullback | — |
| **·FIB** | Fibo 50% | — |
| **·POR** | Pôr do sol | — |
| **·ROM** | Rompe 200 | — |
| **·OND** | Onda | — |

*Dois setups caem na mesma família quando a correlação mensal entre eles passa de 0,45 (ligação por vizinhança: se A anda com B e B anda com C, os três ficam juntos). A sigla vem do setup com mais operações da família. **⚠️ família com mais de um setup = uma aposta só, não várias:** operar dois deles com 1% cada arrisca perto de 2% na mesma ideia, e eles tendem a entrar no mesmo lado nos mesmos dias. As famílias são recalculadas a cada geração — se a correlação mudar, os grupos mudam.*

> [!example]- Quantas vezes operaram no mesmo dia (clique para abrir)
> - **ADX** e **VWAP**: 63% dos dias em que pelo menos um deles operou
> - **ADX** e **Donchian**: 67% dos dias em que pelo menos um deles operou
> - **ADX** e **BB explosão**: 64% dos dias em que pelo menos um deles operou
> - **ADX** e **Extremos sem**: 29% dos dias em que pelo menos um deles operou
> - **ADX** e **Fibo 50%**: 19% dos dias em que pelo menos um deles operou
> - **ADX** e **GPS médias**: 70% dos dias em que pelo menos um deles operou
> - **ADX** e **IFR**: 48% dos dias em que pelo menos um deles operou
> - **ADX** e **MACD**: 54% dos dias em que pelo menos um deles operou
> - **ADX** e **Pôr do sol**: 39% dos dias em que pelo menos um deles operou
> - **ADX** e **1ª vela 80**: 36% dos dias em que pelo menos um deles operou
> - **ADX** e **Quinta**: 8% dos dias em que pelo menos um deles operou
> - **ADX** e **Pullback**: 20% dos dias em que pelo menos um deles operou
> - **ADX** e **Rompe 200**: 14% dos dias em que pelo menos um deles operou
> - **ADX** e **Bollinger**: 20% dos dias em que pelo menos um deles operou
> - **ADX** e **Tendência**: 65% dos dias em que pelo menos um deles operou
> - **ADX** e **Onda**: 65% dos dias em que pelo menos um deles operou
> - **VWAP** e **Donchian**: 81% dos dias em que pelo menos um deles operou
> - **VWAP** e **BB explosão**: 71% dos dias em que pelo menos um deles operou
> - **VWAP** e **Extremos sem**: 30% dos dias em que pelo menos um deles operou
> - **VWAP** e **Fibo 50%**: 22% dos dias em que pelo menos um deles operou
> - **VWAP** e **GPS médias**: 63% dos dias em que pelo menos um deles operou
> - **VWAP** e **IFR**: 47% dos dias em que pelo menos um deles operou
> - **VWAP** e **MACD**: 62% dos dias em que pelo menos um deles operou
> - **VWAP** e **Pôr do sol**: 47% dos dias em que pelo menos um deles operou
> - **VWAP** e **1ª vela 80**: 34% dos dias em que pelo menos um deles operou
> - **VWAP** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **VWAP** e **Pullback**: 26% dos dias em que pelo menos um deles operou
> - **VWAP** e **Rompe 200**: 17% dos dias em que pelo menos um deles operou
> - **VWAP** e **Bollinger**: 22% dos dias em que pelo menos um deles operou
> - **VWAP** e **Tendência**: 80% dos dias em que pelo menos um deles operou
> - **VWAP** e **Onda**: 64% dos dias em que pelo menos um deles operou
> - **Donchian** e **BB explosão**: 79% dos dias em que pelo menos um deles operou
> - **Donchian** e **Extremos sem**: 32% dos dias em que pelo menos um deles operou
> - **Donchian** e **Fibo 50%**: 22% dos dias em que pelo menos um deles operou
> - **Donchian** e **GPS médias**: 68% dos dias em que pelo menos um deles operou
> - **Donchian** e **IFR**: 50% dos dias em que pelo menos um deles operou
> - **Donchian** e **MACD**: 61% dos dias em que pelo menos um deles operou
> - **Donchian** e **Pôr do sol**: 44% dos dias em que pelo menos um deles operou
> - **Donchian** e **1ª vela 80**: 36% dos dias em que pelo menos um deles operou
> - **Donchian** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **Donchian** e **Pullback**: 24% dos dias em que pelo menos um deles operou
> - **Donchian** e **Rompe 200**: 16% dos dias em que pelo menos um deles operou
> - **Donchian** e **Bollinger**: 22% dos dias em que pelo menos um deles operou
> - **Donchian** e **Tendência**: 80% dos dias em que pelo menos um deles operou
> - **Donchian** e **Onda**: 66% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Extremos sem**: 30% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Fibo 50%**: 21% dos dias em que pelo menos um deles operou
> - **BB explosão** e **GPS médias**: 76% dos dias em que pelo menos um deles operou
> - **BB explosão** e **IFR**: 49% dos dias em que pelo menos um deles operou
> - **BB explosão** e **MACD**: 56% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Pôr do sol**: 41% dos dias em que pelo menos um deles operou
> - **BB explosão** e **1ª vela 80**: 34% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Pullback**: 24% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Rompe 200**: 17% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Bollinger**: 25% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Tendência**: 71% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Onda**: 59% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Fibo 50%**: 16% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **GPS médias**: 27% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **IFR**: 27% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **MACD**: 32% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Pôr do sol**: 25% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **1ª vela 80**: 19% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Quinta**: 7% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Pullback**: 18% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Rompe 200**: 6% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Bollinger**: 17% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Tendência**: 33% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Onda**: 29% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **GPS médias**: 19% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **IFR**: 21% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **MACD**: 25% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Pôr do sol**: 20% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **1ª vela 80**: 14% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Quinta**: 6% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Pullback**: 14% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Rompe 200**: 11% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Bollinger**: 14% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Tendência**: 25% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Onda**: 16% dos dias em que pelo menos um deles operou
> - **GPS médias** e **IFR**: 49% dos dias em que pelo menos um deles operou
> - **GPS médias** e **MACD**: 55% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Pôr do sol**: 38% dos dias em que pelo menos um deles operou
> - **GPS médias** e **1ª vela 80**: 36% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Pullback**: 20% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Rompe 200**: 14% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Bollinger**: 24% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Tendência**: 62% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Onda**: 61% dos dias em que pelo menos um deles operou
> - **IFR** e **MACD**: 55% dos dias em que pelo menos um deles operou
> - **IFR** e **Pôr do sol**: 44% dos dias em que pelo menos um deles operou
> - **IFR** e **1ª vela 80**: 29% dos dias em que pelo menos um deles operou
> - **IFR** e **Quinta**: 7% dos dias em que pelo menos um deles operou
> - **IFR** e **Pullback**: 10% dos dias em que pelo menos um deles operou
> - **IFR** e **Rompe 200**: 12% dos dias em que pelo menos um deles operou
> - **IFR** e **Bollinger**: 22% dos dias em que pelo menos um deles operou
> - **IFR** e **Tendência**: 50% dos dias em que pelo menos um deles operou
> - **IFR** e **Onda**: 45% dos dias em que pelo menos um deles operou
> - **MACD** e **Pôr do sol**: 46% dos dias em que pelo menos um deles operou
> - **MACD** e **1ª vela 80**: 31% dos dias em que pelo menos um deles operou
> - **MACD** e **Quinta**: 8% dos dias em que pelo menos um deles operou
> - **MACD** e **Pullback**: 17% dos dias em que pelo menos um deles operou
> - **MACD** e **Rompe 200**: 12% dos dias em que pelo menos um deles operou
> - **MACD** e **Bollinger**: 21% dos dias em que pelo menos um deles operou
> - **MACD** e **Tendência**: 66% dos dias em que pelo menos um deles operou
> - **MACD** e **Onda**: 51% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **1ª vela 80**: 27% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Pullback**: 18% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Rompe 200**: 16% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Bollinger**: 20% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Tendência**: 48% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Onda**: 42% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Quinta**: 13% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Pullback**: 15% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Rompe 200**: 11% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Bollinger**: 17% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Tendência**: 35% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Onda**: 36% dos dias em que pelo menos um deles operou
> - **Quinta** e **Pullback**: 7% dos dias em que pelo menos um deles operou
> - **Quinta** e **Rompe 200**: 6% dos dias em que pelo menos um deles operou
> - **Quinta** e **Bollinger**: 5% dos dias em que pelo menos um deles operou
> - **Quinta** e **Tendência**: 10% dos dias em que pelo menos um deles operou
> - **Quinta** e **Onda**: 8% dos dias em que pelo menos um deles operou
> - **Pullback** e **Rompe 200**: 21% dos dias em que pelo menos um deles operou
> - **Pullback** e **Bollinger**: 11% dos dias em que pelo menos um deles operou
> - **Pullback** e **Tendência**: 27% dos dias em que pelo menos um deles operou
> - **Pullback** e **Onda**: 22% dos dias em que pelo menos um deles operou
> - **Rompe 200** e **Bollinger**: 11% dos dias em que pelo menos um deles operou
> - **Rompe 200** e **Tendência**: 17% dos dias em que pelo menos um deles operou
> - **Rompe 200** e **Onda**: 13% dos dias em que pelo menos um deles operou
> - **Bollinger** e **Tendência**: 21% dos dias em que pelo menos um deles operou
> - **Bollinger** e **Onda**: 18% dos dias em que pelo menos um deles operou
> - **Tendência** e **Onda**: 65% dos dias em que pelo menos um deles operou

![Quedas da carteira](setups/img/carteira_queda.png)

## Ano a ano

*Com 1 contrato por R\$ 10 mil (capital dividido). Todos = os 17 setups juntos · Recomendada = IFR + Pullback + Bollinger · Rec. 1% = a recomendada arriscando 1% por operação · 2ª a 5ª = as outras quatro melhores combinações, na ordem da nota.*

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **⭐ Rec. 1%** | +3,6% | +258,9% | +97,7% | +105,5% | +279,5% | +101,0% | **+11420,8%** (+156,9% · R\$ 1.152.081) |
| **⭐ 1ª · IFR + Pullback + Bollinger** | +2,6% | +38,6% | +23,8% | +21,5% | +38,7% | +31,7% | **+291,0%** (+31,1% · R\$ 39.102) |
| **2ª · Pullback + Bollinger** | +5,7% | +32,1% | +21,4% | +16,9% | +30,6% | +23,3% | **+219,3%** (+26,0% · R\$ 31.928) |
| **3ª · IFR + Pullback + Rompe 200 + Bollinger** | +0,8% | +34,4% | +24,6% | +18,7% | +37,8% | +22,7% | **+238,7%** (+27,4% · R\$ 33.870) |
| **4ª · Fibo 50% + IFR + Pullback + Bollinger** | +2,8% | +40,7% | +20,3% | +19,7% | +36,3% | +25,6% | **+256,7%** (+28,8% · R\$ 35.670) |
| **5ª · Fibo 50% + Pullback + Bollinger** | +5,0% | +36,9% | +17,6% | +16,1% | +30,1% | +18,3% | **+202,0%** (+24,6% · R\$ 30.201) |
| **ADX** | +2,1% | +29,8% | +12,0% | +36,5% | +66,6% | +60,4% | **+441,4%** (+39,9% · R\$ 54.144) |
| **VWAP** | +0,6% | +37,6% | +4,1% | +10,4% | +42,4% | +16,7% | **+164,3%** (+21,3% · R\$ 26.431) |
| **Donchian** | −6,9% | +74,2% | +29,5% | +17,2% | +46,7% | +71,9% | **+521,1%** (+43,8% · R\$ 62.109) |
| **BB explosão** | −5,6% | +20,6% | +36,6% | +3,3% | +41,4% | +57,3% | **+257,2%** (+28,8% · R\$ 35.721) |
| **Extremos sem** | +6,1% | +28,5% | +5,7% | +29,5% | +26,8% | +30,2% | **+207,9%** (+25,0% · R\$ 30.793) |
| **Fibo 50%** | +3,5% | +46,3% | +10,2% | +14,2% | +28,7% | +7,3% | **+163,1%** (+21,2% · R\$ 26.313) |
| **GPS médias** | −0,6% | +40,1% | +54,4% | +22,4% | +15,5% | +67,6% | **+409,4%** (+38,2% · R\$ 50.938) |
| **IFR** | −3,6% | +51,5% | +28,3% | +30,7% | +55,3% | +48,3% | **+464,5%** (+41,1% · R\$ 56.452) |
| **MACD** | −2,9% | +20,7% | +25,7% | +36,6% | +40,1% | +39,0% | **+291,9%** (+31,2% · R\$ 39.189) |
| **Pôr do sol** | +3,9% | +16,5% | +11,6% | +21,5% | +17,1% | +16,2% | **+123,2%** (+17,3% · R\$ 22.315) |
| **1ª vela 80** | +7,7% | +9,1% | +27,7% | +37,8% | +46,7% | +38,6% | **+320,5%** (+33,0% · R\$ 42.048) |
| **Quinta** | +4,0% | +18,1% | +15,3% | +16,4% | +21,9% | +6,9% | **+114,9%** (+16,4% · R\$ 21.494) |
| **Pullback** | +7,5% | +47,1% | +19,7% | +10,8% | +21,2% | +23,6% | **+214,3%** (+25,6% · R\$ 31.429) |
| **Rompe 200** | −4,6% | +22,0% | +26,7% | +10,6% | +34,6% | −1,6% | **+116,0%** (+16,5% · R\$ 21.598) |
| **Bollinger** | +4,0% | +18,2% | +22,8% | +23,1% | +40,2% | +22,5% | **+219,1%** (+25,9% · R\$ 31.911) |
| **Tendência** | −1,7% | +58,4% | +50,3% | +21,6% | +32,2% | +98,3% | **+646,0%** (+49,1% · R\$ 74.601) |
| **Onda** | −3,9% | +5,0% | +26,9% | +62,1% | +22,7% | +68,4% | **+329,1%** (+33,6% · R\$ 42.912) |
| **Todos** | −0,7% | +38,0% | +17,5% | +19,2% | +45,2% | +48,2% | **+313,2%** (+32,6% · R\$ 41.323) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +12,8% | **+83,4%** (+12,8% · R\$ 18.341) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +8,4% | **+65,4%** (+10,5% · R\$ 16.545) |
| *Quem ganhou* | *1ª vela 80* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 01/12/2026.

![Retorno por ano da carteira](setups/img/carteira_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ⭐ IFR + Pullback + Bollinger | Pullback + Bollinger | IFR + Pullback + Rompe 200 + Bollinger | Fibo 50% + IFR + Pullback + Bollinger | Fibo 50% + Pullback + Bollinger | CDI |
> |---|---|---|---|---|---|---|
> | nov/2021 | +1,2% | +2,7% | −0,0% | +1,0% | +2,0% | +0,6% |
> | dez/2021 | +1,4% | +3,0% | +0,8% | +1,8% | +3,0% | +0,7% |
> | jan/2022 | +4,6% | +3,6% | +4,7% | +3,6% | +2,6% | +0,7% |
> | fev/2022 | +0,2% | +1,6% | −0,3% | −0,0% | +0,8% | +0,8% |
> | mar/2022 | +4,6% | +3,0% | +4,6% | +4,5% | +3,4% | +0,9% |
> | abr/2022 | +2,0% | +2,8% | +1,7% | +2,7% | +3,4% | +0,8% |
> | mai/2022 | +1,5% | +1,2% | +1,4% | +2,0% | +2,0% | +1,0% |
> | jun/2022 | +2,7% | +2,2% | +2,2% | +3,3% | +3,3% | +1,0% |
> | jul/2022 | +1,4% | +1,5% | +1,4% | −1,0% | −1,7% | +1,0% |
> | ago/2022 | +6,6% | +4,1% | +6,1% | +6,5% | +4,9% | +1,2% |
> | set/2022 | +0,6% | +1,6% | +0,3% | +0,4% | +0,9% | +1,1% |
> | out/2022 | +4,1% | +3,0% | +2,8% | +4,5% | +3,9% | +1,0% |
> | nov/2022 | +3,6% | +4,6% | +3,8% | +5,0% | +6,1% | +1,0% |
> | dez/2022 | +1,5% | −0,8% | +1,4% | +3,5% | +2,6% | +1,1% |
> | jan/2023 | +3,7% | +4,6% | +3,6% | +2,9% | +3,2% | +1,1% |
> | fev/2023 | +0,5% | +0,1% | +1,7% | +0,6% | +0,3% | +0,9% |
> | mar/2023 | +1,2% | +1,5% | +0,9% | +1,8% | +2,2% | +1,2% |
> | abr/2023 | +0,6% | −0,2% | +0,8% | 0,0% | −0,7% | +0,9% |
> | mai/2023 | +2,0% | +2,7% | +2,3% | +0,6% | +0,5% | +1,1% |
> | jun/2023 | +2,3% | +2,8% | +2,0% | +2,3% | +2,7% | +1,1% |
> | jul/2023 | +2,7% | +1,1% | +3,2% | +3,5% | +2,7% | +1,1% |
> | ago/2023 | +2,2% | +0,7% | +2,2% | +2,5% | +1,6% | +1,1% |
> | set/2023 | +1,6% | +2,3% | +0,9% | +1,1% | +1,4% | +1,0% |
> | out/2023 | +2,4% | +1,8% | +2,3% | +1,3% | +0,5% | +1,0% |
> | nov/2023 | +2,1% | +2,0% | +2,7% | +2,4% | +2,5% | +0,9% |
> | dez/2023 | +0,3% | +0,2% | −0,3% | −0,3% | −0,6% | +0,9% |
> | jan/2024 | +1,4% | +2,5% | +1,3% | +1,6% | +2,4% | +1,0% |
> | fev/2024 | +2,3% | +0,5% | +1,4% | +2,8% | +1,9% | +0,8% |
> | mar/2024 | +1,2% | +1,1% | +2,5% | +1,4% | +1,3% | +0,8% |
> | abr/2024 | +2,6% | +1,4% | +2,2% | +2,5% | +1,6% | +0,9% |
> | mai/2024 | −0,3% | +0,2% | −0,2% | −0,6% | −0,4% | +0,8% |
> | jun/2024 | +1,7% | +1,9% | +1,3% | +1,3% | +1,3% | +0,8% |
> | jul/2024 | +1,7% | +0,8% | +1,5% | +1,0% | +0,2% | +0,9% |
> | ago/2024 | +1,8% | +1,6% | +1,5% | +1,5% | +1,2% | +0,9% |
> | set/2024 | +3,4% | +4,0% | +3,6% | +2,8% | +3,0% | +0,8% |
> | out/2024 | +0,7% | +0,3% | −0,6% | +0,3% | −0,1% | +0,9% |
> | nov/2024 | +1,5% | −0,1% | +1,2% | +2,0% | +1,2% | +0,8% |
> | dez/2024 | +1,8% | +1,6% | +1,7% | +1,6% | +1,4% | +0,8% |
> | jan/2025 | +3,2% | +2,1% | +3,4% | +3,0% | +2,2% | +1,0% |
> | fev/2025 | +3,8% | +2,6% | +4,6% | +3,1% | +2,0% | +1,0% |
> | mar/2025 | +1,7% | +2,7% | +0,7% | +3,1% | +4,3% | +1,0% |
> | abr/2025 | −0,1% | −0,2% | +0,2% | 0,0% | 0,0% | +1,1% |
> | mai/2025 | +4,5% | +3,3% | +3,8% | +4,0% | +3,1% | +1,1% |
> | jun/2025 | +2,4% | +2,5% | +2,0% | +0,9% | +0,5% | +1,1% |
> | jul/2025 | +2,0% | +2,6% | +1,9% | +2,3% | +2,8% | +1,3% |
> | ago/2025 | +7,4% | +3,8% | +5,7% | +6,5% | +3,9% | +1,2% |
> | set/2025 | −0,2% | +1,5% | +0,7% | −0,6% | +0,4% | +1,2% |
> | out/2025 | +3,0% | +3,4% | +2,7% | +2,7% | +2,9% | +1,3% |
> | nov/2025 | +2,7% | +1,1% | +2,3% | +4,0% | +3,4% | +1,1% |
> | dez/2025 | +3,1% | +1,8% | +4,6% | +2,4% | +1,3% | +1,1% |
> | jan/2026 | +3,5% | +2,8% | +4,1% | +3,9% | +3,5% | +1,2% |
> | fev/2026 | −0,1% | −0,9% | −0,5% | −0,4% | −1,1% | +1,0% |
> | mar/2026 | +2,4% | +2,9% | +0,8% | +2,7% | +3,2% | +1,2% |
> | abr/2026 | +6,3% | +5,9% | +4,6% | +5,7% | +5,2% | +1,1% |
> | mai/2026 | +1,6% | −0,2% | +0,4% | +0,6% | −0,9% | +1,1% |
> | jun/2026 | −0,1% | +1,2% | −0,4% | +0,4% | +1,4% | +1,1% |
> | jul/2026 | +3,1% | +0,3% | +3,5% | +1,4% | −1,0% | +1,2% |
> | ago/2026 | +4,4% | +3,6% | +3,6% | +2,0% | +0,8% | +1,1% |
> | set/2026 | +2,2% | +3,6% | +1,2% | +3,1% | +4,3% | +1,1% |
> | out/2026 | +4,3% | −0,4% | +3,2% | +3,9% | +0,6% | +1,1% |
> | nov/2026 | +1,0% | +2,7% | +0,7% | +0,2% | +1,1% | +1,0% |
> | dez/2026 | −0,5% | 0,0% | −0,4% | −0,4% | 0,0% | 0,0% |
> | **Acumulado** | **+291,0%** | **+219,3%** | **+238,7%** | **+256,7%** | **+202,0%** | **+83,4%** |
>
> *As 5 melhores combinações com 1 contrato por R\$ 10 mil. Cada setup tem o mês a mês dele na própria página.*

### Ano a ano arriscando 1% por operação

Os mesmos setups e carteiras, mas com o tamanho sugerido: cada operação usa os contratos que fazem o stop (mais o custo) custar **1% do capital do momento** — a posição diminui nas fases ruins e cresce nas boas. Na carteira, cada setup arrisca 1% do capital total.

*Recomendada = IFR + Pullback + Bollinger. **÷** = 1% dividido entre os setups da carteira (o mesmo risco total de um setup sozinho — compare com as colunas de cada setup). **2ª a 5ª ÷** = as outras melhores combinações, também com 1% dividido: é a comparação mais justa entre elas. **Todos ⚠️** = os 17 setups com 1% cada: até 17% de risco aberto ao mesmo tempo, por isso rende e cai muito mais.*

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **⭐ 1ª · IFR + Pullback + Bollinger** | +3,6% | +258,9% | +97,7% | +105,5% | +279,5% | +101,0% | **+11420,8%** (+156,9% · R\$ 1.152.081) |
| **⭐ 1ª · IFR + Pullback + Bollinger ÷** | +2,2% | +68,9% | +37,8% | +37,8% | +74,2% | +38,9% | **+693,2%** (+50,9% · R\$ 79.321) |
| **2ª · Pullback + Bollinger ÷** | +8,3% | +49,8% | +33,2% | +32,0% | +65,5% | +28,2% | **+505,1%** (+43,0% · R\$ 60.509) |
| **3ª · IFR + Pullback + Rompe 200 + Bollinger ÷** | +0,6% | +56,6% | +35,4% | +30,9% | +65,4% | +29,9% | **+500,0%** (+42,8% · R\$ 60.001) |
| **4ª · Fibo 50% + IFR + Pullback + Bollinger ÷** | +2,2% | +56,5% | +30,8% | +31,3% | +59,6% | +31,7% | **+477,6%** (+41,7% · R\$ 57.758) |
| **5ª · Fibo 50% + Pullback + Bollinger ÷** | +6,2% | +40,7% | +25,6% | +25,5% | +49,7% | +22,6% | **+332,6%** (+33,8% · R\$ 43.256) |
| **ADX** | +2,0% | +51,0% | +7,4% | +71,5% | +164,2% | +92,1% | **+1341,8%** (+69,9% · R\$ 144.179) |
| **VWAP** | +0,3% | +41,5% | +1,5% | +10,3% | +61,5% | +22,4% | **+214,2%** (+25,5% · R\$ 31.416) |
| **Donchian** | −14,9% | +173,6% | +51,8% | +25,9% | +129,6% | +121,4% | **+2162,3%** (+85,9% · R\$ 226.232) |
| **BB explosão** | −12,2% | +24,2% | +66,0% | −10,9% | +100,5% | +85,5% | **+499,4%** (+42,7% · R\$ 59.944) |
| **Extremos sem** | +5,5% | +42,6% | +0,9% | +39,3% | +35,4% | +31,5% | **+276,7%** (+30,2% · R\$ 37.666) |
| **Fibo 50%** | +2,0% | +23,6% | +11,4% | +13,0% | +21,9% | +11,8% | **+116,4%** (+16,6% · R\$ 21.635) |
| **GPS médias** | −4,2% | +68,9% | +118,4% | +46,2% | +29,3% | +113,7% | **+1327,8%** (+69,6% · R\$ 142.784) |
| **IFR** | −9,3% | +108,3% | +45,0% | +48,1% | +88,9% | +59,4% | **+1120,5%** (+64,4% · R\$ 122.048) |
| **MACD** | −2,8% | +27,8% | +30,3% | +51,6% | +60,7% | +39,1% | **+448,5%** (+40,3% · R\$ 54.852) |
| **Pôr do sol** | +4,7% | +21,1% | +10,0% | +33,5% | +18,5% | +15,7% | **+155,1%** (+20,5% · R\$ 25.513) |
| **1ª vela 80** | +10,2% | +7,2% | +36,6% | +73,1% | +77,3% | +44,2% | **+613,6%** (+47,8% · R\$ 71.361) |
| **Quinta** | +4,2% | +19,1% | +16,4% | +19,2% | +23,5% | +8,9% | **+131,5%** (+18,2% · R\$ 23.148) |
| **Pullback** | +10,2% | +70,5% | +24,7% | +9,6% | +29,0% | +24,0% | **+310,5%** (+32,4% · R\$ 41.049) |
| **Rompe 200** | −4,1% | +23,6% | +27,6% | +11,5% | +40,2% | +5,6% | **+149,4%** (+19,9% · R\$ 24.944) |
| **Bollinger** | +6,4% | +30,1% | +40,6% | +56,8% | +108,7% | +31,6% | **+738,4%** (+52,6% · R\$ 83.840) |
| **Tendência** | −2,9% | +94,7% | +78,7% | +31,5% | +62,2% | +117,5% | **+1467,1%** (+72,8% · R\$ 156.710) |
| **Onda** | −3,7% | +8,2% | +36,6% | +97,1% | +36,3% | +56,8% | **+499,8%** (+42,8% · R\$ 59.978) |
| **Todos ÷** | −3,7% | +65,2% | +26,1% | +26,8% | +97,8% | +71,5% | **+762,6%** (+53,5% · R\$ 86.264) |
| **Todos ⚠️** | −24,4% | +330,4% | +23,0% | +29,2% | +877,6% | +425,1% | **+26458,4%** (+203,2% · R\$ 2.655.843) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +12,8% | **+83,4%** (+12,8% · R\$ 18.341) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +8,4% | **+65,4%** (+10,5% · R\$ 16.545) |
| *Quem ganhou* | *Pullback* | *Todos ⚠️* | *GPS médias* | *⭐ 1ª · IFR + Pullback + Bollinger* | *Todos ⚠️* | *Todos ⚠️* | *Todos ⚠️* |

\* ano parcial: os dados vão de 01/11/2021 a 01/12/2026.

> [!example]- Mês a mês arriscando 1% por operação (clique para abrir)
> | Mês | ⭐ IFR + Pullback + Bollinger ÷ | Pullback + Bollinger ÷ | IFR + Pullback + Rompe 200 + Bollinger ÷ | Fibo 50% + IFR + Pullback + Bollinger ÷ | Fibo 50% + Pullback + Bollinger ÷ | CDI |
> |---|---|---|---|---|---|---|
> | nov/2021 | +1,1% | +4,1% | −0,0% | +1,0% | +2,9% | +0,6% |
> | dez/2021 | +1,1% | +4,1% | +0,7% | +1,2% | +3,2% | +0,7% |
> | jan/2022 | +9,1% | +6,9% | +8,5% | +7,0% | +4,8% | +0,7% |
> | fev/2022 | −0,6% | +2,3% | −1,0% | −0,4% | +1,5% | +0,8% |
> | mar/2022 | +8,5% | +5,0% | +7,9% | +6,9% | +4,0% | +0,9% |
> | abr/2022 | +4,1% | +5,8% | +3,3% | +3,8% | +4,8% | +0,8% |
> | mai/2022 | +1,7% | +1,0% | +1,5% | +1,8% | +1,3% | +1,0% |
> | jun/2022 | +4,0% | +2,5% | +3,1% | +3,7% | +2,6% | +1,0% |
> | jul/2022 | +1,8% | +2,2% | +1,7% | +0,6% | +0,5% | +1,0% |
> | ago/2022 | +13,0% | +7,9% | +11,2% | +10,6% | +6,5% | +1,2% |
> | set/2022 | −0,5% | +1,2% | −0,6% | −0,2% | +1,0% | +1,1% |
> | out/2022 | +6,5% | +4,1% | +4,6% | +5,6% | +3,6% | +1,0% |
> | nov/2022 | +4,1% | +4,9% | +3,9% | +3,9% | +4,3% | +1,0% |
> | dez/2022 | +2,6% | −2,2% | +2,3% | +3,0% | −0,2% | +1,1% |
> | jan/2023 | +6,5% | +8,3% | +5,6% | +5,1% | +5,8% | +1,1% |
> | fev/2023 | +0,6% | −0,0% | +1,9% | +0,7% | +0,3% | +0,9% |
> | mar/2023 | +0,8% | +1,4% | +0,5% | +1,2% | +1,7% | +1,2% |
> | abr/2023 | +0,2% | −1,6% | +0,5% | +0,1% | −1,1% | +0,9% |
> | mai/2023 | +2,4% | +3,2% | +2,6% | +1,5% | +1,8% | +1,1% |
> | jun/2023 | +4,8% | +6,3% | +3,8% | +4,0% | +4,8% | +1,1% |
> | jul/2023 | +4,6% | +1,7% | +4,9% | +4,3% | +2,3% | +1,1% |
> | ago/2023 | +3,1% | +0,1% | +3,0% | +2,9% | +0,8% | +1,1% |
> | set/2023 | +3,4% | +5,4% | +2,0% | +2,6% | +3,7% | +1,0% |
> | out/2023 | +3,7% | +2,4% | +3,4% | +2,6% | +1,4% | +1,0% |
> | nov/2023 | +3,6% | +3,5% | +4,2% | +3,2% | +3,1% | +0,9% |
> | dez/2023 | −0,7% | −1,3% | −1,6% | −0,7% | −1,2% | +0,9% |
> | jan/2024 | +2,9% | +5,5% | +2,4% | +2,6% | +4,3% | +1,0% |
> | fev/2024 | +4,0% | +1,1% | +2,4% | +3,7% | +1,6% | +0,8% |
> | mar/2024 | +1,2% | +0,8% | +3,5% | +1,3% | +1,0% | +0,8% |
> | abr/2024 | +4,4% | +2,4% | +3,7% | +3,8% | +2,2% | +0,9% |
> | mai/2024 | −1,3% | −0,4% | −1,1% | −1,1% | −0,5% | +0,8% |
> | jun/2024 | +2,7% | +3,2% | +2,0% | +2,2% | +2,2% | +0,8% |
> | jul/2024 | +2,6% | +1,0% | +2,2% | +2,0% | +0,7% | +0,9% |
> | ago/2024 | +3,8% | +4,3% | +2,9% | +3,0% | +3,0% | +0,9% |
> | set/2024 | +6,2% | +7,8% | +6,1% | +4,9% | +5,4% | +0,8% |
> | out/2024 | +1,0% | +0,6% | −1,0% | +0,7% | +0,4% | +0,9% |
> | nov/2024 | +2,3% | −0,3% | +1,8% | +2,3% | +0,7% | +0,8% |
> | dez/2024 | +2,8% | +2,5% | +2,5% | +2,4% | +2,0% | +0,8% |
> | jan/2025 | +5,9% | +4,2% | +5,8% | +4,8% | +3,3% | +1,0% |
> | fev/2025 | +6,5% | +4,6% | +7,1% | +5,1% | +3,4% | +1,0% |
> | mar/2025 | +4,3% | +7,1% | +2,5% | +4,2% | +6,1% | +1,0% |
> | abr/2025 | −1,0% | −1,1% | −0,5% | −0,5% | −0,4% | +1,1% |
> | mai/2025 | +8,4% | +7,0% | +6,6% | +6,7% | +5,3% | +1,1% |
> | jun/2025 | +3,4% | +3,5% | +2,7% | +2,3% | +2,0% | +1,1% |
> | jul/2025 | +3,0% | +4,3% | +2,6% | +2,8% | +3,6% | +1,3% |
> | ago/2025 | +14,4% | +9,4% | +11,0% | +11,4% | +7,1% | +1,2% |
> | set/2025 | −1,0% | +1,8% | +0,4% | −0,8% | +1,1% | +1,2% |
> | out/2025 | +4,9% | +6,0% | +4,3% | +4,1% | +4,5% | +1,3% |
> | nov/2025 | +4,1% | +2,0% | +3,4% | +4,3% | +2,9% | +1,1% |
> | dez/2025 | +4,7% | +3,1% | +6,1% | +3,8% | +2,4% | +1,1% |
> | jan/2026 | +5,6% | +5,1% | +5,9% | +4,8% | +4,2% | +1,2% |
> | fev/2026 | +0,1% | −0,8% | −0,1% | +0,2% | −0,4% | +1,0% |
> | mar/2026 | +2,1% | +2,4% | +1,1% | +2,1% | +2,3% | +1,2% |
> | abr/2026 | +8,5% | +8,4% | +6,4% | +6,8% | +6,2% | +1,1% |
> | mai/2026 | +1,3% | −1,1% | +0,5% | +1,0% | −0,7% | +1,1% |
> | jun/2026 | −1,0% | +0,4% | −1,0% | −0,5% | +0,7% | +1,1% |
> | jul/2026 | +3,7% | −0,2% | +3,8% | +2,7% | −0,2% | +1,2% |
> | ago/2026 | +5,5% | +4,4% | +4,4% | +4,0% | +2,7% | +1,1% |
> | set/2026 | +2,1% | +3,7% | +1,4% | +2,3% | +3,3% | +1,1% |
> | out/2026 | +5,1% | −0,8% | +3,9% | +4,1% | −0,1% | +1,1% |
> | nov/2026 | +1,5% | +4,2% | +1,1% | +1,1% | +2,8% | +1,0% |
> | dez/2026 | −0,7% | 0,0% | −0,5% | −0,5% | 0,0% | 0,0% |
> | **Acumulado** | **+693,2%** | **+505,1%** | **+500,0%** | **+477,6%** | **+332,6%** | **+83,4%** |
>
> *As 5 melhores combinações com 1% dividido entre os setups de cada uma.*

## Tamanho de posição

Quanto colocar em cada operação da combinação recomendada (**IFR de Tendência + Pullback na Média + Rompimento da Bollinger**). O que manda é o **risco por operação**: quanto do capital se perde se o stop for atingido (stop + custo, em R\$). Hoje, com 1 contrato para cada R\$ 10.000 dividido entre os setups, cada operação arrisca só ~0,18% do capital — por isso a queda foi tão pequena. Dá para alavancar, mas **a queda cresce mais rápido que o retorno**, e o Sharpe não muda: alavancar não melhora o setup, só aumenta o tamanho dos ganhos e das perdas.

| Regra | Risco por operação | Ao ano | Pior queda (ordem real) | Queda típica (sorteio) | 1 vez em 20, pior que |
|---|---|---|---|---|---|
| Atual: 1 contrato por R\$ 10 mil (capital dividido) | 0,18% | +31% | −3% | −5% | −7% |
| Risco fixo de 0,5% por operação | 0,50% | +73% | −8% | −12% | −18% |
| **Risco fixo de 1% por operação ⭐ sugerido** | 1,00% | **+157%** | **−17%** | −22% | −33% |
| Risco fixo de 2% por operação | 2,00% | +408% | −33% | −41% | −56% |
| Kelly ¼ | 2,94% | +899% | −44% | −56% | −73% |
| Kelly ½ | 5,89% | +2830% | −72% | −84% | −95% |
| Kelly cheio | 11,78% | +1661% | −96% | −99% | −100% |
| Larry Williams 2,5% | 1,66% | +298% | −30% | −36% | −52% |
| Larry Williams 5% | 3,33% | +858% | −53% | −61% | −79% |
| Larry Williams 10% | 6,65% | +2069% | −81% | −88% | −97% |

*Capital no CDI, 15 pts de custo, sem imposto, contratos fracionários (com mais capital eles viram inteiros).*

> [!tip] As três colunas de queda, e qual delas usar
> A ordem em que as suas operações aconteceram na vida real foi **um sorteio só**. As mesmas operações, em outra ordem, teriam produzido outra queda. Por isso o sistema monta **2.000 histórias alternativas** com as mesmas operações, sorteando-as ao acaso e com reposição (numa história a mesma operação pode sair duas vezes e outra pode não aparecer), e mede a pior queda de cada uma.
>
> - **Pior queda (ordem real)** — o que de fato aconteceu. Um sorteio só, e você não escolhe qual tira.
> - **Queda típica (sorteio)** — a mediana das histórias simuladas: o que esperar numa vida normal.
> - **1 vez em 20, pior que** — o percentil 5. De cada 20 histórias, **uma foi pior que esse número**.
>
> **Dimensione pela última coluna, não pela primeira.** Olhar a queda real e concluir "aguento isso" é planejar com a sorte que você teve. Se a carteira um dia cair o que está na última coluna, isso **não** significa que os setups pararam de funcionar — é o azar de 1 em 20 chegando, e ele chega.
>
> *Ressalva do método: o sorteio trata cada operação como independente das outras. Se as perdas vierem em cacho — vários setups errando na mesma semana ruim, que é o que acontece em crise — a queda real pode ser pior que a simulada. O número é piso de planejamento, não teto.*

![Curva da combinação recomendada em cada tamanho de posição](setups/img/carteira_risco.png)

### Por que não usar o Kelly cheio ou o Larry Williams de 1987

- **Kelly padrão:** f = acerto − (1 − acerto) ÷ payoff = a fração do capital a arriscar por operação que, em teoria, faz o capital crescer mais rápido. Medido no treino: IFR de Tendência 7,7% · Pullback na Média 19,0% · Rompimento da Bollinger 15,7%. O problema: o Kelly calculado no backtest é **otimista** (quanto do acerto e do payoff vai se repetir?), e acima do ponto ótimo o retorno cai e a queda explode. Por isso quem usa costuma ficar em ¼ ou ½ Kelly — e mesmo assim as quedas são grandes.
- **Larry Williams:** no campeonato de 1987 ele usou o Kelly como fração do capital ÷ **margem** por contrato — a conta foi de US\$ 10 mil a ~US\$ 2,1 milhões, caiu para ~US\$ 700 mil e terminou o ano em ~US\$ 1,1 milhão. Depois ele passou a usar **contratos = capital × risco% ÷ maior perda já vista por contrato**, com ~5% (cauteloso), 10–12% (moderado) e 15–18% (agressivo). Esses percentuais eram para poucas operações por ano; estes setups operam muitas vezes por mês e a maior perda deles é ~1,5 vezes o stop típico, então **Larry com 2,5% ≈ arriscar 1,7% por operação** — perto do tamanho sugerido.

### Calculadora de contratos (risco de 1% por operação)

**contratos = capital × 1% ÷ ((stop em pts + 15) × R\$ 0,20)** — arredonde para baixo. Calcule para cada setup, a cada operação, com o capital do momento (assim a posição cresce quando ganha e diminui quando perde).

| Setup | Stop hoje · risco por contrato | R\$ 10.000 | R\$ 50.000 | R\$ 100.000 | R\$ 200.000 |
|---|---|---|---|---|---|
| ADX da Manhã | 263 pts · R\$ 56 | 1,8 | 9,0 | 18,0 | 36,0 |
| Bandas de VWAP | 766 pts · R\$ 156 | 0,6 | 3,2 | 6,4 | 12,8 |
| Donchian com Médias | 383 pts · R\$ 80 | 1,3 | 6,3 | 12,6 | 25,1 |
| Explosão da Bollinger | 383 pts · R\$ 80 | 1,3 | 6,3 | 12,6 | 25,1 |
| Extremos da Semana (virada de mão) | 766 pts · R\$ 156 | 0,6 | 3,2 | 6,4 | 12,8 |
| Pullback no 50% do dia | 2.107 pts · R\$ 424 | 0,2 | 1,2 | 2,4 | 4,7 |
| GPS de Médias | 383 pts · R\$ 80 | 1,3 | 6,3 | 12,6 | 25,1 |
| IFR de Tendência ⭐ | 350 pts · R\$ 73 | 1,4 | 6,8 | 13,7 | 27,4 |
| MACD na Tendência | 766 pts · R\$ 156 | 0,6 | 3,2 | 6,4 | 12,8 |
| Pôr do Sol (17h45) | 575 pts · R\$ 118 | 0,8 | 4,2 | 8,5 | 17,0 |
| Primeira Vela de 80 Minutos | 574 pts · R\$ 118 | 0,8 | 4,2 | 8,5 | 17,0 |
| Primeira Vela de Quinta | 766 pts · R\$ 156 | 0,6 | 3,2 | 6,4 | 12,8 |
| Pullback na Média ⭐ | 558 pts · R\$ 115 | 0,9 | 4,4 | 8,7 | 17,4 |
| Rompimento da Média de 200 | 766 pts · R\$ 156 | 0,6 | 3,2 | 6,4 | 12,8 |
| Rompimento da Bollinger ⭐ | 322 pts · R\$ 67 | 1,5 | 7,4 | 14,9 | 29,7 |
| Tendência Forte do Dia | 558 pts · R\$ 115 | 0,9 | 4,4 | 8,7 | 17,4 |
| Vai na Onda | 766 pts · R\$ 156 | 0,6 | 3,2 | 6,4 | 12,8 |

*Stops calculados com o ATR (3.723 pts) e o preço (175.060) de hoje — mudam todo dia. ⭐ = setups da combinação recomendada. Com risco de 0,5%, use a metade. Confira a margem de day trade da sua corretora para o número de contratos.*

## Como a carteira é montada

- Cada setup entra com a **versão principal** da sua página.
- O capital é **dividido igualmente** entre os setups da combinação, com 1 contrato para cada R\$ 10.000 dentro de cada setup, e fica aplicado no CDI. O resultado de cada dia é a média dos setups mais o CDI do dia.
- **Risco 1%:** cada setup arrisca 1% do capital total em cada operação (contratos = capital × 1% ÷ (stop + custo) em R\$). Se dois setups estiverem posicionados ao mesmo tempo, o risco aberto é de 2%.
- Custo de 15 pontos por operação, sem imposto. Resultado passado, em backtest.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*
