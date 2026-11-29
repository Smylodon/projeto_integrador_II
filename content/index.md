---
title: Projeto Integrador II
description: Hub de IA Local - agente de código na máquina da própria empresa.
tags:
  - indice
---

**UTFPR Francisco Beltrão · Sistemas de Informação · Projeto Integrador II · Prof. Dr. Adair Rohling · Atualizado em 29/11/2026**

## O problema em três pontos

> [!danger] 1 · CUSTO
> **R$ 10 mil por mês** em ferramentas externas de IA, e uma máquina própria parcialmente ociosa.

> [!warning] 2 · SIGILO
> Os clientes incluem **bancos**. Trechos de código **saem da empresa** quando vão para ferramentas externas.

> [!question] 3 · CAPACIDADE E QUALIDADE
> **Uma única GPU** atende **15 a 18 pessoas** com respostas boas o suficiente? **Ainda não se sabe.**

> [!important] O gasto, sem exagero: 1% do faturamento mensal
> R$ 10 mil em R$ 1 milhão por mês. **Não é uma ameaça à empresa.** É uma **oportunidade de otimização**, que traz também **sigilo e controle**.

## Histórico: como o trabalho evoluiu

> [!tip] Primeira versão → retorno → solução atual
> **05/10:** chat no navegador, Ollama, Qwen2.5-Coder 14B.
> **29/11:** agente no VS Code, llama-server, Qwen3.8-27B e auditoria de uso.
>
> **[[90-historico/index|Ver o histórico completo: linha do tempo, antes e depois e todos os registros]]**

## Hub de IA Local

Um **agente de código no VS Code**, que lê o projeto e escreve o código, atendido **somente pela máquina da empresa** (RTX 4090, 24 GB), com **auditoria de uso**.

> [!question] Questão central
> A infraestrutura existente permite oferecer uma solução de IA que atenda às necessidades das equipes, com qualidade e desempenho adequados, a um custo total inferior ao das ferramentas atualmente utilizadas?

> [!warning] Resposta atual: viável sob condições, ainda não comprovado
> Cabem, **no limite** e por estimativa, **3 sessões simultâneas** de 32 mil tokens, com fila. Qualidade, desempenho e economia **não foram medidos**. Ver [[02-solucao/criterios-e-conclusao|Critérios e conclusão]].

## Guia de leitura da entrega

O enunciado é a [[01-problema/empresa-e-problema|Descrição do Cliente]].

| Ordem | Entrega | Onde está |
| --- | --- | --- |
| 1 | Problema e delimitação | [[01-problema/index\|1. Problema]] |
| 2 | Técnica e conteúdo (BMAD) | [[05-metodo/index\|5. Método]] |
| 3 | Visão do Produto | [[02-solucao/visao-do-produto\|Visão do Produto]] |
| 4 | Documento de requisitos | [[02-solucao/requisitos\|Requisitos]] |
| 5 | Escolhas técnicas e limites | [[03-escolhas-tecnicas/index\|3. Escolhas técnicas]] |
| 6 | Priorização, estimativa e acompanhamento | [[04-planejamento/index\|4. Planejamento]] |
| 7 | Custos, riscos e conclusão | [[02-solucao/custos\|Custos]], [[02-solucao/riscos-e-contingencia\|Riscos]], [[02-solucao/criterios-e-conclusao\|Conclusão]] |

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
| [[90-historico/index\|8. Histórico e evolução]] | Linha do tempo, o que mudou e os registros da primeira versão |

## Números

| Indicador | Valor |
| --- | --- |
| Usuários | 15 a 18 desenvolvedores, 3 equipes |
| Gasto atual com IA | ≈ R$ 10.000/mês (1% do faturamento mensal) |
| Modelo | Qwen3.8-27B, 4 bits (15,4 GiB) |
| Planejamento | 15 itens; cenário local com 82 pontos em 5 sprints |
| Custos | R$ 3.858,40 por mês de operação; com substituição total, retorno de 5 a 9 meses ([[02-solucao/custos\|cenários]]) |

**Slides:** <a href="https://smylodon.github.io/projeto_integrador_II/static/slides.html">abrir a apresentação</a>
