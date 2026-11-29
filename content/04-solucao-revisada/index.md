---
title: "4. Solução revisada: agente de código local"
description: O que mudou após o retorno do professor e qual é a solução atual do grupo.
tags:
  - revisao
  - produto
---

> [!important] Esta é a versão atual
> Revisada em **29/11/2026**. Onde houver diferença em relação às seções [[02-visao-do-produto/index|2]] e [[03-requisitos/index|3]] ou às atividades, **vale o que está aqui**. O conteúdo anterior foi mantido como registro da primeira versão.

## O que o retorno pediu

| Pedido | Antes | Agora |
| --- | --- | --- |
| Um assistente que **escreva o código** no editor | Chat no navegador, com copiar e colar | **Agente no VS Code** (Cline) |
| **Opção melhor que o Ollama** | Ollama | **llama.cpp (`llama-server`)**, com sessões paralelas |
| **Modelo melhor** | Qwen2.5-Coder 14B | **Qwen3.8-27B**, compactado em 4 bits |
| **Controle do uso** fora do trabalho | Registro de quem pediu e quando | **Auditoria de uso** com classificação |

## Em uma frase

Cada desenvolvedor usa, no VS Code, um agente que lê o projeto e altera o código, atendido **somente pela máquina da empresa** (RTX 4090 de 24 GB), com fila e auditoria de uso.

> [!warning] Dá, com estas condições
> - Cerca de **3 sessões simultâneas** com contexto de 32 mil tokens; os demais pedidos **esperam na fila**.
> - Qualidade **inferior** à das ferramentas comerciais de ponta não pode ser descartada.
> - Memória **estimada** e velocidade **ainda não medida**. O piloto é que confirma.

## Páginas

| Página | Conteúdo |
| --- | --- |
| [[04-solucao-revisada/arquitetura\|Arquitetura revisada]] | Desenho local e desenho híbrido para comparação |
| [[04-solucao-revisada/modelo-e-limites\|Modelo, memória e limites]] | Escolha do modelo, memória, perfis e critérios de aceite |
| [[04-solucao-revisada/auditoria-de-uso\|Auditoria de uso]] | Como identificar uso fora do trabalho sem guardar o código |
| [[05-planejamento/index\|Planejamento]] | MoSCoW, estimativas, sprints, Kanban e gráficos |

**Slides da apresentação:** <a href="https://smylodon.github.io/projeto_integrador_II/static/slides.html">abrir no navegador</a>.

## Decisões desta revisão

| # | Decisão | Motivo | Substitui |
| --- | --- | --- | --- |
| D9 | Agente de código no editor (Cline) | Escrever e alterar código sem copiar e colar | Chat no navegador; IDE só na Fase 3 |
| D10 | `llama-server` (llama.cpp) | Com a memória disponível, permite mais sessões que o vLLM | Ollama |
| D11 | Qwen3.8-27B em 4 bits | Cabe nos 24 GB e é a versão mais recente do porte avaliado | D3 |
| D12 | Cenário principal **100% local** | Código permanece na empresa | Cenários local e híbrido em aberto (D7) |
| D13 | Auditoria de uso por categoria | Coibir uso alheio ao trabalho sem armazenar conteúdo | Registro só de metadados |

## O que ficou em aberto

- **Custos:** os valores da [[02-visao-do-produto/analise-economica|análise anterior]] são **referência**. Eles não incluem o desenvolvimento do gateway, da fila e da auditoria, e não foram recalculados para esta solução.
- **Contingência:** no cenário 100% local, uma parada do servidor interrompe o agente. As ferramentas externas, que antes eram a contingência (D7), deixam de fazer parte da solução.
- **Desempenho e qualidade:** dependem do [[04-solucao-revisada/modelo-e-limites#Critérios de aceite do piloto|teste de aceite]].
