---
title: Carteira de setups
date: 2026-12-18
tags: [setup, carteira]
---

**O que acontece quando os setups aprovados são operados juntos? A carteira divide o capital igualmente entre eles e testa todas as combinações, sempre comparando com o CDI e com o Ibovespa comprado.**

*Página gerada em 18/12/2026 21:49 BRT · dados de 01/11/2021 a 18/12/2026 · [voltar para todos os setups](./)*

> [!success] Em resumo: com R\$ 10.000, operando os 15 setups juntos (capital dividido igualmente, capital no CDI)
> - **R\$ 37.393** (+30% ao ano · pior queda −12% · Sharpe 1,11)
> - CDI: **R\$ 18.463** (+13% ao ano) · Ibovespa: **R\$ 15.638** (+9% ao ano · pior queda −22%)
> - **Combinação recomendada (a 1ª do [ranking de carteiras](../entender/o-ranking)): Extremos da Semana (virada de mão) + IFR de Tendência + Pullback na Média + Reversão com as Duas Médias + Rompimento da Bollinger** — R\$ 36.001, +29% ao ano, pior queda −3%. **Arriscando 1% por operação: R\$ 9.446.729, +285% ao ano, pior queda −21%** (veja o tamanho de posição).
> - **Dobrando o risco (2% dividido em vez de 1%): R\$ 265.038, +91% ao ano, pior queda −8%** — contra +47% ao ano e queda −4% com 1%. O site continua recomendando 1%; o 2% está aí só para você ver os números.
> - **Ao vivo desde 27/10/2026** (dias que nenhum vídeo viu), a recomendada com 1% dividido: **+3,4%** em 37 pregões.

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
| **1º** [IFR](ifr-de-tendencia) ·TEN | 1,43 | 2,6 | 69 d | 150% · 69% | 0,25 · 12,6 |
| **2º** [Bollinger](rompimento-da-bollinger) ·TEN | 1,56 | 2,0 | 84 d | 150% · 65% | 0,28 · 4,2 |
| **3º** [Donchian](donchian-com-medias) ·TEN | 1,26 | 2,0 | 188 d | 100% · 66% | 0,30 · 21,4 |
| **4º** [1ª vela 80](primeira-vela-80-min) ·VEL | 1,13 | 1,2 | 298 d | 150% · 63% | 0,13 · 7,7 |
| **5º** [ADX](adx-da-manha) ·ADX | 0,96 | 1,2 | 402 d | 150% · 63% | 0,22 · 29,2 |
| **6º** [Duas Médias](reversao-duas-medias) ·DUA | 1,44 | 2,3 | 227 d | 96% · 44% | −0,01 · 2,7 |
| **7º** [MACD](macd-na-tendencia) ·TEN | 0,88 | 0,8 | 256 d | 150% · 63% | 0,29 · 14,6 |
| **8º** [Tendência](tendencia-forte-do-dia) ·TEN | 1,18 | 1,5 | 206 d | 81% · 60% | 0,32 · 28,3 |
| **9º** [GPS médias](gps-de-medias) ·TEN | 1,02 | 1,2 | 205 d | 59% · 65% | 0,27 · 20,0 |
| **10º** [Pullback](pullback-na-media) ·PUL | 1,18 | 1,8 | 204 d | 28% · 60% | −0,04 · 4,9 |
| **11º** [Onda](vai-na-onda) ·OND | 0,72 | 0,6 | 469 d | 150% · 58% | 0,15 · 19,2 |
| **12º** [Extremos sem](extremos-da-semana-virada) ·EXT | 0,64 | 0,4 | 545 d | 150% · 61% | 0,20 · 9,5 |
| **13º** [VWAP](bandas-de-vwap) ·TEN | 0,43 | 0,2 | 621 d | 134% · 56% | 0,34 · 25,1 |
| **14º** [Quinta](primeira-vela-de-quinta) ·QUI | 0,76 | 0,4 | 212 d | 47% · 48% | −0,08 · 1,8 |
| **15º** [BB explosão](explosao-da-bollinger) ·TEN | 0,57 | 0,4 | 371 d | 62% · 48% | 0,26 · 19,5 |

**Resultado: 1 contrato por R\$ 10 mil × arriscando 1% por operação**

| Setup | Ao ano (1 contrato) | Ao ano (risco 1%) | Pior queda (1 contrato) | Pior queda (risco 1%) | Ao vivo desde 27/10 |
|---|---|---|---|---|---|
| **1º** [IFR](ifr-de-tendencia) | +39% | **+60%** | −9% | **−11%** | 26 op · −0,36R |
| **2º** [Bollinger](rompimento-da-bollinger) | +25% | **+51%** | −6% | **−7%** | 5 op · +0,35R |
| **3º** [Donchian](donchian-com-medias) | +41% | **+81%** | −12% | **−24%** | 39 op · +0,22R |
| **4º** [1ª vela 80](primeira-vela-80-min) | +33% | **+48%** | −16% | **−14%** | 16 op · +0,48R |
| **5º** [ADX](adx-da-manha) | +36% | **+60%** | −17% | **−33%** | 56 op · −0,05R |
| **6º** [Duas Médias](reversao-duas-medias) | +26% | **+56%** | −5% | **−11%** | 9 op · +2,09R |
| **7º** [MACD](macd-na-tendencia) | +30% | **+39%** | −18% | **−11%** | 27 op · +0,00R |
| **8º** [Tendência](tendencia-forte-do-dia) | +44% | **+67%** | −18% | **−24%** | 35 op · +0,09R |
| **9º** [GPS médias](gps-de-medias) | +35% | **+65%** | −17% | **−23%** | 37 op · +0,30R |
| **10º** [Pullback](pullback-na-media) | +25% | **+32%** | −6% | **−9%** | 4 op · +0,49R |
| **11º** [Onda](vai-na-onda) | +30% | **+40%** | −25% | **−20%** | 31 op · +0,13R |
| **12º** [Extremos sem](extremos-da-semana-virada) | +25% | **+30%** | −30% | **−18%** | 12 op · −0,28R |
| **13º** [VWAP](bandas-de-vwap) | +20% | **+24%** | −33% | **−20%** | 34 op · −0,22R |
| **14º** [Quinta](primeira-vela-de-quinta) | +16% | **+18%** | −8% | **−3%** | 3 op · −0,36R |
| **15º** [BB explosão](explosao-da-bollinger) | +23% | **+27%** | −22% | **−30%** | 31 op · +0,31R |

- **IFR de Tendência:** entra na força medida pelo IFR · 10h–11h e 14h–16h
- **Rompimento da Bollinger:** rompimento da banda de Bollinger a favor da tendência · 10h15–11h e 14h–17h30
- **Donchian com Médias:** rompimento de canal a favor da tendência · 10h às 16h
- **Primeira Vela de 80 Minutos:** força da primeira vela do dia, alvo longo com stop móvel · entra 10h20
- **ADX da Manhã:** pega o começo da tendência (ADX subindo), stop curto · 10h–11h
- **Reversão com as Duas Médias:** reversão contra o movimento, a favor do regime das médias · 9h às 12h
- **MACD na Tendência:** tendência do dia confirmada pelo MACD, com break even · 9h–11h30 e 14h–16h
- **Tendência Forte do Dia:** segue a tendência já formada (rompimento longe da abertura) · o dia todo, até 17h
- **GPS de Médias:** tendência com alvo longo e stop curto · 10h–11h e 14h–16h
- **Pullback na Média:** entra na volta da correção até a média · 10h30–12h30 e 14h45–15h45
- **Vai na Onda:** segue o fluxo: 3 velas a favor renovando o extremo do dia com volume · 9h45–16h
- **Extremos da Semana (virada de mão):** rompimento dos extremos da semana com reversão no stop · abertura até 15h (ordens); posição zera às 18h20
- **Bandas de VWAP:** rompimento da banda de VWAP a favor da média de 200 · 10h às 16h
- **Primeira Vela de Quinta:** rompimento da primeira vela do dia (dia da semana escolhido) · 9h15
- **Explosão da Bollinger:** rompimento de volatilidade a favor da tendência · 10h às 16h (zera às 17h)

*Correlação = com os outros setups (baixa é bom para a carteira). Como o ranking é feito: cada setup ganha uma posição em 4 critérios — **Sharpe** (retorno acima do CDI por oscilação), **retorno acima do CDI ÷ pior queda** (quanto rende para cada 1% de queda que você aguenta), **teste ÷ treino** (quanto do resultado por operação de 2021–2023 se manteve em 2024 em diante; 100% = manteve tudo) e **meses acima do CDI**. Vale a média das 4 posições. Correlação baixa com os outros é bom para a carteira, mas não entra na nota de cada setup.*

### Taxa de acerto, payoff e expectativa

As 5 melhores combinações e cada setup, vistos por operação em vez de por ano. [Ver todas as operações, uma a uma](operacoes).

| | Operações · acerto | Ganho · perda média | Payoff | Expectativa (pts · R) | Lucro total (pts · R\$) |
|---|---|---|---|---|---|
| ⭐ **Recomendada** (Extremos sem + IFR + Pullback + Duas Médias + Bollinger) | 2131 · 33,6% | +846 · 307 pts | 2,75 | **79,5 pts** · +0,33 R | 169.418 pts · R\$ 33.884 |
| **2ª** (Extremos sem + IFR + Duas Médias + Bollinger) | 1823 · 32,7% | +870 · 308 pts | 2,82 | **77,7 pts** · +0,33 R | 141.654 pts · R\$ 28.331 |
| **3ª** (Extremos sem + MACD + Pullback + Duas Médias + Bollinger) | 2258 · 29,5% | +906 · 282 pts | 3,21 | **67,7 pts** · +0,27 R | 152.963 pts · R\$ 30.593 |
| **4ª** (Pullback + Duas Médias + Bollinger) | 740 · 33,9% | +787 · 231 pts | 3,40 | **114,1 pts** · +0,57 R | 84.419 pts · R\$ 16.884 |
| **5ª** (Extremos sem + Pullback + Duas Médias + Bollinger + Tendência) | 3121 · 34,4% | +784 · 323 pts | 2,43 | **58,2 pts** · +0,23 R | 181.571 pts · R\$ 36.314 |
| [ADX](adx-da-manha) | 1841 · 18,1% | +1.128 · 215 pts | 5,25 | **28,0 pts** · +0,12 R | 51.609 pts · R\$ 10.322 |
| [VWAP](bandas-de-vwap) | 1582 · 25,1% | +718 · 224 pts | 3,21 | **12,5 pts** · +0,04 R | 19.747 pts · R\$ 3.949 |
| [Donchian](donchian-com-medias) | 1349 · 19,6% | +1.042 · 197 pts | 5,29 | **45,6 pts** · +0,21 R | 61.455 pts · R\$ 12.291 |
| [BB explosão](explosao-da-bollinger) | 1229 · 28,5% | +733 · 264 pts | 2,78 | **19,9 pts** · +0,06 R | 24.482 pts · R\$ 4.896 |
| [Extremos sem](extremos-da-semana-virada) | 597 · 35,5% | +949 · 446 pts | 2,13 | **49,2 pts** · +0,14 R | 29.347 pts · R\$ 5.869 |
| [GPS médias](gps-de-medias) | 1259 · 22,8% | +958 · 230 pts | 4,16 | **40,7 pts** · +0,19 R | 51.213 pts · R\$ 10.243 |
| [IFR](ifr-de-tendencia) | 794 · 31,7% | +817 · 277 pts | 2,95 | **70,1 pts** · +0,24 R | 55.652 pts · R\$ 11.130 |
| [MACD](macd-na-tendencia) | 921 · 21,9% | +1.007 · 229 pts | 4,41 | **42,6 pts** · +0,13 R | 39.196 pts · R\$ 7.839 |
| [1ª vela 80](primeira-vela-80-min) | 488 · 21,7% | +1.387 · 267 pts | 5,20 | **92,3 pts** · +0,31 R | 45.033 pts · R\$ 9.007 |
| [Quinta](primeira-vela-de-quinta) | 111 · 63,1% | +398 · 481 pts | 0,83 | **73,5 pts** · +0,21 R | 8.161 pts · R\$ 1.632 |
| [Pullback](pullback-na-media) | 308 · 38,3% | +725 · 304 pts | 2,38 | **90,1 pts** · +0,28 R | 27.764 pts · R\$ 5.553 |
| [Duas Médias](reversao-duas-medias) | 168 · 22,0% | +1.387 · 167 pts | 8,31 | **175,4 pts** · +1,06 R | 29.465 pts · R\$ 5.893 |
| [Bollinger](rompimento-da-bollinger) | 264 · 36,4% | +632 · 199 pts | 3,17 | **103,0 pts** · +0,59 R | 27.191 pts · R\$ 5.438 |
| [Tendência](tendencia-forte-do-dia) | 1784 · 34,3% | +725 · 321 pts | 2,26 | **38,0 pts** · +0,13 R | 67.804 pts · R\$ 13.561 |
| [Onda](vai-na-onda) | 1212 · 35,3% | +899 · 435 pts | 2,07 | **36,0 pts** · +0,11 R | 43.643 pts · R\$ 8.729 |
| Todos os 15 juntos | 13907 · 27,1% | +871 · 266 pts | 3,28 | **41,8 pts** · +0,16 R | 581.761 pts · R\$ 116.352 |

*Taxa de acerto = operações no lucro ÷ total. Payoff = ganho médio ÷ perda média. **Expectativa matemática** = quanto a operação rende em média (acerto × ganho médio − erro × perda média); em **R** é o mesmo em múltiplos do risco (stop + custo), que é o que o tamanho de 1% usa. Lucro total em pontos, já com o custo de 15 pontos por operação.*

## Qual combinação escolher

Não existe uma única "melhor": depende de quanto de queda você aguenta. As três de cima respondem a três perguntas diferentes — e vale reparar que a de maior retorno costuma ser a de maior queda, porque é a mesma coisa vista de dois lados.

| Perfil | Combinação | **⭐ 1% por setup: ao ano · queda** | ⭐ 1% dividido: ao ano · queda | 1 contrato: ao ano · queda | Sharpe treino → teste |
|---|---|---|---|---|---|
| ⭐ **Recomendada** (1ª do ranking) | Extremos sem + IFR + Pullback + Duas Médias + Bollinger | **+285% · −20,7%** | +47% · −3,7% | +29% · −3,4% | 2,14 → 2,06 |
| 📈 Maior retorno | Tendência | **+67% · −23,6%** | +67% · −23,6% | +44% · −16,1% | 1,53 → 1,01 |
| 🛡️ Menor queda | Pullback + Duas Médias + Bollinger | **+144% · −16,2%** | +48% · −5,1% | +26% · −1,5% | 2,66 → 2,07 |

*R\$ 10 mil viraram, na recomendada: R\$ 36.001 com 1 contrato por R\$ 10 mil · R\$ 72.043 com 1% dividido entre os setups · **R\$ 9.446.729 arriscando 1% por setup**. Nomes: Tendência = Tendência Forte do Dia · ADX = ADX da Manhã · IFR = IFR de Tendência · Pullback = Pullback na Média · VWAP = Bandas de VWAP · Donchian = Donchian com Médias · BB explosão = Explosão da Bollinger · Extremos sem = Extremos da Semana (virada de mão) · GPS médias = GPS de Médias · MACD = MACD na Tendência · 1ª vela 80 = Primeira Vela de 80 Minutos · Quinta = Primeira Vela de Quinta · Duas Médias = Reversão com as Duas Médias · Bollinger = Rompimento da Bollinger · Onda = Vai na Onda.*

### As 5 melhores combinações, lado a lado

A recomendada é a 1ª, mas a diferença para as outras quatro costuma ser pequena, e o que separa uma da outra quase nunca é o retorno. Esta tabela existe para você poder discordar do ranking com dados na mão: se duas rendem praticamente o mesmo e uma delas tem metade da pior queda, metade da sequência de perdas e mais margem por operação, é ela que vale a pena — e aumentar um pouco a posição recupera a diferença de retorno com folga. O contrário não funciona: não existe como diminuir a queda de uma carteira ruim sem diminuir o retorno junto.

| | 1ª ⭐ | 2ª | 3ª | 4ª | 5ª |
|---|---|---|---|---|---|
| **Setups** | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | Extremos sem ·EXT + IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | Extremos sem ·EXT + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | Extremos sem ·EXT + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN + Tendência ·TEN |
| **Nota de sobrevivência** (0 a 10) | **7,83** | **7,02** | **5,89** | **7,15** | **6,82** |
| ├ retorno ÷ queda (treino) · peso 2 | 8,4 · nota 8,4 | 7,1 · nota 7,1 | 7,0 · nota 7,0 | 6,0 · nota 6,0 | 8,4 · nota 8,4 |
| ├ expectativa por operação (treino) · peso 2 | +0,32 R · nota 6,4 | +0,29 R · nota 5,8 | +0,27 R · nota 5,3 | +0,61 R · nota 10,0 | +0,25 R · nota 5,0 |
| ├ dias no vermelho (treino) · peso 1 | 34 d · nota 8,6 | 32 d · nota 8,8 | 83 d · nota 3,7 | 94 d · nota 2,6 | 52 d · nota 6,8 |
| └ pior 60 dias (treino) · peso 1 | −1,2% · nota 8,8 | −2,6% · nota 7,4 | −3,0% · nota 7,0 | −1,7% · nota 8,3 | −2,8% · nota 7,2 |
| **Queda de 1 em 20** · 1% dividido (o tamanho recomendado) | **−9%** | **−11%** | **−8%** | **−10%** | **−10%** |
| **Queda de 1 em 20** · 1% por operação (o corte) | **−38%** | **−38%** | **−35%** | **−28%** | **−42%** |
| Operações · acerto | 2.131 · 33,6% | 1.823 · 32,7% | 2.258 · 29,5% | 740 · 33,9% | 3.121 · 34,4% |
| Ganho médio · perda média | +846 · −307 pts | +870 · −308 pts | +906 · −282 pts | +787 · −231 pts | +784 · −323 pts |
| Payoff · fator de lucro | 2,75 · 1,39 | 2,82 · 1,38 | 3,21 · 1,34 | 3,40 · 1,75 | 2,43 · 1,27 |
| **Expectativa** (pts · R) | **79,5 pts · +0,33 R** | **77,7 pts · +0,33 R** | **67,7 pts · +0,27 R** | **114,1 pts · +0,57 R** | **58,2 pts · +0,23 R** |
| Maior sequência de perdas | 15 seguidas | 17 seguidas | 19 seguidas | 18 seguidas | 25 seguidas |
| **Lucro** (pts · R\$, 1 contrato) | **169.418 · R\$ 33.884** | **141.654 · R\$ 28.331** | **152.963 · R\$ 30.593** | **84.419 · R\$ 16.884** | **181.571 · R\$ 36.314** |
| Pior queda em pontos (1 contrato) | −12.767 pts · −R\$ 2.553 | −14.097 pts · −R\$ 2.819 | −21.275 pts · −R\$ 4.255 | −4.175 pts · −R\$ 835 | −12.680 pts · −R\$ 2.536 |
| **1% dividido:** ao ano · queda | **+47% · −3,7%** | **+51% · −5,1%** | **+43% · −4,2%** | **+48% · −5,1%** | **+49% · −5,2%** |
| 1% por setup: ao ano · queda | +285% · −20,7% | +232% · −21,2% | +237% · −22,0% | +144% · −16,2% | +292% · −25,8% |
| 1 contrato: ao ano · queda | +29% · −3,4% | +29% · −5,3% | +27% · −6,4% | +26% · −1,5% | +30% · −3,7% |
| Tempo abaixo do topo (1% dividido) | 36 pregões | 37 pregões | 36 pregões | 58 pregões | 45 pregões |
| Pior 60 dias (período todo) | −0,7% | 0,0% | −0,1% | −1,6% | −0,2% |
| Sharpe: treino → teste | 2,14 → 2,06 | 1,73 → 2,01 | 1,80 → 1,79 | 2,66 → 2,07 | 2,16 → 1,64 |
| Sharpe · risco/retorno (período todo) | 2,09 · 4,6 | 1,89 · 3,1 | 1,79 · 2,2 | 2,33 · 8,9 | 1,83 · 4,6 |
| Pior ano · correlação média | +21% · 0,07 | +22% · 0,15 | +21% · 0,08 | +19% · 0,01 | +22% · 0,10 |
| **R\$ 10.000 viraram** (1% dividido) | **R\$ 72.043** | **R\$ 81.665** | **R\$ 61.731** | **R\$ 72.432** | **R\$ 75.788** |

*Referência no mesmo período: CDI +13% ao ano · Ibovespa comprado +9% ao ano com pior queda −22%. **Expectativa** = quanto cada operação rende em média (acerto × ganho médio − erro × perda média); em **R** é o mesmo em múltiplos do risco (stop + custo). **Risco/retorno** = retorno acima do CDI ÷ pior queda, no período todo. **Tempo abaixo do topo** = o maior número de pregões seguidos sem recuperar o valor mais alto já atingido — é o que de fato cansa quem opera. Operações, payoff, expectativa e lucro são das operações dos setups da combinação, com 15 pts de custo; as linhas de ao ano e queda usam o capital no CDI.*

> [!info]- Quando a carteira recomendada mudou (clique para abrir)
> | Desde | Combinação | Setups | Nota | Medida pelo critério |
> |---|---|---|---|---|
> | 05/12/2026 | Extremos sem + IFR + Pullback + Duas Médias + Bollinger | 5 | 7,83 | 4 medidas · eficiência e margem com peso 2 |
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
| 1 | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⭐ | +285% · R\$ 9.446.729 | −20,7% · 64 d | −27% · **−38%** | 15 seguidas |
| 2 | Extremos sem ·EXT + IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | +232% · R\$ 4.436.849 | −21,2% · 57 d | −27% · **−38%** | 17 seguidas |
| 3 | Extremos sem ·EXT + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +237% · R\$ 4.785.583 | −22,0% · 75 d | −25% · **−35%** | 19 seguidas |
| 4 | Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +144% · R\$ 928.735 | −16,2% · 64 d | −19% · **−28%** | 18 seguidas |
| 5 | Extremos sem ·EXT + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN + Tendência ·TEN | +292% · R\$ 10.381.161 | −25,8% · 56 d | −31% · **−42%** | 25 seguidas |
| 6 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +241% · R\$ 5.112.514 | −21,9% · 61 d | −23% · **−34%** | 16 seguidas |
| 7 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | +158% · R\$ 1.234.376 | −15,3% · 62 d | −25% · **−37%** | 13 seguidas |
| 8 | MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +198% · R\$ 2.553.160 | −21,1% · 67 d | −22% · **−32%** | 20 seguidas |
| 9 | MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA | +124% · R\$ 607.098 | −14,4% · 82 d | −22% · **−33%** | 18 seguidas |
| 10 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Onda ·OND | +209% · R\$ 3.087.212 | −24,4% · 53 d | −30% · **−44%** | 18 seguidas |
| 11 | Extremos sem ·EXT + MACD ·TEN + Duas Médias ·DUA + Bollinger ·TEN | +190% · R\$ 2.246.259 | −22,7% · 121 d | −25% · **−37%** | 21 seguidas |
| 12 | IFR ·TEN + Pullback ·PUL + Bollinger ·TEN | +147% · R\$ 988.936 | −17,1% · 59 d | −23% · **−33%** | 15 seguidas |
| 13 | IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | +193% · R\$ 2.355.914 | −21,5% · 61 d | −23% · **−33%** | 21 seguidas |
| 14 | Extremos sem ·EXT + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +178% · R\$ 1.820.296 | −21,2% · 125 d | −23% · **−34%** | 14 seguidas |
| 15 | MACD ·TEN + Duas Médias ·DUA + Bollinger ·TEN | +155% · R\$ 1.175.386 | −20,8% · 67 d | −21% · **−31%** | 20 seguidas |
| 16 | MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Onda ·OND | +170% · R\$ 1.570.902 | −23,8% · 55 d | −29% · **−43%** | 23 seguidas |
| 17 | IFR ·TEN + Duas Médias ·DUA | +121% · R\$ 568.199 | −14,9% · 59 d | −24% · **−36%** | 16 seguidas |
| 18 | VWAP ·TEN + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | +175% · R\$ 1.711.373 | −23,7% · 84 d | −29% · **−43%** | 25 seguidas |
| 19 | Extremos sem ·EXT + Bollinger ·TEN + Tendência ·TEN | +148% · R\$ 1.001.884 | −23,9% · 97 d | −31% · **−44%** | 21 seguidas |
| 20 | Duas Médias ·DUA + Tendência ·TEN | +130% · R\$ 683.412 | −22,5% · 77 d | −30% · **−44%** | 16 seguidas |

*Todas as linhas arriscam **1% do capital em cada operação**, em cada setup — não é o tamanho recomendado (que é 1% dividido entre os setups da carteira), e sim o nivelamento que torna o risco comparável: com o mesmo risco por operação, carteira com mais setups fica com mais risco aberto ao mesmo tempo, e é isso que a coluna de queda mostra. **Pior queda real** = o que de fato aconteceu, que foi um sorteio só. **Sorteio** = as mesmas operações em outra ordem, 1.000 vezes: a típica é a mediana e a de 1 em 20 é o percentil 5 — de cada 20 histórias, uma foi pior que aquilo. **Dimensione pela coluna de 1 em 20**, não pela queda real. **Pior sequência** = o maior número de operações perdedoras seguidas.*


**1% × 2% do capital: o que muda**

| Risco total | Por operação | Ao ano | Pior queda | Dias no vermelho | Pior 60 dias | R\$ 10.000 viraram |
|---|---|---|---|---|---|---|
| **1% (recomendado)** | 0,20% | +47% | −4% | 36 d | −1% | R\$ 72.043 |
| 2% (o dobro) | 0,40% | +91% | −8% | 64 d | −4% | R\$ 265.038 |

*Dobrar o risco quase dobra o retorno e quase dobra a queda, mas **não encurta o tempo no vermelho** — esse depende da sequência de acertos e erros, não do tamanho. A validação andando para frente (recalibrando de 6 em 6 meses só com o passado) indicou que esta carteira suporta algo perto de 2%, mas com apenas 7 semestres fora da amostra e nenhum estouro observado a amostra é pequena: zero estouros em 3,5 anos é compatível com uma chance real bem maior que zero. Por isso a recomendação segue 1%.*
### Por que a recomendada é Extremos sem + IFR + Pullback + Duas Médias + Bollinger

Porque é a **1ª do [ranking de carteiras](../entender/o-ranking)**, a mesma régua do resto do site. Com o risco ajustado para cair 24%, ela suporta 1,14% por operação e rende +308% ao ano sem teto de contratos. Quem tivesse começado num mês qualquer do histórico teria, no ano típico, +284% e, no pior ponto de partida, +111%. No teste, o risco calibrado às cegas no treino entregou queda de −27%. São números de backtest, para comparar carteiras; o risco é de quem opera.

**A carteira em operação é outra: IFR + Pullback + Duas Médias + Bollinger**, a 6ª do ranking. É a que o robô executa ([robôs](robos)) e a que a página das [operações](operacoes) acompanha. Recomendada e operada respondem a perguntas diferentes: qual o método põe em primeiro, e o que está de fato rodando.

**Balizador: IFR + Pullback + Bollinger**, a 12ª do ranking. É a carteira operada antes da atual, mantida como ponto fixo de comparação.

**Em quanto tempo cada uma chega ao teto de contratos.** O lote cresce com o capital até o teto de 2.000 contratos. A tabela mostra em quantos meses de histórico, contados do primeiro pregão e partindo de R\$ 100.000, cada carteira passou a operar esse número de contratos, com o risco calibrado do ranking.

| Carteira | 100 | 500 | 1.000 | 2.000 | Operações no teto |
|---|---|---|---|---|---|
| **Extremos sem + IFR + Pullback + Duas Médias + Bollinger** (recomendada) | 7,3 meses (06/2022) | 19,7 meses (06/2023) | 28,1 meses (02/2024) | 35,5 meses (10/2024) | 24% |
| **IFR + Pullback + Duas Médias + Bollinger** (em operação) | 11,7 meses (10/2022) | 28,8 meses (03/2024) | 42,3 meses (05/2025) | 45,9 meses (08/2025) | 6% |
| **IFR + Pullback + Bollinger** (balizador) | 10,2 meses (08/2022) | 33,1 meses (07/2024) | 44,4 meses (07/2025) | 49,2 meses (12/2025) | 1% |

*Enquanto a carteira não chega ao teto, o retorno em percentual é o da coluna sem teto do ranking. Depois do teto o lote para de crescer: o ganho em reais continua, mas o percentual sobre o capital cai, e é por isso que a coluna com teto fica abaixo. **Operações no teto** é a parte das operações do histórico feita já com o lote travado. Quem começa com menos capital leva mais tempo para chegar a cada número. São datas de backtest, com uma única ordem das operações; o risco é de quem opera.*

A **nota de sobrevivência** dela é 7,83 de 10, contra 7,02 da segunda colocada (Extremos sem + IFR + Duas Médias + Bollinger). Desde 03/12/2026 a nota não decide mais a recomendada: fica como uma segunda opinião, que faz outra pergunta. O que ela mede, medida por medida, tudo no treino (até 2023) e sem o CDI na conta de risco — o CDI pinga todo dia, preenche as quedas pequenas e esconde a diferença entre as carteiras:

- **Eficiência:** rende 8,4 vezes ao ano o tamanho da sua pior queda. É a medida que impede uma carteira de ganhar a disputa rendendo um pouco mais e arriscando muito mais — diferença de retorno se resolve com o tamanho da posição, diferença de queda não.
- **Margem:** cada operação rende em média +0,32 R, ou seja, 32% do que arrisca. É a gordura entre o setup e o zero: com margem curta, um custo um pouco maior ou um ano mais fraco já viram prejuízo.
- **Sequência:** passou no máximo 34 pregões seguidos abaixo do topo anterior, e o pior trimestre de toda a série custou −1,2%.
- **Má sorte normal:** em 1.000 histórias alternativas — as mesmas operações em outra ordem — a queda que aparece em 1 de cada 20 é de −9% no tamanho recomendado, e de −38% se cada operação arriscar 1% sozinha. É por esses números que se dimensiona a posição, não pela queda que de fato aconteceu.
- **Fora do treino**, em dados que não participaram de escolha nenhuma, ela entregou +47% ao ano com 1% dividido (Sharpe 2,06).

A correlação média entre os setups dela é 0,07: eles ganham e perdem em momentos diferentes, e é isso que segura a queda. Diversificar protege contra um setup que pare de funcionar, coisa que o backtest não consegue prever. Setups que dependem de um **dia da semana escolhido pelo autor do vídeo** (1ª vela 80, Quinta) pela regra do veredito ficam no máximo como promissores até os dados novos confirmarem — eles aparecem na tabela abaixo, com ⚠️, e o ranking os aceita como promissores.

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

Das **4.943** combinações possíveis, a tabela mostra as **30 melhores**.

*Por que o [ranking de carteiras](../entender/o-ranking) fala em 8.099 combinações e esta página em 4.943: as duas contas estão certas e medem coisas diferentes. Esta página monta as carteiras de 1 a 5 setups e as ordena pela nota de sobrevivência, que desde 03/12/2026 é uma segunda opinião. O motor busca de 1 a 10 setups, e é dele que sai a recomendada. [Por que combinar](../entender/por-que-combinar) explica o limite de 10.*

| # · nota | Combinação | **⭐ 1% por setup: ao ano · queda** | ⭐ 1% dividido: ao ano · queda | Sobrevivência no treino: ret÷queda · dias no vermelho · pior 60 d | Pior ano · correlação |
|---|---|---|---|---|---|
| 1 · **8,97** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+158% · −15,3%** | +51% · −4,0% | 10,0 · 34 d · −1,1% | +21% · −0,05 |
| 2 · **8,94** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+170% · −15,3%** | +42% · −2,5% | 10,5 · 34 d · −0,9% | +20% · −0,02 |
| 3 · **8,63** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+257% · −21,9%** | +44% · −3,2% | 9,3 · 39 d · −0,7% | +21% · 0,02 |
| 4 · **8,34** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+241% · −21,9%** | +52% · −4,5% | 8,2 · 39 d · −0,8% | +22% · 0,03 |
| 5 · **8,17** | IFR ·TEN + MACD ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+222% · −24,2%** | +42% · −3,7% | 10,8 · 34 d · −0,8% | +23% · 0,01 |
| 6 · **8,03** | IFR ·TEN + Quinta ·QUI + Duas Médias ·DUA ⚠️ | **+132% · −15,7%** | +45% · −4,1% | 8,5 · 49 d · −0,8% | +23% · −0,01 |
| 7 · **7,99** | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+208% · −24,2%** | +48% · −5,2% | 9,5 · 34 d · −0,9% | +25% · 0,02 |
| 8 · **7,83** | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⭐ | **+285% · −20,7%** | +47% · −3,7% | 8,4 · 34 d · −1,2% | +21% · 0,07 |
| 9 · **7,57** | IFR ·TEN + Duas Médias ·DUA | **+121% · −14,9%** | +60% · −6,8% | 7,1 · 49 d · −1,4% | +27% · −0,09 |
| 10 · **7,50** | Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+85% · −8,2%** | +34% · −2,4% | 7,0 · 57 d · −1,8% | +17% · −0,04 |
| 11 · **7,49** | IFR ·TEN + MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+304% · −30,1%** | +49% · −5,3% | 8,0 · 39 d · −1,0% | +25% · 0,09 |
| 12 · **7,45** | Extremos sem ·EXT + IFR ·TEN + Quinta ·QUI + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+247% · −21,2%** | +44% · −3,9% | 8,0 · 32 d · −1,8% | +20% · 0,09 |
| 13 · **7,43** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Tendência ·TEN | **+259% · −31,8%** | +56% · −7,5% | 8,0 · 32 d · −0,7% | +21% · 0,05 |
| 14 · **7,42** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Tendência ·TEN ⚠️ | **+275% · −31,8%** | +48% · −5,6% | 8,0 · 32 d · −0,7% | +20% · 0,02 |
| 15 · **7,30** | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN + Tendência ·TEN | **+367% · −37,2%** | +55% · −7,2% | 7,7 · 27 d · −1,8% | +22% · 0,10 |
| 16 · **7,27** | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Bollinger ·TEN ⚠️ | **+158% · −17,1%** | +41% · −3,5% | 6,9 · 34 d · −0,8% | +20% · 0,00 |
| 17 · **7,25** | IFR ·TEN + Quinta ·QUI + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+206% · −22,3%** | +47% · −4,5% | 7,1 · 59 d · −1,9% | +23% · 0,08 |
| 18 · **7,24** | Extremos sem ·EXT + IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+205% · −23,5%** | +40% · −4,4% | 8,4 · 49 d · −2,7% | +20% · −0,01 |
| 19 · **7,21** | MACD ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+211% · −21,1%** | +40% · −3,0% | 6,9 · 45 d · −1,2% | +22% · 0,04 |
| 20 · **7,19** | GPS médias ·TEN + IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA ⚠️ | **+269% · −25,0%** | +48% · −4,7% | 7,0 · 41 d · −1,6% | +21% · 0,01 |
| 21 · **7,15** | Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+144% · −16,2%** | +48% · −5,1% | 6,0 · 94 d · −1,7% | +19% · 0,01 |
| 22 · **7,14** | Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+155% · −15,4%** | +40% · −3,4% | 6,5 · 108 d · −1,4% | +18% · 0,03 |
| 23 · **7,13** | IFR ·TEN + Pullback ·PUL + Bollinger ·TEN | **+147% · −17,1%** | +49% · −5,1% | 6,7 · 34 d · −1,4% | +21% · 0,03 |
| 24 · **7,09** | Extremos sem ·EXT + IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | **+192% · −24,3%** | +46% · −5,7% | 8,2 · 49 d · −3,3% | +21% · −0,01 |
| 25 · **7,06** | MACD ·TEN + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | **+198% · −21,1%** | +46% · −4,2% | 6,4 · 45 d · −1,3% | +23% · 0,04 |
| 26 · **7,04** | Pullback ·PUL + Bollinger ·TEN | **+77% · −8,6%** | +42% · −4,0% | 5,7 · 57 d · −3,1% | +17% · −0,13 |
| 27 · **7,03** | IFR ·TEN + 1ª vela 80 ·VEL + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN ⚠️ | **+336% · −24,8%** | +51% · −3,9% | 7,7 · 63 d · −2,6% | +25% · 0,02 |
| 28 · **7,02** | Extremos sem ·EXT + IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | **+232% · −21,2%** | +51% · −5,1% | 7,1 · 32 d · −2,6% | +22% · 0,15 |
| 29 · **7,00** | Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN + Tendência ·TEN ⚠️ | **+265% · −29,1%** | +46% · −4,9% | 8,0 · 52 d · −2,3% | +19% · 0,05 |
| 30 · **6,99** | IFR ·TEN + Duas Médias ·DUA + Bollinger ·TEN | **+193% · −21,5%** | +58% · −6,4% | 6,3 · 59 d · −2,2% | +26% · 0,12 |
| | *CDI* | *+13% · 0%* | — | — | — |
| | *Ibovespa comprado* | *+9% · −22,3%* | — | — | — |

**A melhor de cada tamanho** — quanto muda acrescentar mais um setup à carteira:

| Setups | Melhor combinação desse tamanho | 1% dividido: ao ano · queda | Dias no vermelho | Pior 60 dias |
|---|---|---|---|---|
| 1 | Pullback ·PUL | +32% · −9,1% | 137 d | −5,5% |
| 2 | IFR ·TEN + Duas Médias ·DUA | +60% · −6,8% | 49 d | −1,4% |
| 3 | IFR ·TEN + Pullback ·PUL + Duas Médias ·DUA | +51% · −4,0% | 34 d | −1,1% |
| 4 | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA | +42% · −2,5% | 34 d | −0,9% |
| 5 | IFR ·TEN + Quinta ·QUI + Pullback ·PUL + Duas Médias ·DUA + Bollinger ·TEN | +44% · −3,2% | 39 d | −0,7% |

**As 4.943 combinações completas** ficam fora da página, numa planilha: [**planilha (.xlsx)**](setups/combinacoes.xlsx) (1.062 KB). Lá os números são numéricos de verdade, então dá para ordenar e filtrar por qualquer coluna — coisa que a lista na página não permitia. Ela saiu daqui porque deixava a página pesada demais para abrir.

*⚠️ = tem setup com dia da semana escolhido pelo autor do vídeo (fora da recomendação). O resultado com 1 contrato por R\$ 10 mil de cada combinação está na planilha. Correlação = média entre os setups da combinação. **Retorno ÷ queda, dias no vermelho e pior 60 dias** são medidos no TREINO (até 2023) e **sem o CDI**: é com eles que a recomendada é escolhida, e o CDI pingando todo dia preencheria as quedas pequenas e esconderia a diferença entre as combinações. Retorno ÷ queda de 2 = rendeu por ano o dobro da pior queda. **1% dividido** = 1% de risco repartido entre os setups (0,5% cada com 2, 0,33% com 3, 0,25% com 4): o mesmo risco total em todas as linhas, a comparação mais justa entre combinações. **1% por setup** = cada setup arrisca 1% do capital total em cada operação (veja abaixo) — com mais setups, mais risco aberto ao mesmo tempo, por isso as combinações grandes rendem e caem mais.*

## Os setups se ajudam?

Setups que ganham e perdem em **momentos diferentes** se completam: um segura a carteira enquanto o outro atravessa uma fase ruim. A correlação mede isso (1 = andam juntos, 0 = independentes, negativo = opostos).

![Correlação mensal entre os setups](setups/img/carteira_correlacao.png)

*Correlação do resultado mensal, medido com risco de 1% do capital por operação em cada setup — é como a carteira é operada, e é a mesma definição usada nos estudos.*

**Famílias (a sigla ·XXX ao lado de cada setup)**

| Sigla | Setups da família | Correlação média dentro dela |
|---|---|---|
| **·TEN** ⚠️ | VWAP, Donchian, BB explosão, GPS médias, IFR, MACD, Bollinger, Tendência | 0,44 |
| **·ADX** | ADX | — |
| **·EXT** | Extremos sem | — |
| **·VEL** | 1ª vela 80 | — |
| **·QUI** | Quinta | — |
| **·PUL** | Pullback | — |
| **·DUA** | Duas Médias | — |
| **·OND** | Onda | — |

*Dois setups caem na mesma família quando a correlação mensal entre eles passa de 0,45 (ligação por vizinhança: se A anda com B e B anda com C, os três ficam juntos). A sigla vem do setup com mais operações da família. **⚠️ família com mais de um setup = uma aposta só, não várias:** operar dois deles com 1% cada arrisca perto de 2% na mesma ideia, e eles tendem a entrar no mesmo lado nos mesmos dias. As famílias são recalculadas a cada geração — se a correlação mudar, os grupos mudam.*

> [!example]- Quantas vezes operaram no mesmo dia (clique para abrir)
> - **ADX** e **VWAP**: 63% dos dias em que pelo menos um deles operou
> - **ADX** e **Donchian**: 67% dos dias em que pelo menos um deles operou
> - **ADX** e **BB explosão**: 64% dos dias em que pelo menos um deles operou
> - **ADX** e **Extremos sem**: 29% dos dias em que pelo menos um deles operou
> - **ADX** e **GPS médias**: 70% dos dias em que pelo menos um deles operou
> - **ADX** e **IFR**: 48% dos dias em que pelo menos um deles operou
> - **ADX** e **MACD**: 54% dos dias em que pelo menos um deles operou
> - **ADX** e **1ª vela 80**: 36% dos dias em que pelo menos um deles operou
> - **ADX** e **Quinta**: 8% dos dias em que pelo menos um deles operou
> - **ADX** e **Pullback**: 20% dos dias em que pelo menos um deles operou
> - **ADX** e **Duas Médias**: 9% dos dias em que pelo menos um deles operou
> - **ADX** e **Bollinger**: 20% dos dias em que pelo menos um deles operou
> - **ADX** e **Tendência**: 64% dos dias em que pelo menos um deles operou
> - **ADX** e **Onda**: 65% dos dias em que pelo menos um deles operou
> - **VWAP** e **Donchian**: 81% dos dias em que pelo menos um deles operou
> - **VWAP** e **BB explosão**: 71% dos dias em que pelo menos um deles operou
> - **VWAP** e **Extremos sem**: 30% dos dias em que pelo menos um deles operou
> - **VWAP** e **GPS médias**: 63% dos dias em que pelo menos um deles operou
> - **VWAP** e **IFR**: 47% dos dias em que pelo menos um deles operou
> - **VWAP** e **MACD**: 61% dos dias em que pelo menos um deles operou
> - **VWAP** e **1ª vela 80**: 35% dos dias em que pelo menos um deles operou
> - **VWAP** e **Quinta**: 9% dos dias em que pelo menos um deles operou
> - **VWAP** e **Pullback**: 26% dos dias em que pelo menos um deles operou
> - **VWAP** e **Duas Médias**: 10% dos dias em que pelo menos um deles operou
> - **VWAP** e **Bollinger**: 22% dos dias em que pelo menos um deles operou
> - **VWAP** e **Tendência**: 80% dos dias em que pelo menos um deles operou
> - **VWAP** e **Onda**: 64% dos dias em que pelo menos um deles operou
> - **Donchian** e **BB explosão**: 79% dos dias em que pelo menos um deles operou
> - **Donchian** e **Extremos sem**: 32% dos dias em que pelo menos um deles operou
> - **Donchian** e **GPS médias**: 69% dos dias em que pelo menos um deles operou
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
> - **Extremos sem** e **GPS médias**: 27% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **IFR**: 27% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **MACD**: 31% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **1ª vela 80**: 19% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Quinta**: 7% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Pullback**: 18% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Duas Médias**: 5% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Bollinger**: 17% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Tendência**: 33% dos dias em que pelo menos um deles operou
> - **Extremos sem** e **Onda**: 29% dos dias em que pelo menos um deles operou
> - **GPS médias** e **IFR**: 48% dos dias em que pelo menos um deles operou
> - **GPS médias** e **MACD**: 54% dos dias em que pelo menos um deles operou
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
> - **IFR** e **Onda**: 44% dos dias em que pelo menos um deles operou
> - **MACD** e **1ª vela 80**: 31% dos dias em que pelo menos um deles operou
> - **MACD** e **Quinta**: 8% dos dias em que pelo menos um deles operou
> - **MACD** e **Pullback**: 17% dos dias em que pelo menos um deles operou
> - **MACD** e **Duas Médias**: 10% dos dias em que pelo menos um deles operou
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
> - **Quinta** e **Tendência**: 9% dos dias em que pelo menos um deles operou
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
> - **Tendência** e **Onda**: 64% dos dias em que pelo menos um deles operou

![Quedas da carteira](setups/img/carteira_queda.png)

## Ano a ano

*Com 1 contrato por R\$ 10 mil (capital dividido). Todos = os 15 setups juntos · Recomendada = Extremos sem + IFR + Pullback + Duas Médias + Bollinger · Rec. 1% = a recomendada arriscando 1% por operação · 2ª a 5ª = as outras quatro melhores combinações, na ordem da nota.*

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **⭐ Rec. 1%** | +5,6% | +564,0% | +158,8% | +237,7% | +404,4% | +205,7% | **+94367,3%** (+284,9% · R\$ 9.446.729) |
| **⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger** | +2,9% | +35,0% | +21,4% | +23,4% | +32,6% | +30,5% | **+260,0%** (+28,7% · R\$ 36.001) |
| **2ª · Extremos sem + IFR + Duas Médias + Bollinger** | +1,7% | +31,9% | +21,7% | +26,8% | +35,5% | +31,9% | **+270,0%** (+29,4% · R\$ 37.002) |
| **3ª · Extremos sem + MACD + Pullback + Duas Médias + Bollinger** | +3,0% | +30,0% | +20,9% | +24,5% | +30,0% | +28,4% | **+236,4%** (+27,0% · R\$ 33.642) |
| **4ª · Pullback + Duas Médias + Bollinger** | +4,0% | +32,8% | +24,2% | +18,6% | +27,0% | +24,7% | **+222,2%** (+25,9% · R\$ 32.216) |
| **5ª · Extremos sem + Pullback + Duas Médias + Bollinger + Tendência** | +3,3% | +37,0% | +25,2% | +21,7% | +28,4% | +35,7% | **+275,7%** (+29,7% · R\$ 37.569) |
| **ADX** | +2,1% | +29,8% | +8,2% | +36,5% | +66,6% | +44,2% | **+370,5%** (+35,6% · R\$ 47.054) |
| **VWAP** | +0,6% | +37,6% | +4,1% | +9,7% | +42,4% | +12,2% | **+152,4%** (+20,0% · R\$ 25.241) |
| **Donchian** | −6,9% | +74,2% | +29,5% | +17,2% | +46,7% | +59,1% | **+474,8%** (+41,1% · R\$ 57.479) |
| **BB explosão** | −2,4% | +7,7% | +55,2% | −5,2% | +55,2% | +16,8% | **+180,7%** (+22,5% · R\$ 28.067) |
| **Extremos sem** | +6,1% | +28,5% | +5,7% | +29,5% | +26,8% | +29,5% | **+206,2%** (+24,6% · R\$ 30.622) |
| **GPS médias** | −0,6% | +40,1% | +54,4% | +22,4% | +15,5% | +53,5% | **+366,6%** (+35,4% · R\$ 46.658) |
| **IFR** | −3,6% | +45,9% | +28,3% | +30,7% | +55,3% | +45,2% | **+431,9%** (+38,9% · R\$ 53.187) |
| **MACD** | −2,9% | +20,7% | +25,7% | +36,6% | +40,1% | +32,9% | **+274,5%** (+29,7% · R\$ 37.451) |
| **1ª vela 80** | +7,7% | +9,1% | +27,7% | +37,8% | +46,7% | +40,9% | **+327,5%** (+33,1% · R\$ 42.746) |
| **Quinta** | +4,0% | +18,1% | +15,3% | +16,4% | +21,9% | +7,6% | **+116,4%** (+16,4% · R\$ 21.637) |
| **Pullback** | +7,5% | +47,1% | +19,7% | +10,2% | +21,2% | +24,4% | **+214,7%** (+25,3% · R\$ 31.470) |
| **Duas Médias** | +0,5% | +33,7% | +29,4% | +22,6% | +19,8% | +28,2% | **+227,4%** (+26,3% · R\$ 32.736) |
| **Bollinger** | +4,0% | +18,2% | +22,8% | +23,1% | +40,2% | +20,6% | **+214,2%** (+25,3% · R\$ 31.419) |
| **Tendência** | −1,7% | +56,1% | +48,9% | +21,6% | +31,6% | +72,4% | **+530,1%** (+43,6% · R\$ 63.009) |
| **Onda** | −3,9% | +6,0% | +26,9% | +61,5% | +22,7% | +49,6% | **+283,2%** (+30,3% · R\$ 38.323) |
| **Todos** | −0,1% | +35,0% | +19,8% | +17,1% | +48,0% | +33,6% | **+273,9%** (+29,6% · R\$ 37.393) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *1ª vela 80* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* | *⭐ Rec. 1%* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

![Retorno por ano da carteira](setups/img/carteira_anos.png)

> [!example]- Mês a mês (clique para abrir)
> | Mês | ⭐ Extremos sem + IFR + Pullback + Duas Médias + Bollinger | Extremos sem + IFR + Duas Médias + Bollinger | Extremos sem + MACD + Pullback + Duas Médias + Bollinger | Pullback + Duas Médias + Bollinger | Extremos sem + Pullback + Duas Médias + Bollinger + Tendência | CDI |
> |---|---|---|---|---|---|---|
> | nov/2021 | +1,5% | +1,3% | +1,8% | +2,1% | +1,3% | +0,6% |
> | dez/2021 | +1,3% | +0,5% | +1,1% | +1,9% | +1,9% | +0,7% |
> | jan/2022 | +4,2% | +3,9% | +3,5% | +4,0% | +2,9% | +0,7% |
> | fev/2022 | +1,0% | +0,6% | +1,1% | +2,4% | +1,3% | +0,8% |
> | mar/2022 | +5,2% | +5,9% | +4,8% | +1,8% | +5,4% | +0,9% |
> | abr/2022 | +2,3% | +2,3% | +2,8% | +4,5% | +3,4% | +0,8% |
> | mai/2022 | +2,0% | +1,9% | +1,6% | +1,2% | +1,4% | +1,0% |
> | jun/2022 | +2,8% | +2,6% | +2,3% | +2,7% | +2,8% | +1,0% |
> | jul/2022 | +0,9% | +0,6% | +1,0% | +0,6% | +0,6% | +1,0% |
> | ago/2022 | +5,9% | +6,2% | +4,7% | +2,9% | +6,2% | +1,2% |
> | set/2022 | +0,3% | −0,4% | +2,0% | +1,8% | +2,2% | +1,1% |
> | out/2022 | +4,4% | +4,4% | +3,5% | +3,3% | +4,0% | +1,0% |
> | nov/2022 | +1,6% | +0,3% | −0,0% | +4,0% | +1,3% | +1,0% |
> | dez/2022 | −0,1% | −0,0% | −0,5% | −0,3% | +0,7% | +1,1% |
> | jan/2023 | +2,8% | +2,7% | +3,3% | +3,2% | +5,1% | +1,1% |
> | fev/2023 | +1,4% | +2,1% | +1,0% | +3,7% | +2,6% | +0,9% |
> | mar/2023 | +0,6% | +0,2% | +1,7% | +1,1% | +1,2% | +1,2% |
> | abr/2023 | +1,7% | +2,0% | +0,3% | +0,3% | +0,8% | +0,9% |
> | mai/2023 | +2,5% | +1,9% | +2,9% | +2,3% | +1,9% | +1,1% |
> | jun/2023 | +3,6% | +4,3% | +3,8% | +4,8% | +5,3% | +1,1% |
> | jul/2023 | +1,9% | +2,3% | +1,7% | +1,6% | +1,7% | +1,1% |
> | ago/2023 | +1,4% | +1,4% | +0,3% | +0,5% | +0,8% | +1,1% |
> | set/2023 | +0,7% | +0,6% | +0,8% | +1,3% | +0,8% | +1,0% |
> | out/2023 | +0,6% | −0,0% | +0,4% | +1,3% | −0,0% | +1,0% |
> | nov/2023 | +2,5% | +2,6% | +2,8% | +1,4% | +2,7% | +0,9% |
> | dez/2023 | −0,1% | −0,2% | +0,2% | +0,4% | +0,1% | +0,9% |
> | jan/2024 | +2,0% | +2,1% | +2,2% | +2,7% | +3,3% | +1,0% |
> | fev/2024 | +2,7% | +3,5% | +3,5% | +0,5% | +3,5% | +0,8% |
> | mar/2024 | +0,7% | +0,4% | +0,3% | +0,8% | +0,7% | +0,8% |
> | abr/2024 | +2,0% | +2,5% | +0,8% | +0,8% | −0,5% | +0,9% |
> | mai/2024 | +1,9% | +2,6% | +1,9% | +1,9% | +2,2% | +0,8% |
> | jun/2024 | +2,2% | +2,0% | +2,7% | +2,7% | +1,9% | +0,8% |
> | jul/2024 | +1,0% | +1,1% | +0,2% | +0,6% | +0,1% | +0,9% |
> | ago/2024 | +2,7% | +3,4% | +3,5% | +1,0% | +2,8% | +0,9% |
> | set/2024 | +3,0% | +2,3% | +3,1% | +3,7% | +3,6% | +0,8% |
> | out/2024 | +1,1% | +1,7% | +1,5% | +1,3% | +0,3% | +0,9% |
> | nov/2024 | +0,2% | +0,8% | −0,0% | +0,2% | −0,7% | +0,8% |
> | dez/2024 | +1,6% | +1,7% | +2,6% | +1,1% | +2,7% | +0,8% |
> | jan/2025 | +0,3% | 0,0% | +1,0% | +1,4% | +1,5% | +1,0% |
> | fev/2025 | +3,9% | +4,1% | +3,6% | +2,0% | +3,6% | +1,0% |
> | mar/2025 | +4,5% | +5,8% | +5,1% | +1,8% | +6,2% | +1,0% |
> | abr/2025 | −1,7% | −2,2% | −3,1% | +0,2% | −3,1% | +1,1% |
> | mai/2025 | +3,8% | +4,3% | +3,3% | +3,2% | +3,6% | +1,1% |
> | jun/2025 | +2,4% | +2,0% | +2,0% | +2,4% | +1,0% | +1,1% |
> | jul/2025 | +0,7% | +0,1% | +0,9% | +2,5% | +0,3% | +1,3% |
> | ago/2025 | +7,3% | +9,4% | +7,0% | +4,1% | +5,8% | +1,2% |
> | set/2025 | −1,0% | −1,6% | −0,9% | +1,3% | −0,7% | +1,2% |
> | out/2025 | +2,9% | +2,7% | +2,8% | +3,0% | +1,9% | +1,3% |
> | nov/2025 | +2,8% | +3,7% | +3,1% | +0,9% | +3,2% | +1,1% |
> | dez/2025 | +3,0% | +3,1% | +2,2% | +1,4% | +2,4% | +1,1% |
> | jan/2026 | +4,6% | +5,8% | +5,7% | +2,2% | +5,9% | +1,2% |
> | fev/2026 | +0,7% | +1,4% | +1,0% | −0,3% | −0,9% | +1,0% |
> | mar/2026 | +2,6% | +1,9% | +4,2% | +1,8% | +5,3% | +1,2% |
> | abr/2026 | +6,5% | +7,5% | +5,3% | +4,3% | +6,1% | +1,1% |
> | mai/2026 | +2,9% | +3,6% | +2,6% | +1,2% | +1,2% | +1,1% |
> | jun/2026 | +1,5% | +1,1% | +1,4% | +0,8% | +2,0% | +1,1% |
> | jul/2026 | +2,4% | +2,9% | +1,9% | +0,4% | +3,3% | +1,2% |
> | ago/2026 | +4,6% | +4,7% | +4,5% | +4,0% | +5,5% | +1,1% |
> | set/2026 | 0,0% | −1,4% | −0,3% | +4,0% | +1,0% | +1,1% |
> | out/2026 | +0,6% | +0,7% | −2,5% | +0,1% | +1,2% | +1,1% |
> | nov/2026 | +1,8% | +1,7% | +2,9% | +4,4% | +3,7% | +1,0% |
> | dez/2026 | −1,1% | −1,5% | −1,2% | −0,4% | −2,7% | +0,7% |
> | **Acumulado** | **+260,0%** | **+270,0%** | **+236,4%** | **+222,2%** | **+275,7%** | **+84,6%** |
>
> *As 5 melhores combinações com 1 contrato por R\$ 10 mil. Cada setup tem o mês a mês dele na própria página.*

### Ano a ano arriscando 1% por operação

Os mesmos setups e carteiras, mas com o tamanho sugerido: cada operação usa os contratos que fazem o stop (mais o custo) custar **1% do capital do momento** — a posição diminui nas fases ruins e cresce nas boas. Na carteira, cada setup arrisca 1% do capital total.

*Recomendada = Extremos sem + IFR + Pullback + Duas Médias + Bollinger. **÷** = 1% dividido entre os setups da carteira (o mesmo risco total de um setup sozinho — compare com as colunas de cada setup). **2ª a 5ª ÷** = as outras melhores combinações, também com 1% dividido: é a comparação mais justa entre elas. **Todos ⚠️** = os 15 setups com 1% cada: até 15% de risco aberto ao mesmo tempo, por isso rende e cai muito mais.*

| | 2021* | 2022 | 2023 | 2024 | 2025 | 2026* | **No período** (média/ano · R\$ 10.000 viraram) |
|---|---|---|---|---|---|---|---|
| **⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger** | +5,6% | +564,0% | +158,8% | +237,7% | +404,4% | +205,7% | **+94367,3%** (+284,9% · R\$ 9.446.729) |
| **⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger ÷** | +2,2% | +65,4% | +35,8% | +40,9% | +57,5% | +41,3% | **+620,4%** (+47,5% · R\$ 72.043) |
| **2ª · Extremos sem + IFR + Duas Médias + Bollinger ÷** | +0,3% | +63,6% | +38,3% | +50,0% | +65,0% | +45,4% | **+716,6%** (+51,2% · R\$ 81.665) |
| **3ª · Extremos sem + MACD + Pullback + Duas Médias + Bollinger ÷** | +3,6% | +51,8% | +32,6% | +41,5% | +52,2% | +37,5% | **+517,3%** (+43,1% · R\$ 61.731) |
| **4ª · Pullback + Duas Médias + Bollinger ÷** | +5,2% | +62,2% | +44,8% | +37,6% | +53,8% | +38,6% | **+624,3%** (+47,6% · R\$ 72.432) |
| **5ª · Extremos sem + Pullback + Duas Médias + Bollinger + Tendência ÷** | +3,6% | +65,0% | +41,4% | +38,0% | +53,0% | +48,5% | **+657,9%** (+48,9% · R\$ 75.788) |
| **ADX** | +2,0% | +51,0% | −1,4% | +71,5% | +164,2% | +56,3% | **+976,1%** (+59,6% · R\$ 107.613) |
| **VWAP** | +0,3% | +41,5% | +1,5% | +9,3% | +61,5% | +19,6% | **+204,0%** (+24,5% · R\$ 30.401) |
| **Donchian** | −14,9% | +173,6% | +51,8% | +25,9% | +129,6% | +100,6% | **+1950,2%** (+81,2% · R\$ 205.021) |
| **BB explosão** | −4,0% | +2,8% | +78,6% | −18,4% | +95,5% | +22,0% | **+243,2%** (+27,5% · R\$ 34.320) |
| **Extremos sem** | +5,5% | +42,6% | +0,9% | +39,3% | +35,4% | +31,5% | **+276,6%** (+29,8% · R\$ 37.664) |
| **GPS médias** | −4,2% | +68,9% | +118,4% | +46,2% | +29,3% | +92,1% | **+1183,1%** (+65,2% · R\$ 128.314) |
| **IFR** | −9,3% | +92,5% | +45,0% | +48,1% | +88,9% | +54,1% | **+990,6%** (+60,0% · R\$ 109.061) |
| **MACD** | −2,8% | +27,8% | +30,3% | +51,6% | +60,7% | +35,9% | **+435,6%** (+39,1% · R\$ 53.558) |
| **1ª vela 80** | +10,2% | +7,2% | +36,6% | +73,1% | +77,3% | +46,1% | **+623,2%** (+47,6% · R\$ 72.323) |
| **Quinta** | +4,2% | +19,1% | +16,4% | +19,2% | +23,5% | +9,6% | **+133,0%** (+18,1% · R\$ 23.301) |
| **Pullback** | +10,2% | +70,5% | +24,7% | +8,5% | +29,0% | +24,8% | **+309,1%** (+31,9% · R\$ 40.908) |
| **Duas Médias** | −1,1% | +84,7% | +66,7% | +48,9% | +30,9% | +60,7% | **+853,0%** (+55,8% · R\$ 95.295) |
| **Bollinger** | +6,4% | +30,1% | +40,6% | +56,8% | +108,7% | +28,5% | **+718,9%** (+51,2% · R\$ 81.889) |
| **Tendência** | −2,9% | +90,3% | +75,9% | +31,5% | +61,0% | +94,1% | **+1235,9%** (+66,5% · R\$ 133.593) |
| **Onda** | −3,7% | +9,2% | +36,6% | +95,9% | +36,3% | +46,3% | **+461,4%** (+40,4% · R\$ 56.143) |
| **Todos ÷** | −2,0% | +58,8% | +25,5% | +24,2% | +96,6% | +47,5% | **+603,9%** (+46,8% · R\$ 70.394) |
| **Todos ⚠️** | −17,3% | +290,2% | +29,1% | +26,4% | +944,0% | +164,6% | **+14455,9%** (+166,4% · R\$ 1.455.589) |
| **CDI** | +1,3% | +12,3% | +13,0% | +10,8% | +14,2% | +13,5% | **+84,6%** (+12,8% · R\$ 18.463) |
| **Ibovespa** | −0,7% | +4,7% | +22,3% | −10,4% | +34,0% | +2,4% | **+56,4%** (+9,2% · R\$ 15.638) |
| *Quem ganhou* | *Pullback* | *⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger* | *⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger* | *⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger* | *Todos ⚠️* | *⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger* | *⭐ 1ª · Extremos sem + IFR + Pullback + Duas Médias + Bollinger* |

\* ano parcial: os dados vão de 01/11/2021 a 18/12/2026.

> [!example]- Mês a mês arriscando 1% por operação (clique para abrir)
> | Mês | ⭐ Extremos sem + IFR + Pullback + Duas Médias + Bollinger ÷ | Extremos sem + IFR + Duas Médias + Bollinger ÷ | Extremos sem + MACD + Pullback + Duas Médias + Bollinger ÷ | Pullback + Duas Médias + Bollinger ÷ | Extremos sem + Pullback + Duas Médias + Bollinger + Tendência ÷ | CDI |
> |---|---|---|---|---|---|---|
> | nov/2021 | +1,5% | +1,1% | +2,4% | +3,1% | +1,7% | +0,6% |
> | dez/2021 | +0,7% | −0,8% | +1,2% | +1,9% | +1,9% | +0,7% |
> | jan/2022 | +8,8% | +8,7% | +6,8% | +8,9% | +5,9% | +0,7% |
> | fev/2022 | +1,9% | +1,2% | +2,6% | +5,0% | +2,7% | +0,8% |
> | mar/2022 | +7,6% | +8,6% | +5,8% | +2,3% | +7,3% | +0,9% |
> | abr/2022 | +5,9% | +6,5% | +6,8% | +11,5% | +8,1% | +0,8% |
> | mai/2022 | +2,4% | +2,2% | +1,6% | +1,0% | +1,2% | +1,0% |
> | jun/2022 | +4,7% | +4,7% | +3,5% | +4,6% | +4,3% | +1,0% |
> | jul/2022 | +0,4% | −0,5% | +0,6% | −0,6% | −0,0% | +1,0% |
> | ago/2022 | +10,2% | +10,8% | +6,9% | +4,9% | +10,0% | +1,2% |
> | set/2022 | 0,0% | −0,8% | +2,4% | +2,3% | +3,2% | +1,1% |
> | out/2022 | +7,0% | +7,3% | +5,1% | +6,0% | +5,8% | +1,0% |
> | nov/2022 | +3,1% | +2,2% | +1,7% | +5,6% | +2,7% | +1,0% |
> | dez/2022 | 0,0% | +0,1% | −1,0% | −1,4% | +0,4% | +1,1% |
> | jan/2023 | +4,2% | +4,1% | +4,5% | +5,1% | +7,1% | +1,1% |
> | fev/2023 | +5,4% | +7,5% | +4,9% | +10,8% | +7,3% | +0,9% |
> | mar/2023 | −0,1% | −0,8% | +1,4% | +0,3% | +1,0% | +1,2% |
> | abr/2023 | +1,6% | +2,0% | −0,2% | −0,6% | +0,2% | +0,9% |
> | mai/2023 | +2,9% | +1,8% | +3,4% | +2,9% | +1,9% | +1,1% |
> | jun/2023 | +8,4% | +10,5% | +8,5% | +12,7% | +11,6% | +1,1% |
> | jul/2023 | +3,5% | +4,6% | +2,7% | +3,0% | +3,0% | +1,1% |
> | ago/2023 | +1,4% | +1,5% | −0,4% | −0,6% | +0,3% | +1,1% |
> | set/2023 | +1,0% | +1,0% | +1,2% | +2,2% | +1,2% | +1,0% |
> | out/2023 | +0,6% | −0,5% | 0,0% | +1,3% | −0,6% | +1,0% |
> | nov/2023 | +3,4% | +3,3% | +3,6% | +2,0% | +3,5% | +0,9% |
> | dez/2023 | −1,0% | −1,3% | −0,6% | −0,6% | −0,6% | +0,9% |
> | jan/2024 | +3,9% | +4,5% | +4,4% | +6,1% | +6,3% | +1,0% |
> | fev/2024 | +4,0% | +5,3% | +4,7% | +0,6% | +5,7% | +0,8% |
> | mar/2024 | +0,3% | −0,6% | −0,5% | +0,1% | +0,5% | +0,8% |
> | abr/2024 | +3,0% | +3,9% | +1,1% | +0,9% | −1,5% | +0,9% |
> | mai/2024 | +3,7% | +5,2% | +3,9% | +4,4% | +4,2% | +0,8% |
> | jun/2024 | +4,2% | +4,2% | +5,1% | +6,1% | +3,7% | +0,8% |
> | jul/2024 | +1,4% | +1,7% | +0,1% | +0,3% | −0,2% | +0,9% |
> | ago/2024 | +4,3% | +5,7% | +5,4% | +2,1% | +4,9% | +0,9% |
> | set/2024 | +5,7% | +4,3% | +5,7% | +7,7% | +6,8% | +0,8% |
> | out/2024 | +2,1% | +3,6% | +2,8% | +3,0% | +0,6% | +0,9% |
> | nov/2024 | +0,4% | +1,6% | −0,1% | +0,1% | −1,2% | +0,8% |
> | dez/2024 | +1,9% | +2,1% | +2,8% | +1,3% | +3,4% | +0,8% |
> | jan/2025 | +1,0% | +0,8% | +1,5% | +2,1% | +3,2% | +1,0% |
> | fev/2025 | +5,8% | +6,0% | +4,8% | +3,0% | +5,2% | +1,0% |
> | mar/2025 | +6,5% | +8,4% | +7,4% | +4,0% | +9,4% | +1,0% |
> | abr/2025 | −2,0% | −2,7% | −2,9% | −0,4% | −3,7% | +1,1% |
> | mai/2025 | +7,1% | +8,2% | +5,9% | +6,9% | +7,0% | +1,1% |
> | jun/2025 | +3,6% | +3,0% | +3,2% | +4,0% | +1,5% | +1,1% |
> | jul/2025 | +1,4% | +0,6% | +1,8% | +4,2% | +0,9% | +1,3% |
> | ago/2025 | +13,3% | +17,4% | +11,5% | +10,2% | +10,5% | +1,2% |
> | set/2025 | −1,9% | −2,8% | −1,5% | +1,3% | −1,6% | +1,2% |
> | out/2025 | +4,6% | +4,4% | +4,4% | +5,5% | +2,8% | +1,3% |
> | nov/2025 | +3,8% | +5,5% | +4,3% | +1,3% | +5,1% | +1,1% |
> | dez/2025 | +4,0% | +3,8% | +3,2% | +2,1% | +4,0% | +1,1% |
> | jan/2026 | +5,9% | +7,6% | +6,8% | +3,8% | +8,0% | +1,2% |
> | fev/2026 | +0,7% | +1,2% | +0,7% | −0,2% | −0,8% | +1,0% |
> | mar/2026 | +1,3% | +0,4% | +2,3% | +0,3% | +3,6% | +1,2% |
> | abr/2026 | +7,3% | +8,5% | +6,0% | +5,9% | +6,8% | +1,1% |
> | mai/2026 | +3,9% | +4,8% | +3,3% | +2,6% | +1,8% | +1,1% |
> | jun/2026 | +0,3% | −0,5% | +0,6% | −0,4% | +1,1% | +1,1% |
> | jul/2026 | +2,4% | +2,9% | +1,3% | −0,4% | +3,3% | +1,2% |
> | ago/2026 | +6,7% | +7,3% | +6,0% | +7,0% | +7,4% | +1,1% |
> | set/2026 | +2,2% | +1,4% | +2,3% | +6,6% | +3,4% | +1,1% |
> | out/2026 | +1,9% | +2,3% | −1,4% | −0,2% | +1,6% | +1,1% |
> | nov/2026 | +4,8% | +5,3% | +6,0% | +10,1% | +7,3% | +1,0% |
> | dez/2026 | −1,9% | −2,5% | −1,2% | −1,3% | −2,7% | +0,7% |
> | **Acumulado** | **+620,4%** | **+716,6%** | **+517,3%** | **+624,3%** | **+657,9%** | **+84,6%** |
>
> *As 5 melhores combinações com 1% dividido entre os setups de cada uma.*

## Tamanho de posição

Quanto colocar em cada operação da combinação recomendada (**Extremos da Semana (virada de mão) + IFR de Tendência + Pullback na Média + Reversão com as Duas Médias + Rompimento da Bollinger**). O que manda é o **risco por operação**: quanto do capital se perde se o stop for atingido (stop + custo, em R\$). Hoje, com 1 contrato para cada R\$ 10.000 dividido entre os setups, cada operação arrisca só ~0,13% do capital — por isso a queda foi tão pequena. Dá para alavancar, mas **a queda cresce mais rápido que o retorno**, e o Sharpe não muda: alavancar não melhora o setup, só aumenta o tamanho dos ganhos e das perdas.

| Regra | Risco por operação | Ao ano | Pior queda (ordem real) | Queda típica (sorteio) | 1 vez em 20, pior que |
|---|---|---|---|---|---|
| Atual: 1 contrato por R\$ 10 mil (capital dividido) | 0,13% | +29% | −3% | −4% | −6% |
| Risco fixo de 0,5% por operação | 0,50% | +116% | −10% | −14% | −21% |
| **Risco fixo de 1% por operação ⭐ sugerido** | 1,00% | **+285%** | **−21%** | −27% | −37% |
| Risco fixo de 2% por operação | 2,00% | +916% | −39% | −47% | −63% |
| Kelly ¼ | 2,32% | +1978% | −49% | −57% | −74% |
| Kelly ½ | 4,65% | +8906% | −77% | −84% | −95% |
| Kelly cheio | 9,29% | +nan% | −174580208% | −99% | −100% |
| Larry Williams 2,5% | 1,57% | +593% | −33% | −42% | −56% |
| Larry Williams 5% | 3,15% | +2164% | −59% | −67% | −82% |
| Larry Williams 10% | 6,29% | +5157% | −89% | −92% | −98% |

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

- **Kelly padrão:** f = acerto − (1 − acerto) ÷ payoff = a fração do capital a arriscar por operação que, em teoria, faz o capital crescer mais rápido. Medido no treino: Extremos da Semana (virada de mão) 4,0% · IFR de Tendência 7,0% · Pullback na Média 19,0% · Reversão com as Duas Médias 11,1% · Rompimento da Bollinger 15,7%. O problema: o Kelly calculado no backtest é **otimista** (quanto do acerto e do payoff vai se repetir?), e acima do ponto ótimo o retorno cai e a queda explode. Por isso quem usa costuma ficar em ¼ ou ½ Kelly — e mesmo assim as quedas são grandes.
- **Larry Williams:** no campeonato de 1987 ele usou o Kelly como fração do capital ÷ **margem** por contrato — a conta foi de US\$ 10 mil a ~US\$ 2,1 milhões, caiu para ~US\$ 700 mil e terminou o ano em ~US\$ 1,1 milhão. Depois ele passou a usar **contratos = capital × risco% ÷ maior perda já vista por contrato**, com ~5% (cauteloso), 10–12% (moderado) e 15–18% (agressivo). Esses percentuais eram para poucas operações por ano; estes setups operam muitas vezes por mês e a maior perda deles é ~1,6 vezes o stop típico, então **Larry com 2,5% ≈ arriscar 1,6% por operação** — perto do tamanho sugerido.

### Calculadora de contratos (risco de 1% por operação)

**contratos = capital × 1% ÷ ((stop em pts + 15) × R\$ 0,20)** — arredonde para baixo. Calcule para cada setup, a cada operação, com o capital do momento (assim a posição cresce quando ganha e diminui quando perde).

| Setup | Stop hoje · risco por contrato | R\$ 10.000 | R\$ 50.000 | R\$ 100.000 | R\$ 200.000 |
|---|---|---|---|---|---|
| ADX da Manhã | 252 pts · R\$ 53 | 1,9 | 9,4 | 18,7 | 37,5 |
| Bandas de VWAP | 597 pts · R\$ 122 | 0,8 | 4,1 | 8,2 | 16,3 |
| Donchian com Médias | 298 pts · R\$ 63 | 1,6 | 8,0 | 16,0 | 31,9 |
| Explosão da Bollinger | 448 pts · R\$ 93 | 1,1 | 5,4 | 10,8 | 21,6 |
| Extremos da Semana (virada de mão) ⭐ | 597 pts · R\$ 122 | 0,8 | 4,1 | 8,2 | 16,3 |
| GPS de Médias | 298 pts · R\$ 63 | 1,6 | 8,0 | 16,0 | 31,9 |
| IFR de Tendência ⭐ | 336 pts · R\$ 70 | 1,4 | 7,1 | 14,2 | 28,5 |
| MACD na Tendência | 597 pts · R\$ 122 | 0,8 | 4,1 | 8,2 | 16,3 |
| Primeira Vela de 80 Minutos | 447 pts · R\$ 92 | 1,1 | 5,4 | 10,8 | 21,6 |
| Primeira Vela de Quinta | 597 pts · R\$ 122 | 0,8 | 4,1 | 8,2 | 16,3 |
| Pullback na Média ⭐ | 435 pts · R\$ 90 | 1,1 | 5,6 | 11,1 | 22,2 |
| Reversão com as Duas Médias ⭐ | 150 pts · R\$ 33 | 3,0 | 15,2 | 30,3 | 60,6 |
| Rompimento da Bollinger ⭐ | 250 pts · R\$ 53 | 1,9 | 9,4 | 18,8 | 37,7 |
| Tendência Forte do Dia | 435 pts · R\$ 90 | 1,1 | 5,6 | 11,1 | 22,2 |
| Vai na Onda | 597 pts · R\$ 122 | 0,8 | 4,1 | 8,2 | 16,3 |

*Stops calculados com o ATR (2.900 pts) e o preço (168.005) de hoje — mudam todo dia. ⭐ = setups da combinação recomendada. Com risco de 0,5%, use a metade. Confira a margem de day trade da sua corretora para o número de contratos.*

## Como a carteira é montada

- Cada setup entra com a **versão principal** da sua página.
- O capital é **dividido igualmente** entre os setups da combinação, com 1 contrato para cada R\$ 10.000 dentro de cada setup, e fica aplicado no CDI. O resultado de cada dia é a média dos setups mais o CDI do dia.
- **Risco 1%:** cada setup arrisca 1% do capital total em cada operação (contratos = capital × 1% ÷ (stop + custo) em R\$). Se dois setups estiverem posicionados ao mesmo tempo, o risco aberto é de 2%.
- Custo de 15 pontos por operação, sem imposto. Resultado passado, em backtest.

*Leitura educacional baseada em backtest. Não é recomendação de investimento.*
