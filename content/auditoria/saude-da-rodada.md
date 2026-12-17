---
title: "Saúde da rodada · 17/12/2026 18:47"
date: 2026-12-17
description: "Auditoria dos dados: Saúde da rodada. Medido em 17/12/2026 às 18:47."
---

*Medido em 17/12/2026 às 18:47 · parte da [Auditoria dos dados](/auditoria/)*

## O deploy precisou de segunda tentativa?

O site publica por um workflow do GitHub que tenta o deploy até três vezes, porque o GitHub Pages devolve erro 500 de vez em quando. Isso conserta o problema e **esconde a frequência dele**: a rodada termina em `success` e o campo que a API mostra não registra que a primeira tentativa falhou. O único rastro fica no resultado de cada PASSO, e é de lá que este número vem.

| Site | Rodadas olhadas | Janela | Precisaram de retry |
|---|---:|---|---:|
| pendulodemercado | — | — | não medido: a API respondeu 404 Not Found |
| safecluster | 10 | 12/12 14:04 a 16/12 18:47 | **0** |

Medido em **16/12/2026 às 18:48**. Cada retry que publicou é um erro 500 que o site tomou sem ninguém ver.

## Conta real × sinal

Pregão de 17/12/2026 · **1** sinal(is) da regra · **3** posição(ões) na conta.

### Sinal sem negócio — a regra mandou e a conta não operou

Perda silenciosa: não aparece em nenhum outro lugar do site.

| Horário | Setup | Lado | Resultado que a regra previa |
|---|---|---|---:|
| 10:15 | IFR de Tendência | compra | -351,51 pts |

### Operações fora do robô

Não é alarme: são posições que nunca passaram pela carteira de setups — mão própria ou outro robô na mesma conta. Ficam aqui para o resultado do dia fechar com o extrato da corretora.

| Entrada | De quem | Contratos | Pontos | Saída | Resultado |
|---|---|---:|---:|---|---:|
| 10:14 | fora do robô | 1 | -90 | — | R$ -18,00 |
| 10:45 | fora do robô | 1 | -200 | stop | R$ -40,00 |
| 11:00 | fora do robô | 1 | -335 | stop | R$ -67,00 |

## Algum aviso deixou de sair?

Nenhum aviso ficou pelo caminho hoje. Todo alerta que o sistema quis mandar foi aceito pelo Telegram.

## Algum reserva segurou a página?

Nenhum fallback acionado hoje nem ontem nos geradores do site: toda leitura das rodadas de produção usou a fonte principal.

> [!quote]- Aviso
> Conteúdo educacional. Não constitui recomendação de investimento.
