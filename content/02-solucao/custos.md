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

A solução só é aprovável com **substituição total** das ferramentas externas: economia mensal de R$ 6.141,60.

| Desenvolvimento | Investimento | Retorno | Mensal com investimento em 12 meses |
| --- | --- | --- | --- |
| 160 h | R$ 30.000 | 4,9 meses | R$ 6.358,40 |
| 240 h | R$ 42.000 | 6,8 meses | R$ 7.358,40 |
| 320 h | R$ 54.000 | 8,8 meses | R$ 8.358,40 |

Os três cenários ficam abaixo dos R$ 10.000 atuais já no primeiro ano. O **horizonte de 12 meses** é uma proposta; a decisão é do cliente.

> [!note] Por que a substituição parcial foi descartada
> Manter R$ 4.000 por mês em ferramentas externas levaria o custo em 12 meses a R$ 10.358,40, R$ 11.358,40 e R$ 12.358,40 nos três cenários, acima do atual. Além disso, código continuaria saindo da empresa.

## Pontos de equilíbrio

| Limite | Servidor ligado 220 h por mês | Servidor ligado 720 h por mês |
| --- | --- | --- |
| Horas de desenvolvimento, em 12 meses | cerca de 451 h | cerca de 422 h |
| Suporte mensal, sem investimento | cerca de 60 h | cerca de 58 h |
| Suporte mensal, com 240 h de desenvolvimento em 12 meses | cerca de 37 h | cerca de 35 h |

## O que pode inverter o resultado

| Fator | Efeito |
| --- | --- |
| Suporte acima dos pontos de equilíbrio | A solução fica mais cara que a situação atual |
| Agente não substituir as ferramentas | A solução é considerada inviável |
| Período de piloto | Paga-se o atual e o local ao mesmo tempo: cerca de R$ 13.858 por mês |
| Compra de nobreak, disco ou GPU | **Não incluídos** |

## O que falta para fechar

- Detalhar o gasto atual: ferramentas, licenças e uso de cada uma (R$ 10.000 equivalem a cerca de R$ 555 a 667 por desenvolvedor).
- Estimar as horas de desenvolvimento e justificar as de suporte.
- Medir o consumo de energia e cotar os equipamentos.
