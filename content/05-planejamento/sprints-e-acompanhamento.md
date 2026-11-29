---
title: Sprints e acompanhamento
description: Plano de sprints, quadro Kanban e gráficos burn-down e burn-up planejados.
tags:
  - planejamento
  - scrum
---

> [!info] Conexões
> Parte de [[05-planejamento/index|Planejamento]]. Itens em [[05-planejamento/priorizacao-e-estimativa]].

## Premissas

- Sprints de **2 semanas**.
- Capacidade de **até 21 pontos** por sprint (assumida; a velocidade real só se conhece depois dos primeiros sprints).

## Ciclo Scrum

```mermaid
flowchart LR
  PB["Backlog do produto"] --> PL["Planejamento<br>do sprint"] --> SB["Backlog<br>do sprint"] --> EX["Execução<br>reunião diária"] --> RV["Revisão"] --> RT["Retrospectiva"] --> PL
```

## Plano de sprints

### Local (63 pontos, 3 sprints)

| Sprint | Itens | Pontos | Meta |
| --- | --- | --- | --- |
| 1 | R-01, R-02, R-03, R-04 | 21 | Modelo respondendo com acesso controlado |
| 2 | R-05, R-06, R-07 | 21 | Agente no VS Code, com fila e testado |
| 3 | R-08, R-11 | 21 | Auditoria e painel |

### Híbrido (81 pontos, 4 sprints)

| Sprint | Itens | Pontos |
| --- | --- | --- |
| 1 | R-01, R-02, R-03, R-04 | 21 |
| 2 | R-05, R-06, R-07 | 21 |
| 3 | R-08, R-09 | 18 |
| 4 | R-10, R-11 | 21 |

## Quadro Kanban (situação inicial)

| Backlog do produto | Sprint 1 (a fazer) | Em andamento | Concluído |
| --- | --- | --- | --- |
| R-05, R-06, R-07, R-08, R-11 | R-01, R-02, R-03, R-04 | — | — |

## Burn-down planejado (trabalho restante)

Cenário local:

```mermaid
xychart-beta
  title "Pontos restantes (planejado)"
  x-axis ["Início", "Sprint 1", "Sprint 2", "Sprint 3"]
  y-axis "Pontos" 0 --> 70
  line [63, 42, 21, 0]
```

## Burn-up planejado (trabalho concluído)

```mermaid
xychart-beta
  title "Pontos concluídos x escopo (planejado)"
  x-axis ["Início", "Sprint 1", "Sprint 2", "Sprint 3"]
  y-axis "Pontos" 0 --> 70
  line [63, 63, 63, 63]
  line [0, 21, 42, 63]
```

A linha horizontal é o **escopo** (63 pontos); a linha crescente é o **concluído**.

| Cenário | Restante ao fim de cada sprint |
| --- | --- |
| Local | 63 → 42 → 21 → 0 |
| Híbrido | 81 → 60 → 39 → 21 → 0 |

> [!note]
> Os gráficos mostram **apenas o planejado**. A linha de realizado será acrescentada a cada sprint executado.
