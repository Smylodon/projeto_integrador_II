---
title: Projeto Integrador II
description: Hub de IA Local - agente de código na máquina da própria empresa.
tags:
  - indice
---

**Sistemas de Informação · Projeto Integrador II · Atualizado em 29/11/2026**

## Hub de IA Local

Um **agente de código no VS Code**, que lê o projeto e escreve o código, atendido **somente pela máquina da empresa** (RTX 4090, 24 GB), com **auditoria de uso**.

> [!question] Questão central
> A infraestrutura existente permite oferecer uma solução de IA que atenda às necessidades das equipes, com qualidade e desempenho adequados, a um custo total inferior ao das ferramentas atualmente utilizadas?

> [!warning] Dá, com estas condições
> Cerca de **3 sessões simultâneas** de 32 mil tokens, com **fila**. Memória estimada; velocidade e qualidade ainda **não medidas**.

## Percurso

```mermaid
flowchart LR
  P["1 · Problema"] --> S["2 · Solução"] --> T["3 · Escolhas<br>técnicas"] --> L["4 · Planejamento"]
```

| Seção | O que responde |
| --- | --- |
| [[01-problema/index\|1. Problema]] | Quem é a empresa e o que se quer resolver |
| [[02-solucao/index\|2. Solução]] | O que propomos, arquitetura e auditoria de uso |
| [[03-escolhas-tecnicas/index\|3. Escolhas técnicas]] | Prós, contras e limites do modelo e do llama-server |
| [[04-planejamento/index\|4. Planejamento]] | MoSCoW, estimativas, sprints, Kanban e gráficos |
| [[05-metodo/index\|5. Método (BMAD)]] | Como o grupo chegou à solução |
| [[06-equipe/index\|6. Equipe e atividades]] | Quem fez o quê |
| [[Anexos/index\|7. Anexos]] | Documentos e slides |
| [[90-historico/index\|8. Histórico]] | Primeira versão: visão do produto e 44 histórias |

## Números

| Indicador | Valor |
| --- | --- |
| Usuários | 15 a 18 desenvolvedores, 3 equipes |
| Gasto atual com IA | ≈ R$ 10.000/mês (1% do faturamento mensal) |
| Modelo | Qwen3.8-27B, 4 bits (15,4 GiB) |
| Planejamento | 11 itens; cenário local com 63 pontos em 3 sprints |
| Custos | A recalcular; os da [[90-historico/visao-do-produto/analise-economica\|primeira versão]] são referência |

**Slides:** <a href="https://smylodon.github.io/projeto_integrador_II/static/slides.html">abrir a apresentação</a>
