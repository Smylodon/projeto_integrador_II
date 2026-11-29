---
title: "8. Histórico e evolução"
description: Linha do tempo do trabalho, o que mudou após o retorno recebido e todos os registros preservados.
tags:
  - historico
  - evolucao
---

> [!important] Como o trabalho evoluiu
> A primeira versão está **registrada**, marcada como antiga, ao lado do que a substituiu. Alguns documentos de apresentação da primeira entrega não fazem mais parte do site.

## Linha do tempo

> [!note] 1 · 22 a 29/09 · Estudos
> Custos, memória da placa, fila de atendimento e preparação do servidor. Documentos nos [[Anexos/index|Anexos]].

> [!abstract] 2 · 05/10 · Primeira versão
> **Chat no navegador**, Ollama e Qwen2.5-Coder 14B, com Visão do Produto e **44 histórias**.

> [!warning] 3 · Após a primeira entrega · Retorno e nova técnica
> Pedidos: **agente que escreva o código**, opção **melhor que o Ollama**, **modelo melhor** e **controle de uso**.
> Em **16/11**, aula de **priorização, estimativa e acompanhamento**.

> [!success] 4 · 29/11 · Solução atual
> Agente no **VS Code**, **llama-server**, **Qwen3.8-27B**, **auditoria de uso**, backlog priorizado e estimado.

```mermaid
flowchart TB
  A["22 a 29/09<br>Estudos"] --> B["05/10<br>Primeira versão"]
  B --> C["Retorno recebido<br>e aula de 16/11"]
  C --> D["29/11<br>Solução atual"]
```

## Do pedido à resposta

| Pedido ou técnica | O que fizemos | Onde ver |
| --- | --- | --- |
| Agente que escreva código | Cline no VS Code | [[02-solucao/arquitetura\|Arquitetura]] |
| Melhor que o Ollama | llama-server, com prós e contras | [[03-escolhas-tecnicas/llama-server\|llama-server]] |
| Modelo melhor | Qwen3.8-27B, com prós e contras | [[03-escolhas-tecnicas/modelo-qwen\|Modelo]] |
| Controle de uso | Classificação sem guardar o texto | [[02-solucao/auditoria-de-uso\|Auditoria]] |
| Priorização | MoSCoW e razão valor/esforço | [[04-planejamento/priorizacao-e-estimativa\|Priorização]] |
| Estimativa | Story points, a confirmar em Planning Poker | [[04-planejamento/priorizacao-e-estimativa\|Estimativa]] |
| Acompanhamento | Kanban, burn-down e burn-up planejados | [[04-planejamento/sprints-e-acompanhamento\|Acompanhamento]] |

## Antes e depois

| Tema | Primeira versão | Versão atual |
| --- | --- | --- |
| Uso | Chat no navegador | **Agente no VS Code** |
| Modelo | Qwen2.5-Coder 14B | **Qwen3.8-27B** |
| Servidor | Ollama | **llama-server** |
| Atendimento | 1 geração por vez | **3 sessões** e fila |
| Controle | Quem e quando | **Auditoria de uso** |
| Cenários | Local ou híbrido | **Somente local** |
| Requisitos | 44 histórias | **Backlog revisado**, priorizado e estimado |
| Planejamento | Fases | **MoSCoW, story points, sprints e gráficos** |

As razões de cada troca estão na [[05-metodo/index#Trilha de decisões (resumo)|trilha de decisões]].

## Registros da primeira versão

| Assunto | Primeira versão | O que vale hoje |
| --- | --- | --- |
| Visão do Produto | [[90-historico/visao-do-produto/index\|Visão]] | [[02-solucao/visao-do-produto\|Visão atual]] |
| Escopo e fases | [[90-historico/visao-do-produto/escopo-e-fases\|Escopo e fases]] | [[04-planejamento/index\|Planejamento]] |
| Arquitetura | [[90-historico/visao-do-produto/arquitetura-da-solucao\|Arquitetura]] | [[02-solucao/arquitetura\|Arquitetura atual]] |
| Proposta de valor | [[90-historico/visao-do-produto/proposta-de-valor\|Proposta de valor]] | [[02-solucao/visao-do-produto\|Visão atual]] |
| Custos | [[90-historico/visao-do-produto/analise-economica\|Análise econômica]] | [[02-solucao/custos\|Custos]] |
| Requisitos | [[90-historico/requisitos/index\|Visão geral]], [[90-historico/requisitos/backlog-do-produto\|44 histórias]], [[90-historico/requisitos/requisitos-nao-funcionais\|não funcionais]], [[90-historico/requisitos/rastreabilidade\|rastreabilidade]] | [[02-solucao/requisitos\|Requisitos]] |
| Modelos | [[90-historico/referencias/modelos-candidatos\|Candidatos]] | [[03-escolhas-tecnicas/modelo-qwen\|Modelo atual]] |
| Critérios | [[90-historico/referencias/criterios-de-avaliacao\|Critérios]] | [[02-solucao/criterios-e-conclusao\|Critérios atuais]] |
| Atividade 1 | [[90-historico/atividades/atividade-1-primeira-versao\|Servidor]] | [[06-equipe/atividade-1-servidor-padrao\|Servidor atual]] |
| Atividade 2 | [[90-historico/atividades/atividade-2-primeira-versao\|Custo e instalação]] | [[06-equipe/atividade-2-custos-e-instalacao-llm\|Custo e instalação atual]] |
| Atividade 3 | [[90-historico/atividades/atividade-3-primeira-versao\|Infraestrutura]] | [[06-equipe/atividade-3-infraestrutura-e-distribuicao\|Infraestrutura atual]] |
| Atividade 5 | [[90-historico/atividades/atividade-5-primeira-versao\|Segurança]] | [[06-equipe/atividade-5-seguranca\|Segurança atual]] |
