---
title: "O volume do WIN: o campo que caiu a um terço e ninguém viu"
date: 2026-12-01
description: "A contagem de negócios do WIN no MT5 vale cerca de um terço do oficial desde 23/10/2026. O volume em contratos está íntegro. Medido contra o boletim da B3 em 31 pregões."
---

# 30% dos negócios

> **Corrigido — conferido em 07/12/2026 às 14h28.** O monitor ao vivo e o resumo da noite passaram a decidir por **contratos**, o mesmo campo que o backtest usa. As quatro últimas rodadas registram “contratos (real_volume)”, e o candle das 14h00 de 07/12 traz 343.637 contratos. A contagem de negócios do MT5 continua valendo cerca de um terço do oficial, como esta página mede abaixo, mas nem o backtest nem o sinal ao vivo decidem mais por ela.

*É o que o campo de volume que os setups leem entrega desde 23/10/2026. Medido em 01/12/2026 às 10h08 · 31 pregões, de 15/10 a 30/11/2026 · fonte: boletim `ConsolidatedTradesDerivatives` da B3, do acervo próprio.*

> [!warning] Correção de 01/12/2026 às 10h45 — o elo que esta página afirmava estava errado
> A primeira versão desta página, publicada às 10h18, dizia que os cinco setups que decidem por volume leem o campo quebrado. **Não leem.** O backtest lê os contratos, que é o campo oficial; quem lê o campo quebrado é o monitor ao vivo e o resumo da noite. A seção "O que isso muda para quem opera" abaixo já está corrigida, e o risco real — backtest e sinal ao vivo decidindo por grandezas diferentes — está descrito lá.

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

**Setup que decide por volume: o backtest está sobre o campo oficial, o sinal ao vivo não.** Medido em 01/12/2026 às 10h42, lendo o código. O backtest lê a série pelo `ler()` do módulo `estudo_vdpm_vies`, cuja linha 53 **prefere os contratos** quando eles existem — o campo que fecha com a B3 em 31 de 31 pregões. Já o monitor ao vivo e o resumo da noite leem pelo `serie_win.py`, cujo volume vem da contagem de negócios, o campo que caiu a um terço. E o monitor entrega essa série ao mesmo motor de setups que o backtest usa, onde s07, s08 e s43 decidem pela média do volume.

Então o risco não é backtest contaminado — é **backtest e sinal ao vivo decidindo por grandezas diferentes**. E a diferença não se cancela por escala: contratos por negócio variam de barra para barra, com a razão entre o percentil 90 e o 10 em 1,3 a 1,5. Uma barra acima da média em contratos pode estar abaixo da média em negócios, e aí o sinal que aparece na tela não é o que o histórico testou.

**O que não fazer:** tratar divergência entre o sinal ao vivo e o setup testado como erro de execução, enquanto os dois lados não lerem o mesmo campo; e calibrar limiar **absoluto** de volume com série que atravesse 23/10/2026, porque de um lado da data o número vale três vezes o do outro.

**O conserto foi escrito em 01/12/2026 e ainda não está instalado — e não era "uma linha", como esta página dizia às 10h45.** Medir a cadeia mostrou por quê: o feed ao vivo **não tem** coluna de contratos. O cabeçalho de `WIN$N_M15.csv` é `datetime,open,high,low,close,tick_volume` e nada mais. O serviço do MT5 colhe os contratos no mesmo `CopyRates` do envio ao vivo e os descarta ao montar o JSON, enquanto o envio do histórico sempre mandou as duas colunas. São três peças, e a ordem entre elas não é detalhe:

1. **o receptor** passa a aceitar barra de 6 ou 7 campos e grava os contratos no fim do arquivo — feito às 13h05;
2. **o serviço do MT5** passa a enviá-los: `SinalB3_Feed_Service_v1.21`, escrito às 13h09 e **ainda não instalado na VM**;
3. **o `serie_win.py`** prefere os contratos, com regra mais estreita que a do `ler()` — a coluna tem de estar **completa** no trecho emendado, senão a série misturaria as duas grandezas, que é a própria doença. Feito às 13h07.

Invertida, a ordem derruba o feed: o receptor em memória ainda desempacota seis campos, e sete o fariam estourar a cada envio.

**O que o sinal ao vivo mede hoje, 01/12/2026 às 13h26: ainda o número de negócios.** O código já prefere contratos, mas a coluna não existe no arquivo do feed enquanto o serviço v1.21 não subir na VM — e, sem a coluna completa, o `serie_win` fica em negócios em vez de misturar grandeza. Esta página é atualizada quando a troca estiver em produção.

## O que isso desbloqueia

A página [O fechamento do WIN](/auditoria/fechamento-do-win) registra que quatro pregões de outubro ficaram sem reparo **por falta de fonte**: o reparo da barra de leilão foi recusado porque a contagem de negócios do dia era cerca de três vezes a soma dos minutos, e reconstruir sem explicar essa diferença seria indefensável.

A diferença está explicada, e não tem relação com leilão: é o campo de negócios que caiu a um terço em todo o acervo, a partir de 23/10. O que a reconstrução usa — contratos — **decompõe** nesses quatro dias, com 99,8% a 99,9% já no arquivo e o resíduo cabendo no minuto que falta. E o fechamento oficial dos quatro dias está no boletim: 178.360, 178.400, 173.300 e 171.050 pontos, contra erros de −95, −140, +25 e +95 pontos na última vela do arquivo.

O reparo mexe no arquivo que o exportador reescreve às 20h01, então fica para depois do fechamento. A pendência está registrada na fila de trabalho.

**A decisão que cabia a quem opera foi tomada em 01/12/2026 às 12h46: alinhar para contratos**, que é a grandeza em que o backtest aprovou os setups.

E esta página precisa corrigir o que afirmava aqui às 10h18: apontar o volume da série para os contratos **não** muda cinco anos de histórico de teste, porque o backtest já lê contratos — é o `ler()` quem decide, e ele prefere a coluna oficial desde sempre. O que muda é só o sinal ao vivo, que passa a medir a mesma grandeza que o histórico mediu.

**O tamanho da mudança, medido em 01/12/2026 às 11h27:** em candles de 15 minutos, que é o tempo gráfico dos três setups que usam volume, o veredito do filtro — barra acima ou abaixo da média do volume — difere entre os dois campos em **1.807 de 47.565 barras (3,80%)** com média de 10 períodos. No trecho a partir de 23/10/2026, onde a contagem de negócios vale um terço, são **4,53%** — quase o mesmo. Os dois números juntos dizem que o desacordo **não** vem da quebra do campo: vem de negócio e contrato serem grandezas diferentes, e de o filtro ser invariante a escala.

## Como conferir

Três medições, todas sobre o acervo local, nenhuma escrevendo nada:

- `medir_win_contra_b3_v1.py` — a barra diária do WIN contra os seis campos do boletim, pregão por pregão.
- `medir_colunas_volume_win_v1.py` — qual das duas colunas de volume fecha com a B3.
- `medir_uniformidade_tick_v1.py` — se a perda é uniforme dentro do dia.

A tabela completa, com os 31 pregões e as duas colunas lado a lado, sai da segunda.
