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
| Custo | Em 24 meses, menor que o atual na substituição total e na parcial até cerca de 302 h | Horas de desenvolvimento e suporte |
| Sigilo | Atendido pelo desenho | Teste da blindagem (R-13) |

## Critérios de viabilidade

Medidos no piloto: **2 semanas**, uma equipe de 5 a 6 pessoas.

| Critério | Meta | Primeira versão | Se falhar |
| --- | --- | --- | --- |
| Qualidade | ≥ 7 de 10 tarefas **e** no máximo 1 a menos que a ferramenta atual | ≥ 70% de respostas úteis | Inviável |
| Espera na fila | ≤ 2 minutos em 90% | ≤ 30 s em 95% | Inviável após ajuste de perfil |
| Disponibilidade | ≥ 98% do horário comercial do piloto, pelo monitoramento | ≥ 98% | Inviável se persistir após correção |
| Segurança | Nenhum incidente e nenhum código enviado para fora pelo Hub | Nenhum incidente | Inviável |
| Custo | Mensal, com investimento em 24 meses, < R$ 10.000 | < R$ 10.000 | Inviável |
| Auditoria | Falso positivo ≤ 5% **e** detecção ≥ 70% | Não existia | Não elimina; a auditoria não bloqueia |

A regra de qualidade vem da Descrição do Cliente: economizar **sem comprometer a produtividade ou a qualidade**. Dez tarefas são uma amostra pequena; o resultado é indicativo.

### Por que a espera mudou

A meta de 30 segundos supunha respostas de chat de cerca de 10 segundos. Um **agente** executa várias chamadas por tarefa, que tende a durar minutos, e aqui há poucas vagas. A meta de 2 minutos é **menos exigente** e precisa ser aceita pelos usuários no piloto. Ela é uma proposta, não um resultado.

## Quando concluiremos que é inviável

Depois de ajustar o perfil, basta um destes:

- qualidade abaixo da meta;
- menos de 2 sessões de 32 mil tokens estáveis;
- espera ou disponibilidade fora da meta;
- incidente de segurança, ou impossibilidade de impedir o envio de código pelo Hub;
- custo mensal, com investimento em 24 meses, de R$ 10.000 ou mais.

Inviabilidade é um **resultado válido** do estudo. **Substituição parcial** também: ela é viável se cumprir os mesmos critérios.
