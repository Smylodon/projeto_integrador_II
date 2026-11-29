---
title: "O servidor: llama-server"
description: Prós e contras do llama-server para o Qwen3.8-27B em uma RTX 4090.
tags:
  - tecnica
  - infraestrutura
---

> [!info] Conexões
> Parte de [[03-escolhas-tecnicas/index\|Escolhas técnicas]]. O `llama-server` é o servidor do projeto **llama.cpp**. Consultas em **29/11/2026**.

## Prós

| Ponto | Por que importa aqui |
| --- | --- |
| **Formato GGUF compacto** | 15,4 GiB, o que deixa mais memória para sessões |
| **Sessões paralelas** com processamento contínuo (`--parallel`) | Atende várias pessoas na mesma placa |
| **Controle fino** de contexto e cache | Permite escolher os perfis de uso |
| **Cache em 8 bits** opcional | Pode dobrar o contexto; qualidade a testar |
| **Cache de pedidos na RAM** (`--cache-ram`) | Aproveita os 128 GB de RAM |
| **API compatível com a da OpenAI** e modelos de conversa com ferramentas (`--jinja`) | Integra com o agente e o gateway |
| **Chaves de acesso e métricas** | Ajuda a operar e monitorar |
| **Código aberto** (MIT) | Sem custo de licença |

## Contras

| Ponto | Consequência | Como tratar |
| --- | --- | --- |
| **Reprocessamento do pedido** em modelos híbridos | O servidor pode reler toda a conversa a cada passo, aumentando muito a espera do agente | Pontos de retomada, cache na RAM e teste com a versão atual |
| **Menos indicado que o vLLM para muita simultaneidade** | O ganho com mais usuários é limitado | Reavaliar com GPU maior |
| **Contexto repartido entre sessões** | Mais sessões, menos contexto para cada uma | Perfis definidos |
| **Muitas opções e versões frequentes** | Configuração errada ou mudança de comportamento | Fixar a versão e documentar |
| **Sem cota por equipe nem auditoria** | Não resolve o controle de uso | Gateway e [[02-solucao/auditoria-de-uso\|auditoria]] |
| **Mesma base técnica usada pelo Ollama** | Pode parecer pouca mudança | O ganho está no controle direto de sessões e memória |

## O problema do reprocessamento

Modelos com parte da atenção linear guardam um estado que não pode ser "rebobinado" para qualquer ponto. Quando o início do pedido muda, o servidor pode processar tudo de novo. Há registros no projeto:

| Registro | Situação em 29/11/2026 |
| --- | --- |
| [#22746](https://github.com/ggml-org/llama.cpp/issues/22746): Qwen3.6-27B reprocessando o pedido inteiro | Encerrado como resolvido (agosto de 2026) |
| [#21831](https://github.com/ggml-org/llama.cpp/issues/21831): erro semelhante em conversas com várias etapas | Encerrado por inatividade, sem confirmação do erro |
| [#28194](https://github.com/ggml-org/llama.cpp/issues/28194): restauração de sessão sem reaproveitar o cache | Aberto |

> [!warning] Risco principal desta escolha
> Não testamos se o problema ocorre com o Qwen3.8-27B e o agente escolhido. É o **primeiro teste** do piloto: medir o tempo da segunda mensagem em diante.

## Comparação

| Critério | llama-server | vLLM | Ollama |
| --- | --- | --- | --- |
| Arquivo em 4 bits | 15,4 GiB | 17,3 a 19,6 GiB (terceiros) | Também usa GGUF |
| Sessões de 32 mil (estimativa) | 3 | 1 a 2 | Semelhante ao llama-server (mesmo tipo de arquivo); não medido |
| Muitos usuários simultâneos | Intermediário | Ponto forte | Mais simples |
| Controle de memória | Alto | Alto | Menor |
| Facilidade | Média | Média a difícil | Alta |

A saída do Ollama atende a uma **exigência recebida** sobre a primeira versão; não resulta de comparação medida pelo grupo.

## Quando mudar de escolha

- **GPU de 48 GB ou mais:** avaliar o vLLM com a versão de 8 bits do fabricante.
- **Reprocessamento confirmado no teste:** atualizar a versão ou avaliar outro modelo ou servidor.

Fontes: [documentação do llama-server](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md), [llama.cpp](https://github.com/ggml-org/llama.cpp).
