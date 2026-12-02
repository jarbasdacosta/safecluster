---
title: Carteira de setups
date: 2026-12-02
tags: [setup, carteira]
---

**O que acontece quando os setups aprovados são operados juntos? A carteira divide o capital igualmente entre eles e testa todas as combinações, sempre comparando com o CDI e com o Ibovespa comprado.**

*Página gerada em 02/12/2026 20:33 BRT · dados de 01/11/2021 a 02/12/2026 · [voltar para todos os setups](./)*

> [!success] Em resumo: com R\$ 10.000, operando os 18 setups juntos (capital dividido igualmente, capital no CDI)
> - **R\$ 40.903** (+32% ao ano · pior queda −12% · Sharpe 1,24)
> - CDI: **R\$ 18.351** (+13% ao ano) · Ibovespa: **R\$ 16.355** (+10% ao ano · pior queda −22%)
> - **Combinação recomendada (melhor equilíbrio entre retorno, queda e estabilidade): IFR de Tendência + Pullback na Média + Reversão com as Duas Médias** — R\$ 39.330, +31% ao ano, pior queda −2%. **Arriscando 1% por operação: R\$ 965.919, +148% ao ano, pior queda −14%** (veja o tamanho de posição).
> - **Dobrando o risco (2% dividido em vez de 1%): R\$ 275.373, +93% ao ano, pior queda −9%** — contra +49% ao ano e queda −4% com 1%. O site continua recomendando 1%; o 2% está aí só para você ver os números.
> - **Ao vivo desde 27/10/2026** (dias que nenhum vídeo viu), a recomendada com 1% dividido: **+3,4%** em 25 pregões.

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
| **1º** [IFR](ifr-de-tendencia) ·TEN | 1,52 | 2,9 | 69 d | 150% · 69% | 0,23 · 12,5 |
| **2º** [Bollinger](rompimento-da-bollinger) ·TEN | 1,62 | 2,1 | 84 d | 150% · 65% | 0,23 · 4,2 |
| **3º** [Donchian](donchian-com-medias) ·TEN | 1,35 | 2,2 | 188 d | 113% · 66% | 0,27 · 21,2 |
| **4º** [Pôr do sol](por-do-sol) ·POR | 1,29 | 0,7 | 328 d | 150% · 66% | −0,06 · 8,1 |
| **5º** [ADX](adx-da-manha) ·ADX | 1,09 | 1,4 | 198 d | 150% · 65% | 0,20 · 28,9 |
| **6º** [1ª vela 80](primeira-vela-80-min) ·VEL | 1,18 | 1,2 | 298 d | 150% · 63% | 0,13 · 7,7 |
| **7º** [Duas Médias](reversao-duas-medias) ·DUA | 1,57 | 2,6 | 217 d | 95% · 48% | −0,01 · 2,5 |
| **8º** [MACD](macd-na-tendencia) ·TEN | 0,93 | 0,9 | 256 d | 150% · 63% | 0,25 · 14,6 |
| **9º** [Tendência](tendencia-forte-do-dia) ·TEN | 1,33 | 1,8 | 206 d | 93% · 60% | 0,30 · 28,2 |
| **10º** [GPS médias](gps-de-medias) ·TEN | 1,12 | 1,3 | 205 d | 71% · 65% | 0,24 · 19,8 |
| **11º** [Pullback](pullback-na-media) ·PUL | 1,19 | 1,8 | 204 d | 29% · 60% | −0,02 · 4,9 |
| **12º** [BB explosão](explosao-da-bollinger) ·TEN | 0,84 | 0,7 | 273 d | 150% · 58% | 0,27 · 19,4 |
| **13º** [Onda](vai-na-onda) ·OND | 0,83 | 0,7 | 471 d | 150% · 58% | 0,13 · 19,1 |
| **14º** [Extremos sem](extremos-da-semana-virada) ·EXT | 0,66 | 0,4 | 545 d | 150% · 61% | 0,17 · 9,4 |
| **15º** [VWAP](bandas-de-vwap) ·TEN | 0,47 | 0,2 | 511 d | 150% · 56% | 0,32 · 25,1 |
| **16º** [Quinta](primeira-vela-de-quinta) ·QUI | 0,77 | 0,4 | 200 d | 47% · 48% | −0,06 · 1,8 |
| **17º** [Fibo 50%](fibo-50-do-dia) ·FIB | 0,65 | 0,4 | 223 d | 30% · 53% | 0,19 · 3,6 |
| **18º** [Rompe 200](rompe-media-200) ·ROM | 0,40 | 0,2 | 208 d | 17% · 44% | 0,13 · 3,3 |

**Resultado: 1 contrato por R\$ 10 mil × arriscando 1% por operação**

| Setup | Ao ano (1 contrato) | Ao ano (risco 1%) | Pior queda (1 contrato) | Pior queda (risco 1%) | Ao vivo desde 27/10 |
|---|---|---|---|---|---|
| **1º** [IFR](ifr-de-tendencia) | +41% | **+64%** | −9% | **−11%** | 22 op · −0,24R |
| **2º** [Bollinger](rompimento-da-bollinger) | +26% | **+52%** | −6% | **−7%** | 3 op · +1,28R |
| **3º** [Donchian](donchian-com-medias) | +43% | **+85%** | −12% | **−24%** | 24 op · +0,77R |
| **4º** [Pôr do sol](por-do-sol) | +17% | **+20%** | −6% | **−3%** | 11 op · +0,30R |
| **5º** [ADX](adx-da-manha) | +40% | **+69%** | −17% | **−31%** | 37 op · +0,47R |
| **6º** [1ª vela 80](primeira-vela-80-min) | +34% | **+49%** | −16% | **−14%** | 11 op · +0,90R |
| **7º** [Duas Médias](reversao-duas-medias) | +26% | **+45%** | −5% | **−8%** | 6 op · +1,76R |
| **8º** [MACD](macd-na-tendencia) | +31% | **+40%** | −18% | **−11%** | 23 op · +0,09R |
| **9º** [Tendência](tendencia-forte-do-dia) | +49% | **+72%** | −18% | **−24%** | 25 op · +0,50R |
| **10º** [GPS médias](gps-de-medias) | +38% | **+69%** | −17% | **−23%** | 24 op · +0,90R |
| **11º** [Pullback](pullback-na-media) | +26% | **+32%** | −6% | **−9%** | 4 op · +0,49R |
| **12º** [BB explosão](explosao-da-bollinger) | +28% | **+42%** | −20% | **−33%** | 19 op · +1,19R |
| **13º** [Onda](vai-na-onda) | +34% | **+43%** | −26% | **−20%** | 20 op · +0,58R |
| **14º** [Extremos sem](extremos-da-semana-virada) | +25% | **+30%** | −28% | **−18%** | 9 op · −0,31R |
| **15º** [VWAP](bandas-de-vwap) | +21% | **+25%** | −31% | **−20%** | 31 op · −0,14R |
| **16º** [Quinta](primeira-vela-de-quinta) | +16% | **+18%** | −8% | **−3%** | 3 op · −0,36R |
| **17º** [Fibo 50%](fibo-50-do-dia) | +21% | **+17%** | −17% | **−3%** | 2 op · +0,20R |
| **18º** [Rompe 200](rompe-media-200) | +17% | **+20%** | −17% | **−10%** | 1 op · −1,02R |

- **IFR de Tendência:** entra na força medida pelo IFR · 10h–11h e 14h–16h
- **Rompimento da Bollinger:** rompimento da banda de Bollinger a favor da tendência · 10h15–11h e 14h–17h30
- **Donchian com Médias:** rompimento de canal a favor da tendência · 10h às 16h
- **Pôr do Sol (17h45):** scalp no fim do pregão, a favor do dia · 17h50 às 18h10
- **ADX da Manhã:** pega o começo da tendência (ADX subindo), stop curto · 10h–11h
- **Primeira Vela de 80 Minutos:** força da primeira vela do dia, alvo longo com stop móvel · entra 10h20
- **Reversão com as Duas Médias:** reversão contra o movimento, a favor do regime das médias · 9h às 12h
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
| ⭐ **Recomendada** (IFR + Pullback + Duas Médias) | 1252 · 33,2% | +831 · 275 pts | 3,02 | **92,5 pts** · +0,34 R | 115.805 pts · R\$ 23.161 |
| **2ª** (IFR + Pullback + Duas Médias + Rompe 200) | 1458 · 34,0% | +825 · 295 pts | 2,79 | **85,7 pts** · +0,32 R | 125.013 pts · R\$ 25.003 |
| **3ª** (Pullback + Duas Médias + Rompe 200 + Bollinger) | 930 · 36,3% | +775 · 284 pts | 2,73 | **101,0 pts** · +0,44 R | 93.949 pts · R\$ 18.790 |
| **4ª** (IFR + Pullback + Duas Médias + Bollinger) | 1514 · 33,8% | +794 · 262 pts | 3,03 | **94,9 pts** · +0,39 R | 143.742 pts · R\$ 28.748 |
| **5ª** (IFR + Pullback + Duas Médias + Rompe 200 + Bollinger) | 1720 · 34,4% | +794 · 281 pts | 2,83 | **88,9 pts** · +0,36 R | 152.951 pts · R\$ 30.590 |
| [ADX](adx-da-manha) | 1822 · 18,3% | +1.129 · 214 pts | 5,27 | **32,0 pts** · +0,14 R | 58.388 pts · R\$ 11.678 |
| [VWAP](bandas-de-vwap) | 1582 · 25,1% | +718 · 222 pts | 3,23 | **13,6 pts** · +0,04 R | 21.492 pts · R\$ 4.298 |
| [Donchian](donchian-com-medias) | 1334 · 19,7% | +1.042 · 195 pts | 5,34 | **48,9 pts** · +0,22 R | 65.168 pts · R\$ 13.034 |
| [BB explosão](explosao-da-bollinger) | 1220 · 26,1% | +753 · 225 pts | 3,34 | **29,6 pts** · +0,12 R | 36.066 pts · R\$ 7.213 |
| [Extremos sem](extremos-da-semana-virada) | 594 · 35,5% | +948 · 444 pts | 2,13 | **50,4 pts** · +0,14 R | 29.911 pts · R\$ 5.982 |
| [Fibo 50%](fibo-50-do-dia) | 227 · 41,9% | +865 · 472 pts | 1,83 | **87,6 pts** · +0,08 R | 19.893 pts · R\$ 3.979 |
| [GPS médias](gps-de-medias) | 1246 · 23,0% | +956 · 228 pts | 4,19 | **44,5 pts** · +0,20 R | 55.477 pts · R\$ 11.095 |
| [IFR](ifr-de-tendencia) | 790 · 32,2% | +818 · 277 pts | 2,95 | **74,7 pts** · +0,26 R | 59.001 pts · R\$ 11.800 |
| [MACD](macd-na-tendencia) | 917 · 22,0% | +1.007 · 227 pts | 4,43 | **44,6 pts** · +0,13 R | 40.943 pts · R\$ 8.189 |
| [Pôr do sol](por-do-sol) | 508 · 53,7% | +123 · 101 pts | 1,22 | **19,6 pts** · +0,07 R | 9.939 pts · R\$ 1.988 |
| [1ª vela 80](primeira-vela-80-min) | 483 · 21,7% | +1.388 · 263 pts | 5,27 | **95,8 pts** · +0,31 R | 46.291 pts · R\$ 9.258 |
| [Quinta](primeira-vela-de-quinta) | 111 · 63,1% | +398 · 481 pts | 0,83 | **73,5 pts** · +0,21 R | 8.161 pts · R\$ 1.632 |
| [Pullback](pullback-na-media) | 307 · 38,1% | +731 · 303 pts | 2,42 | **91,3 pts** · +0,28 R | 28.029 pts · R\$ 5.606 |
| [Duas Médias](reversao-duas-medias) | 155 · 29,0% | +1.166 · 216 pts | 5,41 | **185,6 pts** · +0,86 R | 28.775 pts · R\$ 5.755 |
| [Rompe 200](rompe-media-200) | 206 · 38,8% | +793 · 431 pts | 1,84 | **44,7 pts** · +0,16 R | 9.208 pts · R\$ 1.842 |
| [Bollinger](rompimento-da-bollinger) | 262 · 36,6% | +632 · 197 pts | 3,21 | **106,6 pts** · +0,61 R | 27.937 pts · R\$ 5.587 |
| [Tendência](tendencia-forte-do-dia) | 1776 · 34,6% | +727 · 319 pts | 2,28 | **42,7 pts** · +0,14 R | 75.859 pts · R\$ 15.172 |
| [Onda](vai-na-onda) | 1202 · 35,5% | +900 · 432 pts | 2,08 | **41,2 pts** · +0,11 R | 49.526 pts · R\$ 9.905 |
| Todos os 18 juntos | 14742 · 28,4% | +822 · 263 pts | 3,13 | **45,5 pts** · +0,16 R | 670.063 pts · R\$ 134.013 |

*Taxa de acerto = operações no lucro ÷ total. Payoff = ganho médio ÷ perda média. **Expectativa matemática** = quanto a operação rende em média (acerto × ganho médio − erro × perda média); em **R** é o mesmo em múltiplos do risco (stop + custo), que é o que o tamanho de 1% usa. Lucro total em pontos, já com o custo de 15 pontos por operação.*

## Qual combinação escolher

Não existe uma única "melhor": depende de quanto de queda você aguenta. As três de cima respondem a três perguntas diferentes — e vale reparar que a de maior retorno costuma ser a de maior queda, porque é a mesma coisa vista de dois lados.

| Perfil | Combinação | **⭐ 1% por setup: ao ano · queda** | ⭐ 1% dividido: ao ano · queda | 1 contrato: ao ano · queda | Sharpe treino → teste |
|---|---|---|---|---|---|
| ⭐ **Equilíbrio** (recomendada) | IFR + Pullback + Duas Médias | **+148% · −13,6%** | +49% · −3,8% | +31% · −2,0% | 2,73 → 2,10 |
| 📈 Maior retorno | Tendência | **+72% · −23,6%** | +72% · −23,6% | +49% · −16,1% | 1,58 → 1,21 |
| 🛡️ Menor queda | Pôr do sol + Pullback + Duas Médias + Bollinger | **+145% · −13,8%** | +38% · −2,9% | +24% · −1,1% | 2,80 → 2,44 |

*R\$ 10 mil viraram, na recomendada: R\$ 39.330 com 1 contrato por R\$ 10 mil · R\$ 73.531 com 1% dividido entre os setups · **R\$ 965.919 arriscando 1% por setup**. Nomes: Tendência = Tendência Forte do Dia · ADX = ADX da Manhã · IFR = IFR de Tendência · Pullback = Pullback na Média · VWAP = Bandas de VWAP · Donchian = Donchian com Médias · BB explosão = Explosão da Bollinger · Extremos sem = Extremos da Semana (virada de mão) · Fibo 50% = Pullback no 50% do dia · GPS médias = GPS de Médias · MACD = MACD na Tendência · Pôr do sol = Pôr do Sol (17h45) · 1ª vela 80 = Primeira Vela de 80 Minutos · Quinta = Primeira Vela de Quinta · Duas Médias = Reversão com as Duas Médias · Rompe 200 = Rompimento da Média de 200 · Bollinger = Rompimento da Bollinger · Onda = Vai na Onda.*

### As 5 melhores combinações, lado a lado

A recomendada é a 1ª, mas a diferença para as outras quatro costuma ser pequena, e o que separa uma da outra quase nunca é o retorno. Esta tabela existe para você poder discordar da nota com dados na mão: se duas rendem praticamente o mesmo e uma delas tem metade da pior queda, metade da sequência de perdas e mais margem por operação, é ela que vale a pena — e aumentar um pouco a posição recupera a diferença de retorno com folga. O contrário não funciona: não existe como diminuir a queda de uma carteira ruim sem diminuir o retorno junto.

| | 1ª ⭐ | 2ª | 3ª | 4ª | 5ª |
|---|---|---|---|---|---|
| **Setups** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN |
| **Nota de sobrevivência** (0 a 10) | **8,67** | **8,60** | **8,41** | **8,35** | **8,29** |
| ├ retorno ÷ queda (treino) · peso 2 | 9,0 · nota 9,0 | 9,4 · nota 9,4 | 7,7 · nota 7,7 | 8,8 · nota 8,8 | 8,8 · nota 8,8 |
| ├ expectativa por operação (treino) · peso 2 | +0,39 R · nota 7,8 | +0,37 R · nota 7,3 | +0,49 R · nota 9,8 | +0,39 R · nota 7,8 | +0,37 R · nota 7,4 |
| ├ dias no vermelho (treino) · peso 1 | 35 d · nota 8,5 | 39 d · nota 8,1 | 44 d · nota 7,6 | 39 d · nota 8,1 | 34 d · nota 8,6 |
| └ pior 60 dias (treino) · peso 1 | −0,0% · nota 10,0 | 0,0% · nota 10,0 | −2,0% · nota 8,0 | −1,1% · nota 8,9 | −1,2% · nota 8,8 |
| **Queda de 1 em 20** · 1% dividido (o tamanho recomendado) | **−13%** | **−10%** | **−8%** | **−9%** | **−8%** |
| **Queda de 1 em 20** · 1% por operação (o corte) | **−34%** | **−34%** | **−28%** | **−32%** | **−34%** |
| Operações · acerto | 1.252 · 33,2% | 1.458 · 34,0% | 930 · 36,3% | 1.514 · 33,8% | 1.720 · 34,4% |
| Ganho médio · perda média | +831 · −275 pts | +825 · −295 pts | +775 · −284 pts | +794 · −262 pts | +794 · −281 pts |
| Payoff · fator de lucro | 3,02 · 1,50 | 2,79 · 1,44 | 2,73 · 1,56 | 3,03 · 1,55 | 2,83 · 1,48 |
| **Expectativa** (pts · R) | **92,5 pts · +0,34 R** | **85,7 pts · +0,32 R** | **101,0 pts · +0,44 R** | **94,9 pts · +0,39 R** | **88,9 pts · +0,36 R** |
| Maior sequência de perdas | 12 seguidas | 14 seguidas | 13 seguidas | 16 seguidas | 14 seguidas |
| **Lucro** (pts · R\$, 1 contrato) | **115.805 · R\$ 23.161** | **125.013 · R\$ 25.003** | **93.949 · R\$ 18.790** | **143.742 · R\$ 28.748** | **152.951 · R\$ 30.590** |
| Pior queda em pontos (1 contrato) | −5.719 pts · −R\$ 1.144 | −8.110 pts · −R\$ 1.622 | −6.242 pts · −R\$ 1.248 | −6.916 pts · −R\$ 1.383 | −10.200 pts · −R\$ 2.040 |
| **1% dividido:** ao ano · queda | **+49% · −3,8%** | **+41% · −2,8%** | **+38% · −2,7%** | **+50% · −3,7%** | **+44% · −2,7%** |
| 1% por setup: ao ano · queda | +148% · −13,6% | +161% · −13,2% | +143% · −13,2% | +230% · −17,9% | +247% · −20,0% |
| 1 contrato: ao ano · queda | +31% · −2,0% | +28% · −1,9% | +24% · −1,6% | +30% · −1,7% | +27% · −1,9% |
| Tempo abaixo do topo (1% dividido) | 42 pregões | 49 pregões | 44 pregões | 34 pregões | 47 pregões |
| Pior 60 dias (período todo) | +0,3% | −0,5% | +0,9% | +1,5% | +1,6% |
| Sharpe: treino → teste | 2,73 → 2,10 | 2,62 → 1,79 | 2,65 → 1,73 | 2,86 → 2,36 | 2,76 → 2,08 |
| Sharpe · risco/retorno (período todo) | 2,35 · 9,2 | 2,12 · 7,6 | 2,13 · 6,6 | 2,55 · 10,0 | 2,34 · 7,6 |
| Pior ano · correlação média | +21% · −0,06 | +18% · 0,06 | +16% · 0,03 | +22% · 0,00 | +19% · 0,06 |
| **R\$ 10.000 viraram** (1% dividido) | **R\$ 73.531** | **R\$ 56.626** | **R\$ 50.518** | **R\$ 77.008** | **R\$ 61.903** |

*Referência no mesmo período: CDI +13% ao ano · Ibovespa comprado +10% ao ano com pior queda −22%. **Expectativa** = quanto cada operação rende em média (acerto × ganho médio − erro × perda média); em **R** é o mesmo em múltiplos do risco (stop + custo). **Risco/retorno** = retorno acima do CDI ÷ pior queda, no período todo. **Tempo abaixo do topo** = o maior número de pregões seguidos sem recuperar o valor mais alto já atingido — é o que de fato cansa quem opera. Operações, payoff, expectativa e lucro são das operações dos setups da combinação, com 15 pts de custo; as linhas de ao ano e queda usam o capital no CDI.*

> [!info]- Quando a carteira recomendada mudou (clique para abrir)
> | Desde | Combinação | Setups | Nota | Medida pelo critério |
> |---|---|---|---|---|
> | 02/12/2026 | IFR + Pullback + Duas Médias | 3 | 8,67 | 4 medidas · eficiência e margem com peso 2 |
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
| 1 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA ⭐ | +148% · R\$ 965.919 | −13,6% · 62 d | −23% · **−34%** | 12 seguidas |
| 2 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | +161% · R\$ 1.260.896 | −13,2% · 68 d | −23% · **−34%** | 14 seguidas |
| 3 | Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN | +143% · R\$ 875.090 | −13,2% · 58 d | −18% · **−28%** | 13 seguidas |
| 4 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +230% · R\$ 4.079.519 | −17,9% · 59 d | −22% · **−32%** | 16 seguidas |
| 5 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN | +247% · R\$ 5.294.323 | −20,0% · 61 d | −23% · **−34%** | 14 seguidas |
| 6 | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | +155% · R\$ 1.119.164 | −13,8% · 50 d | −23% · **−34%** | 16 seguidas |
| 7 | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Duas Médias ·DUA | +164% · R\$ 1.328.202 | −13,8% · 65 d | −22% · **−33%** | 13 seguidas |
| 8 | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA | +198% · R\$ 2.447.774 | −18,4% · 52 d | −24% · **−35%** | 19 seguidas |
| 9 | Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | +80% · R\$ 194.997 | −16,7% · 90 d | −18% · **−28%** | 17 seguidas |
| 10 | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | +178% · R\$ 1.730.131 | −13,6% · 61 d | −23% · **−34%** | 16 seguidas |
| 11 | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +251% · R\$ 5.589.093 | −18,1% · 59 d | −22% · **−31%** | 14 seguidas |
| 12 | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | +169% · R\$ 1.456.385 | −15,7% · 68 d | −23% · **−33%** | 17 seguidas |
| 13 | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +273% · R\$ 7.608.224 | −20,7% · 64 d | −26% · **−36%** | 15 seguidas |
| 14 | Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +130% · R\$ 656.129 | −14,3% · 58 d | −17% · **−25%** | 16 seguidas |
| 15 | Fibo 50% ·FIB + IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Duas Médias ·DUA | +172% · R\$ 1.538.847 | −14,0% · 63 d | −22% · **−32%** | 18 seguidas |
| 16 | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +293% · R\$ 9.856.821 | −24,5% · 59 d | −24% · **−34%** | 21 seguidas |
| 17 | Fibo 50% ·FIB + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN | +151% · R\$ 1.019.285 | −14,5% · 66 d | −18% · **−27%** | 15 seguidas |
| 18 | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +239% · R\$ 4.699.513 | −18,1% · 61 d | −22% · **−32%** | 20 seguidas |
| 19 | IFR ·TEN + Duas Médias ·DUA | +112% · R\$ 438.926 | −12,1% · 41 d | −22% · **−34%** | 16 seguidas |
| 20 | Fibo 50% ·FIB + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | +86% · R\$ 228.525 | −16,6% · 90 d | −18% · **−28%** | 12 seguidas |

*Todas as linhas arriscam **1% do capital em cada operação**. em cada setup — não é o tamanho recomendado (que é 1% dividido entre os setups da carteira). e sim o nivelamento que torna o risco comparável: com o mesmo risco por operação. carteira com mais setups fica com mais risco aberto ao mesmo tempo. e é isso que a coluna de queda mostra. **Pior queda real** = o que de fato aconteceu. que foi um sorteio só. **Sorteio** = as mesmas operações em outra ordem. 1.000 vezes: a típica é a mediana e a de 1 em 20 é o percentil 5 — de cada 20 histórias. uma foi pior que aquilo. **Dimensione pela coluna de 1 em 20**. não pela queda real. **Pior sequência** = o maior número de operações perdedoras seguidas.*


**1% × 2% do capital: o que muda**

| Risco total | Por operação | Ao ano | Pior queda | Dias no vermelho | Pior 60 dias | R\$ 10.000 viraram |
|---|---|---|---|---|---|---|
| **1% (recomendado)** | 0,33% | +49% | −4% | 42 d | 0% | R\$ 73.531 |
| 2% (o dobro) | 0,67% | +93% | −9% | 50 d | −2% | R\$ 275.373 |

*Dobrar o risco quase dobra o retorno e quase dobra a queda, mas **não encurta o tempo no vermelho** — esse depende da sequência de acertos e erros, não do tamanho. A validação andando para frente (recalibrando de 6 em 6 meses só com o passado) indicou que esta carteira suporta algo perto de 2%, mas com apenas 7 semestres fora da amostra e nenhum estouro observado a amostra é pequena: zero estouros em 3,5 anos é compatível com uma chance real bem maior que zero. Por isso a recomendação segue 1%.*
### Por que a recomendada é IFR + Pullback + Duas Médias

Ela tirou a maior **nota de sobrevivência**: 8,67 de 10, contra 8,60 da segunda colocada (IFR + Pullback + Duas Médias + Rompe 200). O que isso quer dizer, medida por medida, tudo no treino (até 2023) e sem o CDI na conta de risco — o CDI pinga todo dia, preenche as quedas pequenas e esconde a diferença entre as carteiras:

- **Eficiência:** rende 9,0 vezes ao ano o tamanho da sua pior queda. É a medida que impede uma carteira de ganhar a disputa rendendo um pouco mais e arriscando muito mais — diferença de retorno se resolve com o tamanho da posição, diferença de queda não.
- **Margem:** cada operação rende em média +0,39 R, ou seja, 39% do que arrisca. É a gordura entre o setup e o zero: com margem curta, um custo um pouco maior ou um ano mais fraco já viram prejuízo.
- **Sequência:** passou no máximo 35 pregões seguidos abaixo do topo anterior, e o pior trimestre de toda a série custou −0,0%.
- **Má sorte normal:** em 1.000 histórias alternativas — as mesmas operações em outra ordem — a queda que aparece em 1 de cada 20 é de −13% no tamanho recomendado. e de −34% se cada operação arriscar 1% sozinha. É por esses números que se dimensiona a posição. não pela queda que de fato aconteceu.
- **Fora do treino**, em dados que não participaram de escolha nenhuma, ela entregou +43% ao ano com 1% dividido (Sharpe 2,10).

A correlação média entre os setups dela é −0,06: eles ganham e perdem em momentos diferentes, e é isso que segura a queda. Acrescentar qualquer um dos outros 15 setups aprovados piora a nota dela — a tabela das combinações mostra onde cada mistura fica. A recomendação considera só combinações de **2 ou mais setups**: diversificar protege contra um setup que pare de funcionar, coisa que o backtest não consegue prever. Setups que dependem de um **dia da semana escolhido pelo autor do vídeo** (1ª vela 80, Quinta) ficam fora dos três perfis até os dados novos confirmarem — eles aparecem na tabela abaixo, com ⚠️, mas não são recomendados.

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

Das **12.615** combinações possíveis. a tabela mostra as **30 melhores**.

| # · nota | Combinação | **⭐ 1% por setup: ao ano · queda** | ⭐ 1% dividido: ao ano · queda | Sobrevivência no treino: ret÷queda · dias no vermelho · pior 60 d | Pior ano · correlação |
|---|---|---|---|---|---|
| 1 · **8,67** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+159% · −13,7%** | +41% · −2,5% | 9,2 · 34 d · −0,0% | +20% · −0,01 |
| 2 · **8,67** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA ⭐ | **+148% · −13,6%** | +49% · −3,8% | 9,0 · 35 d · −0,0% | +21% · −0,06 |
| 3 · **8,62** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM ⚠️ | **+173% · −14,4%** | +36% · −2,5% | 9,6 · 39 d · −0,0% | +18% · 0,05 |
| 4 · **8,60** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | **+161% · −13,2%** | +41% · −2,8% | 9,4 · 39 d · 0,0% | +18% · 0,06 |
| 5 · **8,59** | Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN ⚠️ | **+154% · −14,2%** | +34% · −2,2% | 8,6 · 44 d · −1,8% | +16% · 0,04 |
| 6 · **8,50** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+245% · −18,0%** | +43% · −2,7% | 9,3 · 39 d · −1,0% | +21% · 0,01 |
| 7 · **8,41** | Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN | **+143% · −13,2%** | +38% · −2,7% | 7,7 · 44 d · −2,0% | +16% · 0,03 |
| 8 · **8,35** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+230% · −17,9%** | +50% · −3,7% | 8,8 · 39 d · −1,1% | +22% · 0,00 |
| 9 · **8,29** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN | **+247% · −20,0%** | +44% · −2,7% | 8,8 · 34 d · −1,2% | +19% · 0,06 |
| 10 · **8,28** | Fibo 50% ·FIB + IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+167% · −13,9%** | +35% · −1,9% | 8,9 · 35 d · −0,3% | +19% · 0,03 |
| 11 · **8,08** | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+155% · −13,8%** | +40% · −2,7% | 8,3 · 35 d · −0,5% | +19% · 0,02 |
| 12 · **8,07** | Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM ⚠️ | **+89% · −17,6%** | +29% · −4,0% | 8,6 · 79 d · −2,4% | +15% · 0,06 |
| 13 · **8,03** | IFR ·TEN + Pôr do sol ·POR + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+176% · −13,9%** | +36% · −2,0% | 9,5 · 39 d · −0,4% | +20% · 0,02 |
| 14 · **8,01** | IFR ·TEN + MACD ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+212% · −18,5%** | +41% · −2,9% | 9,6 · 37 d · −0,1% | +23% · 0,01 |
| 15 · **7,99** | IFR ·TEN + Quinta ·QUI + Duas Médias ·DUA ⚠️ | **+122% · −12,1%** | +43% · −3,4% | 8,4 · 41 d · −0,7% | +23% · 0,00 |
| 16 · **7,94** | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Duas Médias ·DUA | **+164% · −13,8%** | +41% · −2,5% | 9,2 · 39 d · −0,5% | +21% · −0,02 |
| 17 · **7,92** | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+198% · −18,4%** | +47% · −4,0% | 9,4 · 37 d · −0,3% | +25% · 0,00 |
| 18 · **7,89** | Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+140% · −13,5%** | +37% · −2,9% | 6,6 · 61 d · −1,7% | +18% · 0,02 |
| 19 · **7,86** | Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | **+80% · −16,7%** | +33% · −5,2% | 8,3 · 82 d · −3,2% | +14% · 0,07 |
| 20 · **7,85** | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | **+178% · −13,6%** | +37% · −2,4% | 9,0 · 39 d · −0,4% | +19% · 0,04 |
| 21 · **7,83** | IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+251% · −18,1%** | +44% · −2,7% | 9,1 · 39 d · −1,4% | +21% · 0,00 |
| 22 · **7,82** | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | **+169% · −15,7%** | +36% · −2,6% | 7,8 · 39 d · −0,3% | +18% · 0,08 |
| 23 · **7,64** | IFR ·TEN + Quinta ·QUI + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN ⚠️ | **+212% · −19,7%** | +40% · −3,1% | 8,4 · 43 d · −2,2% | +20% · 0,07 |
| 24 · **7,59** | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+273% · −20,7%** | +46% · −3,7% | 7,7 · 34 d · −0,6% | +20% · 0,06 |
| 25 · **7,58** | Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+130% · −14,3%** | +44% · −4,4% | 6,0 · 66 d · −1,9% | +18% · −0,02 |
| 26 · **7,55** | Fibo 50% ·FIB + IFR ·TEN + Pôr do sol ·POR + Pullback ·PUL + Duas Médias ·DUA | **+172% · −14,0%** | +36% · −2,0% | 8,6 · 39 d · −0,9% | +19% · 0,00 |
| 27 · **7,55** | Fibo 50% ·FIB + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM ⚠️ | **+95% · −17,6%** | +27% · −3,0% | 8,4 · 79 d · −2,0% | +15% · 0,05 |
| 28 · **7,53** | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+293% · −24,5%** | +48% · −3,8% | 8,5 · 39 d · −1,2% | +25% · 0,06 |
| 29 · **7,53** | Fibo 50% ·FIB + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM + Bollinger ·TEN | **+151% · −14,5%** | +33% · −2,3% | 6,4 · 44 d · −2,1% | +16% · 0,05 |
| 30 · **7,52** | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+239% · −18,1%** | +43% · −3,0% | 7,1 · 39 d · −1,5% | +20% · 0,06 |
| | *CDI* | *+13% · 0%* | — | — | — |
| | *Ibovespa comprado* | *+10% · −21,5%* | — | — | — |

**A melhor de cada tamanho** — quanto muda acrescentar mais um setup à carteira:

| Setups | Melhor combinação desse tamanho | 1% dividido: ao ano · queda | Dias no vermelho | Pior 60 dias |
|---|---|---|---|---|
| 1 | Pullback ·PUL | +32% · −9,1% | 137 d | −5,5% |
| 2 | IFR ·TEN + Duas Médias ·DUA | +56% · −5,6% | 41 d | −1,3% |
| 3 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA ⭐ | +49% · −3,8% | 35 d | −0,0% |
| 4 | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA | +41% · −2,5% | 34 d | −0,0% |
| 5 | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Rompe 200 ·ROM | +36% · −2,5% | 39 d | −0,0% |

**As 12.615 combinações completas** ficam fora da página. numa planilha: [**planilha (.xlsx)**](setups/combinacoes.xlsx) (2.718 KB). Lá os números são numéricos de verdade, então dá para ordenar e filtrar por qualquer coluna — coisa que a lista na página não permitia. Ela saiu daqui porque deixava a página pesada demais para abrir.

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
| **·DUA** | Duas Médias | — |
| **·ROM** | Rompe 200 | — |
| **·OND** | Onda | — |

*Dois setups caem na mesma família quando a correlação mensal entre eles passa de 0,45 (ligação por vizinhança: se A anda com B e B anda com C, os três ficam juntos). A sigla vem do setup com mais operações da família. **⚠️ família com mais de um setup = uma aposta só, não várias:** operar dois deles com 1% cada arrisca perto de 2% na mesma ideia, e eles tendem a entrar no mesmo lado nos mesmos dias. As famílias são recalculadas a cada geração — se a correlação mudar, os grupos mudam.*

> [!example]- Quantas vezes operaram no mesmo dia (clique para abrir)
> - **ADX** e **VWAP**: 64% dos dias em que pelo menos um deles operou
> - **ADX** e **Donchian**: 67% dos dias em que pelo menos um deles operou
> - **ADX** e **BB explosão**: 64% dos dias em que pelo menos um deles operou
> - **ADX** e **Extremos sem**: 29% dos dias em que pelo menos um deles operou
> - **ADX** e **Fibo 50%**: 19% dos dias em que pelo menos um deles operou
> - **ADX** e **GPS médias**: 71% dos dias em que pelo menos um deles operou
> - **ADX** e **IFR**: 48% dos dias em que pelo menos um deles operou
> - **ADX** e **MACD**: 54% dos dias em que pelo menos um deles operou
> - **ADX** e **Pôr do sol**: 39% dos dias em que pelo menos um deles operou
> - **ADX** e **1ª vela 80**: 36% dos dias em que pelo menos um deles operou
> - **ADX** e **Quinta**: 8% dos dias em que pelo menos um deles operou
> - **ADX** e **Pullback**: 20% dos dias em que pelo menos um deles operou
> - **ADX** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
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
> - **VWAP** e **1ª vela 80**: 35% dos dias em que pelo menos um deles operou
> - **VWAP** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **VWAP** e **Pullback**: 26% dos dias em que pelo menos um deles operou
> - **VWAP** e **Duas Médias**: 10% dos dias em que pelo menos um deles operou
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
> - **Donchian** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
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
> - **BB explosão** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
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
> - **Extremos sem** e **Duas Médias**: 6% dos dias em que pelo menos um deles operou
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
> - **Fibo 50%** e **Duas Médias**: 7% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Rompe 200**: 11% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Bollinger**: 14% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Tendência**: 24% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Onda**: 16% dos dias em que pelo menos um deles operou
> - **GPS médias** e **IFR**: 49% dos dias em que pelo menos um deles operou
> - **GPS médias** e **MACD**: 55% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Pôr do sol**: 38% dos dias em que pelo menos um deles operou
> - **GPS médias** e **1ª vela 80**: 36% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Pullback**: 20% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Rompe 200**: 14% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Bollinger**: 24% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Tendência**: 62% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Onda**: 61% dos dias em que pelo menos um deles operou
> - **IFR** e **MACD**: 55% dos dias em que pelo menos um deles operou
> - **IFR** e **Pôr do sol**: 44% dos dias em que pelo menos um deles operou
> - **IFR** e **1ª vela 80**: 29% dos dias em que pelo menos um deles operou
> - **IFR** e **Quinta**: 7% dos dias em que pelo menos um deles operou
> - **IFR** e **Pullback**: 10% dos dias em que pelo menos um deles operou
> - **IFR** e **Duas Médias**: 10% dos dias em que pelo menos um deles operou
> - **IFR** e **Rompe 200**: 12% dos dias em que pelo menos um deles operou
> - **IFR** e **Bollinger**: 22% dos dias em que pelo menos um deles operou
> - **IFR** e **Tendência**: 50% dos dias em que pelo menos um deles operou
> - **IFR** e **Onda**: 45% dos dias em que pelo menos um deles operou
> - **MACD** e **Pôr do sol**: 46% dos dias em que pelo menos um deles operou
> - **MACD** e **1ª vela 80**: 31% dos dias em que pelo menos um deles operou
> - **MACD** e **Quinta**: 8% dos dias em que pelo menos um deles operou
> - **MACD** e **Pullback**: 17% dos dias em que pelo menos um deles operou
> - **MACD** e **Duas Médias**: 11% dos dias em que pelo menos um deles operou
> - **MACD** e **Rompe 200**: 12% dos dias em que pelo menos um deles operou
> - **MACD** e **Bollinger**: 21% dos dias em que pelo menos um deles operou
> - **MACD** e **Tendência**: 67% dos dias em que pelo menos um deles operou
> - **MACD** e **Onda**: 51% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **1ª vela 80**: 27% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Pullback**: 18% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Rompe 200**: 16% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Bollinger**: 21% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Tendência**: 48% dos dias em que pelo menos um deles operou
> - **Pôr do sol** e **Onda**: 42% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Quinta**: 13% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Pullback**: 15% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Duas Médias**: 7% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Rompe 200**: 11% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Bollinger**: 17% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Tendência**: 35% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Onda**: 36% dos dias em que pelo menos um deles operou
> - **Quinta** e **Pullback**: 7% dos dias em que pelo menos um deles operou
> - **Quinta** e **Duas Médias**: 3% dos dias em que pelo menos um deles operou
> - **Quinta** e **Rompe 200**: 6% dos dias em que pelo menos um deles operou
> - **Quinta** e **Bollinger**: 5% dos dias em que pelo menos um deles operou
> - **Quinta** e **Tendência**: 10% dos dias em que pelo menos um deles operou
> - **Quinta** e **Onda**: 8% dos dias em que pelo menos um deles operou
> - **Pullback** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
> - **Pullback** e **Rompe 200**: 21% dos dias em que pelo menos um deles operou
> - **Pullback** e **Bollinger**: 11% dos dias em que pelo menos um deles operou
> - **Pullback** e **Tendência**: 27% dos dias em que pelo menos um deles operou
> - **Pullback** e **Onda**: 22% dos dias em que pelo menos um deles operou
> - **Duas Médias** e **Rompe 200**: 12% dos dias em que pelo menos um deles operou
> - **Duas Médias** e **Bollinger**: 7% dos dias em que pelo menos um deles operou
> - **Duas Médias** e **Tendência**: 10% dos dias em que pelo menos um deles operou
> - **Duas Médias** e **Onda**: 9% dos dias em que pelo menos um deles operou
> - **Rompe 200** e **Bollinger**: 11% dos dias em que pelo menos um deles operou
> - **Rompe 200** e **Tendência**: 17% dos dias em que pelo menos um deles operou
> - **Rompe 200** e **Onda**: 13% dos dias em que pelo menos um deles operou
> - **Bollinger** e **Tendência**: 21% dos dias em que pelo menos um deles operou
> - **Bollinger** e **Onda**: 18% dos dias em que pelo menos um deles operou
> - **Tendência** e **Onda**: 64% dos dias em que pelo menos um deles operou

![Quedas da carteira](setups/img/carteira_queda.png)

## Ano a ano

*Com 1 contrato por R\$ 10 mil (capital dividido). Todos = os 18 setups juntos · Recomendada = IFR + Pullback + Duas Médias · Rec. 1% = a recomendada arriscando 1% por operação · 2ª a 5ª = as outras quatro melhores combinações, na ordem da nota.*

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **⭐ Rec. 1%** | +0,5% | +388,7% | +98,6% | +79,4% | +128,6% | +141,3% | **+9559,2%** (+147,8% · R\$ 965.919) |
| **⭐ 1ª · IFR + Pullback + Duas Médias** | +1,9% | +45,7% | +24,4% | +20,9% | +30,9% | +34,5% | **+293,3%** (+31,3% · R\$ 39.330) |
| **2ª · IFR + Pullback + Duas Médias + Rompe 200** | +0,3% | +39,5% | +25,1% | +18,3% | +32,0% | +24,6% | **+240,2%** (+27,5% · R\$ 34.017) |
| **3ª · Pullback + Duas Médias + Rompe 200 + Bollinger** | +2,2% | +30,8% | +23,6% | +16,4% | +28,4% | +18,2% | **+192,0%** (+23,7% · R\$ 29.203) |
| **4ª · IFR + Pullback + Duas Médias + Bollinger** | +2,4% | +38,3% | +24,1% | +21,5% | +33,3% | +31,3% | **+273,8%** (+29,9% · R\$ 37.380) |
| **5ª · IFR + Pullback + Duas Médias + Rompe 200 + Bollinger** | +1,0% | +35,0% | +24,7% | +19,3% | +33,6% | +24,1% | **+236,2%** (+27,2% · R\$ 33.622) |
| **ADX** | +2,1% | +29,8% | +12,0% | +36,5% | +66,6% | +58,7% | **+435,7%** (+39,6% · R\$ 53.570) |
| **VWAP** | +0,6% | +37,6% | +4,1% | +10,4% | +42,4% | +14,8% | **+160,1%** (+20,9% · R\$ 26.005) |
| **Donchian** | −6,9% | +74,2% | +29,5% | +17,2% | +46,7% | +70,5% | **+516,0%** (+43,5% · R\$ 61.596) |
| **BB explosão** | −5,6% | +20,6% | +36,6% | +3,3% | +41,4% | +54,7% | **+251,3%** (+28,3% · R\$ 35.135) |
| **Extremos sem** | +6,1% | +28,5% | +5,7% | +29,5% | +26,8% | +30,3% | **+208,1%** (+25,0% · R\$ 30.809) |
| **Fibo 50%** | +3,5% | +46,3% | +10,2% | +14,2% | +28,7% | +7,4% | **+163,3%** (+21,2% · R\$ 26.327) |
| **GPS médias** | −0,6% | +40,1% | +54,4% | +22,4% | +15,5% | +66,3% | **+405,3%** (+37,9% · R\$ 50.533) |
| **IFR** | −3,6% | +51,5% | +28,3% | +30,7% | +55,3% | +48,4% | **+464,8%** (+41,0% · R\$ 56.481) |
| **MACD** | −2,9% | +20,7% | +25,7% | +36,6% | +40,1% | +36,8% | **+285,6%** (+30,7% · R\$ 38.557) |
| **Pôr do sol** | +3,9% | +16,5% | +11,6% | +21,5% | +17,1% | +16,2% | **+123,3%** (+17,3% · R\$ 22.331) |
| **1ª vela 80** | +7,7% | +9,1% | +27,7% | +37,8% | +46,7% | +43,7% | **+335,9%** (+34,0% · R\$ 43.594) |
| **Quinta** | +4,0% | +18,1% | +15,3% | +16,4% | +21,9% | +7,0% | **+115,1%** (+16,4% · R\$ 21.505) |
| **Pullback** | +7,5% | +47,1% | +19,7% | +10,8% | +21,2% | +23,7% | **+214,5%** (+25,5% · R\$ 31.445) |
| **Duas Médias** | +2,1% | +36,8% | +24,4% | +21,2% | +17,8% | +29,9% | **+221,9%** (+26,1% · R\$ 32.189) |
| **Rompe 200** | −4,6% | +22,0% | +26,7% | +10,6% | +34,6% | −1,6% | **+116,1%** (+16,5% · R\$ 21.609) |
| **Bollinger** | +4,0% | +18,2% | +22,8% | +23,1% | +40,2% | +21,7% | **+217,0%** (+25,7% · R\$ 31.699) |
| **Tendência** | −1,7% | +58,4% | +50,3% | +21,6% | +32,2% | +95,6% | **+635,9%** (+48,6% · R\$ 73.588) |
| **Onda** | −3,9% | +5,0% | +26,9% | +62,1% | +22,7% | +68,5% | **+329,3%** (+33,6% · R\$ 42.932) |
| **Todos** | −0,7% | +38,0% | +17,5% | +19,2% | +45,2% | +46,7% | **+309,0%** (+32,3% · R\$ 40.903) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +12,8% | **+83,5%** (+12,8% · R\$ 18.351) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +7,1% | **+63,5%** (+10,3% · R\$ 16.355) |
| *Quem ganhou* | *1ª vela 80* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 02/12/2026.

![Retorno por ano da carteira](setups/img/carteira_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ⭐ IFR + Pullback + Duas Médias | IFR + Pullback + Duas Médias + Rompe 200 | Pullback + Duas Médias + Rompe 200 + Bollinger | IFR + Pullback + Duas Médias + Bollinger | IFR + Pullback + Duas Médias + Rompe 200 + Bollinger | CDI |
> |---|---|---|---|---|---|---|
> | nov/2021 | +0,4% | −0,6% | +0,6% | +1,0% | +0,1% | +0,6% |
> | dez/2021 | +1,5% | +0,9% | +1,6% | +1,4% | +0,9% | +0,7% |
> | jan/2022 | +5,1% | +5,1% | +4,0% | +4,4% | +4,5% | +0,7% |
> | fev/2022 | +1,1% | +0,4% | +1,2% | +1,0% | +0,4% | +0,8% |
> | mar/2022 | +4,4% | +4,5% | +3,3% | +4,1% | +4,2% | +0,9% |
> | abr/2022 | +2,8% | +2,3% | +3,0% | +2,9% | +2,5% | +0,8% |
> | mai/2022 | +1,8% | +1,6% | +1,1% | +1,4% | +1,3% | +1,0% |
> | jun/2022 | +4,3% | +3,4% | +2,7% | +3,4% | +2,9% | +1,0% |
> | jul/2022 | +0,8% | +1,0% | +0,9% | +0,7% | +0,9% | +1,0% |
> | ago/2022 | +5,4% | +5,3% | +3,3% | +5,0% | +4,9% | +1,2% |
> | set/2022 | +1,3% | +0,8% | +1,2% | +1,1% | +0,7% | +1,1% |
> | out/2022 | +4,5% | +3,0% | +1,9% | +3,8% | +2,8% | +1,0% |
> | nov/2022 | +3,5% | +3,6% | +3,8% | +3,2% | +3,4% | +1,0% |
> | dez/2022 | +3,4% | +2,8% | +0,9% | +2,2% | +1,9% | +1,1% |
> | jan/2023 | +1,9% | +2,2% | +3,1% | +2,8% | +2,9% | +1,1% |
> | fev/2023 | +3,0% | +3,6% | +3,7% | +2,7% | +3,2% | +0,9% |
> | mar/2023 | +0,9% | +0,6% | +0,7% | +0,9% | +0,7% | +1,2% |
> | abr/2023 | +1,1% | +1,1% | +0,4% | +0,7% | +0,8% | +0,9% |
> | mai/2023 | +2,3% | +2,5% | +2,4% | +1,9% | +2,1% | +1,1% |
> | jun/2023 | +3,1% | +2,6% | +3,5% | +3,5% | +3,0% | +1,1% |
> | jul/2023 | +2,8% | +3,3% | +2,3% | +2,6% | +3,1% | +1,1% |
> | ago/2023 | +2,0% | +2,1% | +0,9% | +1,6% | +1,7% | +1,1% |
> | set/2023 | +0,4% | 0,0% | +0,9% | +1,2% | +0,7% | +1,0% |
> | out/2023 | +2,3% | +2,2% | +1,4% | +1,9% | +1,9% | +1,0% |
> | nov/2023 | +1,7% | +2,4% | +2,3% | +1,7% | +2,3% | +0,9% |
> | dez/2023 | +0,7% | −0,0% | −0,2% | +0,5% | −0,1% | +0,9% |
> | jan/2024 | +1,4% | +1,3% | +2,4% | +2,0% | +1,8% | +1,0% |
> | fev/2024 | +2,0% | +1,2% | +0,1% | +1,8% | +1,2% | +0,8% |
> | mar/2024 | +1,2% | +2,5% | +2,1% | +0,9% | +2,0% | +0,8% |
> | abr/2024 | +2,0% | +1,8% | +1,1% | +2,1% | +1,9% | +0,9% |
> | mai/2024 | +1,1% | +0,8% | +1,4% | +1,1% | +0,9% | +0,8% |
> | jun/2024 | +2,5% | +1,9% | +1,8% | +2,1% | +1,7% | +0,8% |
> | jul/2024 | +1,3% | +1,2% | +0,6% | +1,3% | +1,2% | +0,9% |
> | ago/2024 | +0,6% | +0,6% | +0,8% | +1,2% | +1,1% | +0,9% |
> | set/2024 | +3,7% | +3,8% | +3,7% | +3,3% | +3,4% | +0,8% |
> | out/2024 | +1,1% | −0,3% | −0,2% | +1,3% | +0,2% | +0,9% |
> | nov/2024 | +1,1% | +1,0% | +0,3% | +1,3% | +1,2% | +0,8% |
> | dez/2024 | +1,2% | +1,2% | +1,1% | +1,4% | +1,4% | +0,8% |
> | jan/2025 | +2,1% | +2,6% | +2,0% | +2,3% | +2,7% | +1,0% |
> | fev/2025 | +3,3% | +4,3% | +3,2% | +3,0% | +3,8% | +1,0% |
> | mar/2025 | −0,4% | −0,8% | +0,7% | +1,2% | +0,5% | +1,0% |
> | abr/2025 | +0,5% | +0,7% | +0,4% | +0,2% | +0,4% | +1,1% |
> | mai/2025 | +4,3% | +3,7% | +3,1% | +4,4% | +3,8% | +1,1% |
> | jun/2025 | +2,7% | +2,2% | +1,9% | +2,3% | +2,0% | +1,1% |
> | jul/2025 | +2,0% | +1,8% | +2,2% | +2,1% | +1,9% | +1,3% |
> | ago/2025 | +5,6% | +4,5% | +3,0% | +6,3% | +5,3% | +1,2% |
> | set/2025 | −0,4% | +0,6% | +1,8% | 0,0% | +0,7% | +1,2% |
> | out/2025 | +2,6% | +2,5% | +2,7% | +2,7% | +2,6% | +1,3% |
> | nov/2025 | +1,9% | +1,7% | +0,9% | +2,2% | +1,9% | +1,1% |
> | dez/2025 | +3,2% | +4,6% | +3,3% | +2,5% | +3,8% | +1,1% |
> | jan/2026 | +2,0% | +3,0% | +3,1% | +2,9% | +3,5% | +1,2% |
> | fev/2026 | +0,2% | −0,3% | −0,6% | +0,2% | −0,2% | +1,0% |
> | mar/2026 | +3,4% | +1,5% | +1,3% | +2,6% | +1,3% | +1,2% |
> | abr/2026 | +3,5% | +2,6% | +3,1% | +5,0% | +3,9% | +1,1% |
> | mai/2026 | +2,8% | +1,4% | −0,2% | +1,9% | +0,9% | +1,1% |
> | jun/2026 | +1,3% | +0,7% | +1,1% | +0,8% | +0,3% | +1,1% |
> | jul/2026 | +3,2% | +3,5% | +1,3% | +2,4% | +2,8% | +1,2% |
> | ago/2026 | +4,6% | +3,7% | +3,0% | +4,2% | +3,6% | +1,1% |
> | set/2026 | +3,1% | +1,8% | +2,2% | +2,6% | +1,7% | +1,1% |
> | out/2026 | +5,0% | +3,7% | +0,1% | +3,5% | +2,8% | +1,1% |
> | nov/2026 | +1,6% | +1,1% | +2,6% | +2,1% | +1,6% | +1,0% |
> | dez/2026 | −0,4% | −0,3% | −0,1% | −0,5% | −0,4% | +0,1% |
> | **Acumulado** | **+293,3%** | **+240,2%** | **+192,0%** | **+273,8%** | **+236,2%** | **+83,5%** |
>
> *As 5 melhores combinações com 1 contrato por R\$ 10 mil. Cada setup tem o mês a mês dele na própria página.*

### Ano a ano arriscando 1% por operação

Os mesmos setups e carteiras, mas com o tamanho sugerido: cada operação usa os contratos que fazem o stop (mais o custo) custar **1% do capital do momento** — a posição diminui nas fases ruins e cresce nas boas. Na carteira, cada setup arrisca 1% do capital total.

*Recomendada = IFR + Pullback + Duas Médias. **÷** = 1% dividido entre os setups da carteira (o mesmo risco total de um setup sozinho — compare com as colunas de cada setup). **2ª a 5ª ÷** = as outras melhores combinações, também com 1% dividido: é a comparação mais justa entre elas. **Todos ⚠️** = os 18 setups com 1% cada: até 18% de risco aberto ao mesmo tempo, por isso rende e cai muito mais.*

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **⭐ 1ª · IFR + Pullback + Duas Médias** | +0,5% | +388,7% | +98,6% | +79,4% | +128,6% | +141,3% | **+9559,2%** (+147,8% · R\$ 965.919) |
| **⭐ 1ª · IFR + Pullback + Duas Médias ÷** | +1,1% | +87,3% | +37,9% | +31,3% | +45,7% | +47,2% | **+635,3%** (+48,6% · R\$ 73.531) |
| **2ª · IFR + Pullback + Duas Médias + Rompe 200 ÷** | −0,2% | +69,2% | +35,5% | +26,2% | +44,5% | +35,7% | **+466,3%** (+41,1% · R\$ 56.626) |
| **3ª · Pullback + Duas Médias + Rompe 200 + Bollinger ÷** | +3,9% | +49,3% | +34,1% | +28,0% | +47,9% | +28,4% | **+405,2%** (+37,9% · R\$ 50.518) |
| **4ª · IFR + Pullback + Duas Médias + Bollinger ÷** | +2,5% | +71,5% | +39,0% | +37,7% | +60,1% | +43,1% | **+670,1%** (+50,0% · R\$ 77.008) |
| **5ª · IFR + Pullback + Duas Médias + Rompe 200 + Bollinger ÷** | +1,1% | +60,8% | +36,8% | +32,2% | +56,1% | +34,8% | **+519,0%** (+43,6% · R\$ 61.903) |
| **ADX** | +2,0% | +51,0% | +7,4% | +71,5% | +164,2% | +88,4% | **+1313,6%** (+69,2% · R\$ 141.362) |
| **VWAP** | +0,3% | +41,5% | +1,5% | +10,3% | +61,5% | +21,3% | **+211,2%** (+25,3% · R\$ 31.118) |
| **Donchian** | −14,9% | +173,6% | +51,8% | +25,9% | +129,6% | +119,2% | **+2140,0%** (+85,4% · R\$ 224.003) |
| **BB explosão** | −12,2% | +24,2% | +66,0% | −10,9% | +100,5% | +81,9% | **+487,8%** (+42,2% · R\$ 58.775) |
| **Extremos sem** | +5,5% | +42,6% | +0,9% | +39,3% | +35,4% | +31,6% | **+276,8%** (+30,1% · R\$ 37.685) |
| **Fibo 50%** | +2,0% | +23,6% | +11,4% | +13,0% | +21,9% | +11,8% | **+116,5%** (+16,6% · R\$ 21.646) |
| **GPS médias** | −4,2% | +68,9% | +118,4% | +46,2% | +29,3% | +111,7% | **+1314,3%** (+69,2% · R\$ 141.428) |
| **IFR** | −9,3% | +108,3% | +45,0% | +48,1% | +88,9% | +59,4% | **+1121,1%** (+64,4% · R\$ 122.112) |
| **MACD** | −2,8% | +27,8% | +30,3% | +51,6% | +60,7% | +37,8% | **+443,3%** (+39,9% · R\$ 54.331) |
| **Pôr do sol** | +4,7% | +21,1% | +10,0% | +33,5% | +18,5% | +15,8% | **+155,3%** (+20,5% · R\$ 25.530) |
| **1ª vela 80** | +10,2% | +7,2% | +36,6% | +73,1% | +77,3% | +48,4% | **+634,7%** (+48,6% · R\$ 73.465) |
| **Quinta** | +4,2% | +19,1% | +16,4% | +19,2% | +23,5% | +9,0% | **+131,6%** (+18,1% · R\$ 23.159) |
| **Pullback** | +10,2% | +70,5% | +24,7% | +9,6% | +29,0% | +24,0% | **+310,7%** (+32,4% · R\$ 41.070) |
| **Duas Médias** | +3,0% | +75,2% | +40,1% | +35,9% | +22,2% | +55,2% | **+551,8%** (+45,1% · R\$ 65.177) |
| **Rompe 200** | −4,1% | +23,6% | +27,6% | +11,5% | +40,2% | +5,6% | **+149,6%** (+19,9% · R\$ 24.957) |
| **Bollinger** | +6,4% | +30,1% | +40,6% | +56,8% | +108,7% | +30,3% | **+730,4%** (+52,2% · R\$ 83.043) |
| **Tendência** | −2,9% | +94,7% | +78,7% | +31,5% | +62,2% | +115,1% | **+1449,8%** (+72,3% · R\$ 154.979) |
| **Onda** | −3,7% | +8,2% | +36,6% | +97,1% | +36,3% | +56,9% | **+500,1%** (+42,7% · R\$ 60.007) |
| **Todos ÷** | −3,7% | +65,2% | +26,1% | +26,8% | +97,8% | +69,5% | **+752,6%** (+53,1% · R\$ 85.265) |
| **Todos ⚠️** | −24,4% | +330,4% | +23,0% | +29,2% | +877,6% | +393,7% | **+24867,2%** (+199,3% · R\$ 2.496.722) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +12,8% | **+83,5%** (+12,8% · R\$ 18.351) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +7,1% | **+63,5%** (+10,3% · R\$ 16.355) |
| *Quem ganhou* | *Pullback* | *⭐ 1ª · IFR + Pullback + Duas Médias* | *GPS médias* | *Onda* | *Todos ⚠️* | *Todos ⚠️* | *Todos ⚠️* |

\* ano parcial: os dados vão de 01/11/2021 a 02/12/2026.

> [!example]- Mês a mês arriscando 1% por operação (clique para abrir)
> | Mês | ⭐ IFR + Pullback + Duas Médias ÷ | IFR + Pullback + Duas Médias + Rompe 200 ÷ | Pullback + Duas Médias + Rompe 200 + Bollinger ÷ | IFR + Pullback + Duas Médias + Bollinger ÷ | IFR + Pullback + Duas Médias + Rompe 200 + Bollinger ÷ | CDI |
> |---|---|---|---|---|---|---|
> | nov/2021 | −0,6% | −1,3% | +1,2% | +0,9% | 0,0% | +0,6% |
> | dez/2021 | +1,7% | +1,1% | +2,6% | +1,6% | +1,1% | +0,7% |
> | jan/2022 | +10,2% | +9,2% | +7,0% | +8,8% | +8,3% | +0,7% |
> | fev/2022 | +1,6% | +0,7% | +2,2% | +1,2% | +0,5% | +0,8% |
> | mar/2022 | +8,0% | +7,6% | +5,3% | +7,6% | +7,3% | +0,9% |
> | abr/2022 | +5,4% | +4,2% | +6,1% | +6,1% | +5,0% | +0,8% |
> | mai/2022 | +2,4% | +2,1% | +1,0% | +1,5% | +1,4% | +1,0% |
> | jun/2022 | +8,0% | +6,1% | +4,3% | +6,0% | +4,9% | +1,0% |
> | jul/2022 | +0,4% | +0,6% | +0,4% | +0,4% | +0,6% | +1,0% |
> | ago/2022 | +9,8% | +8,8% | +5,1% | +9,4% | +8,7% | +1,2% |
> | set/2022 | +1,2% | +0,6% | +1,4% | +0,6% | +0,3% | +1,1% |
> | out/2022 | +7,4% | +5,2% | +3,0% | +6,1% | +4,7% | +1,0% |
> | nov/2022 | +4,0% | +3,8% | +4,0% | +3,8% | +3,7% | +1,0% |
> | dez/2022 | +6,8% | +5,3% | +1,2% | +4,0% | +3,4% | +1,1% |
> | jan/2023 | +2,1% | +2,4% | +4,6% | +4,6% | +4,3% | +1,1% |
> | fev/2023 | +6,4% | +6,3% | +6,5% | +5,5% | +5,6% | +0,9% |
> | mar/2023 | +0,2% | +0,1% | +0,2% | +0,2% | +0,1% | +1,2% |
> | abr/2023 | +1,4% | +1,4% | −0,3% | +0,3% | +0,5% | +0,9% |
> | mai/2023 | +3,2% | +3,3% | +2,9% | +2,2% | +2,5% | +1,1% |
> | jun/2023 | +5,8% | +4,6% | +7,3% | +7,5% | +6,2% | +1,1% |
> | jul/2023 | +4,6% | +5,0% | +3,3% | +4,5% | +4,8% | +1,1% |
> | ago/2023 | +2,7% | +2,7% | +0,2% | +1,8% | +2,0% | +1,1% |
> | set/2023 | −0,2% | −0,7% | +2,0% | +2,3% | +1,4% | +1,0% |
> | out/2023 | +3,4% | +3,2% | +1,5% | +2,5% | +2,5% | +1,0% |
> | nov/2023 | +2,5% | +3,4% | +3,3% | +2,7% | +3,4% | +0,9% |
> | dez/2023 | +0,6% | −0,6% | −1,5% | −0,3% | −1,1% | +0,9% |
> | jan/2024 | +2,1% | +1,9% | +4,9% | +4,0% | +3,4% | +1,0% |
> | fev/2024 | +2,9% | +1,6% | −0,1% | +2,9% | +1,9% | +0,8% |
> | mar/2024 | +1,6% | +3,8% | +2,7% | +0,6% | +2,6% | +0,8% |
> | abr/2024 | +2,9% | +2,6% | +1,6% | +3,3% | +3,0% | +0,9% |
> | mai/2024 | +1,9% | +1,4% | +2,5% | +1,8% | +1,4% | +0,8% |
> | jun/2024 | +4,3% | +3,2% | +3,2% | +3,7% | +2,9% | +0,8% |
> | jul/2024 | +1,6% | +1,4% | +0,5% | +1,7% | +1,5% | +0,9% |
> | ago/2024 | −0,0% | 0,0% | +1,7% | +2,3% | +1,9% | +0,9% |
> | set/2024 | +6,7% | +6,4% | +6,6% | +6,0% | +5,9% | +0,8% |
> | out/2024 | +1,4% | −0,8% | +0,1% | +2,3% | +0,4% | +0,9% |
> | nov/2024 | +1,2% | +0,9% | +0,1% | +1,9% | +1,6% | +0,8% |
> | dez/2024 | +1,2% | +1,3% | +1,3% | +1,8% | +1,8% | +0,8% |
> | jan/2025 | +2,9% | +3,5% | +2,9% | +3,9% | +4,2% | +1,0% |
> | fev/2025 | +5,1% | +6,1% | +4,5% | +4,9% | +5,7% | +1,0% |
> | mar/2025 | −1,5% | −1,8% | +2,3% | +2,7% | +1,6% | +1,0% |
> | abr/2025 | +0,4% | +0,5% | −0,0% | −0,5% | −0,2% | +1,1% |
> | mai/2025 | +7,4% | +5,9% | +6,0% | +8,4% | +7,0% | +1,1% |
> | jun/2025 | +4,0% | +3,1% | +2,6% | +3,3% | +2,7% | +1,1% |
> | jul/2025 | +2,6% | +2,3% | +3,3% | +3,1% | +2,7% | +1,3% |
> | ago/2025 | +9,4% | +7,2% | +6,5% | +12,4% | +10,0% | +1,2% |
> | set/2025 | −1,5% | 0,0% | +2,1% | −0,7% | +0,3% | +1,2% |
> | out/2025 | +3,7% | +3,4% | +4,4% | +4,5% | +4,1% | +1,3% |
> | nov/2025 | +2,0% | +1,7% | +1,3% | +3,1% | +2,7% | +1,1% |
> | dez/2025 | +4,3% | +5,7% | +4,1% | +3,6% | +4,9% | +1,1% |
> | jan/2026 | +2,2% | +3,3% | +4,5% | +4,5% | +5,0% | +1,2% |
> | fev/2026 | +0,5% | +0,2% | −0,3% | +0,3% | +0,1% | +1,0% |
> | mar/2026 | +4,1% | +2,6% | +2,3% | +3,1% | +2,1% | +1,2% |
> | abr/2026 | +4,1% | +3,1% | +4,5% | +6,6% | +5,3% | +1,1% |
> | mai/2026 | +3,9% | +2,3% | +0,2% | +2,3% | +1,4% | +1,1% |
> | jun/2026 | +1,9% | +1,2% | +1,5% | +0,7% | +0,4% | +1,1% |
> | jul/2026 | +3,7% | +3,8% | +0,7% | +2,6% | +2,9% | +1,2% |
> | ago/2026 | +6,3% | +5,0% | +4,3% | +6,0% | +5,0% | +1,1% |
> | set/2026 | +4,0% | +2,7% | +3,3% | +3,4% | +2,5% | +1,1% |
> | out/2026 | +6,2% | +4,7% | −0,0% | +4,1% | +3,3% | +1,1% |
> | nov/2026 | +3,3% | +2,4% | +4,8% | +3,9% | +3,1% | +1,0% |
> | dez/2026 | −0,6% | −0,4% | −0,2% | −0,7% | −0,5% | +0,1% |
> | **Acumulado** | **+635,3%** | **+466,3%** | **+405,2%** | **+670,1%** | **+519,0%** | **+83,5%** |
>
> *As 5 melhores combinações com 1% dividido entre os setups de cada uma.*

## Tamanho de posição

Quanto colocar em cada operação da combinação recomendada (**IFR de Tendência + Pullback na Média + Reversão com as Duas Médias**). O que manda é o **risco por operação**: quanto do capital se perde se o stop for atingido (stop + custo, em R\$). Hoje, com 1 contrato para cada R\$ 10.000 dividido entre os setups, cada operação arrisca só ~0,19% do capital — por isso a queda foi tão pequena. Dá para alavancar, mas **a queda cresce mais rápido que o retorno**, e o Sharpe não muda: alavancar não melhora o setup, só aumenta o tamanho dos ganhos e das perdas.

| Regra | Risco por operação | Ao ano | Pior queda (ordem real) | Queda típica (sorteio) | 1 vez em 20, pior que |
|---|---|---|---|---|---|
| Atual: 1 contrato por R\$ 10 mil (capital dividido) | 0,19% | +31% | −2% | −5% | −7% |
| Risco fixo de 0,5% por operação | 0,50% | +70% | −6% | −12% | −18% |
| **Risco fixo de 1% por operação ⭐ sugerido** | 1,00% | **+148%** | **−14%** | −23% | −34% |
| Risco fixo de 2% por operação | 2,00% | +386% | −27% | −41% | −56% |
| Kelly ¼ | 2,83% | +778% | −37% | −56% | −73% |
| Kelly ½ | 5,67% | +2681% | −64% | −84% | −95% |
| Kelly cheio | 11,34% | +2743% | −97% | −99% | −100% |
| Larry Williams 2,5% | 1,73% | +344% | −23% | −38% | −54% |
| Larry Williams 5% | 3,46% | +1124% | −45% | −64% | −80% |
| Larry Williams 10% | 6,91% | +3674% | −77% | −90% | −98% |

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

- **Kelly padrão:** f = acerto − (1 − acerto) ÷ payoff = a fração do capital a arriscar por operação que, em teoria, faz o capital crescer mais rápido. Medido no treino: IFR de Tendência 7,7% · Pullback na Média 19,0% · Reversão com as Duas Médias 14,9%. O problema: o Kelly calculado no backtest é **otimista** (quanto do acerto e do payoff vai se repetir?), e acima do ponto ótimo o retorno cai e a queda explode. Por isso quem usa costuma ficar em ¼ ou ½ Kelly — e mesmo assim as quedas são grandes.
- **Larry Williams:** no campeonato de 1987 ele usou o Kelly como fração do capital ÷ **margem** por contrato — a conta foi de US\$ 10 mil a ~US\$ 2,1 milhões, caiu para ~US\$ 700 mil e terminou o ano em ~US\$ 1,1 milhão. Depois ele passou a usar **contratos = capital × risco% ÷ maior perda já vista por contrato**, com ~5% (cauteloso), 10–12% (moderado) e 15–18% (agressivo). Esses percentuais eram para poucas operações por ano; estes setups operam muitas vezes por mês e a maior perda deles é ~1,4 vezes o stop típico, então **Larry com 2,5% ≈ arriscar 1,7% por operação** — perto do tamanho sugerido.

### Calculadora de contratos (risco de 1% por operação)

**contratos = capital × 1% ÷ ((stop em pts + 15) × R\$ 0,20)** — arredonde para baixo. Calcule para cada setup, a cada operação, com o capital do momento (assim a posição cresce quando ganha e diminui quando perde).

| Setup | Stop hoje · risco por contrato | R\$ 10.000 | R\$ 50.000 | R\$ 100.000 | R\$ 200.000 |
|---|---|---|---|---|---|
| ADX da Manhã | 260 pts · R\$ 55 | 1,8 | 9,1 | 18,2 | 36,3 |
| Bandas de VWAP | 816 pts · R\$ 166 | 0,6 | 3,0 | 6,0 | 12,0 |
| Donchian com Médias | 408 pts · R\$ 85 | 1,2 | 5,9 | 11,8 | 23,7 |
| Explosão da Bollinger | 408 pts · R\$ 85 | 1,2 | 5,9 | 11,8 | 23,7 |
| Extremos da Semana (virada de mão) | 816 pts · R\$ 166 | 0,6 | 3,0 | 6,0 | 12,0 |
| Pullback no 50% do dia | 2.243 pts · R\$ 452 | 0,2 | 1,1 | 2,2 | 4,4 |
| GPS de Médias | 408 pts · R\$ 85 | 1,2 | 5,9 | 11,8 | 23,7 |
| IFR de Tendência ⭐ | 347 pts · R\$ 72 | 1,4 | 6,9 | 13,8 | 27,6 |
| MACD na Tendência | 816 pts · R\$ 166 | 0,6 | 3,0 | 6,0 | 12,0 |
| Pôr do Sol (17h45) | 612 pts · R\$ 125 | 0,8 | 4,0 | 8,0 | 16,0 |
| Primeira Vela de 80 Minutos | 611 pts · R\$ 125 | 0,8 | 4,0 | 8,0 | 16,0 |
| Primeira Vela de Quinta | 816 pts · R\$ 166 | 0,6 | 3,0 | 6,0 | 12,0 |
| Pullback na Média ⭐ | 594 pts · R\$ 122 | 0,8 | 4,1 | 8,2 | 16,4 |
| Reversão com as Duas Médias ⭐ | 200 pts · R\$ 43 | 2,3 | 11,6 | 23,3 | 46,5 |
| Rompimento da Média de 200 | 816 pts · R\$ 166 | 0,6 | 3,0 | 6,0 | 12,0 |
| Rompimento da Bollinger | 342 pts · R\$ 71 | 1,4 | 7,0 | 14,0 | 28,0 |
| Tendência Forte do Dia | 594 pts · R\$ 122 | 0,8 | 4,1 | 8,2 | 16,4 |
| Vai na Onda | 816 pts · R\$ 166 | 0,6 | 3,0 | 6,0 | 12,0 |

*Stops calculados com o ATR (3.962 pts) e o preço (173.650) de hoje — mudam todo dia. ⭐ = setups da combinação recomendada. Com risco de 0,5%, use a metade. Confira a margem de day trade da sua corretora para o número de contratos.*

## Como a carteira é montada

- Cada setup entra com a **versão principal** da sua página.
- O capital é **dividido igualmente** entre os setups da combinação, com 1 contrato para cada R\$ 10.000 dentro de cada setup, e fica aplicado no CDI. O resultado de cada dia é a média dos setups mais o CDI do dia.
- **Risco 1%:** cada setup arrisca 1% do capital total em cada operação (contratos = capital × 1% ÷ (stop + custo) em R\$). Se dois setups estiverem posicionados ao mesmo tempo, o risco aberto é de 2%.
- Custo de 15 pontos por operação, sem imposto. Resultado passado, em backtest.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*
