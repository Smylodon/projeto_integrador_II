---
title: Modelo, memória e limites
description: Escolha do Qwen3.8-27B, conta de memória, perfis de uso e critérios de aceite do piloto.
tags:
  - revisao
  - modelos
  - capacidade
---

> [!info] Conexões
> Detalha a [[04-solucao-revisada/index|Solução revisada]]. Substitui, como escolha atual, a [[referencias/modelos-candidatos|comparação anterior]]. Dados consultados em **29/11/2026**.

## Por que o Qwen3.8-27B

- Licença **Apache 2.0**, compatível com uso comercial.
- Publicado em agosto de 2026, voltado a tarefas de agente.
- Versão compactada **Q4_K_M com 15,4 GiB**, que cabe nos 24 GB.

| Teste (mais é melhor) | Qwen3.8-27B | Qwen3.6-27B |
| --- | --- | --- |
| Terminal-Bench 2.1 | 73,0 | 63,4 |
| SWE-bench Pro | 61,7 | 53,5 |

> [!warning] Leitura correta
> Números **publicados pelo próprio fabricante**, para o modelo **sem compactação** e em ambiente de teste dele. Não representam o desempenho da versão de 4 bits na máquina da empresa.

O Devstral Small 2 24B (68,0% no SWE-bench Verified e 22,5% no Terminal-Bench 2, segundo a Mistral) também foi considerado. As versões dos testes diferem, então os números não permitem comparação direta com a tabela acima.

Fontes: [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B), [arquivos compactados (Unsloth, terceiro)](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF), [Devstral Small 2](https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512), [Cline](https://github.com/cline/cline), [llama.cpp](https://github.com/ggml-org/llama.cpp), [LiteLLM](https://docs.litellm.ai/docs/proxy/virtual_keys).

## Conta de memória

Premissas do cálculo:

- GPU: **24 GiB**;
- reserva para o executor: **2 GiB** (assumida);
- modelo: **15,4 GiB**;
- sobra para as sessões: **cerca de 6,6 GiB**;
- cada sessão: **64 KiB por token** (16 camadas de atenção completa × 2 × 4 cabeças × 256 × 2 bytes), mais **cerca de 0,15 GiB** de estado das outras 48 camadas.

| Contexto por sessão | Memória por sessão | Sessões simultâneas |
| --- | --- | --- |
| 16 mil | ≈ 1,15 GiB | 5 |
| **32 mil** | **≈ 2,15 GiB** | **3** |
| 64 mil | ≈ 4,15 GiB | 1 |

> [!warning] Estimativa de planejamento
> Calculada a partir da configuração publicada do modelo. O consumo real depende do executor e precisa ser medido. A leitura de imagens, se ativada, usa memória adicional.

## Por que llama-server e não vLLM

| Servidor | Arquivo do modelo em 4 bits | Sobra | Sessões de 32 mil |
| --- | --- | --- | --- |
| **llama.cpp** | 15,4 GiB (GGUF Q4_K_M) | ≈ 6,6 GiB | **3** |
| vLLM | 17,3 a 19,6 GiB (AWQ, versões de terceiros) | ≈ 2,4 a 4,7 GiB | 1 a 2 |

O vLLM é indicado para muitos pedidos simultâneos, mas nesta máquina falta memória para aproveitar essa vantagem. **Com uma GPU maior, a escolha deve ser revista.**

## Perfis de uso

| Perfil | Configuração | Ganha | Perde |
| --- | --- | --- | --- |
| Qualidade | 1 sessão de 64 mil | O agente enxerga mais do projeto | Fila longa |
| **Equilíbrio (adotado)** | **3 sessões de 32 mil** | Atende mais pessoas | Menos contexto por tarefa |
| Volume | 5 sessões de 16 mil | Fila menor | Risco de o agente **não concluir** tarefas por falta de contexto |

## O limite, em números

**Sessão simultânea não é usuário.** As 15 a 18 pessoas têm acesso, mas dividem 3 vagas. A capacidade depende de quanto tempo cada tarefa ocupa uma vaga, o que **ainda não foi medido**. Exemplos hipotéticos:

| Se cada tarefa ocupar a vaga por | Tarefas por hora (3 vagas, máximo teórico) | Por pessoa (15) |
| --- | --- | --- |
| 2 minutos | 90 | 6 por hora |
| 5 minutos | 36 | 2,4 por hora |
| 10 minutos | 18 | 1,2 por hora |

Perto do máximo teórico a fila cresce muito, então o uso confortável fica abaixo desses valores. Dividir a GPU entre 3 sessões também pode deixar cada uma mais lenta.

## Critérios de aceite do piloto

Definidos **antes** do teste (proposta a confirmar):

| Critério | Meta |
| --- | --- |
| Tarefas concluídas pelo agente | Pelo menos **7 de 10** tarefas definidas previamente |
| Espera na fila | Até **2 minutos** em 90% dos pedidos |
| Memória | 3 sessões de 32 mil sem estourar os 24 GB |
| Auditoria | Nenhum texto de código armazenado |

Se não atingir, as saídas são: mudar de perfil, restringir o número de usuários ou ampliar o hardware.
