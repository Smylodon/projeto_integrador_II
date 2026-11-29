---
title: "5. Método (BMAD)"
description: A técnica usada para buscar a solução, o conteúdo que a alimentou e a trilha de decisões do grupo.
tags:
  - bmad
  - metodo
---

> [!abstract] O que esta seção responde
> **Como** o grupo chegou à solução e **com base em quê**. A técnica é o **BMAD**; o conteúdo é o conjunto de fontes, estudos e decisões que alimentaram cada etapa.

> [!important] Revisão de 29/11/2026
> O método foi reaplicado após o retorno recebido: ver [[05-metodo/aplicacao-no-projeto#Ciclo de revisão (29/11/2026)|ciclo de revisão e decisões D9 a D16]]. O restante desta página registra o primeiro ciclo.

## Ciclo atual em resumo

| Fase | Documento atual |
| --- | --- |
| Análise | [[01-problema/index\|Problema]] e [[03-escolhas-tecnicas/index\|Escolhas técnicas]] |
| Brief | [[02-solucao/visao-do-produto\|Visão do Produto]] |
| Planejamento | [[02-solucao/requisitos\|Requisitos]] e [[04-planejamento/index\|Priorização e sprints]] |
| Solução | [[02-solucao/arquitetura\|Arquitetura]] e [[02-solucao/custos\|Custos]] |
| Validação | [[02-solucao/criterios-e-conclusao\|Critérios e conclusão]] |

## Como esta seção se liga ao resto

```mermaid
flowchart LR
  C["Contexto<br>empresa e problema"] --> B["1 · BMAD<br>técnica e conteúdo"]
  B --> V["2 · Visão do Produto"]
  V --> R["3 · Requisitos<br>Backlog"]
  B -. fontes e estudos .-> AT["Atividades 1 a 5"]
  AT -. evidências .-> V
  AT -. histórias .-> R
```

| Quero saber... | Vá para |
| --- | --- |
| O que é o BMAD e por que serve a este projeto | [[05-metodo/o-que-e-bmad\|O que é o BMAD]] |
| Como cada fase do BMAD virou um documento do trabalho, e o registro de uso | [[05-metodo/aplicacao-no-projeto\|Aplicação do BMAD no projeto]] |
| De onde veio o problema | [[01-problema/empresa-e-problema\|Caracterização da empresa e do problema]] |
| O que foi decidido e delimitado | [[01-problema/proposta-e-delimitacao\|Proposta e delimitação]] |
| O produto resultante | [[02-solucao/visao-do-produto\|Visão do Produto]] |
| O que o produto deve fazer | [[02-solucao/requisitos\|Requisitos]] |

## A técnica em uma frase

O BMAD organiza o desenvolvimento assistido por IA em **papéis especializados** (analista, gerente de produto, arquiteto, desenvolvedor, testes) e em **fases** que produzem documentos encadeados, da análise do problema até a implementação. Cada documento alimenta o seguinte, o que dá **rastreabilidade** do problema à solução. Detalhes em [[05-metodo/o-que-e-bmad|O que é o BMAD]].

## O conteúdo usado para buscar a solução

Fontes e estudos que sustentam as decisões, e onde aparecem:

| Conteúdo | Para que serviu | Onde aparece |
| --- | --- | --- |
| Descrição do caso (empresa, equipes, faturamento, gasto, hardware) | Definir o problema e o cliente | [[01-problema/empresa-e-problema\|Caracterização da empresa e do problema]] |
| Delimitação do projeto ("IA própria", foco do protótipo) | Manter o escopo viável | [[01-problema/proposta-e-delimitacao\|Proposta e delimitação]] |
| Modelos locais candidatos (tamanhos no Ollama, usos) | Escolher o modelo | [[90-historico/referencias/modelos-candidatos\|Modelos de IA locais candidatos]] |
| Estudo de memória e simulador de custos (20 cenários de memória, 66 verificações de cálculo) | Provar que o modelo cabe na GPU e estimar custo | [[06-equipe/atividade-2-custos-e-instalacao-llm\|Atividade 2: Custo e instalação da LLM]] |
| Roteiro de preparação do servidor (9 etapas, testes de 24 h) | Garantir a plataforma | [[06-equipe/atividade-1-servidor-padrao\|Atividade 1: Servidor padrão]] |
| Estudo de infraestrutura, capacidade, fila e diferenciais | Dimensionar e distribuir a solução | [[06-equipe/atividade-3-infraestrutura-e-distribuicao\|Atividade 3: Infraestrutura e distribuição]] |
| Critérios de avaliação do resultado | Definir como julgar a viabilidade | [[90-historico/referencias/criterios-de-avaliacao\|Critérios de avaliação do resultado]] |
| Licenças do Ollama (MIT) e do Qwen2.5-Coder (Apache 2.0) | Garantir uso comercial | [[06-equipe/atividade-3-infraestrutura-e-distribuicao\|Atividade 3: Infraestrutura e distribuição]] |

## Trilha de decisões (resumo)

| # | Decisão | Alternativa descartada | Registro |
| --- | --- | --- | --- |
| D1 | "IA própria" = modelo já treinado, administrado pela empresa | Treinar uma IA do zero | [[01-problema/proposta-e-delimitacao\|Proposta e delimitação]] |
| D2 | Foco: perguntas, explicações de código e correções | Substituir todas as ferramentas atuais | [[01-problema/proposta-e-delimitacao\|Proposta e delimitação]] |
| D3 | Ollama + Qwen2.5-Coder 14B | Modelos maiores (18 a 19 GB) | [[06-equipe/atividade-2-custos-e-instalacao-llm\|Atividade 2: Custo e instalação da LLM]] |
| D4 | Uma geração por vez, com fila e estados visíveis | Atendimento totalmente paralelo desde o início | [[06-equipe/atividade-2-custos-e-instalacao-llm\|Atividade 2: Custo e instalação da LLM]] |
| D5 | Gateway autenticado; Ollama só em `127.0.0.1` | Expor a API do Ollama na rede | [[06-equipe/atividade-1-servidor-padrao\|Atividade 1: Servidor padrão]] |
| D6 | Implantação em fases (piloto → três equipes → IDE) | Implantação única | [[06-equipe/atividade-3-infraestrutura-e-distribuicao\|Atividade 3: Infraestrutura e distribuição]] |
| D7 | Ferramentas externas mantidas como contingência | Desligar as ferramentas externas | [[06-equipe/atividade-3-infraestrutura-e-distribuicao\|Atividade 3: Infraestrutura e distribuição]] |
| D8 | Requisitos em **Backlog de histórias** | Requisitos tradicionais | [[90-historico/requisitos/index\|Requisitos (primeira versão)]] |

O registro completo, com o mapeamento fase a fase, está em [[05-metodo/aplicacao-no-projeto|Aplicação do BMAD no projeto]].

> [!warning] Sobre o uso real do BMAD
> A técnica foi aplicada **principalmente com o Claude**, e **não há registro dos prompts**. Esta seção mostra **onde cada fase se reflete nos documentos** e como o resultado foi **verificado** (cálculos, fontes e revisão). Ver [[05-metodo/aplicacao-no-projeto#Como a IA foi usada|Como a IA foi usada]].
