---
title: 6 · O método de escolha
date: 2026-12-02
description: "A regra adotada, as outras testadas, e o que não funcionou"
tags: [entender]
---


> [!success] A regra
> **Entre os 10% de combinações que mais renderam no período de treino, escolhe-se a que menos balançou.**
>
> Nem a que mais rendeu, nem a que menos balançou no geral: a mais lisa entre as boas. São 164 combinações no grupo de cima, de 1.640 que cabem no limite de perda — que por sua vez saíram de 6.868 combinações possíveis.

O resto desta página é a prova de que essa regra é melhor que as alternativas — e a medida de quanto dessa afirmação é sólida e quanto não é.

## Como as regras foram comparadas
Cada regra escolheu 20 combinações usando **só o primeiro período**. Depois, as escolhas foram medidas no segundo, sem retoque.

E — isto é o essencial, pela etapa [4 · Por que a carteira mais lisa rende mais](suavidade) — o risco por operação de cada carteira foi **ajustado até ela cair 40%** antes de comparar. Sem isso, a regra que escolhe carteiras instáveis ganha por estar mais alavancada, e nós concluiríamos que ela é mais competente.

Entre as regras está o **sorteio**: escolher 20 ao acaso. É a régua. Uma regra que não bate o sorteio não é uma regra, é um enfeite.

## O resultado das 11 regras
| Regra | Quantas vezes o sorteio | Faixa de incerteza | Risco/op | Erro da promessa | Furaram 50% |
|---|---|---|---|---|---|
| grupo de cima + menor queda | 2,85× | 2,55 a 3,14 | 1,43% | 1,21× | 7 de 20 |
| peneira 13 setups + grupo de cima + menor queda | 2,85× | 2,60 a 3,12 | 1,43% | 1,21× | 7 de 20 |
| peneira 11 setups + grupo de cima + menor queda | 2,77× | 2,03 a 3,32 | 1,55% | 1,29× | 12 de 20 |
| **grupo de cima + menor cauda** | 2,56× | 2,29 a 2,64 | 1,33% | 1,20× | 7 de 20 |
| peneira 10 setups + grupo de cima + menor queda | 2,23× | 2,08 a 2,75 | 1,46% | 1,22× | 9 de 20 |
| grupo de cima + mais rende no limite | 2,13× | 1,91 a 2,55 | 1,26% | 1,24× | 10 de 20 |
| topo por retorno | 1,87× | 1,28 a 1,96 | 1,02% | 1,29× | 12 de 20 |
| no limite + maior retorno | 1,87× | 1,21 a 1,96 | 1,02% | 1,29× | 12 de 20 |
| *sorteio (a régua)* | 1,00× | 0,84 a 1,17 | 1,45% | 1,15× | 6 de 20 |
| menor cauda | 0,55× | 0,15 a 0,85 | 3,74% | 1,01× | 7 de 20 |
| menor queda | 0,32× | 0,18 a 0,44 | 3,34% | 1,37× | 13 de 20 |

## Escolher por um critério só — e por que isso falha

### Escolher as que mais renderam: 1,87× o sorteio
**Bate o sorteio, mas fica atrás da regra adotada (2,56×).** E a coluna do risco mostra o mecanismo: as carteiras que essa regra escolhe suportam 1,02% por operação antes de cair 40%, contra 1,33% das escolhidas pela regra adotada.

As carteiras dela são menos lisas — suportam menos risco pela mesma dor — e ainda assim o resultado se sustentou nesta rodada. Antes de concluir qualquer coisa, olhe a faixa de incerteza na tabela acima: ela é larga o bastante para esta ordem trocar.

### Escolher as que menos balançaram: 0,32× e 0,55× o sorteio
**As duas perdem do sorteio.** Elas precisam de 3,34% e 3,74% por operação para chegar aos mesmos 40% — 2,8 vezes o risco da regra adotada.

O motivo é desconfortável: **carteira que quase não cai é carteira que quase não faz nada.** A queda rasa delas não vem de qualidade, vem de inércia — por isso é preciso arriscar tanto mais para chegar na mesma dor, e mesmo assim o resultado não acompanha.

> [!tip] A conclusão que vale levar
> Dos critérios isolados, 2 de 3 ficam abaixo do sorteio nesta rodada. **O que funciona é o meio**: delimitar as boas pelo retorno e, dentro delas, preferir a mais lisa.

## Quanto dessa conclusão é sólido
A regra adotada deu **2,56× o sorteio**. Mas a faixa de incerteza desse número vai de **2,29 a 2,64** — e isso precisa ser dito com a mesma ênfase que o resultado.

Com 20 escolhas de resultados muito dispersos, não é possível afirmar com firmeza que *esta* regra rende exatamente *tantas* vezes o sorteio.

> [!abstract] Então o que é sólido?
> **O padrão entre as regras, não o número de nenhuma delas.**
>
> 5 regras diferentes que combinam retorno com uma medida de risco caem todas entre 2,23× e 2,85× o sorteio. E 2 das 3 regras que usam um critério só ficam **abaixo** do sorteio.
>
> Vários caminhos independentes chegando no mesmo lugar, e os extremos caindo longe, vale mais que a precisão de uma medida isolada. **O jeito de escolher importa; o tamanho exato da vantagem, não sabemos.**

Entre as 5 regras que empatam em retorno, o desempate foi por **menor erro de calibração entre as indistinguíveis** — porque o limite de perda é um limite emocional, não uma preferência de rentabilidade. Entre duas regras que rendem igual, vale mais a que mente menos sobre o risco.

## O preço do método
Uma coisa desconfortável que o teste mostrou: **o sorteio cumpre a promessa de risco melhor que a regra adotada.** Erro de 1,15× contra 1,20×.

Tem explicação, e ela vale para qualquer método de seleção. A regra escolhe as carteiras mais lisas do primeiro período — e o que é escolhido por ser extremo tende a voltar para o meio depois. O sorteio não escolhe extremo nenhum, então não tem de onde voltar.

Em números: as duas calibradas para 40%, o sorteio entregou 46% e a regra 48%. **A regra cobra 2 pontos de estouro a mais e paga 2,56× o retorno do sorteio.** É troca defensável, mas é troca — e quem não aceita esses pontos a mais deve sortear.

Seja qual for o caso, o número que você leva para a prática é o mesmo: **40% prometido não é 40% vivido.** A etapa [10 · O que pode dar errado](limites) tem a correção.

> [!abstract] Confira a conta você mesmo
> <a href="regras.xlsx" target="_blank" download type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet">⬇ Baixar regras.xlsx</a> — as regras comparadas na mesma queda, com faixa de incerteza, risco por operação e erro da promessa; mais a comparação a risco fixo (para ver como ela engana) e as regras descartadas por inconsistência
>
> A planilha sai do mesmo cálculo que esta página, não de um cálculo paralelo: contratos inteiros, mesmo custo, mesmas regras. Se os números divergirem, é defeito nosso e queremos saber.

---

← **anterior:** [5 · O que o passado consegue prever](o-que-o-passado-preve)  
→ **próxima:** [7 · O ranking](o-ranking)  

[a trilha toda](./) · [glossário](glossario)
