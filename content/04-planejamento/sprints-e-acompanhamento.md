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
flowchart LR
  PB["Backlog do produto"] --> PL["Planejamento<br>do sprint"] --> SB["Backlog<br>do sprint"] --> EX["Execução<br>reunião diária"] --> RV["Revisão"] --> RT["Retrospectiva"] --> PL
```

## Plano de sprints

### Local (79 pontos, 5 sprints)

| Sprint | Itens | Pontos | Meta |
| --- | --- | --- | --- |
| 1 | R-12, R-01, R-02 | 18 | Risco testado e modelo respondendo |
| 2 | R-03, R-04, R-05, R-13 | 18 | Agente no VS Code com acesso controlado e blindado |
| 3 | R-06, R-07, R-14 | 19 | Fila, validação e contingência |
| 4 | R-08, R-15 | 16 | Classificador testado e auditoria |
| 5 | R-11 | 8 | Painel |

> [!important] Ponto de decisão
> Ao fim do **Sprint 1**, o resultado do R-12 decide se o plano segue, muda de perfil ou troca a escolha técnica.

### Híbrido (97 pontos, 5 sprints)

| Sprint | Itens | Pontos |
| --- | --- | --- |
| 1 | R-12, R-01, R-02 | 18 |
| 2 | R-03, R-04, R-05, R-13 | 18 |
| 3 | R-06, R-07, R-14 | 19 |
| 4 | R-08, R-15, R-09 | 21 |
| 5 | R-10, R-11 | 21 |

## Quadro Kanban (situação inicial)

| Backlog do produto | Sprint 1 (a fazer) | Em andamento | Concluído |
| --- | --- | --- | --- |
| R-03 a R-08, R-11, R-13 a R-15 | R-12, R-01, R-02 | — | — |

## Burn-down planejado (trabalho restante)

Cenário local:

![[04-planejamento/burn-down.svg]]

## Burn-up planejado (trabalho concluído)

![[04-planejamento/burn-up.svg]]

A linha tracejada é o **escopo** (79 pontos); a linha crescente é o **concluído**.

| Cenário | Restante ao fim de cada sprint |
| --- | --- |
| Local | 79 → 61 → 43 → 24 → 8 → 0 |
| Híbrido | 97 → 79 → 61 → 42 → 21 → 0 |

> [!note]
> Os gráficos mostram **apenas o planejado**. A linha de realizado será acrescentada a cada sprint executado.
