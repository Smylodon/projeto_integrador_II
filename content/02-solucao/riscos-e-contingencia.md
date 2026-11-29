---
title: Riscos e contingência
description: Riscos da solução atual, tratamento e o que fazer se o servidor parar.
tags:
  - riscos
  - seguranca
---

> [!info] Conexões
> Parte da [[02-solucao/index|Solução]]. Complementa a [[06-equipe/atividade-5-seguranca|Segurança]].

## Riscos

| Risco | Impacto | Tratamento | História |
| --- | --- | --- | --- |
| Servidor reprocessa o pedido a cada passo | Agente lento demais | Testar primeiro; versão, cache ou troca | R-12 |
| Cabem só 2 sessões | Fila maior | Usar o plano de 2 sessões | R-12 |
| 32 mil tokens insuficientes | Tarefas não concluídas | Cache em 8 bits com 64 mil; tarefas menores | R-12, R-07 |
| Qualidade ou produtividade abaixo da meta | Solução não substitui as atuais | Critério de inviabilidade | R-07 |
| Agente apontado para provedor externo | Código sai da empresa | Provedor fixado e saída bloqueada | R-13 |
| Comando perigoso ou instrução escondida em arquivo | Dano ou vazamento | Aprovação obrigatória, Git e privilégio mínimo | R-13 |
| Falso positivo na auditoria | Bloqueio injusto | Começar só com aviso; revisão humana | R-08, R-15 |
| Monitoramento desproporcional | Problema de privacidade | Política, base legal definida com o jurídico, retenção e acesso restrito | R-15 |
| Servidor parado | Equipe sem agente | Plano abaixo | R-14 |

## Contingência mínima

No cenário local, **não há ferramenta externa de reserva**.

1. Alerta automático avisa a infraestrutura e as equipes.
2. Desenvolvimento segue **sem o agente**; o trabalho em andamento está no Git.
3. Recuperação pelo roteiro e backup. Meta proposta: **1 dia útil**, a confirmar no teste de restauração.
4. Prazos críticos não devem depender do agente.
5. Contratar uma ferramenta externa como reserva muda o custo e o sigilo, e exige decisão da empresa.

**Nobreak e disco de dados** continuam não garantidos; sem eles o risco de parada e perda é maior.
