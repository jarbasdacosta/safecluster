---
title: "O volume do WIN: o campo que caiu a um terço e ninguém viu"
date: 2026-12-01
description: "A contagem de negócios do WIN no MT5 vale cerca de um terço do oficial desde 23/10/2026. O volume em contratos está íntegro. Medido contra o boletim da B3 em 31 pregões."
---

# 30% dos negócios

*É o que o campo de volume que os setups leem entrega desde 23/10/2026. Medido em 01/12/2026 às 10h08 · 31 pregões, de 15/10 a 30/11/2026 · fonte: boletim `ConsolidatedTradesDerivatives` da B3, do acervo próprio.*

> [!warning] O que está íntegro e o que não está
> O **volume em contratos** do arquivo de minutos do WIN fecha com a B3 em **31 de 31** pregões. A **contagem de negócios** do mesmo arquivo fecha em **7 de 31** — nos outros 24 ela vale de 29% a 42% do dia.

## O que foi medido

O arquivo de minutos do WIN (`WINSN_M1.csv`) traz duas colunas de volume: `tick_volume`, que é a contagem de **negócios**, e `real_volume`, que é a quantidade de **contratos**. O boletim diário da B3 publica as duas grandezas para o vencimento negociado, e é contra ele que a comparação foi feita — não contra o próprio MT5, que seria fonte conferindo a si mesma.

| O que a coluna mede | Pregões em que fecha com a B3 | Observação |
|---|---|---|
| Contratos (`real_volume`) | **31 de 31** | 25 exatos no contrato; 6 entre 99,8% e 99,9%, errando de 20 a 50 mil contratos em 20 milhões |
| Negócios (`tick_volume`) | **7 de 31** | 15 a 22/10 e 26/11; nos outros 24 pregões soma de 29% a 42% do total do dia |

Os 6 pregões em que os contratos não fecham na unidade são 26, 27, 28 e 29/10, mais 12/11 e 24/11 — e a diferença neles é exatamente o minuto do leilão de fechamento que o arquivo não tem.

## Não é dado perdido

Três medições separam "captura falhou" de "campo veio errado", e as três apontam para a segunda:

1. **Nenhum minuto falta.** Todo pregão tem de 553 a 566 barras de um minuto, igual aos pregões íntegros.
2. **Os contratos estão todos lá**, com selo oficial, nos 31 pregões.
3. **A perda é um fator quase uniforme.** A razão entre contratos e negócios, minuto a minuto, é de 3,0 nos pregões íntegros (3,01 em 22/10 e 3,16 em 26/11) e de 9,3 a 9,9 nos atingidos (9,32 em 23/10 e 9,93 em 30/11). A dispersão quase não muda — a razão entre o percentil 90 e o 10 fica em 1,32 e 1,38 nos íntegros contra 1,53 e 1,43 nos atingidos — e **não há um único minuto** com negócios zerados e contratos positivos.

Em outras palavras: o MT5 continua entregando o pregão inteiro, mas passou a contar os negócios por um critério que rende cerca de um terço do que a B3 conta.

## O que isso muda para quem opera

Esta parte é leitura de risco, não recomendação, e quem opera é quem decide.

**Setup que decide por preço está sobre terreno oficial.** A barra diária do WIN reproduz o boletim da B3 campo por campo — abertura, máxima, mínima e fechamento — nos 31 pregões. Em 26/10, o dia da queda de 14,4%, os seis campos batem na unidade, volume incluído.

**Setup que decide por volume não está corrompido, mas tem três dias suspeitos.** Cinco setups usam volume: dois exigem que ele esteja acima ou abaixo da média dele mesmo, dois calculam VWAP (que é uma razão) e um tem filtro opcional. Comparação com a própria média e razão são **invariantes a fator uniforme** — então, dentro do período atingido, esses filtros decidem exatamente o mesmo que decidiriam com o número certo. O problema está onde a escala pula de 3 para 9:

| Pregão | O que acontece na fronteira |
|---|---|
| 23/10/2026 | A média dos 10 períodos anteriores ainda carrega a escala antiga: o filtro de "volume acima da média" fica bloqueado e o de "volume abaixo da média" dispara sem motivo de mercado |
| 26/11/2026 | Pregão íntegro isolado no meio do período atingido: o volume aparenta 3 vezes a vizinhança, e o filtro de "acima da média" dispara por artefato |
| 27/11/2026 | A volta para a escala atingida, com o espelho do mesmo problema |

**O que não fazer:** tratar sinal de volume no WIN nesses três pregões como informação de mercado; e calibrar qualquer limiar **absoluto** de volume com série que atravesse 23/10, porque de um lado da data o número vale três vezes o do outro. Limiar **relativo** — média, percentil, razão — atravessa sem problema.

## O que isso desbloqueia

A página [O fechamento do WIN](/auditoria/fechamento-do-win) registra que quatro pregões de outubro ficaram sem reparo **por falta de fonte**: o reparo da barra de leilão foi recusado porque a contagem de negócios do dia era cerca de três vezes a soma dos minutos, e reconstruir sem explicar essa diferença seria indefensável.

A diferença está explicada, e não tem relação com leilão: é o campo de negócios que caiu a um terço em todo o acervo, a partir de 23/10. O que a reconstrução usa — contratos — **decompõe** nesses quatro dias, com 99,8% a 99,9% já no arquivo e o resíduo cabendo no minuto que falta. E o fechamento oficial dos quatro dias está no boletim: 178.360, 178.400, 173.300 e 171.050 pontos, contra erros de −95, −140, +25 e +95 pontos na última vela do arquivo.

O reparo mexe no arquivo que o exportador reescreve às 20h01, então fica para depois do fechamento. A pendência está registrada na fila de trabalho, com a decisão que cabe a quem opera: apontar o volume da série para os contratos dá campo oficial e conferível, mas muda cinco anos de histórico de teste e muda o significado do filtro, que passa a ser contratos em vez de negócios.

## Como conferir

Três medições, todas sobre o acervo local, nenhuma escrevendo nada:

- `medir_win_contra_b3_v1.py` — a barra diária do WIN contra os seis campos do boletim, pregão por pregão.
- `medir_colunas_volume_win_v1.py` — qual das duas colunas de volume fecha com a B3.
- `medir_uniformidade_tick_v1.py` — se a perda é uniforme dentro do dia.

A tabela completa, com os 31 pregões e as duas colunas lado a lado, sai da segunda.
