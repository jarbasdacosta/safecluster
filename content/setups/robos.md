---
title: Robôs
date: 2026-12-03
tags: [setup]
---

**Qual arquivo de robô (EA do MetaTrader 5) opera quais setups.** O nome do arquivo traz a versão, e a mesma versão aparece na primeira linha do quadro do robô no gráfico. [Voltar para os setups](./)

*Página gerada em 03/12/2026 09:43 BRT · ranking do motor de 02/12/2026 22:09.*

## Em uso

### `Carteira5_JC_v2.02`

**Opera: IFR + Pullback + Duas Médias + Bollinger**

Mini índice (WIN), gráfico de 15 minutos · risco padrão de 1,2% do saldo por operação · em uso desde 03/12/2026 09:42.

Essa combinação não está entre as 20 primeiras do [ranking de carteiras](../entender/o-ranking).

| Setup | No robô | Veredito do teste |
|---|---|---|
| [IFR de Tendência](ifr-de-tendencia) | ligado | ✅ aprovado |
| [Pullback na Média](pullback-na-media) | ligado | 🟡 promissor |
| [Reversão com as Duas Médias](reversao-duas-medias) | ligado | ✅ aprovado |
| [Rompimento da Bollinger](rompimento-da-bollinger) | ligado | ✅ aprovado |
| [MACD na Tendência](macd-na-tendencia) | desligado | 🟡 promissor |
| [Pôr do Sol (17h45)](por-do-sol) | desligado | ❌ reprovado pelo administrador |

MACD e Pôr do Sol vêm desligados por padrão; ligam-se nos parâmetros de entrada do robô, no grupo Setups. Desligar um setup bloqueia só entradas novas: operação aberta segue até sair. Em conta pequena o risco real por operação fica abaixo do padrão, porque o número de contratos é arredondado para baixo.

## Versões anteriores

| Arquivo | Setups que operava | Situação |
|---|---|---|
| `Carteira5_JC_v2.01` | MACD + Pullback + Duas Médias + Bollinger | substituído pela v2.02 em 03/12/2026 às 09h42 (o IFR entrou no lugar do MACD) |
| `Carteira5_JC_v2.00` | MACD + Pôr do sol + Pullback + Duas Médias + Bollinger | substituído pela v2.01 em 03/12/2026 (o Pôr do Sol passou a vir desligado) |
| `CarteiraSetups_JC_v1.20` | IFR + Pullback + Bollinger | substituído pela Carteira5 em 03/12/2026 |

*Robô em uso não é recomendação: é o registro do que está rodando. Leitura educacional baseada em backtest; o risco é de quem opera.*
