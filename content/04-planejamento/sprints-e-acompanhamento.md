---
title: Sprints e acompanhamento
description: Plano de sprints, quadro Kanban e gráficos burn-down e burn-up planejados.
tags:
  - planejamento
  - scrum
---

> [!info] Conexões
> Parte de [[04-planejamento/index|Planejamento]]. Itens em [[04-planejamento/priorizacao-e-estimativa|Priorização e estimativa]].

## Premissas

- Sprints de **2 semanas**.
- Capacidade de **até 21 pontos** por sprint (assumida; a velocidade real só se conhece depois dos primeiros sprints).

## Ciclo Scrum

```mermaid
flowchart TB
  PB["Backlog do produto"] --> PL["Planejamento<br>do sprint"] --> SB["Backlog<br>do sprint"] --> EX["Execução<br>reunião diária"] --> RV["Revisão"] --> RT["Retrospectiva"] --> PL
```

## Plano de sprints

### Local (82 pontos, 5 sprints)

| Sprint | Itens | Pontos | Meta |
| --- | --- | --- | --- |
| 1 | R-12, R-01 | 13 | Ambiente do teste e maior risco decididos; servidor pronto |
| 2 | R-02, R-03, R-04, R-05 | 18 | Modelo, acesso e agente, só com código de exemplo |
| 3 | R-13, R-06, R-14 | 19 | Blindagem, fila e contingência |
| 4 | R-07, R-08 | 16 | Piloto de validação e classificador testado |
| 5 | R-15, R-11 | 16 | Auditoria e painel |

> [!important] Ponto de decisão
> No **Sprint 1**, o R-12 roda em ambiente provisório (GPU equivalente de 24 GB, alugada ou emprestada), em paralelo à preparação do servidor. Os limites definidos nele decidem se o plano segue. O servidor leva 8 dos cerca de 10 dias úteis do sprint, então o teste não pode esperar por ele.

### Híbrido (100 pontos, 6 sprints)

| Sprint | Itens | Pontos |
| --- | --- | --- |
| 1 | R-12, R-01 | 13 |
| 2 | R-02, R-03, R-04, R-05 | 18 |
| 3 | R-13, R-06, R-14 | 19 |
| 4 | R-07, R-08, R-09 | 21 |
| 5 | R-15, R-10 | 21 |
| 6 | R-11 | 8 |

## Quadro Kanban (situação inicial)

| Backlog do produto | Sprint 1 (a fazer) | Em andamento | Concluído |
| --- | --- | --- | --- |
| R-02 a R-08, R-11, R-13 a R-15 | R-12, R-01 | — | — |

## Burn-down planejado (trabalho restante)

Cenário local:

![[04-planejamento/burn-down.svg]]

## Burn-up planejado (trabalho concluído)

![[04-planejamento/burn-up.svg]]

A linha tracejada é o **escopo** (82 pontos); a linha crescente é o **concluído**.

O agente trabalha **somente com código de exemplo** até a blindagem do Sprint 3.

| Cenário | Restante ao fim de cada sprint |
| --- | --- |
| Local | 82 → 69 → 51 → 32 → 16 → 0 |
| Híbrido | 100 → 87 → 69 → 50 → 29 → 8 → 0 |

> [!note]
> Os gráficos mostram **apenas o planejado**. A linha de realizado será acrescentada a cada sprint executado.
