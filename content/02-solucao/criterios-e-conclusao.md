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
| Custo | Menor que o atual em 12 meses, com substituição total, até cerca de 420 a 450 h de desenvolvimento | Horas de desenvolvimento e suporte |
| Sigilo | Atendido pelo desenho | Teste da blindagem (R-13) |

## Critérios de viabilidade

Medidos no piloto: **2 semanas**, uma equipe de 5 a 6 pessoas.

| Critério | Meta | Primeira versão | Se falhar |
| --- | --- | --- | --- |
| Qualidade | ≥ 7 de 10 tarefas **e** no máximo 1 a menos que a ferramenta atual | ≥ 70% de respostas úteis | Inviável |
| Produtividade | Tempo mediano por tarefa no máximo 20% acima do da ferramenta atual | Não existia | Inviável |
| Espera na fila | ≤ 2 minutos em 90% | ≤ 30 s em 95% | Inviável após ajuste de perfil |
| Disponibilidade | ≥ 98% do horário comercial do piloto, pelo monitoramento | ≥ 98% | Inviável se persistir após correção |
| Segurança | Nenhum incidente e nenhum código enviado para fora a partir das estações do Hub (no piloto) e de todas as estações (após a aprovação) | Nenhum incidente | Inviável |
| Custo | Mensal, com investimento em 12 meses, < R$ 10.000 | < R$ 10.000 | Inviável |
| Auditoria | Falso positivo ≤ 5% **e** detecção ≥ 70% | Não existia | Não elimina; a auditoria não bloqueia |

As regras de qualidade e produtividade vêm da [[01-problema/empresa-e-problema#Texto original da Descrição do Cliente|Descrição do Cliente]]: avaliar economia **sem comprometer a produtividade dos profissionais ou a qualidade dos sistemas**. Dez tarefas são uma amostra pequena; o resultado é indicativo.

**Limite da disponibilidade:** em 2 semanas de 8 h por dia útil, 98% permitem cerca de **1,6 h** de parada. Uma falha que consuma a meta de recuperação de 1 dia útil reprova o piloto; a exigência é intencional, porque não há ferramenta de reserva.

**Limite da capacidade:** o piloto tem 5 a 6 pessoas. O atendimento a 15–18 é verificado apenas por **carga simulada** (R-07), que não substitui o uso real.

### Por que a espera mudou

A meta de 30 segundos supunha respostas de chat de cerca de 10 segundos. Um **agente** executa várias chamadas por tarefa, que tende a durar minutos, e aqui há poucas vagas. A meta de 2 minutos é **menos exigente** e precisa ser aceita pelos usuários no piloto. Ela é uma proposta, não um resultado.

## Quando concluiremos que é inviável

Depois de ajustar o perfil, basta um destes:

- qualidade ou produtividade abaixo da meta;
- menos de 2 sessões de 32 mil tokens estáveis;
- espera ou disponibilidade fora da meta;
- incidente de segurança, ou impossibilidade de impedir o envio de código para fora a partir das estações do Hub;
- custo mensal, com investimento em 12 meses, de R$ 10.000 ou mais;
- necessidade de manter ferramentas externas para o trabalho.

Inviabilidade é um **resultado válido** do estudo.

**Transição:** durante o piloto, as ferramentas atuais continuam em uso, em estações separadas das do Hub, e os dois custos se somam. As tarefas de comparação usam código sem dados de clientes. Só com a aprovação os contratos externos são encerrados e o bloqueio é estendido a todas as estações.
