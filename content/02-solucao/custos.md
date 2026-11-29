---
title: Custos
description: Cenários de custo e retorno da solução local, com premissas e o que falta confirmar.
tags:
  - custos
---

> [!info] Conexões
> Parte da [[02-solucao/index|Solução]]. Base herdada da [[90-historico/visao-do-produto/analise-economica|análise da primeira versão]].

> [!warning] Cenários, não orçamento
> As horas de desenvolvimento **não foram estimadas**. Por isso são mostrados três cenários. Nenhum valor foi cotado.

## Custo mensal de operação

| Item | Valor | Premissa |
| --- | --- | --- |
| Suporte técnico | R$ 3.000,00 | 20 h × R$ 150; as 20 h **não têm justificativa registrada** |
| Reserva de manutenção | R$ 500,00 | Provisão |
| Monitoramento | R$ 200,00 | Provisão |
| Energia e refrigeração | R$ 158,40 | 0,5 kW médios × 220 h × R$ 1,20, mais 20% |
| **Total** | **R$ 3.858,40** | |

**Energia:** os 0,5 kW são consumo **médio** assumido; o valor acima de 800 W citado na Atividade 3 é o **pico**, usado para dimensionar o nobreak. Se o servidor ficar ligado o mês todo (720 h) com a mesma média, a energia sobe para R$ 518,40 e o total para R$ 4.218,40.

## Retorno

Investimento: implantação-base de R$ 6.000 (40 h) mais desenvolvimento a R$ 150/h.

| Desenvolvimento | Investimento total | Substituição total: economia de R$ 6.141,60 | Substituição parcial: economia de R$ 2.141,60 |
| --- | --- | --- | --- |
| 160 h | R$ 30.000 | 4,9 meses | 14,0 meses |
| 240 h | R$ 42.000 | 6,8 meses | 19,6 meses |
| 320 h | R$ 54.000 | 8,8 meses | 25,2 meses |

- **Total:** todas as ferramentas externas são canceladas.
- **Parcial:** continuam R$ 4.000 por mês em ferramentas externas (valor assumido).

## Custo mensal com o investimento diluído em 12 meses

| Desenvolvimento | Total | Parcial |
| --- | --- | --- |
| 160 h | R$ 6.358,40 | R$ 10.358,40 |
| 240 h | R$ 7.358,40 | R$ 11.358,40 |
| 320 h | R$ 8.358,40 | R$ 12.358,40 |

Com substituição **total**, os três cenários ficam abaixo de R$ 10.000. Com substituição **parcial**, no primeiro ano **nenhum** fica.

## O que pode inverter o resultado

| Fator | Efeito |
| --- | --- |
| Suporte acima de cerca de 60 h por mês | A operação local deixa de ser mais barata, mesmo sem contar o investimento |
| Agente não substituir as ferramentas | Vale a coluna parcial, ou não há economia |
| Período de piloto | Paga-se o atual e o local ao mesmo tempo: cerca de R$ 13.858 por mês |
| Compra de nobreak, disco ou GPU | **Não incluídos** |

## O que falta para fechar

- Detalhar o gasto atual: ferramentas, licenças e uso de cada uma (R$ 10.000 equivalem a cerca de R$ 555 a 667 por desenvolvedor).
- Estimar as horas de desenvolvimento e justificar as de suporte.
- Medir o consumo de energia e cotar os equipamentos.
