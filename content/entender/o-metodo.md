---
title: 6 · O método de escolha
date: 2026-12-17
description: "A regra adotada, as outras testadas, e o que não funcionou"
tags: [entender]
---


> [!success] A regra
> **Entre os 10% de combinações que mais renderam no período de treino, escolhe-se a que menos balançou.**
>
> Nem a que mais rendeu, nem a que menos balançou no geral: a mais lisa entre as boas. São 40 combinações no grupo de cima, de 150 que cabem no limite de perda — que por sua vez saíram de 15.913 combinações possíveis.
>
> **Nesta rodada o corte da cauda ficou de fora.** Nos dois cortes do treino, a queda e a cauda, cabiam menos combinações que o mínimo que o método precisa para comparar as regras. Por isso o universo desta rodada é o das 150 que cabem pela queda; o limite de perda de 24% e o veto de 33% continuam valendo.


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
| grupo de cima + mais rende no limite | 1,75× | 1,32 a 2,46 | 0,91% | 1,37× | 10 de 20 |
| topo por retorno | 1,63× | 1,12 a 2,18 | 0,90% | 1,39× | 11 de 20 |
| no limite + maior retorno | 1,63× | 1,12 a 2,13 | 0,90% | 1,39× | 11 de 20 |
| grupo de cima + menor queda | 1,61× | 1,32 a 1,94 | 0,95% | 1,37× | 10 de 20 |
| peneira 10 setups + grupo de cima + menor queda | 1,61× | 1,29 a 1,92 | 0,95% | 1,37× | 10 de 20 |
| peneira 11 setups + grupo de cima + menor queda | 1,61× | 1,29 a 1,92 | 0,95% | 1,37× | 10 de 20 |
| **grupo de cima + menor cauda** | 1,37× | 1,29 a 1,55 | 0,96% | 1,28× | 6 de 20 |
| peneira 8 setups + grupo de cima + menor queda | 1,11× | 1,00 a 1,29 | 1,20% | 1,33× | 5 de 20 |
| *sorteio (a régua)* | 1,00× | 0,83 a 1,29 | 1,06% | 1,35× | 9 de 20 |
| menor cauda | 0,67× | 0,46 a 0,93 | 1,72% | 1,11× | 6 de 20 |
| menor queda | 0,65× | 0,48 a 0,80 | 1,72% | 1,34× | 8 de 20 |

## Escolher por um critério só — e por que isso falha

### Escolher as que mais renderam: 1,63× o sorteio
**Foi a melhor desta rodada** — veja a ressalva abaixo. E a coluna do risco mostra o mecanismo: as carteiras que essa regra escolhe suportam 0,90% por operação antes de cair 24%, contra 0,96% das escolhidas pela regra adotada.

As carteiras dela são menos lisas — suportam menos risco pela mesma dor — e ainda assim o resultado se sustentou nesta rodada. Antes de concluir qualquer coisa, olhe a faixa de incerteza na tabela acima: ela é larga o bastante para esta ordem trocar.

### Escolher as que menos balançaram: 0,65× e 0,67× o sorteio
**As duas perdem do sorteio.** Elas precisam de 1,72% e 1,72% por operação para chegar aos mesmos 24% — 1,8 vezes o risco da regra adotada.

O motivo é desconfortável: **carteira que quase não cai é carteira que quase não faz nada.** A queda rasa delas não vem de qualidade, vem de inércia — por isso é preciso arriscar tanto mais para chegar na mesma dor, e mesmo assim o resultado não acompanha.

> [!tip] A conclusão que vale levar
> Dos critérios isolados, 2 de 3 ficam abaixo do sorteio nesta rodada. **O que funciona é o meio**: delimitar as boas pelo retorno e, dentro delas, preferir a mais lisa.

## Quanto dessa conclusão é sólido
A regra adotada deu **1,37× o sorteio**. Mas a faixa de incerteza desse número vai de **1,29 a 1,55** — e isso precisa ser dito com a mesma ênfase que o resultado.

Com 20 escolhas de resultados muito dispersos, não é possível afirmar com firmeza que *esta* regra rende exatamente *tantas* vezes o sorteio.

> [!abstract] Então o que é sólido?
> **O padrão entre as regras, não o número de nenhuma delas.**
>
> 4 regras diferentes que combinam retorno com uma medida de risco caem todas entre 1,37× e 1,75× o sorteio. E 2 das 3 regras que usam um critério só ficam **abaixo** do sorteio.
>
> Vários caminhos independentes chegando no mesmo lugar, e os extremos caindo longe, vale mais que a precisão de uma medida isolada. **O jeito de escolher importa; o tamanho exato da vantagem, não sabemos.**

Entre as 5 regras que empatam em retorno, o desempate foi por **menor erro de calibração entre as indistinguíveis** — porque o limite de perda é um limite emocional, não uma preferência de rentabilidade. Entre duas regras que rendem igual, vale mais a que mente menos sobre o risco.

## O que tentamos e não funcionou

A tabela da etapa [2 · Os setups](os-setups#quais-setups-entregam-o-que-prometem) mostra quais setups fazem a promessa de risco falhar. O passo natural seria **tirá-los do universo antes de escolher**. Testamos, com 3 cortes diferentes.

Não funcionou: os cortes discordam entre si — a vencedora seria o corte sorteado. O espalhamento entre os cortes foi de 1,45× no retorno e 1,03× no cumprimento da promessa. Cortes vizinhos dando resultados tão diferentes significa que a 'vencedora' seria o corte sorteado, não a ideia.

> [!example] Por que isso está no site
> Porque uma tentativa que falhou é informação, e esconder tentativas falhadas é o jeito mais fácil de fazer um método parecer melhor do que é.
>
> Se você só visse as regras que funcionaram, não teria como saber quantas foram tentadas — e quanto mais regras se tenta, mais fácil uma delas parecer boa por acaso.

## O preço do método
Nesta rodada a regra adotada **cumpriu a promessa de risco melhor que o sorteio**: erro de 1,28× contra 1,35×. Calibradas as duas para 24%, a regra entregou 31% e o sorteio 32%.

Não conte com isso. O efeito que costuma aparecer é o inverso — o que se escolhe por ser extremo tende a voltar para o meio, e o sorteio não escolhe extremo nenhum. Quando a regra fica à frente também no cumprimento, ela está levando as duas coisas, e levar as duas é o tipo de resultado que não se repete.

Seja qual for o caso, o número que você leva para a prática é o mesmo: **24% prometido não é 24% vivido.** A etapa [10 · O que pode dar errado](limites) tem a correção.

> [!abstract] Confira a conta você mesmo
> <a href="regras.xlsx" target="_blank" download type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet">⬇ Baixar regras.xlsx</a> — as regras comparadas na mesma queda, com faixa de incerteza, risco por operação e erro da promessa; mais a comparação a risco fixo (para ver como ela engana) e as regras descartadas por inconsistência
>
> A planilha sai do mesmo cálculo que esta página, não de um cálculo paralelo: contratos inteiros, mesmo custo, mesmas regras. Se os números divergirem, é defeito nosso e queremos saber.

---

← **anterior:** [5 · O que o passado consegue prever](o-que-o-passado-preve)  
→ **próxima:** [7 · O ranking](o-ranking)  

[a trilha toda](./) · [glossário](glossario)
