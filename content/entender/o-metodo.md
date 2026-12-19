---
title: 6 · O método de escolha
date: 2026-12-18
description: "A regra adotada, as outras testadas, e o que não funcionou"
tags: [entender]
---


> [!success] A regra
> **Entre os 10% de combinações que mais renderam no período de treino, escolhe-se a que menos balançou.**
>
> Nem a que mais rendeu, nem a que menos balançou no geral: a mais lisa entre as boas. São 40 combinações no grupo de cima, de 77 que cabem no limite de perda — que por sua vez saíram de 8.099 combinações possíveis.
>
> **Nesta rodada o corte da cauda ficou de fora.** Nos dois cortes do treino, a queda e a cauda, cabiam menos combinações que o mínimo que o método precisa para comparar as regras. Por isso o universo desta rodada é o das 77 que cabem pela queda; o limite de perda de 24% e o veto de 33% continuam valendo.


> [!info] As regras fixas desta rodada
> **Limite de perda: 24%.** O risco por operação de cada carteira é ajustado até ela cair isso, e só então as carteiras são comparadas.
>
> **Veto: 33%.** A carteira que passa disso no período de teste sai da lista e a próxima da fila é avaliada.
>
> **Ordem do ranking: retorno ao ano sem teto de contratos.** As escolhidas são ordenadas pelo que rendem com a posição acompanhando o capital, sem o limite de contratos — é o que vale para quem começa agora. O capital com teto continua publicado ao lado, como projeção de até onde a conta cresce. Regra adotada em 03/12/2026; antes a ordem era pelo capital com teto, que achatava as diferenças entre as carteiras que crescem mais rápido.
>
> **Setup reprovado não entra em carteira nenhuma** — nem o reprovado pelos dados, nem o reprovado pelo administrador por não ser operável na prática. A lista está em [testados](../setups/testados).
>
> **O balizador acompanha o ranking.** É a carteira operada antes da atual, mantida sempre na tabela como ponto fixo de comparação, tenha o método a escolhido ou não.
>
> **A carteira em operação** é lida do registro dos robôs ([robôs](../setups/robos)) e aparece marcada com ⭐ no ranking.

O resto desta página é a prova de que essa regra é melhor que as alternativas — e a medida de quanto dessa afirmação é sólida e quanto não é.

## Como as regras foram comparadas
Cada regra escolheu 20 combinações usando **só o primeiro período**. Depois, as escolhas foram medidas no segundo, sem retoque.

E — isto é o essencial, pela etapa [4 · Por que a carteira mais lisa rende mais](suavidade) — o risco por operação de cada carteira foi **ajustado até ela cair 24%** antes de comparar. Sem isso, a regra que escolhe carteiras instáveis ganha por estar mais alavancada, e nós concluiríamos que ela é mais competente.

Entre as regras está o **sorteio**: escolher 20 ao acaso. É a régua. Uma regra que não bate o sorteio não é uma regra, é um enfeite.

## O resultado das 11 regras
| Regra | Quantas vezes o sorteio | Faixa de incerteza | Risco/op | Erro da promessa | Furaram 33% |
|---|---|---|---|---|---|
| grupo de cima + mais rende no limite | 1,91× | 1,54 a 1,99 | 0,95% | 1,36× | 9 de 20 |
| topo por retorno | 1,59× | 1,34 a 1,94 | 0,91% | 1,37× | 10 de 20 |
| no limite + maior retorno | 1,59× | 1,31 a 1,94 | 0,91% | 1,37× | 10 de 20 |
| grupo de cima + menor queda | 1,45× | 1,31 a 1,93 | 0,98% | 1,37× | 9 de 20 |
| peneira 10 setups + grupo de cima + menor queda | 1,45× | 1,31 a 1,89 | 1,00% | 1,37× | 9 de 20 |
| **grupo de cima + menor cauda** | 1,42× | 1,30 a 1,55 | 0,99% | 1,35× | 7 de 20 |
| peneira 8 setups + grupo de cima + menor queda | 1,37× | 1,30 a 1,69 | 1,02% | 1,36× | 8 de 20 |
| peneira 9 setups + grupo de cima + menor queda | 1,37× | 1,30 a 1,69 | 1,02% | 1,36× | 8 de 20 |
| *sorteio (a régua)* | 1,00× | 0,67 a 1,44 | 1,01% | 1,34× | 8 de 20 |
| menor cauda | 0,99× | 0,71 a 1,30 | 1,55% | 1,24× | 4 de 20 |
| menor queda | 0,95× | 0,79 a 1,19 | 1,46% | 1,36× | 8 de 20 |

## Escolher por um critério só — e por que isso falha

### Escolher as que mais renderam: 1,59× o sorteio
**Foi a melhor desta rodada** — veja a ressalva abaixo. E a coluna do risco mostra o mecanismo: as carteiras que essa regra escolhe suportam 0,91% por operação antes de cair 24%, contra 0,99% das escolhidas pela regra adotada.

As carteiras dela são menos lisas — suportam menos risco pela mesma dor — e ainda assim o resultado se sustentou nesta rodada. Antes de concluir qualquer coisa, olhe a faixa de incerteza na tabela acima: ela é larga o bastante para esta ordem trocar.

### Escolher as que menos balançaram: 0,95× e 0,99× o sorteio
**As duas perdem do sorteio.** Elas precisam de 1,46% e 1,55% por operação para chegar aos mesmos 24% — 1,6 vezes o risco da regra adotada.

O motivo é desconfortável: **carteira que quase não cai é carteira que quase não faz nada.** A queda rasa delas não vem de qualidade, vem de inércia — por isso é preciso arriscar tanto mais para chegar na mesma dor, e mesmo assim o resultado não acompanha.

> [!tip] A conclusão que vale levar
> Dos critérios isolados, 2 de 3 ficam abaixo do sorteio nesta rodada. **O que funciona é o meio**: delimitar as boas pelo retorno e, dentro delas, preferir a mais lisa.

## Quanto dessa conclusão é sólido
A regra adotada deu **1,42× o sorteio**. Mas a faixa de incerteza desse número vai de **1,30 a 1,55** — e isso precisa ser dito com a mesma ênfase que o resultado.

Com 20 escolhas de resultados muito dispersos, não é possível afirmar com firmeza que *esta* regra rende exatamente *tantas* vezes o sorteio.

> [!abstract] Então o que é sólido?
> **O padrão entre as regras, não o número de nenhuma delas.**
>
> 7 regras diferentes que combinam retorno com uma medida de risco caem todas entre 1,37× e 1,91× o sorteio. E 2 das 3 regras que usam um critério só ficam **abaixo** do sorteio.
>
> Vários caminhos independentes chegando no mesmo lugar, e os extremos caindo longe, vale mais que a precisão de uma medida isolada. **O jeito de escolher importa; o tamanho exato da vantagem, não sabemos.**

Entre as 8 regras que empatam em retorno, o desempate foi por **menor erro de calibração entre as indistinguíveis** — porque o limite de perda é um limite emocional, não uma preferência de rentabilidade. Entre duas regras que rendem igual, vale mais a que mente menos sobre o risco.

## O preço do método
A regra adotada e o sorteio cumprem a promessa de risco praticamente igual nesta rodada (1,35× contra 1,34×), com a regra pagando 1,42× o retorno do sorteio. Quando o cumprimento empata, a escolha do método sai de graça — e é o único caso em que sai.

Seja qual for o caso, o número que você leva para a prática é o mesmo: **24% prometido não é 24% vivido.** A etapa [10 · O que pode dar errado](limites) tem a correção.

> [!abstract] Confira a conta você mesmo
> <a href="regras.xlsx" target="_blank" download type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet">⬇ Baixar regras.xlsx</a> — as regras comparadas na mesma queda, com faixa de incerteza, risco por operação e erro da promessa; mais a comparação a risco fixo (para ver como ela engana) e as regras descartadas por inconsistência
>
> A planilha sai do mesmo cálculo que esta página, não de um cálculo paralelo: contratos inteiros, mesmo custo, mesmas regras. Se os números divergirem, é defeito nosso e queremos saber.

---

← **anterior:** [5 · O que o passado consegue prever](o-que-o-passado-preve)  
→ **próxima:** [7 · O ranking](o-ranking)  

[a trilha toda](./) · [glossário](glossario)
