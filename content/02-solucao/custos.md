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

Investimento: implantação-base de R$ 6.000 (40 h) **mais** o desenvolvimento a R$ 150/h. Assume-se que não há sobreposição entre os dois. As horas **não foram derivadas** dos story points do [[04-planejamento/index|planejamento]].

| Desenvolvimento | Investimento | Substituição parcial (economia R$ 2.141,60) | Substituição total (economia R$ 6.141,60) |
| --- | --- | --- | --- |
| 160 h | R$ 30.000 | 14,0 meses | 4,9 meses |
| 240 h | R$ 42.000 | 19,6 meses | 6,8 meses |
| 320 h | R$ 54.000 | 25,2 meses | 8,8 meses |

- **Parcial:** parte do trabalho continua em ferramentas externas, usadas fora do Hub, ao custo assumido de R$ 4.000 por mês. A Descrição do Cliente pede **reduzir a dependência**, e não eliminá-la.
- **Total:** todas as ferramentas externas são canceladas.

## Custo mensal com o investimento diluído

### Em 24 meses (horizonte do critério)

| Desenvolvimento | Parcial | Total |
| --- | --- | --- |
| 160 h | R$ 9.108,40 | R$ 5.108,40 |
| 240 h | R$ 9.608,40 | R$ 5.608,40 |
| 320 h | R$ 10.108,40 | R$ 6.108,40 |

### Em 12 meses

| Desenvolvimento | Parcial | Total |
| --- | --- | --- |
| 160 h | R$ 10.358,40 | R$ 6.358,40 |
| 240 h | R$ 11.358,40 | R$ 7.358,40 |
| 320 h | R$ 12.358,40 | R$ 8.358,40 |

> [!warning] Escolha do horizonte
> O critério usa **24 meses**, período em que se espera aproveitar o investimento no mesmo equipamento. A escolha foi feita **depois** de conhecidos os cenários: em **12 meses**, nenhum cenário parcial fica abaixo de R$ 10.000. É uma proposta a validar com quem decide.

## Pontos de equilíbrio

| Limite | Parcial | Total |
| --- | --- | --- |
| Horas de desenvolvimento, em 12 meses | cerca de 131 h | cerca de 451 h |
| Horas de desenvolvimento, em 24 meses | cerca de 302 h | cerca de 942 h |
| Suporte mensal, sem investimento | cerca de 34 h | cerca de 60 h |
| Suporte mensal, com 240 h diluídas em 24 meses | cerca de 22 h | cerca de 49 h |

## O que pode inverter o resultado

| Fator | Efeito |
| --- | --- |
| Suporte acima dos pontos de equilíbrio | A solução fica mais cara que a situação atual |
| Agente não substituir as ferramentas | Vale a coluna parcial, ou não há economia |
| Período de piloto | Paga-se o atual e o local ao mesmo tempo: cerca de R$ 13.858 por mês |
| Compra de nobreak, disco ou GPU | **Não incluídos** |

## O que falta para fechar

- Detalhar o gasto atual: ferramentas, licenças e uso de cada uma (R$ 10.000 equivalem a cerca de R$ 555 a 667 por desenvolvedor).
- Estimar as horas de desenvolvimento e justificar as de suporte.
- Medir o consumo de energia e cotar os equipamentos.
