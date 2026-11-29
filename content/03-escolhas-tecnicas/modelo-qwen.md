---
title: "O modelo: Qwen3.8-27B"
description: Prós e contras do Qwen3.8-27B para um agente de código em uma RTX 4090.
tags:
  - tecnica
  - modelos
---

> [!info] Conexões
> Parte de [[03-escolhas-tecnicas/index\|Escolhas técnicas]]. Consultas em **29/11/2026**.

## Ficha

| Item | Valor |
| --- | --- |
| Fabricante | Qwen (Alibaba) |
| Publicação | Agosto de 2026 |
| Licença | Apache 2.0 |
| Tamanho | 27 bilhões de parâmetros |
| Contexto nativo | 262.144 tokens |
| Versão usada | GGUF `UD-Q4_K_M` (4 bits), 15,4 GiB, preparada pela Unsloth |

## Prós

| Ponto | Por que importa aqui |
| --- | --- |
| **Licença Apache 2.0** | Permite uso comercial |
| **Voltado a agentes** | É o tipo de tarefa pedida: ler o projeto e alterar código |
| **Cabe em 24 GB** em 4 bits | Sobram cerca de 6,6 GiB para as sessões |
| **Atenção híbrida** (16 camadas completas e 48 lineares) | Cada token de contexto ocupa pouca memória (≈ 64 KiB) |
| **Raciocínio ajustável** | Pode ser reduzido ou desligado por pedido |
| **Lê imagens** | Útil para telas e diagramas; fora do perfil de 3 sessões (cerca de 0,86 GiB a mais) |
| **Evolução sobre o 3.6** | Terminal-Bench 2.1: 73,0 contra 63,4; SWE-bench Pro: 61,7 contra 53,5 |

## Contras

| Ponto | Consequência | Como tratar |
| --- | --- | --- |
| **Testes feitos pelo fabricante**, sem compactação | Não provam o resultado na nossa máquina | Teste com tarefas da empresa |
| **Testes com contexto muito maior** (256 mil em avaliações citadas pelo fabricante) | Com **32 mil** o desempenho tende a ser menor | Testar 64 mil com cache em 8 bits |
| **Raciocínio ligado e preservado por padrão** | Consome o contexto rapidamente | Ajustar o esforço; o fabricante alerta que reduzir pode gerar mais falhas |
| **Fabricante recomenda saídas muito longas** para tarefas de agente | Incompatível com 32 mil por sessão | Dividir as tarefas em partes menores |
| **Compactação em 4 bits por terceiro** | Perda de qualidade não medida | Fixar a versão do arquivo e comparar no piloto |
| **Modelo recente** | Ferramentas ainda podem ter falhas | Fixar versões |
| **Arquitetura híbrida** | Ver o [[03-escolhas-tecnicas/llama-server\|reprocessamento no llama-server]] | Teste específico |
| **Origem do fornecedor** | Clientes como bancos podem exigir aprovação, mesmo rodando localmente | Verificar contratos |

## Alternativas

| Modelo | A favor | Contra |
| --- | --- | --- |
| Qwen3.6-27B | Mais tempo de uso; porte semelhante | Resultados menores nos testes do fabricante |
| Devstral Small 2 24B | Feito para código; Apache 2.0 | 68,0% no SWE-bench Verified e 22,5% no Terminal-Bench 2, segundo a Mistral (testes não diretamente comparáveis com os acima) |
| Qwen2.5-Coder 14B (anterior) | Leve | Proposta recusada; geração anterior |

Fontes: [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B), [arquivos GGUF](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF), [Devstral Small 2](https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512).
