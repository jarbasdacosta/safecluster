---
title: Carteira de setups
date: 2026-12-07
tags: [setup, carteira]
---

**O que acontece quando os setups aprovados são operados juntos? A carteira divide o capital igualmente entre eles e testa todas as combinações, sempre comparando com o CDI e com o Ibovespa comprado.**

*Página gerada em 07/12/2026 18:44 BRT · dados de 01/11/2021 a 07/12/2026 · [voltar para todos os setups](./)*

> [!success] Em resumo: com R\$ 10.000, operando os 16 setups juntos (capital dividido igualmente, capital no CDI)
> - **R\$ 40.600** (+32% ao ano · pior queda −12% · Sharpe 1,22)
> - CDI: **R\$ 18.378** (+13% ao ano) · Ibovespa: **R\$ 15.999** (+10% ao ano · pior queda −22%)
> - **Combinação recomendada (a 1ª do [ranking de carteiras](../entender/o-ranking)): Extremos da Semana (virada de mão) + IFR de Tendência + Pullback na Média + Reversão com as Duas Médias + Rompimento da Bollinger** — R\$ 36.357, +29% ao ano, pior queda −3%. **Arriscando 1% por operação: R\$ 11.167.820, +302% ao ano, pior queda −21%** (veja o tamanho de posição).
> - **Dobrando o risco (2% dividido em vez de 1%): R\$ 282.968, +94% ao ano, pior queda −8%** — contra +49% ao ano e queda −4% com 1%. O site continua recomendando 1%; o 2% está aí só para você ver os números.
> - **Ao vivo desde 27/10/2026** (dias que nenhum vídeo viu), a recomendada com 1% dividido: **+4,4%** em 28 pregões.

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
| **1º** [IFR](ifr-de-tendencia) ·TEN | 1,51 | 2,9 | 69 d | 150% · 69% | 0,25 · 12,6 |
| **2º** [Bollinger](rompimento-da-bollinger) ·TEN | 1,61 | 2,1 | 84 d | 150% · 65% | 0,27 · 4,2 |
| **3º** [Donchian](donchian-com-medias) ·TEN | 1,36 | 2,2 | 188 d | 115% · 68% | 0,30 · 21,2 |
| **4º** [ADX](adx-da-manha) ·ADX | 1,08 | 1,4 | 198 d | 150% · 65% | 0,23 · 28,9 |
| **5º** [1ª vela 80](primeira-vela-80-min) ·VEL | 1,16 | 1,2 | 298 d | 150% · 63% | 0,13 · 7,7 |
| **6º** [MACD](macd-na-tendencia) ·TEN | 0,91 | 0,8 | 256 d | 150% · 63% | 0,28 · 14,6 |
| **7º** [Duas Médias](reversao-duas-medias) ·DUA | 1,47 | 2,4 | 217 d | 106% · 44% | −0,01 · 2,6 |
| **8º** [Tendência](tendencia-forte-do-dia) ·TEN | 1,30 | 1,8 | 206 d | 90% · 60% | 0,32 · 28,2 |
| **9º** [GPS médias](gps-de-medias) ·TEN | 1,11 | 1,3 | 205 d | 70% · 65% | 0,27 · 19,8 |
| **10º** [Pullback](pullback-na-media) ·PUL | 1,19 | 1,8 | 204 d | 29% · 60% | −0,04 · 4,9 |
| **11º** [BB explosão](explosao-da-bollinger) ·TEN | 0,84 | 0,7 | 273 d | 150% · 58% | 0,32 · 19,4 |
| **12º** [Onda](vai-na-onda) ·OND | 0,78 | 0,7 | 471 d | 150% · 58% | 0,14 · 19,1 |
| **13º** [Extremos sem](extremos-da-semana-virada) ·EXT | 0,62 | 0,3 | 545 d | 150% · 61% | 0,20 · 9,5 |
| **14º** [VWAP](bandas-de-vwap) ·TEN | 0,45 | 0,2 | 511 d | 143% · 56% | 0,35 · 25,1 |
| **15º** [Quinta](primeira-vela-de-quinta) ·QUI | 0,77 | 0,4 | 203 d | 47% · 48% | −0,08 · 1,8 |
| **16º** [Fibo 50%](fibo-50-do-dia) ·FIB | 0,65 | 0,4 | 223 d | 30% · 53% | 0,21 · 3,6 |

**Resultado: 1 contrato por R\$ 10 mil × arriscando 1% por operação**

| Setup | Ao ano (1 contrato) | Ao ano (risco 1%) | Pior queda (1 contrato) | Pior queda (risco 1%) | Ao vivo desde 27/10 |
|---|---|---|---|---|---|
| **1º** [IFR](ifr-de-tendencia) | +41% | **+64%** | −9% | **−11%** | 23 op · −0,27R |
| **2º** [Bollinger](rompimento-da-bollinger) | +26% | **+52%** | −6% | **−7%** | 3 op · +1,28R |
| **3º** [Donchian](donchian-com-medias) | +44% | **+86%** | −12% | **−24%** | 27 op · +0,75R |
| **4º** [ADX](adx-da-manha) | +39% | **+69%** | −17% | **−31%** | 38 op · +0,43R |
| **5º** [1ª vela 80](primeira-vela-80-min) | +34% | **+48%** | −16% | **−14%** | 12 op · +0,74R |
| **6º** [MACD](macd-na-tendencia) | +30% | **+40%** | −18% | **−11%** | 24 op · +0,05R |
| **7º** [Duas Médias](reversao-duas-medias) | +27% | **+58%** | −5% | **−11%** | 6 op · +3,68R |
| **8º** [Tendência](tendencia-forte-do-dia) | +48% | **+71%** | −18% | **−24%** | 27 op · +0,39R |
| **9º** [GPS médias](gps-de-medias) | +38% | **+69%** | −17% | **−23%** | 27 op · +0,79R |
| **10º** [Pullback](pullback-na-media) | +26% | **+32%** | −6% | **−9%** | 4 op · +0,49R |
| **11º** [BB explosão](explosao-da-bollinger) | +28% | **+42%** | −20% | **−33%** | 22 op · +1,01R |
| **12º** [Onda](vai-na-onda) | +32% | **+42%** | −26% | **−20%** | 23 op · +0,37R |
| **13º** [Extremos sem](extremos-da-semana-virada) | +24% | **+30%** | −30% | **−18%** | 11 op · −0,44R |
| **14º** [VWAP](bandas-de-vwap) | +20% | **+25%** | −31% | **−20%** | 32 op · −0,16R |
| **15º** [Quinta](primeira-vela-de-quinta) | +16% | **+18%** | −8% | **−3%** | 3 op · −0,36R |
| **16º** [Fibo 50%](fibo-50-do-dia) | +21% | **+17%** | −17% | **−3%** | 2 op · +0,20R |

- **IFR de Tendência:** entra na força medida pelo IFR · 10h–11h e 14h–16h
- **Rompimento da Bollinger:** rompimento da banda de Bollinger a favor da tendência · 10h15–11h e 14h–17h30
- **Donchian com Médias:** rompimento de canal a favor da tendência · 10h às 16h
- **ADX da Manhã:** pega o começo da tendência (ADX subindo), stop curto · 10h–11h
- **Primeira Vela de 80 Minutos:** força da primeira vela do dia, alvo longo com stop móvel · entra 10h20
- **MACD na Tendência:** tendência do dia confirmada pelo MACD, com break even · 9h–11h30 e 14h–16h
- **Reversão com as Duas Médias:** reversão contra o movimento, a favor do regime das médias · 9h às 12h
- **Tendência Forte do Dia:** segue a tendência já formada (rompimento longe da abertura) · o dia todo, até 17h
- **GPS de Médias:** tendência com alvo longo e stop curto · 10h–11h e 14h–16h
- **Pullback na Média:** entra na volta da correção até a média · 10h30–12h30 e 14h45–15h45
- **Explosão da Bollinger:** rompimento de volatilidade a favor da tendência · 10h às 16h (zera às 17h)
- **Vai na Onda:** segue o fluxo: 3 velas a favor renovando o extremo do dia com volume · 9h45–16h
- **Extremos da Semana (virada de mão):** rompimento dos extremos da semana com reversão no stop · abertura até 15h (ordens); posição zera às 18h20
- **Bandas de VWAP:** rompimento da banda de VWAP a favor da média de 200 · 10h às 16h
- **Primeira Vela de Quinta:** rompimento da primeira vela do dia (dia da semana escolhido) · 9h15
- **Pullback no 50% do dia:** pullback na metade do range do dia, a favor da tendência · 10h às 11h30

*Correlação = com os outros setups (baixa é bom para a carteira). Como o ranking é feito: cada setup ganha uma posição em 4 critérios — **Sharpe** (retorno acima do CDI por oscilação), **retorno acima do CDI ÷ pior queda** (quanto rende para cada 1% de queda que você aguenta), **teste ÷ treino** (quanto do resultado por operação de 2021–2023 se manteve em 2024 em diante; 100% = manteve tudo) e **meses acima do CDI**. Vale a média das 4 posições. Correlação baixa com os outros é bom para a carteira, mas não entra na nota de cada setup.*

### Taxa de acerto, payoff e expectativa

As 5 melhores combinações e cada setup, vistos por operação em vez de por ano. [Ver todas as operações, uma a uma](operacoes).

| | Operações · acerto | Ganho · perda média | Payoff | Expectativa (pts · R) | Lucro total (pts · R\$) |
|---|---|---|---|---|---|
| ⭐ **Recomendada** (Extremos sem + IFR + Pullback + Duas Médias + Bollinger) | 2120 · 33,7% | +847 · 308 pts | 2,75 | **81,6 pts** · +0,34 R | 173.032 pts · R\$ 34.606 |
| **2ª** (Extremos sem + Fibo 50% + IFR + Pullback + Duas Médias + Bollinger) | 2347 · 34,5% | +849 · 322 pts | 2,64 | **82,2 pts** · +0,31 R | 192.925 pts · R\$ 38.585 |
| **3ª** (Extremos sem + IFR + Duas Médias + Bollinger) | 1813 · 33,0% | +869 · 308 pts | 2,82 | **80,0 pts** · +0,35 R | 145.004 pts · R\$ 29.001 |
| **4ª** (Extremos sem + Fibo 50% + MACD + Pullback + Duas Médias + Bollinger) | 2474 · 30,6% | +902 · 297 pts | 3,04 | **70,5 pts** · +0,26 R | 174.376 pts · R\$ 34.875 |
| **5ª** (Extremos sem + Fibo 50% + IFR + MACD + Pullback + Duas Médias) | 3003 · 30,5% | +907 · 300 pts | 3,03 | **68,3 pts** · +0,23 R | 205.083 pts · R\$ 41.017 |
| [ADX](adx-da-manha) | 1823 · 18,3% | +1.129 · 214 pts | 5,27 | **31,9 pts** · +0,14 R | 58.116 pts · R\$ 11.623 |
| [VWAP](bandas-de-vwap) | 1583 · 25,1% | +718 · 223 pts | 3,22 | **13,0 pts** · +0,04 R | 20.644 pts · R\$ 4.129 |
| [Donchian](donchian-com-medias) | 1337 · 19,8% | +1.038 · 195 pts | 5,32 | **49,3 pts** · +0,22 R | 65.941 pts · R\$ 13.188 |
| [BB explosão](explosao-da-bollinger) | 1223 · 26,1% | +753 · 226 pts | 3,33 | **29,4 pts** · +0,12 R | 35.929 pts · R\$ 7.186 |
| [Extremos sem](extremos-da-semana-virada) | 596 · 35,4% | +948 · 446 pts | 2,12 | **47,3 pts** · +0,13 R | 28.162 pts · R\$ 5.632 |
| [Fibo 50%](fibo-50-do-dia) | 227 · 41,9% | +865 · 472 pts | 1,83 | **87,6 pts** · +0,08 R | 19.893 pts · R\$ 3.979 |
| [GPS médias](gps-de-medias) | 1249 · 23,1% | +955 · 229 pts | 4,18 | **44,3 pts** · +0,20 R | 55.376 pts · R\$ 11.075 |
| [IFR](ifr-de-tendencia) | 791 · 32,1% | +818 · 277 pts | 2,95 | **74,1 pts** · +0,26 R | 58.644 pts · R\$ 11.729 |
| [MACD](macd-na-tendencia) | 918 · 22,0% | +1.007 · 228 pts | 4,41 | **43,7 pts** · +0,13 R | 40.095 pts · R\$ 8.019 |
| [1ª vela 80](primeira-vela-80-min) | 484 · 21,7% | +1.388 · 264 pts | 5,26 | **94,3 pts** · +0,31 R | 45.652 pts · R\$ 9.130 |
| [Quinta](primeira-vela-de-quinta) | 111 · 63,1% | +398 · 481 pts | 0,83 | **73,5 pts** · +0,21 R | 8.161 pts · R\$ 1.632 |
| [Pullback](pullback-na-media) | 307 · 38,1% | +731 · 303 pts | 2,42 | **91,3 pts** · +0,28 R | 28.029 pts · R\$ 5.606 |
| [Duas Médias](reversao-duas-medias) | 164 · 22,6% | +1.391 · 167 pts | 8,33 | **184,5 pts** · +1,12 R | 30.260 pts · R\$ 6.052 |
| [Bollinger](rompimento-da-bollinger) | 262 · 36,6% | +632 · 197 pts | 3,21 | **106,6 pts** · +0,61 R | 27.937 pts · R\$ 5.587 |
| [Tendência](tendencia-forte-do-dia) | 1778 · 34,5% | +727 · 320 pts | 2,28 | **42,0 pts** · +0,13 R | 74.596 pts · R\$ 14.919 |
| [Onda](vai-na-onda) | 1205 · 35,4% | +900 · 434 pts | 2,08 | **38,9 pts** · +0,11 R | 46.930 pts · R\$ 9.386 |
| Todos os 16 juntos | 14058 · 27,3% | +874 · 264 pts | 3,31 | **45,8 pts** · +0,17 R | 644.365 pts · R\$ 128.873 |

*Taxa de acerto = operações no lucro ÷ total. Payoff = ganho médio ÷ perda média. **Expectativa matemática** = quanto a operação rende em média (acerto × ganho médio − erro × perda média); em **R** é o mesmo em múltiplos do risco (stop + custo), que é o que o tamanho de 1% usa. Lucro total em pontos, já com o custo de 15 pontos por operação.*

## Qual combinação escolher

Não existe uma única "melhor": depende de quanto de queda você aguenta. As três de cima respondem a três perguntas diferentes — e vale reparar que a de maior retorno costuma ser a de maior queda, porque é a mesma coisa vista de dois lados.

| Perfil | Combinação | **⭐ 1% por setup: ao ano · queda** | ⭐ 1% dividido: ao ano · queda | 1 contrato: ao ano · queda | Sharpe treino → teste |
|---|---|---|---|---|---|
| ⭐ **Recomendada** (1ª do ranking) | Extremos sem + IFR + Pullback + Duas Médias + Bollinger | **+302% · −20,7%** | +49% · −3,7% | +29% · −3,4% | 2,19 → 2,11 |
| 📈 Maior retorno | Tendência | **+71% · −23,6%** | +71% · −23,6% | +48% · −16,1% | 1,58 → 1,17 |
| 🛡️ Menor queda | Pullback + Duas Médias + Bollinger | **+149% · −16,2%** | +49% · −5,1% | +26% · −1,5% | 2,66 → 2,17 |

*R\$ 10 mil viraram, na recomendada: R\$ 36.357 com 1 contrato por R\$ 10 mil · R\$ 74.287 com 1% dividido entre os setups · **R\$ 11.167.820 arriscando 1% por setup**. Nomes: Tendência = Tendência Forte do Dia · ADX = ADX da Manhã · IFR = IFR de Tendência · Pullback = Pullback na Média · VWAP = Bandas de VWAP · Donchian = Donchian com Médias · BB explosão = Explosão da Bollinger · Extremos sem = Extremos da Semana (virada de mão) · Fibo 50% = Pullback no 50% do dia · GPS médias = GPS de Médias · MACD = MACD na Tendência · 1ª vela 80 = Primeira Vela de 80 Minutos · Quinta = Primeira Vela de Quinta · Duas Médias = Reversão com as Duas Médias · Bollinger = Rompimento da Bollinger · Onda = Vai na Onda.*

### As 5 melhores combinações, lado a lado

A recomendada é a 1ª, mas a diferença para as outras quatro costuma ser pequena, e o que separa uma da outra quase nunca é o retorno. Esta tabela existe para você poder discordar do ranking com dados na mão: se duas rendem praticamente o mesmo e uma delas tem metade da pior queda, metade da sequência de perdas e mais margem por operação, é ela que vale a pena — e aumentar um pouco a posição recupera a diferença de retorno com folga. O contrário não funciona: não existe como diminuir a queda de uma carteira ruim sem diminuir o retorno junto.

| | 1ª ⭐ | 2ª | 3ª | 4ª | 5ª |
|---|---|---|---|---|---|
| **Setups** | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | Extremos sem ·EXT + Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | Extremos sem ·EXT + IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | Extremos sem ·EXT + Fibo 50% ·FIB + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | Extremos sem ·EXT + Fibo 50% ·FIB + IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA |
| **Nota de sobrevivência** (0 a 10) | **7,98** | **7,58** | **7,19** | **5,60** | **6,97** |
| ├ retorno ÷ queda (treino) · peso 2 | 8,7 · nota 8,7 | 7,8 · nota 7,8 | 7,4 · nota 7,4 | 6,2 · nota 6,2 | 8,8 · nota 8,8 |
| ├ expectativa por operação (treino) · peso 2 | +0,33 R · nota 6,6 | +0,31 R · nota 6,2 | +0,30 R · nota 6,0 | +0,25 R · nota 5,0 | +0,24 R · nota 4,7 |
| ├ dias no vermelho (treino) · peso 1 | 34 d · nota 8,6 | 34 d · nota 8,6 | 32 d · nota 8,8 | 83 d · nota 3,7 | 49 d · nota 7,1 |
| └ pior 60 dias (treino) · peso 1 | −1,2% · nota 8,8 | −1,1% · nota 8,9 | −2,6% · nota 7,4 | −2,6% · nota 7,4 | −2,3% · nota 7,7 |
| **Queda de 1 em 20** · 1% dividido (o tamanho recomendado) | **−9%** | **−7%** | **−11%** | **−7%** | **−8%** |
| **Queda de 1 em 20** · 1% por operação (o corte) | **−37%** | **−38%** | **−37%** | **−36%** | **−40%** |
| Operações · acerto | 2.120 · 33,7% | 2.347 · 34,5% | 1.813 · 33,0% | 2.474 · 30,6% | 3.003 · 30,5% |
| Ganho médio · perda média | +847 · −308 pts | +849 · −322 pts | +869 · −308 pts | +902 · −297 pts | +907 · −300 pts |
| Payoff · fator de lucro | 2,75 · 1,40 | 2,64 · 1,39 | 2,82 · 1,39 | 3,04 · 1,34 | 3,03 · 1,33 |
| **Expectativa** (pts · R) | **81,6 pts · +0,34 R** | **82,2 pts · +0,31 R** | **80,0 pts · +0,35 R** | **70,5 pts · +0,26 R** | **68,3 pts · +0,23 R** |
| Maior sequência de perdas | 15 seguidas | 16 seguidas | 17 seguidas | 20 seguidas | 20 seguidas |
| **Lucro** (pts · R\$, 1 contrato) | **173.032 · R\$ 34.606** | **192.925 · R\$ 38.585** | **145.004 · R\$ 29.001** | **174.376 · R\$ 34.875** | **205.083 · R\$ 41.017** |
| Pior queda em pontos (1 contrato) | −12.767 pts · −R\$ 2.553 | −15.629 pts · −R\$ 3.126 | −14.097 pts · −R\$ 2.819 | −26.228 pts · −R\$ 5.246 | −22.430 pts · −R\$ 4.486 |
| **1% dividido:** ao ano · queda | **+49% · −3,7%** | **+43% · −2,9%** | **+53% · −5,1%** | **+39% · −3,4%** | **+41% · −3,8%** |
| 1% por setup: ao ano · queda | +302% · −20,7% | +313% · −20,3% | +245% · −21,2% | +254% · −22,4% | +269% · −24,4% |
| 1 contrato: ao ano · queda | +29% · −3,4% | +28% · −3,8% | +30% · −5,3% | +26% · −6,7% | +29% · −5,6% |
| Tempo abaixo do topo (1% dividido) | 36 pregões | 36 pregões | 37 pregões | 33 pregões | 43 pregões |
| Pior 60 dias (período todo) | −0,7% | +0,1% | 0,0% | +0,3% | +0,5% |
| Sharpe: treino → teste | 2,19 → 2,11 | 2,38 → 1,91 | 1,79 → 2,05 | 2,03 → 1,65 | 1,96 → 1,66 |
| Sharpe · risco/retorno (período todo) | 2,14 · 4,8 | 2,08 · 3,9 | 1,94 · 3,2 | 1,78 · 2,0 | 1,76 · 2,9 |
| Pior ano · correlação média | +21% · 0,06 | +19% · 0,09 | +22% · 0,14 | +19% · 0,09 | +20% · 0,07 |
| **R\$ 10.000 viraram** (1% dividido) | **R\$ 74.287** | **R\$ 60.746** | **R\$ 84.735** | **R\$ 52.476** | **R\$ 56.395** |

*Referência no mesmo período: CDI +13% ao ano · Ibovespa comprado +10% ao ano com pior queda −22%. **Expectativa** = quanto cada operação rende em média (acerto × ganho médio − erro × perda média); em **R** é o mesmo em múltiplos do risco (stop + custo). **Risco/retorno** = retorno acima do CDI ÷ pior queda, no período todo. **Tempo abaixo do topo** = o maior número de pregões seguidos sem recuperar o valor mais alto já atingido — é o que de fato cansa quem opera. Operações, payoff, expectativa e lucro são das operações dos setups da combinação, com 15 pts de custo; as linhas de ao ano e queda usam o capital no CDI.*

> [!info]- Quando a carteira recomendada mudou (clique para abrir)
> | Desde | Combinação | Setups | Nota | Medida pelo critério |
> |---|---|---|---|---|
> | 05/12/2026 | Extremos sem + IFR + Pullback + Duas Médias + Bollinger | 5 | 7,98 | 4 medidas · eficiência e margem com peso 2 |
> | 03/12/2026 | MACD + Pullback + Duas Médias + Bollinger | 4 | 6,99 | 4 medidas · eficiência e margem com peso 2 |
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
| 1 | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⭐ | +302% · R\$ 11.167.820 | −20,7% · 64 d | −26% · **−37%** | 15 seguidas |
| 2 | Extremos sem ·EXT + Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +313% · R\$ 12.804.910 | −20,3% · 64 d | −26% · **−38%** | 16 seguidas |
| 3 | Extremos sem ·EXT + IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | +245% · R\$ 5.192.764 | −21,2% · 57 d | −26% · **−37%** | 17 seguidas |
| 4 | Extremos sem ·EXT + Fibo 50% ·FIB + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +254% · R\$ 5.880.358 | −22,4% · 75 d | −25% · **−36%** | 20 seguidas |
| 5 | Extremos sem ·EXT + Fibo 50% ·FIB + IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA | +269% · R\$ 7.325.361 | −24,4% · 66 d | −28% · **−40%** | 20 seguidas |
| 6 | Extremos sem ·EXT + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +244% · R\$ 5.125.430 | −22,0% · 75 d | −25% · **−36%** | 19 seguidas |
| 7 | Extremos sem ·EXT + Fibo 50% ·FIB + IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | +255% · R\$ 5.971.987 | −22,8% · 61 d | −26% · **−36%** | 18 seguidas |
| 8 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | +168% · R\$ 1.450.573 | −15,3% · 62 d | −24% · **−35%** | 12 seguidas |
| 9 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +257% · R\$ 6.128.823 | −21,9% · 61 d | −23% · **−34%** | 16 seguidas |
| 10 | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +267% · R\$ 7.054.434 | −24,2% · 67 d | −23% · **−34%** | 20 seguidas |
| 11 | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | +176% · R\$ 1.679.322 | −17,8% · 61 d | −24% · **−35%** | 16 seguidas |
| 12 | MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +205% · R\$ 2.772.877 | −21,1% · 67 d | −22% · **−32%** | 20 seguidas |
| 13 | Extremos sem ·EXT + Fibo 50% ·FIB + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +192% · R\$ 2.243.940 | −20,2% · 125 d | −23% · **−33%** | 15 seguidas |
| 14 | Fibo 50% ·FIB + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +213% · R\$ 3.193.897 | −23,4% · 67 d | −21% · **−31%** | 21 seguidas |
| 15 | Extremos sem ·EXT + Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Bollinger ·TEN | +196% · R\$ 2.379.818 | −23,8% · 64 d | −26% · **−38%** | 15 seguidas |
| 16 | IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | +205% · R\$ 2.796.012 | −21,5% · 61 d | −22% · **−33%** | 21 seguidas |
| 17 | Extremos sem ·EXT + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +184% · R\$ 1.929.791 | −21,2% · 125 d | −24% · **−35%** | 14 seguidas |
| 18 | Fibo 50% ·FIB + IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | +214% · R\$ 3.228.091 | −23,8% · 67 d | −22% · **−33%** | 25 seguidas |
| 19 | Pullback ·PUL + Duas Médias ·DUA + Tendência ·TEN | +177% · R\$ 1.711.656 | −23,1% · 61 d | −29% · **−43%** | 18 seguidas |
| 20 | Fibo 50% ·FIB + Pullback ·PUL + Duas Médias ·DUA + Tendência ·TEN | +185% · R\$ 1.961.166 | −25,3% · 66 d | −29% · **−41%** | 21 seguidas |

*Todas as linhas arriscam **1% do capital em cada operação**, em cada setup — não é o tamanho recomendado (que é 1% dividido entre os setups da carteira), e sim o nivelamento que torna o risco comparável: com o mesmo risco por operação, carteira com mais setups fica com mais risco aberto ao mesmo tempo, e é isso que a coluna de queda mostra. **Pior queda real** = o que de fato aconteceu, que foi um sorteio só. **Sorteio** = as mesmas operações em outra ordem, 1.000 vezes: a típica é a mediana e a de 1 em 20 é o percentil 5 — de cada 20 histórias, uma foi pior que aquilo. **Dimensione pela coluna de 1 em 20**, não pela queda real. **Pior sequência** = o maior número de operações perdedoras seguidas.*


**1% × 2% do capital: o que muda**

| Risco total | Por operação | Ao ano | Pior queda | Dias no vermelho | Pior 60 dias | R\$ 10.000 viraram |
|---|---|---|---|---|---|---|
| **1% (recomendado)** | 0,20% | +49% | −4% | 36 d | −1% | R\$ 74.287 |
| 2% (o dobro) | 0,40% | +94% | −8% | 64 d | −4% | R\$ 282.968 |

*Dobrar o risco quase dobra o retorno e quase dobra a queda, mas **não encurta o tempo no vermelho** — esse depende da sequência de acertos e erros, não do tamanho. A validação andando para frente (recalibrando de 6 em 6 meses só com o passado) indicou que esta carteira suporta algo perto de 2%, mas com apenas 7 semestres fora da amostra e nenhum estouro observado a amostra é pequena: zero estouros em 3,5 anos é compatível com uma chance real bem maior que zero. Por isso a recomendação segue 1%.*
### Por que a recomendada é Extremos sem + IFR + Pullback + Duas Médias + Bollinger

Porque é a **1ª do [ranking de carteiras](../entender/o-ranking)**, a mesma régua do resto do site. Com o risco ajustado para cair 24%, ela suporta 1,14% por operação e rende +328% ao ano sem teto de contratos. Quem tivesse começado num mês qualquer do histórico teria, no ano típico, +299% e, no pior ponto de partida, +118%. No teste, o risco calibrado às cegas no treino entregou queda de −27%. São números de backtest, para comparar carteiras; o risco é de quem opera.

**A carteira em operação é outra: IFR + Pullback + Duas Médias + Bollinger**, a 9ª do ranking. É a que o robô executa ([robôs](robos)) e a que a página das [operações](operacoes) acompanha. Recomendada e operada respondem a perguntas diferentes: qual o método põe em primeiro, e o que está de fato rodando.

**Balizador: IFR + Pullback + Bollinger**, a fora das escolhidas do ranking, onde entra só como comparação. É a carteira operada antes da atual, mantida como ponto fixo de comparação.

**Em quanto tempo cada uma chega ao teto de contratos.** O lote cresce com o capital até o teto de 2.000 contratos. A tabela mostra em quantos meses de histórico, contados do primeiro pregão e partindo de R\$ 100.000, cada carteira passou a operar esse número de contratos, com o risco calibrado do ranking.

| Carteira | 100 | 500 | 1.000 | 2.000 | Operações no teto |
|---|---|---|---|---|---|
| **Extremos sem + IFR + Pullback + Duas Médias + Bollinger** (recomendada) | 6,1 meses (04/2022) | 16,4 meses (03/2023) | 28,1 meses (02/2024) | 33,1 meses (07/2024) | 26% |
| **IFR + Pullback + Duas Médias + Bollinger** (em operação) | 10,4 meses (09/2022) | 28,1 meses (02/2024) | 36,2 meses (10/2024) | 45,9 meses (08/2025) | 6% |
| **IFR + Pullback + Bollinger** (balizador) | 10,2 meses (08/2022) | 32,7 meses (07/2024) | 42,5 meses (05/2025) | 49,2 meses (12/2025) | 3% |

*Enquanto a carteira não chega ao teto, o retorno em percentual é o da coluna sem teto do ranking. Depois do teto o lote para de crescer: o ganho em reais continua, mas o percentual sobre o capital cai, e é por isso que a coluna com teto fica abaixo. **Operações no teto** é a parte das operações do histórico feita já com o lote travado. Quem começa com menos capital leva mais tempo para chegar a cada número. São datas de backtest, com uma única ordem das operações; o risco é de quem opera.*

A **nota de sobrevivência** dela é 7,98 de 10, contra 7,58 da segunda colocada (Extremos sem + Fibo 50% + IFR + Pullback + Duas Médias + Bollinger). Desde 03/12/2026 a nota não decide mais a recomendada: fica como uma segunda opinião, que faz outra pergunta. O que ela mede, medida por medida, tudo no treino (até 2023) e sem o CDI na conta de risco — o CDI pinga todo dia, preenche as quedas pequenas e esconde a diferença entre as carteiras:

- **Eficiência:** rende 8,7 vezes ao ano o tamanho da sua pior queda. É a medida que impede uma carteira de ganhar a disputa rendendo um pouco mais e arriscando muito mais — diferença de retorno se resolve com o tamanho da posição, diferença de queda não.
- **Margem:** cada operação rende em média +0,33 R, ou seja, 33% do que arrisca. É a gordura entre o setup e o zero: com margem curta, um custo um pouco maior ou um ano mais fraco já viram prejuízo.
- **Sequência:** passou no máximo 34 pregões seguidos abaixo do topo anterior, e o pior trimestre de toda a série custou −1,2%.
- **Má sorte normal:** em 1.000 histórias alternativas — as mesmas operações em outra ordem — a queda que aparece em 1 de cada 20 é de −9% no tamanho recomendado, e de −37% se cada operação arriscar 1% sozinha. É por esses números que se dimensiona a posição, não pela queda que de fato aconteceu.
- **Fora do treino**, em dados que não participaram de escolha nenhuma, ela entregou +49% ao ano com 1% dividido (Sharpe 2,11).

A correlação média entre os setups dela é 0,06: eles ganham e perdem em momentos diferentes, e é isso que segura a queda. Diversificar protege contra um setup que pare de funcionar, coisa que o backtest não consegue prever. Setups que dependem de um **dia da semana escolhido pelo autor do vídeo** (1ª vela 80, Quinta) pela regra do veredito ficam no máximo como promissores até os dados novos confirmarem — eles aparecem na tabela abaixo, com ⚠️, e o ranking os aceita como promissores.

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

Cada linha divide R\$ 10.000 igualmente entre os setups da combinação (1 contrato para cada R\$ 10.000 dentro de cada setup), com o capital aplicado no CDI. A ordem é a **nota de sobrevivência**, de 0 a 10. Desde 03/12/2026 a nota **não decide mais a recomendada**: quem decide é o [ranking de carteiras](../entender/o-ranking). A nota fica como uma segunda opinião, com outra pergunta.

A pergunta que a nota tenta responder não é *qual rendeu mais*. É **qual tem mais chance de ainda estar de pé daqui a alguns anos** — porque o que tira alguém do jogo não é um dia ruim, é uma sequência ruim, e porque uma carteira que rende o mesmo arriscando o dobro não é equivalente: é pior. Quatro medidas, todas calculadas **só no treino** (até 2023) e **sem o CDI** na conta de risco, cada uma numa régua fixa:

| Medida | Peso | Nota 0 | Nota 10 | Para que serve |
|---|---|---|---|---|
| **Retorno ÷ pior queda** | 2 | 0,0× | 10,0× | **eficiência**: quanto rende por ano para cada 1% de queda que você precisa aguentar. Render 30% caindo 3% é melhor do que render 40% caindo 10% — e o tamanho da posição resolve a diferença de retorno, o de queda não |
| **Expectativa por operação** | 2 | +0,00 R | +0,50 R | **margem**: quanto cada operação rende, em média, em múltiplos do que ela arrisca. É a gordura que separa o setup do zero — com pouca margem, um aumento de custo ou uma piora discreta já viram prejuízo |
| Dias seguidos no vermelho | 1 | 120 pregões | 20 pregões | **sequência**: o maior tempo que a carteira passou abaixo do seu melhor momento sem recuperar. É o que cansa e faz desistir |
| Pior janela de 60 pregões | 1 | −10% | 0% | **o pior trimestre**: o resultado acumulado dos 60 pregões seguidos mais feios de toda a série, caiam onde caírem no calendário |

**Por que eficiência e margem pesam o dobro.** Entre as carteiras boas, as duas últimas medidas são quase iguais: todas passam de 34 a 44 pregões no vermelho e perdem de 0,3% a 1,4% no pior trimestre. Com peso igual, uma diferença de um ponto percentual num trimestre específico de 2011 — que é ruído, não qualidade — decidia a carteira sozinha. Foi o que aconteceu em 07/11/2026: a carteira eleita perdia da segunda colocada em sete das nove medidas e ganhou só por essa. As duas primeiras, ao contrário, separam de verdade.

**E há um corte antes da nota.** Entre as 40 melhores, cada uma passa por 1.000 histórias alternativas — as mesmas operações, reembaralhadas — e quem perde mais que −40% em 1 de cada 20 dessas histórias sai da lista das melhores pela nota, por melhor que seja a média. Esse teste é feito com **1% em cada operação**, e não com o 1% dividido do tamanho recomendado: dividido, todas as candidatas ficam entre −9% e −13% e o corte não separaria nada; nivelando por operação, a diferença entre elas aparece inteira. A ordem real dos acontecimentos foi um sorteio só, e planejar com ela é planejar com a sorte que se teve.

A régua é **fixa**: a nota de uma combinação não depende de quais outras existem, então a primeira pela nota só troca quando os números dela mudam. Até 06/11/2026 a nota era a média das *posições* no ranking, e bastava um setup novo ser aprovado — trazendo milhares de combinações para o conjunto — para a recomendada mudar sem que nada nela tivesse piorado.

Das **6.887** combinações possíveis, a tabela mostra as **30 melhores**.

*Por que o [ranking de carteiras](../entender/o-ranking) fala em 15.913 combinações e esta página em 6.887: as duas contas estão certas e medem coisas diferentes. Esta página monta as carteiras de 1 a 5 setups e as ordena pela nota de sobrevivência, que desde 03/12/2026 é uma segunda opinião. O motor busca de 1 a 10 setups, e é dele que sai a recomendada. [Por que combinar](../entender/por-que-combinar) explica o limite de 10.*

| # · nota | Combinação | **⭐ 1% por setup: ao ano · queda** | ⭐ 1% dividido: ao ano · queda | Sobrevivência no treino: ret÷queda · dias no vermelho · pior 60 d | Pior ano · correlação |
|---|---|---|---|---|---|
| 1 · **9,07** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+168% · −15,3%** | +53% · −4,0% | 10,4 · 34 d · −1,1% | +22% · −0,06 |
| 2 · **9,03** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+180% · −15,3%** | +44% · −2,5% | 10,9 · 34 d · −0,9% | +20% · −0,03 |
| 3 · **8,81** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+273% · −21,9%** | +46% · −3,2% | 9,6 · 39 d · −0,7% | +21% · 0,02 |
| 4 · **8,53** | Fibo 50% ·FIB + IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+189% · −17,8%** | +38% · −2,2% | 9,2 · 34 d · −0,7% | +19% · 0,02 |
| 5 · **8,52** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+257% · −21,9%** | +53% · −4,5% | 8,5 · 39 d · −0,8% | +22% · 0,01 |
| 6 · **8,33** | IFR ·TEN + MACD ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+236% · −24,2%** | +43% · −3,7% | 11,2 · 28 d · −0,8% | +24% · 0,00 |
| 7 · **8,29** | IFR ·TEN + Quinta ·QUI + Duas Médias ·DUA ⚠️ | **+140% · −15,7%** | +47% · −4,1% | 8,9 · 49 d · −0,8% | +24% · −0,01 |
| 8 · **8,27** | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+222% · −24,2%** | +50% · −5,2% | 9,9 · 28 d · −0,9% | +25% · 0,01 |
| 9 · **8,16** | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+176% · −17,8%** | +43% · −3,2% | 8,0 · 34 d · −0,9% | +20% · 0,01 |
| 10 · **7,98** | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⭐ | **+302% · −20,7%** | +49% · −3,7% | 8,7 · 34 d · −1,2% | +21% · 0,06 |
| 11 · **7,84** | IFR ·TEN + Duas Médias ·DUA | **+129% · −14,9%** | +63% · −6,8% | 7,6 · 49 d · −1,4% | +27% · −0,10 |
| 12 · **7,71** | Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+267% · −24,2%** | +45% · −3,8% | 7,0 · 39 d · −1,2% | +20% · 0,06 |
| 13 · **7,63** | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+324% · −30,1%** | +51% · −5,3% | 8,3 · 39 d · −1,0% | +25% · 0,08 |
| 14 · **7,62** | Extremos sem ·EXT + IFR ·TEN + Quinta ·QUI + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+261% · −21,2%** | +45% · −3,9% | 8,4 · 32 d · −1,8% | +20% · 0,09 |
| 15 · **7,61** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Tendência ·TEN | **+284% · −31,8%** | +59% · −7,5% | 8,4 · 32 d · −0,7% | +22% · 0,04 |
| 16 · **7,59** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Tendência ·TEN ⚠️ | **+302% · −31,8%** | +50% · −5,6% | 8,3 · 32 d · −0,7% | +21% · 0,02 |
| 17 · **7,58** | Extremos sem ·EXT + Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+313% · −20,3%** | +43% · −2,9% | 7,8 · 34 d · −1,1% | +19% · 0,09 |
| 18 · **7,50** | Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+87% · −8,2%** | +34% · −2,4% | 7,0 · 57 d · −1,8% | +17% · −0,04 |
| 19 · **7,49** | Fibo 50% ·FIB + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+169% · −17,7%** | +35% · −3,1% | 5,8 · 63 d · −1,6% | +18% · 0,04 |
| 20 · **7,47** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+167% · −17,1%** | +42% · −3,5% | 7,2 · 34 d · −0,8% | +20% · −0,00 |
| 21 · **7,46** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN + Tendência ·TEN | **+403% · −37,2%** | +58% · −7,2% | 8,0 · 27 d · −1,8% | +22% · 0,09 |
| 22 · **7,45** | IFR ·TEN + Quinta ·QUI + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+219% · −22,3%** | +49% · −4,5% | 7,4 · 59 d · −1,9% | +24% · 0,07 |
| 23 · **7,45** | Fibo 50% ·FIB + IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+230% · −26,4%** | +43% · −4,3% | 7,9 · 32 d · −0,8% | +23% · 0,05 |
| 24 · **7,41** | Extremos sem ·EXT + IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+217% · −23,5%** | +41% · −4,4% | 8,7 · 49 d · −2,7% | +20% · −0,01 |
| 25 · **7,34** | IFR ·TEN + Pullback ·PUL + Bollinger ·TEN | **+155% · −17,1%** | +51% · −5,1% | 7,0 · 34 d · −1,4% | +22% · 0,01 |
| 26 · **7,31** | Fibo 50% ·FIB + IFR ·TEN + Quinta ·QUI + Duas Médias ·DUA ⚠️ | **+147% · −18,1%** | +39% · −3,3% | 6,9 · 49 d · −0,8% | +21% · 0,07 |
| 27 · **7,30** | GPS médias ·TEN + IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+292% · −25,0%** | +50% · −4,7% | 7,2 · 41 d · −1,6% | +21% · 0,01 |
| 28 · **7,26** | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+203% · −24,3%** | +47% · −5,7% | 8,5 · 49 d · −3,3% | +21% · −0,01 |
| 29 · **7,21** | MACD ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+219% · −21,1%** | +41% · −3,0% | 6,9 · 45 d · −1,2% | +22% · 0,03 |
| 30 · **7,19** | Extremos sem ·EXT + IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | **+245% · −21,2%** | +53% · −5,1% | 7,4 · 32 d · −2,6% | +22% · 0,14 |
| | *CDI* | *+13% · 0%* | — | — | — |
| | *Ibovespa comprado* | *+10% · −21,5%* | — | — | — |

**A melhor de cada tamanho** — quanto muda acrescentar mais um setup à carteira:

| Setups | Melhor combinação desse tamanho | 1% dividido: ao ano · queda | Dias no vermelho | Pior 60 dias |
|---|---|---|---|---|
| 1 | Pullback ·PUL | +32% · −9,1% | 137 d | −5,5% |
| 2 | IFR ·TEN + Duas Médias ·DUA | +63% · −6,8% | 49 d | −1,4% |
| 3 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | +53% · −4,0% | 34 d | −1,1% |
| 4 | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA | +44% · −2,5% | 34 d | −0,9% |
| 5 | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +46% · −3,2% | 39 d | −0,7% |
| 6 | Extremos sem ·EXT + Fibo 50% ·FIB + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +43% · −2,9% | 34 d | −1,1% |

**As 6.887 combinações completas** ficam fora da página, numa planilha: [**planilha (.xlsx)**](setups/combinacoes.xlsx) (1.480 KB). Lá os números são numéricos de verdade, então dá para ordenar e filtrar por qualquer coluna — coisa que a lista na página não permitia. Ela saiu daqui porque deixava a página pesada demais para abrir.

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
| **·DUA** | Duas Médias | — |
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
> - **ADX** e **1ª vela 80**: 36% dos dias em que pelo menos um deles operou
> - **ADX** e **Quinta**: 8% dos dias em que pelo menos um deles operou
> - **ADX** e **Pullback**: 20% dos dias em que pelo menos um deles operou
> - **ADX** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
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
> - **VWAP** e **1ª vela 80**: 35% dos dias em que pelo menos um deles operou
> - **VWAP** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **VWAP** e **Pullback**: 26% dos dias em que pelo menos um deles operou
> - **VWAP** e **Duas Médias**: 10% dos dias em que pelo menos um deles operou
> - **VWAP** e **Bollinger**: 22% dos dias em que pelo menos um deles operou
> - **VWAP** e **Tendência**: 80% dos dias em que pelo menos um deles operou
> - **VWAP** e **Onda**: 64% dos dias em que pelo menos um deles operou
> - **Donchian** e **BB explosão**: 79% dos dias em que pelo menos um deles operou
> - **Donchian** e **Extremos sem**: 32% dos dias em que pelo menos um deles operou
> - **Donchian** e **Fibo 50%**: 22% dos dias em que pelo menos um deles operou
> - **Donchian** e **GPS médias**: 68% dos dias em que pelo menos um deles operou
> - **Donchian** e **IFR**: 50% dos dias em que pelo menos um deles operou
> - **Donchian** e **MACD**: 61% dos dias em que pelo menos um deles operou
> - **Donchian** e **1ª vela 80**: 36% dos dias em que pelo menos um deles operou
> - **Donchian** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **Donchian** e **Pullback**: 24% dos dias em que pelo menos um deles operou
> - **Donchian** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
> - **Donchian** e **Bollinger**: 22% dos dias em que pelo menos um deles operou
> - **Donchian** e **Tendência**: 80% dos dias em que pelo menos um deles operou
> - **Donchian** e **Onda**: 66% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Extremos sem**: 30% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Fibo 50%**: 21% dos dias em que pelo menos um deles operou
> - **BB explosão** e **GPS médias**: 76% dos dias em que pelo menos um deles operou
> - **BB explosão** e **IFR**: 49% dos dias em que pelo menos um deles operou
> - **BB explosão** e **MACD**: 56% dos dias em que pelo menos um deles operou
> - **BB explosão** e **1ª vela 80**: 34% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Pullback**: 24% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Bollinger**: 25% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Tendência**: 71% dos dias em que pelo menos um deles operou
> - **BB explosão** e **Onda**: 59% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Fibo 50%**: 16% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **GPS médias**: 27% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **IFR**: 27% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **MACD**: 31% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **1ª vela 80**: 19% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Quinta**: 7% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Pullback**: 18% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Duas Médias**: 6% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Bollinger**: 17% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Tendência**: 33% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Onda**: 29% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **GPS médias**: 19% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **IFR**: 21% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **MACD**: 25% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **1ª vela 80**: 14% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Quinta**: 6% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Pullback**: 14% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Duas Médias**: 7% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Bollinger**: 14% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Tendência**: 24% dos dias em que pelo menos um deles operou
> - **Fibo 50%** e **Onda**: 16% dos dias em que pelo menos um deles operou
> - **GPS médias** e **IFR**: 49% dos dias em que pelo menos um deles operou
> - **GPS médias** e **MACD**: 55% dos dias em que pelo menos um deles operou
> - **GPS médias** e **1ª vela 80**: 36% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Pullback**: 20% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Bollinger**: 24% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Tendência**: 62% dos dias em que pelo menos um deles operou
> - **GPS médias** e **Onda**: 61% dos dias em que pelo menos um deles operou
> - **IFR** e **MACD**: 55% dos dias em que pelo menos um deles operou
> - **IFR** e **1ª vela 80**: 29% dos dias em que pelo menos um deles operou
> - **IFR** e **Quinta**: 7% dos dias em que pelo menos um deles operou
> - **IFR** e **Pullback**: 10% dos dias em que pelo menos um deles operou
> - **IFR** e **Duas Médias**: 10% dos dias em que pelo menos um deles operou
> - **IFR** e **Bollinger**: 22% dos dias em que pelo menos um deles operou
> - **IFR** e **Tendência**: 50% dos dias em que pelo menos um deles operou
> - **IFR** e **Onda**: 45% dos dias em que pelo menos um deles operou
> - **MACD** e **1ª vela 80**: 31% dos dias em que pelo menos um deles operou
> - **MACD** e **Quinta**: 8% dos dias em que pelo menos um deles operou
> - **MACD** e **Pullback**: 17% dos dias em que pelo menos um deles operou
> - **MACD** e **Duas Médias**: 11% dos dias em que pelo menos um deles operou
> - **MACD** e **Bollinger**: 21% dos dias em que pelo menos um deles operou
> - **MACD** e **Tendência**: 66% dos dias em que pelo menos um deles operou
> - **MACD** e **Onda**: 51% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Quinta**: 13% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Pullback**: 15% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Duas Médias**: 7% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Bollinger**: 17% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Tendência**: 35% dos dias em que pelo menos um deles operou
> - **1ª vela 80** e **Onda**: 36% dos dias em que pelo menos um deles operou
> - **Quinta** e **Pullback**: 7% dos dias em que pelo menos um deles operou
> - **Quinta** e **Duas Médias**: 3% dos dias em que pelo menos um deles operou
> - **Quinta** e **Bollinger**: 5% dos dias em que pelo menos um deles operou
> - **Quinta** e **Tendência**: 10% dos dias em que pelo menos um deles operou
> - **Quinta** e **Onda**: 8% dos dias em que pelo menos um deles operou
> - **Pullback** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
> - **Pullback** e **Bollinger**: 11% dos dias em que pelo menos um deles operou
> - **Pullback** e **Tendência**: 27% dos dias em que pelo menos um deles operou
> - **Pullback** e **Onda**: 21% dos dias em que pelo menos um deles operou
> - **Duas Médias** e **Bollinger**: 7% dos dias em que pelo menos um deles operou
> - **Duas Médias** e **Tendência**: 10% dos dias em que pelo menos um deles operou
> - **Duas Médias** e **Onda**: 9% dos dias em que pelo menos um deles operou
> - **Bollinger** e **Tendência**: 21% dos dias em que pelo menos um deles operou
> - **Bollinger** e **Onda**: 18% dos dias em que pelo menos um deles operou
> - **Tendência** e **Onda**: 65% dos dias em que pelo menos um deles operou

![Quedas da carteira](setups/img/carteira_queda.png)

## Ano a ano

*Com 1 contrato por R\$ 10 mil (capital dividido). Todos = os 16 setups juntos · Recomendada = Extremos sem + IFR + Pullback + Duas Médias + Bollinger · Rec. 1% = a recomendada arriscando 1% por operação · 2ª a 5ª = as outras quatro melhores combinações, na ordem da nota.*

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **⭐ Rec. 1%** | +5,6% | +618,6% | +158,8% | +246,5% | +404,4% | +225,4% | **+111578,2%** (+301,6% · R\$ 11.167.820) |
| **⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger** | +2,9% | +36,0% | +21,4% | +23,7% | +32,6% | +30,5% | **+263,6%** (+29,1% · R\$ 36.357) |
| **2ª · Extremos sem + Fibo 50% + IFR + Pullback + Duas Médias + Bollinger** | +3,0% | +37,8% | +19,5% | +22,1% | +32,1% | +26,7% | **+246,5%** (+27,9% · R\$ 34.645) |
| **3ª · Extremos sem + IFR + Duas Médias + Bollinger** | +1,7% | +33,2% | +21,7% | +27,0% | +35,5% | +32,0% | **+274,5%** (+29,9% · R\$ 37.453) |
| **4ª · Extremos sem + Fibo 50% + MACD + Pullback + Duas Médias + Bollinger** | +3,1% | +32,8% | +19,1% | +23,0% | +29,8% | +24,9% | **+225,1%** (+26,3% · R\$ 32.509) |
| **5ª · Extremos sem + Fibo 50% + IFR + MACD + Pullback + Duas Médias** | +1,8% | +38,5% | +20,0% | +24,3% | +32,1% | +29,1% | **+258,8%** (+28,8% · R\$ 35.880) |
| **ADX** | +2,1% | +29,8% | +12,0% | +36,5% | +66,6% | +58,0% | **+433,6%** (+39,3% · R\$ 53.360) |
| **VWAP** | +0,6% | +37,6% | +4,1% | +10,4% | +42,4% | +13,0% | **+156,0%** (+20,5% · R\$ 25.604) |
| **Donchian** | −6,9% | +74,2% | +29,5% | +17,2% | +46,7% | +73,4% | **+526,4%** (+43,8% · R\$ 62.640) |
| **BB explosão** | −5,6% | +20,6% | +36,6% | +3,3% | +41,4% | +54,5% | **+250,9%** (+28,2% · R\$ 35.091) |
| **Extremos sem** | +6,1% | +28,5% | +5,7% | +29,5% | +26,8% | +25,9% | **+197,8%** (+24,1% · R\$ 29.777) |
| **Fibo 50%** | +3,5% | +46,3% | +10,2% | +14,2% | +28,7% | +7,5% | **+163,7%** (+21,2% · R\$ 26.367) |
| **GPS médias** | −0,6% | +40,1% | +54,4% | +22,4% | +15,5% | +66,2% | **+405,1%** (+37,8% · R\$ 50.506) |
| **IFR** | −3,6% | +51,5% | +28,3% | +30,7% | +55,3% | +47,6% | **+461,6%** (+40,8% · R\$ 56.163) |
| **MACD** | −2,9% | +20,7% | +25,7% | +36,6% | +40,1% | +34,7% | **+279,6%** (+30,2% · R\$ 37.962) |
| **1ª vela 80** | +7,7% | +9,1% | +27,7% | +37,8% | +46,7% | +42,1% | **+331,0%** (+33,6% · R\$ 43.103) |
| **Quinta** | +4,0% | +18,1% | +15,3% | +16,4% | +21,9% | +7,1% | **+115,4%** (+16,4% · R\$ 21.538) |
| **Pullback** | +7,5% | +47,1% | +19,7% | +10,8% | +21,2% | +23,9% | **+214,9%** (+25,5% · R\$ 31.493) |
| **Duas Médias** | +0,5% | +33,7% | +29,4% | +23,3% | +19,8% | +28,9% | **+231,0%** (+26,8% · R\$ 33.103) |
| **Bollinger** | +4,0% | +18,2% | +22,8% | +23,1% | +40,2% | +21,9% | **+217,5%** (+25,7% · R\$ 31.748) |
| **Tendência** | −1,7% | +58,4% | +50,3% | +21,6% | +32,2% | +91,0% | **+618,5%** (+47,8% · R\$ 71.851) |
| **Onda** | −3,9% | +5,0% | +26,9% | +62,1% | +22,7% | +60,0% | **+307,9%** (+32,1% · R\$ 40.790) |
| **Todos** | −0,7% | +38,0% | +17,5% | +19,2% | +45,2% | +45,6% | **+306,0%** (+32,0% · R\$ 40.600) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,0% | **+83,8%** (+12,8% · R\$ 18.378) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +4,8% | **+60,0%** (+9,8% · R\$ 15.999) |
| *Quem ganhou* | *1ª vela 80* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 07/12/2026.

![Retorno por ano da carteira](setups/img/carteira_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ⭐ Extremos sem + IFR + Pullback + Duas Médias + Bollinger | Extremos sem + Fibo 50% + IFR + Pullback + Duas Médias + Bollinger | Extremos sem + IFR + Duas Médias + Bollinger | Extremos sem + Fibo 50% + MACD + Pullback + Duas Médias + Bollinger | Extremos sem + Fibo 50% + IFR + MACD + Pullback + Duas Médias | CDI |
> |---|---|---|---|---|---|---|
> | nov/2021 | +1,5% | +1,4% | +1,3% | +1,6% | +0,8% | +0,6% |
> | dez/2021 | +1,3% | +1,6% | +0,5% | +1,4% | +1,0% | +0,7% |
> | jan/2022 | +4,2% | +3,6% | +3,9% | +3,0% | +3,8% | +0,7% |
> | fev/2022 | +1,0% | +0,7% | +0,6% | +0,8% | +0,3% | +0,8% |
> | mar/2022 | +5,2% | +5,1% | +5,9% | +4,7% | +5,5% | +0,9% |
> | abr/2022 | +2,5% | +2,9% | +2,6% | +3,1% | +2,7% | +0,8% |
> | mai/2022 | +2,0% | +2,2% | +1,9% | +1,9% | +2,2% | +1,0% |
> | jun/2022 | +2,8% | +3,2% | +2,6% | +2,8% | +3,3% | +1,0% |
> | jul/2022 | +0,9% | −0,6% | +0,6% | −0,5% | −0,4% | +1,0% |
> | ago/2022 | +5,9% | +6,0% | +6,2% | +5,0% | +6,3% | +1,2% |
> | set/2022 | +0,3% | +0,2% | −0,4% | +1,6% | +1,3% | +1,1% |
> | out/2022 | +4,4% | +4,6% | +4,4% | +3,9% | +4,6% | +1,0% |
> | nov/2022 | +1,6% | +2,8% | +0,3% | +1,4% | +1,3% | +1,0% |
> | dez/2022 | +0,5% | +2,0% | +0,6% | +1,1% | +2,4% | +1,1% |
> | jan/2023 | +2,8% | +2,4% | +2,7% | +2,9% | +2,2% | +1,1% |
> | fev/2023 | +1,4% | +1,3% | +2,1% | +1,0% | +1,0% | +0,9% |
> | mar/2023 | +0,6% | +1,1% | +0,2% | +2,0% | +2,0% | +1,2% |
> | abr/2023 | +1,7% | +1,1% | +2,0% | −0,0% | +0,4% | +0,9% |
> | mai/2023 | +2,5% | +1,4% | +1,9% | +1,8% | +1,8% | +1,1% |
> | jun/2023 | +3,6% | +3,4% | +4,3% | +3,5% | +2,9% | +1,1% |
> | jul/2023 | +1,9% | +2,5% | +2,3% | +2,4% | +3,0% | +1,1% |
> | ago/2023 | +1,4% | +1,7% | +1,4% | +0,8% | +1,6% | +1,1% |
> | set/2023 | +0,7% | +0,6% | +0,6% | +0,6% | 0,0% | +1,0% |
> | out/2023 | +0,6% | +0,1% | −0,0% | −0,0% | +0,4% | +1,0% |
> | nov/2023 | +2,5% | +2,7% | +2,6% | +3,0% | +3,0% | +0,9% |
> | dez/2023 | −0,1% | −0,4% | −0,2% | −0,2% | −0,1% | +0,9% |
> | jan/2024 | +2,0% | +2,0% | +2,1% | +2,3% | +1,5% | +1,0% |
> | fev/2024 | +2,7% | +3,0% | +3,5% | +3,7% | +4,5% | +0,8% |
> | mar/2024 | +0,7% | +0,9% | +0,4% | +0,5% | +0,8% | +0,8% |
> | abr/2024 | +2,1% | +2,1% | +2,5% | +1,1% | +1,6% | +0,9% |
> | mai/2024 | +2,1% | +1,5% | +2,7% | +1,4% | +1,0% | +0,8% |
> | jun/2024 | +2,2% | +1,8% | +2,0% | +2,3% | +2,3% | +0,8% |
> | jul/2024 | +1,0% | +0,7% | +1,1% | −0,0% | +0,4% | +0,9% |
> | ago/2024 | +2,7% | +2,3% | +3,4% | +3,0% | +2,8% | +0,9% |
> | set/2024 | +3,0% | +2,7% | +2,3% | +2,7% | +2,7% | +0,8% |
> | out/2024 | +1,1% | +0,8% | +1,7% | +1,1% | +1,0% | +0,9% |
> | nov/2024 | +0,2% | +0,8% | +0,8% | +0,6% | +1,0% | +0,8% |
> | dez/2024 | +1,6% | +1,6% | +1,7% | +2,4% | +2,4% | +0,8% |
> | jan/2025 | +0,3% | +0,6% | 0,0% | +1,2% | +1,6% | +1,0% |
> | fev/2025 | +3,9% | +3,4% | +4,1% | +3,1% | +3,8% | +1,0% |
> | mar/2025 | +4,5% | +5,0% | +5,8% | +5,5% | +4,4% | +1,0% |
> | abr/2025 | −1,7% | −1,3% | −2,2% | −2,5% | −2,4% | +1,1% |
> | mai/2025 | +3,8% | +3,6% | +4,3% | +3,2% | +3,6% | +1,1% |
> | jun/2025 | +2,4% | +1,4% | +2,0% | +1,1% | +1,3% | +1,1% |
> | jul/2025 | +0,7% | +1,1% | +0,1% | +1,3% | +1,0% | +1,3% |
> | ago/2025 | +7,3% | +6,8% | +9,4% | +6,5% | +7,5% | +1,2% |
> | set/2025 | −1,0% | −1,1% | −1,6% | −1,1% | −1,9% | +1,2% |
> | out/2025 | +2,9% | +2,7% | +2,7% | +2,6% | +2,5% | +1,3% |
> | nov/2025 | +2,8% | +3,7% | +3,7% | +3,9% | +4,4% | +1,1% |
> | dez/2025 | +3,0% | +2,6% | +3,1% | +1,9% | +2,8% | +1,1% |
> | jan/2026 | +4,6% | +4,7% | +5,8% | +5,6% | +5,5% | +1,2% |
> | fev/2026 | +0,7% | +0,4% | +1,4% | +0,6% | +0,9% | +1,0% |
> | mar/2026 | +2,6% | +2,8% | +1,9% | +4,1% | +4,3% | +1,2% |
> | abr/2026 | +6,5% | +6,0% | +7,5% | +5,1% | +4,7% | +1,1% |
> | mai/2026 | +2,9% | +2,0% | +3,6% | +1,8% | +2,8% | +1,1% |
> | jun/2026 | +1,5% | +1,6% | +1,1% | +1,5% | +1,2% | +1,1% |
> | jul/2026 | +2,4% | +1,4% | +2,9% | +1,0% | +2,4% | +1,2% |
> | ago/2026 | +4,6% | +3,0% | +4,7% | +2,9% | +3,4% | +1,1% |
> | set/2026 | 0,0% | +1,0% | −1,4% | +0,7% | +0,4% | +1,1% |
> | out/2026 | +0,6% | +0,9% | +0,7% | −1,6% | +0,8% | +1,1% |
> | nov/2026 | +1,8% | +1,1% | +1,7% | +2,0% | +1,1% | +1,0% |
> | dez/2026 | −1,1% | −0,9% | −1,4% | −1,0% | −1,2% | +0,2% |
> | **Acumulado** | **+263,6%** | **+246,5%** | **+274,5%** | **+225,1%** | **+258,8%** | **+83,8%** |
>
> *As 5 melhores combinações com 1 contrato por R\$ 10 mil. Cada setup tem o mês a mês dele na própria página.*

### Ano a ano arriscando 1% por operação

Os mesmos setups e carteiras, mas com o tamanho sugerido: cada operação usa os contratos que fazem o stop (mais o custo) custar **1% do capital do momento** — a posição diminui nas fases ruins e cresce nas boas. Na carteira, cada setup arrisca 1% do capital total.

*Recomendada = Extremos sem + IFR + Pullback + Duas Médias + Bollinger. **÷** = 1% dividido entre os setups da carteira (o mesmo risco total de um setup sozinho — compare com as colunas de cada setup). **2ª a 5ª ÷** = as outras melhores combinações, também com 1% dividido: é a comparação mais justa entre elas. **Todos ⚠️** = os 16 setups com 1% cada: até 16% de risco aberto ao mesmo tempo, por isso rende e cai muito mais.*

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger** | +5,6% | +618,6% | +158,8% | +246,5% | +404,4% | +225,4% | **+111578,2%** (+301,6% · R\$ 11.167.820) |
| **⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger ÷** | +2,2% | +68,1% | +35,8% | +41,7% | +57,5% | +42,6% | **+642,9%** (+48,8% · R\$ 74.287) |
| **2ª · Extremos sem + Fibo 50% + IFR + Pullback + Duas Médias + Bollinger ÷** | +2,2% | +59,9% | +31,5% | +36,6% | +51,0% | +37,0% | **+507,5%** (+43,0% · R\$ 60.746) |
| **3ª · Extremos sem + IFR + Duas Médias + Bollinger ÷** | +0,3% | +66,9% | +38,3% | +50,7% | +65,0% | +47,2% | **+747,4%** (+52,7% · R\$ 84.735) |
| **4ª · Extremos sem + Fibo 50% + MACD + Pullback + Duas Médias + Bollinger ÷** | +3,4% | +46,8% | +28,9% | +37,0% | +46,7% | +33,5% | **+424,8%** (+38,9% · R\$ 52.476) |
| **5ª · Extremos sem + Fibo 50% + IFR + MACD + Pullback + Duas Médias ÷** | +0,7% | +59,5% | +29,8% | +35,7% | +44,4% | +38,1% | **+464,0%** (+40,9% · R\$ 56.395) |
| **ADX** | +2,0% | +51,0% | +7,4% | +71,5% | +164,2% | +86,8% | **+1301,6%** (+68,7% · R\$ 140.163) |
| **VWAP** | +0,3% | +41,5% | +1,5% | +10,3% | +61,5% | +20,2% | **+208,5%** (+25,0% · R\$ 30.854) |
| **Donchian** | −14,9% | +173,6% | +51,8% | +25,9% | +129,6% | +123,3% | **+2181,7%** (+85,8% · R\$ 228.174) |
| **BB explosão** | −12,2% | +24,2% | +66,0% | −10,9% | +100,5% | +81,5% | **+486,6%** (+42,0% · R\$ 58.664) |
| **Extremos sem** | +5,5% | +42,6% | +0,9% | +39,3% | +35,4% | +29,2% | **+269,9%** (+29,6% · R\$ 36.987) |
| **Fibo 50%** | +2,0% | +23,6% | +11,4% | +13,0% | +21,9% | +12,0% | **+116,8%** (+16,6% · R\$ 21.679) |
| **GPS médias** | −4,2% | +68,9% | +118,4% | +46,2% | +29,3% | +111,5% | **+1312,7%** (+69,0% · R\$ 141.270) |
| **IFR** | −9,3% | +108,3% | +45,0% | +48,1% | +88,9% | +58,1% | **+1110,8%** (+63,9% · R\$ 121.075) |
| **MACD** | −2,8% | +27,8% | +30,3% | +51,6% | +60,7% | +36,6% | **+438,7%** (+39,6% · R\$ 53.870) |
| **1ª vela 80** | +10,2% | +7,2% | +36,6% | +73,1% | +77,3% | +47,1% | **+628,4%** (+48,2% · R\$ 72.841) |
| **Quinta** | +4,2% | +19,1% | +16,4% | +19,2% | +23,5% | +9,1% | **+131,9%** (+18,1% · R\$ 23.195) |
| **Pullback** | +10,2% | +70,5% | +24,7% | +9,6% | +29,0% | +24,2% | **+311,3%** (+32,3% · R\$ 41.133) |
| **Duas Médias** | −1,1% | +84,7% | +66,7% | +51,4% | +30,9% | +64,8% | **+894,1%** (+57,6% · R\$ 99.410) |
| **Bollinger** | +6,4% | +30,1% | +40,6% | +56,8% | +108,7% | +30,5% | **+731,7%** (+52,1% · R\$ 83.170) |
| **Tendência** | −2,9% | +94,7% | +78,7% | +31,5% | +62,2% | +111,1% | **+1421,3%** (+71,5% · R\$ 152.128) |
| **Onda** | −3,7% | +8,2% | +36,6% | +97,1% | +36,3% | +52,5% | **+483,1%** (+41,8% · R\$ 58.308) |
| **Todos ÷** | −3,7% | +65,2% | +26,1% | +26,8% | +97,8% | +68,9% | **+749,5%** (+52,8% · R\$ 84.948) |
| **Todos ⚠️** | −24,4% | +330,4% | +23,0% | +29,2% | +877,6% | +381,4% | **+24247,1%** (+197,0% · R\$ 2.434.714) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,0% | **+83,8%** (+12,8% · R\$ 18.378) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +4,8% | **+60,0%** (+9,8% · R\$ 15.999) |
| *Quem ganhou* | *Pullback* | *⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger* | *⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger* | *⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger* | *Todos ⚠️* | *Todos ⚠️* | *⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger* |

\* ano parcial: os dados vão de 01/11/2021 a 07/12/2026.

> [!example]- Mês a mês arriscando 1% por operação (clique para abrir)
> | Mês | ⭐ Extremos sem + IFR + Pullback + Duas Médias + Bollinger ÷ | Extremos sem + Fibo 50% + IFR + Pullback + Duas Médias + Bollinger ÷ | Extremos sem + IFR + Duas Médias + Bollinger ÷ | Extremos sem + Fibo 50% + MACD + Pullback + Duas Médias + Bollinger ÷ | Extremos sem + Fibo 50% + IFR + MACD + Pullback + Duas Médias ÷ | CDI |
> |---|---|---|---|---|---|---|
> | nov/2021 | +1,5% | +1,4% | +1,1% | +2,1% | +0,5% | +0,6% |
> | dez/2021 | +0,7% | +0,8% | −0,8% | +1,2% | +0,2% | +0,7% |
> | jan/2022 | +8,8% | +7,4% | +8,7% | +5,8% | +7,2% | +0,7% |
> | fev/2022 | +1,9% | +1,6% | +1,2% | +2,2% | +1,2% | +0,8% |
> | mar/2022 | +7,6% | +6,7% | +8,6% | +5,2% | +6,7% | +0,9% |
> | abr/2022 | +6,5% | +5,9% | +7,2% | +6,1% | +4,9% | +0,8% |
> | mai/2022 | +2,4% | +2,3% | +2,2% | +1,7% | +2,4% | +1,0% |
> | jun/2022 | +4,7% | +4,4% | +4,7% | +3,4% | +4,6% | +1,0% |
> | jul/2022 | +0,4% | −0,2% | −0,5% | −0,0% | +0,1% | +1,0% |
> | ago/2022 | +10,2% | +9,1% | +10,8% | +6,4% | +8,8% | +1,2% |
> | set/2022 | 0,0% | +0,1% | −0,8% | +2,1% | +1,6% | +1,1% |
> | out/2022 | +7,0% | +6,3% | +7,3% | +4,7% | +6,2% | +1,0% |
> | nov/2022 | +3,1% | +3,1% | +2,2% | +1,9% | +1,8% | +1,0% |
> | dez/2022 | +1,1% | +1,6% | +1,5% | −0,2% | +2,5% | +1,1% |
> | jan/2023 | +4,2% | +3,6% | +4,1% | +3,9% | +2,4% | +1,1% |
> | fev/2023 | +5,4% | +4,7% | +7,5% | +4,2% | +4,1% | +0,9% |
> | mar/2023 | −0,1% | +0,3% | −0,8% | +1,5% | +1,4% | +1,2% |
> | abr/2023 | +1,6% | +1,3% | +2,0% | −0,2% | +0,9% | +0,9% |
> | mai/2023 | +2,9% | +2,2% | +1,8% | +2,7% | +2,9% | +1,1% |
> | jun/2023 | +8,4% | +7,3% | +10,5% | +7,4% | +5,5% | +1,1% |
> | jul/2023 | +3,5% | +3,5% | +4,6% | +2,8% | +3,9% | +1,1% |
> | ago/2023 | +1,4% | +1,6% | +1,5% | 0,0% | +1,6% | +1,1% |
> | set/2023 | +1,0% | +0,9% | +1,0% | +1,1% | −0,7% | +1,0% |
> | out/2023 | +0,6% | +0,4% | −0,5% | −0,1% | +1,0% | +1,0% |
> | nov/2023 | +3,4% | +3,2% | +3,3% | +3,3% | +3,4% | +0,9% |
> | dez/2023 | −1,0% | −0,9% | −1,3% | −0,6% | −0,0% | +0,9% |
> | jan/2024 | +3,9% | +3,5% | +4,5% | +4,0% | +2,0% | +1,0% |
> | fev/2024 | +4,0% | +3,8% | +5,3% | +4,4% | +5,5% | +0,8% |
> | mar/2024 | +0,3% | +0,5% | −0,6% | −0,2% | +0,6% | +0,8% |
> | abr/2024 | +3,2% | +3,0% | +3,9% | +1,4% | +2,1% | +0,9% |
> | mai/2024 | +4,1% | +3,3% | +5,6% | +3,5% | +2,7% | +0,8% |
> | jun/2024 | +4,2% | +3,6% | +4,2% | +4,3% | +4,2% | +0,8% |
> | jul/2024 | +1,4% | +1,2% | +1,7% | +0,1% | +0,7% | +0,9% |
> | ago/2024 | +4,3% | +3,7% | +5,7% | +4,6% | +3,5% | +0,9% |
> | set/2024 | +5,7% | +4,9% | +4,3% | +4,9% | +4,8% | +0,8% |
> | out/2024 | +2,1% | +1,7% | +3,6% | +2,3% | +1,7% | +0,9% |
> | nov/2024 | +0,4% | +0,7% | +1,6% | +0,3% | +0,9% | +0,8% |
> | dez/2024 | +1,9% | +1,8% | +2,1% | +2,5% | +2,5% | +0,8% |
> | jan/2025 | +1,0% | +1,1% | +0,8% | +1,5% | +1,9% | +1,0% |
> | fev/2025 | +5,8% | +5,0% | +6,0% | +4,2% | +5,2% | +1,0% |
> | mar/2025 | +6,5% | +6,1% | +8,4% | +6,8% | +3,9% | +1,0% |
> | abr/2025 | −2,0% | −1,5% | −2,7% | −2,3% | −1,9% | +1,1% |
> | mai/2025 | +7,1% | +6,2% | +8,2% | +5,3% | +5,2% | +1,1% |
> | jun/2025 | +3,6% | +2,8% | +3,0% | +2,5% | +2,8% | +1,1% |
> | jul/2025 | +1,4% | +1,5% | +0,6% | +1,9% | +1,2% | +1,3% |
> | ago/2025 | +13,3% | +11,5% | +17,4% | +9,9% | +10,4% | +1,2% |
> | set/2025 | −1,9% | −1,6% | −2,8% | −1,3% | −2,7% | +1,2% |
> | out/2025 | +4,6% | +4,1% | +4,4% | +3,9% | +3,2% | +1,3% |
> | nov/2025 | +3,8% | +4,0% | +5,5% | +4,3% | +4,7% | +1,1% |
> | dez/2025 | +4,0% | +3,5% | +3,8% | +2,8% | +3,9% | +1,1% |
> | jan/2026 | +5,9% | +5,3% | +7,6% | +6,0% | +5,2% | +1,2% |
> | fev/2026 | +0,7% | +0,6% | +1,2% | +0,7% | +1,1% | +1,0% |
> | mar/2026 | +1,3% | +1,4% | +0,4% | +2,2% | +2,4% | +1,2% |
> | abr/2026 | +7,3% | +6,4% | +8,5% | +5,3% | +4,4% | +1,1% |
> | mai/2026 | +3,9% | +3,2% | +4,8% | +2,7% | +4,2% | +1,1% |
> | jun/2026 | +0,3% | +0,5% | −0,5% | +0,7% | +0,6% | +1,1% |
> | jul/2026 | +2,4% | +1,9% | +2,9% | +1,0% | +3,1% | +1,2% |
> | ago/2026 | +6,7% | +5,5% | +7,3% | +4,9% | +5,4% | +1,1% |
> | set/2026 | +2,2% | +2,3% | +1,4% | +2,4% | +2,0% | +1,1% |
> | out/2026 | +1,9% | +1,8% | +2,3% | −1,0% | +2,1% | +1,1% |
> | nov/2026 | +4,8% | +4,0% | +5,3% | +5,0% | +3,4% | +1,0% |
> | dez/2026 | −1,0% | −0,8% | −1,3% | −0,6% | −0,9% | +0,2% |
> | **Acumulado** | **+642,9%** | **+507,5%** | **+747,4%** | **+424,8%** | **+464,0%** | **+83,8%** |
>
> *As 5 melhores combinações com 1% dividido entre os setups de cada uma.*

## Tamanho de posição

Quanto colocar em cada operação da combinação recomendada (**Extremos da Semana (virada de mão) + IFR de Tendência + Pullback na Média + Reversão com as Duas Médias + Rompimento da Bollinger**). O que manda é o **risco por operação**: quanto do capital se perde se o stop for atingido (stop + custo, em R\$). Hoje, com 1 contrato para cada R\$ 10.000 dividido entre os setups, cada operação arrisca só ~0,13% do capital — por isso a queda foi tão pequena. Dá para alavancar, mas **a queda cresce mais rápido que o retorno**, e o Sharpe não muda: alavancar não melhora o setup, só aumenta o tamanho dos ganhos e das perdas.

| Regra | Risco por operação | Ao ano | Pior queda (ordem real) | Queda típica (sorteio) | 1 vez em 20, pior que |
|---|---|---|---|---|---|
| Atual: 1 contrato por R\$ 10 mil (capital dividido) | 0,13% | +29% | −3% | −4% | −6% |
| Risco fixo de 0,5% por operação | 0,50% | +120% | −10% | −14% | −21% |
| **Risco fixo de 1% por operação ⭐ sugerido** | 1,00% | **+302%** | **−21%** | −26% | −38% |
| Risco fixo de 2% por operação | 2,00% | +1003% | −39% | −47% | −62% |
| Kelly ¼ | 2,38% | +2299% | −50% | −56% | −73% |
| Kelly ½ | 4,77% | +11187% | −78% | −84% | −94% |
| Kelly cheio | 9,54% | +nan% | −278932900% | −99% | −100% |
| Larry Williams 2,5% | 1,57% | +643% | −33% | −41% | −56% |
| Larry Williams 5% | 3,14% | +2485% | −59% | −67% | −83% |
| Larry Williams 10% | 6,29% | +6598% | −89% | −92% | −98% |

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

- **Kelly padrão:** f = acerto − (1 − acerto) ÷ payoff = a fração do capital a arriscar por operação que, em teoria, faz o capital crescer mais rápido. Medido no treino: Extremos da Semana (virada de mão) 4,0% · IFR de Tendência 7,7% · Pullback na Média 19,0% · Reversão com as Duas Médias 11,1% · Rompimento da Bollinger 15,7%. O problema: o Kelly calculado no backtest é **otimista** (quanto do acerto e do payoff vai se repetir?), e acima do ponto ótimo o retorno cai e a queda explode. Por isso quem usa costuma ficar em ¼ ou ½ Kelly — e mesmo assim as quedas são grandes.
- **Larry Williams:** no campeonato de 1987 ele usou o Kelly como fração do capital ÷ **margem** por contrato — a conta foi de US\$ 10 mil a ~US\$ 2,1 milhões, caiu para ~US\$ 700 mil e terminou o ano em ~US\$ 1,1 milhão. Depois ele passou a usar **contratos = capital × risco% ÷ maior perda já vista por contrato**, com ~5% (cauteloso), 10–12% (moderado) e 15–18% (agressivo). Esses percentuais eram para poucas operações por ano; estes setups operam muitas vezes por mês e a maior perda deles é ~1,6 vezes o stop típico, então **Larry com 2,5% ≈ arriscar 1,6% por operação** — perto do tamanho sugerido.

### Calculadora de contratos (risco de 1% por operação)

**contratos = capital × 1% ÷ ((stop em pts + 15) × R\$ 0,20)** — arredonde para baixo. Calcule para cada setup, a cada operação, com o capital do momento (assim a posição cresce quando ganha e diminui quando perde).

| Setup | Stop hoje · risco por contrato | R\$ 10.000 | R\$ 50.000 | R\$ 100.000 | R\$ 200.000 |
|---|---|---|---|---|---|
| ADX da Manhã | 254 pts · R\$ 54 | 1,9 | 9,3 | 18,6 | 37,1 |
| Bandas de VWAP | 859 pts · R\$ 175 | 0,6 | 2,9 | 5,7 | 11,4 |
| Donchian com Médias | 430 pts · R\$ 89 | 1,1 | 5,6 | 11,2 | 22,5 |
| Explosão da Bollinger | 430 pts · R\$ 89 | 1,1 | 5,6 | 11,2 | 22,5 |
| Extremos da Semana (virada de mão) ⭐ | 859 pts · R\$ 175 | 0,6 | 2,9 | 5,7 | 11,4 |
| Pullback no 50% do dia | 2.363 pts · R\$ 476 | 0,2 | 1,1 | 2,1 | 4,2 |
| GPS de Médias | 430 pts · R\$ 89 | 1,1 | 5,6 | 11,2 | 22,5 |
| IFR de Tendência ⭐ | 339 pts · R\$ 71 | 1,4 | 7,1 | 14,1 | 28,2 |
| MACD na Tendência | 859 pts · R\$ 175 | 0,6 | 2,9 | 5,7 | 11,4 |
| Primeira Vela de 80 Minutos | 644 pts · R\$ 132 | 0,8 | 3,8 | 7,6 | 15,2 |
| Primeira Vela de Quinta | 859 pts · R\$ 175 | 0,6 | 2,9 | 5,7 | 11,4 |
| Pullback na Média ⭐ | 626 pts · R\$ 128 | 0,8 | 3,9 | 7,8 | 15,6 |
| Reversão com as Duas Médias ⭐ | 150 pts · R\$ 33 | 3,0 | 15,2 | 30,3 | 60,6 |
| Rompimento da Bollinger ⭐ | 361 pts · R\$ 75 | 1,3 | 6,7 | 13,3 | 26,6 |
| Tendência Forte do Dia | 626 pts · R\$ 128 | 0,8 | 3,9 | 7,8 | 15,6 |
| Vai na Onda | 859 pts · R\$ 175 | 0,6 | 2,9 | 5,7 | 11,4 |

*Stops calculados com o ATR (4.175 pts) e o preço (169.540) de hoje — mudam todo dia. ⭐ = setups da combinação recomendada. Com risco de 0,5%, use a metade. Confira a margem de day trade da sua corretora para o número de contratos.*

## Como a carteira é montada

- Cada setup entra com a **versão principal** da sua página.
- O capital é **dividido igualmente** entre os setups da combinação, com 1 contrato para cada R\$ 10.000 dentro de cada setup, e fica aplicado no CDI. O resultado de cada dia é a média dos setups mais o CDI do dia.
- **Risco 1%:** cada setup arrisca 1% do capital total em cada operação (contratos = capital × 1% ÷ (stop + custo) em R\$). Se dois setups estiverem posicionados ao mesmo tempo, o risco aberto é de 2%.
- Custo de 15 pontos por operação, sem imposto. Resultado passado, em backtest.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*
