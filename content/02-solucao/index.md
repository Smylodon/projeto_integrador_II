---
title: "2. Solução"
description: O que mudou após o retorno do professor e qual é a solução atual do grupo.
tags:
  - revisao
  - produto
---

> [!important] Esta é a versão atual
> Revisada em **29/11/2026**. Onde houver diferença em relação às páginas do [[90-historico/index|Histórico]] ou às atividades, **vale o que está aqui**. O conteúdo anterior foi mantido como registro da primeira versão.

## O que o retorno pediu

| Pedido | Antes | Agora |
| --- | --- | --- |
| Um assistente que **escreva o código** no editor | Chat no navegador, com copiar e colar | **Agente no VS Code** (Cline) |
| **Opção melhor que o Ollama** | Ollama | **llama.cpp (`llama-server`)**, com sessões paralelas |
| **Modelo melhor** | Qwen2.5-Coder 14B | **Qwen3.8-27B**, compactado em 4 bits |
| **Controle do uso** fora do trabalho | Registro de quem pediu e quando | **Auditoria de uso** com classificação |

## Em uma frase

Cada desenvolvedor usa, no VS Code, um agente que lê o projeto e altera o código, atendido **somente pela máquina da empresa** (RTX 4090 de 24 GB), com fila e auditoria de uso.

> [!warning] Viável sob condições, ainda não comprovado
> - Cerca de **3 sessões simultâneas** com contexto de 32 mil tokens, **no limite da memória** (plano com 2); os demais pedidos **esperam na fila**.
> - Qualidade **inferior** à das ferramentas comerciais de ponta não pode ser descartada.
> - Memória **estimada** e velocidade **ainda não medida**. O piloto é que confirma.

## Páginas

| Página | Conteúdo |
| --- | --- |
| [[02-solucao/visao-do-produto\|Visão do Produto]] | Declaração de visão, público e escopo |
| [[02-solucao/requisitos\|Requisitos]] | Histórias, critérios de aceitação, requisitos não funcionais e rastreabilidade |
| [[02-solucao/custos\|Custos]] | Cenários de custo e retorno |
| [[02-solucao/riscos-e-contingencia\|Riscos e contingência]] | O que pode dar errado e o que fazer |
| [[02-solucao/criterios-e-conclusao\|Critérios e conclusão]] | Resposta à questão central |
| [[02-solucao/referencias\|Referências]] | Fontes consultadas |
| [[02-solucao/arquitetura\|Arquitetura revisada]] | Desenho local e desenho híbrido para comparação |
| [[03-escolhas-tecnicas/index\|Escolhas técnicas]] | Prós e contras do modelo e do llama-server |
| [[03-escolhas-tecnicas/memoria-e-limites\|Memória e limites]] | Conta de memória, perfis, fila e critérios de aceite |
| [[02-solucao/auditoria-de-uso\|Auditoria de uso]] | Como identificar uso fora do trabalho sem guardar o código |
| [[04-planejamento/index\|Planejamento]] | MoSCoW, estimativas, sprints, Kanban e gráficos |

**Slides da apresentação:** <a href="https://smylodon.github.io/projeto_integrador_II/static/slides.html">abrir no navegador</a>.

## Decisões e situação

As decisões D9 a D17 estão no [[05-metodo/aplicacao-no-projeto#Ciclo de revisão (29/11/2026)|ciclo de revisão]]. A resposta atual à questão central está em [[02-solucao/criterios-e-conclusao|Critérios e conclusão]]: **viável sob condições, ainda não comprovado**.
