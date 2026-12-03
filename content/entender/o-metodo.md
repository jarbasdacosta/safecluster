---
title: 6 · O método de escolha
date: 2026-12-03
description: "A regra adotada, as outras testadas, e o que não funcionou"
tags: [entender]
---


> [!success] A regra
> **Entre as combinações que cabem no limite de perda, escolhem-se as 20 que mais renderam no período de treino.**
>
> São 85 as que cabem no limite, de 30.826 combinações possíveis. O nome desta regra na tabela abaixo é *topo por retorno*. Ela foi a adotada porque, entre as regras que empatam em retorno no teste, é a que menos erra a promessa de risco.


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
| **topo por retorno** | 2,70× | 2,39 a 3,54 | 1,26% | 1,21× | 2 de 20 |
| no limite + maior retorno | 2,70× | 2,39 a 3,54 | 1,26% | 1,21× | 2 de 20 |
| grupo de cima + mais rende no limite | 2,45× | 1,99 a 2,80 | 1,40% | 1,23× | 3 de 20 |
| grupo de cima + menor queda | 1,86× | 1,46 a 2,37 | 1,50% | 1,22× | 3 de 20 |
| grupo de cima + menor cauda | 1,86× | 1,53 a 2,99 | 1,48% | 1,21× | 3 de 20 |
| peneira 10 setups + grupo de cima + menor queda | 1,86× | 1,46 a 2,37 | 1,50% | 1,22× | 3 de 20 |
| peneira 12 setups + grupo de cima + menor queda | 1,86× | 1,46 a 2,36 | 1,50% | 1,22× | 3 de 20 |
| peneira 9 setups + grupo de cima + menor queda | 1,53× | 1,08 a 1,99 | 1,48% | 1,28× | 5 de 20 |
| *sorteio (a régua)* | 1,00× | 0,62 a 1,92 | 1,30% | 1,41× | 11 de 20 |
| menor cauda | 0,58× | 0,37 a 0,75 | 2,09% | 1,21× | 7 de 20 |
| menor queda | 0,58× | 0,33 a 0,62 | 1,84% | 1,42× | 10 de 20 |

## Escolher por um critério só — e por que isso falha

### Escolher as que mais renderam: 2,70× o sorteio
**É a regra adotada nesta rodada.** As carteiras que ela escolhe suportam 1,26% por operação antes de cair 24%. O quanto essa vantagem é firme está em *Quanto dessa conclusão é sólido*, mais abaixo.

### Escolher as que menos balançaram: 0,58× e 0,58× o sorteio
**As duas perdem do sorteio.** Elas precisam de 1,84% e 2,09% por operação para chegar aos mesmos 24% — 1,7 vezes o risco da regra adotada.

O motivo é desconfortável: **carteira que quase não cai é carteira que quase não faz nada.** A queda rasa delas não vem de qualidade, vem de inércia — por isso é preciso arriscar tanto mais para chegar na mesma dor, e mesmo assim o resultado não acompanha.

> [!tip] A conclusão que vale levar
> Dos critérios isolados, 2 de 3 ficam abaixo do sorteio nesta rodada. **O que funciona é o meio**: delimitar as boas pelo retorno e, dentro delas, preferir a mais lisa.

## Quanto dessa conclusão é sólido
A regra adotada deu **2,70× o sorteio**. Mas a faixa de incerteza desse número vai de **2,39 a 3,54** — e isso precisa ser dito com a mesma ênfase que o resultado.

Com 20 escolhas de resultados muito dispersos, não é possível afirmar com firmeza que *esta* regra rende exatamente *tantas* vezes o sorteio.

> [!abstract] Então o que é sólido? Nesta rodada, menos do que o usual
> **O padrão entre as regras é a evidência — e nesta rodada ele está fraco.**
>
> As regras que combinam retorno com risco ficaram entre 2,45× e 2,70× o sorteio, e 2 das 3 regras de critério único ficaram abaixo do sorteio.
>
> Quando as regras combinadas se espalham muito, ou quando os critérios isolados não ficam claramente atrás, o que se mede deixa de separar método de acaso. **Trate o ranking desta rodada com mais reserva que o habitual** e compare com as rodadas anteriores antes de mudar de carteira.

Entre as 3 regras que empatam em retorno, o desempate foi por **menor erro de calibração entre as indistinguíveis** — porque o limite de perda é um limite emocional, não uma preferência de rentabilidade. Entre duas regras que rendem igual, vale mais a que mente menos sobre o risco.

## O preço do método
Nesta rodada a regra adotada **cumpriu a promessa de risco melhor que o sorteio**: erro de 1,21× contra 1,41×. Calibradas as duas para 24%, a regra entregou 29% e o sorteio 34%.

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
