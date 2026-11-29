---
title: Critérios e conclusão
description: Resposta atual à questão central, critérios de viabilidade e quando a solução seria inviável.
tags:
  - conclusao
  - avaliacao
---

> [!info] Conexões
> Responde à [[01-problema/proposta-e-delimitacao|questão central]].

## Questão central

> A infraestrutura existente permite oferecer uma solução de IA que atenda às necessidades das equipes, com qualidade e desempenho adequados, a um custo total inferior ao das ferramentas atualmente utilizadas?

## Resposta atual

> [!warning] Viável sob condições, ainda não comprovado
> A estimativa de memória indica que a solução **cabe no limite** da máquina. Qualidade, desempenho e economia **não foram demonstrados**. A questão central permanece **em aberto** até o piloto.

| Eixo | O que se sabe | O que falta |
| --- | --- | --- |
| Capacidade | 3 sessões de 32 mil por estimativa, com folga de 0,15 GiB | Medir (R-12) |
| Qualidade | Testes publicados pelo fabricante | 10 tarefas com comparação (R-07) |
| Desempenho | Nada medido | Tempo de resposta e fila |
| Custo | Menor que o atual **se** houver substituição total | Horas de desenvolvimento e suporte |
| Sigilo | Atendido pelo desenho | Teste da blindagem (R-13) |

## Critérios de viabilidade

| Critério | Meta | Primeira versão |
| --- | --- | --- |
| Qualidade | ≥ 70% (7 de 10 tarefas) | ≥ 70% de respostas úteis |
| Espera na fila | ≤ 2 minutos em 90% | ≤ 30 s em 95% |
| Disponibilidade | ≥ 98% no horário comercial | Igual |
| Segurança | Nenhum incidente e nenhum código enviado para fora | Nenhum incidente |
| Custo | Mensal com investimento diluído em 12 meses < R$ 10.000 | Abaixo de R$ 10.000 |
| Auditoria | Falso positivo ≤ 5% | Não existia |

### Por que a espera mudou

A meta de 30 segundos supunha respostas de chat de cerca de 10 segundos. Um **agente** executa várias chamadas por tarefa, que tende a durar minutos, e aqui há poucas vagas. A meta de 2 minutos é **menos exigente** e precisa ser aceita pelos usuários no piloto. Ela é uma proposta, não um resultado.

## Quando concluiremos que é inviável

A configuração será considerada **inviável** se, depois de ajustar o perfil, ocorrer qualquer um destes:

- menos de 7 das 10 tarefas concluídas;
- menos de 2 sessões de 32 mil tokens estáveis;
- espera acima da meta com o grupo piloto;
- impossibilidade de impedir o envio de código para fora;
- custo mensal, com investimento diluído, igual ou maior que o atual.

Inviabilidade é um **resultado válido** do estudo.
