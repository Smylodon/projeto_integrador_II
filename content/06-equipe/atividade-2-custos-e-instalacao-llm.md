---
title: "Atividade 2: Custo e instalação da LLM"
description: Modelo, memória, roteiro de instalação e custos da solução atual.
tags:
  - atividade
  - custos
  - llm
---

**Responsável pela atividade:** José · **Revisão para a solução atual:** 29/11/2026

> [!info] Sobre esta versão
> Atualiza a entrega para a solução atual. A entrega original está em [[90-historico/atividades/atividade-2-primeira-versao|Atividade 2 (primeira versão)]].

> [!warning] Situação
> Roteiro e cálculos **prontos**; instalação **ainda não executada**; memória **estimada** e desempenho **não medido**.

## Como a solução funciona

Cada desenvolvedor usa, no **VS Code**, um agente que lê o projeto e altera o código, atendido pela máquina da empresa.

```mermaid
flowchart TB
  D["Desenvolvedor<br>VS Code + Cline"] --> G["Gateway<br>chave por usuário, fila e auditoria"]
  G --> S["llama-server<br>só em 127.0.0.1"]
  S --> M["Qwen3.8-27B 4 bits<br>RTX 4090 24 GB"]
```

## Modelo e memória

| Item | Valor |
| --- | --- |
| Modelo | [[03-escolhas-tecnicas/modelo-qwen\|Qwen3.8-27B]], Apache 2.0 |
| Arquivo | `Qwen3.8-27B-UD-Q4_K_M.gguf` (Unsloth), 15,4 GiB |
| Servidor | [[03-escolhas-tecnicas/llama-server\|llama-server]] (llama.cpp, MIT) |
| Sessões | 3 de 32.768 tokens, sem leitura de imagens |
| Memória | 15,4 GiB do modelo + 2 GiB de reserva assumida + 3 × 2,14 GiB |
| Folga | 0,15 GiB: **cabe no limite**; plano com 2 sessões |

Conta completa em [[03-escolhas-tecnicas/memoria-e-limites|Memória e limites]].

## Instalação

Parte do servidor entregue pela [[06-equipe/atividade-1-servidor-padrao|Atividade 1]].

0. **Testar o maior risco primeiro** ([[02-solucao/requisitos|R-12]]), em GPU provisória de 24 GB, enquanto o servidor é preparado. O resultado decide se a escolha se mantém.
1. **Conferir o servidor:** GPU, memória, disco e rede.
2. **Baixar o modelo** para `/srv/ia/modelos` e registrar o SHA-256.
3. **Subir o `llama-server`** em contêiner, com versão fixada.
4. **Instalar o gateway**, com uma chave por usuário e fila.
5. **Configurar o agente** nas estações, apontando só para o gateway, e aplicar a blindagem.
6. **Conferir na máquina da empresa** antes de liberar: memória, sessões e tempo de resposta.

### Configuração de referência do servidor

```yaml
services:
  llama:
    image: ghcr.io/ggml-org/llama.cpp:server-cuda   # fixar a versão testada
    ports:
      - "127.0.0.1:8080:8080"        # só a própria máquina
    volumes:
      - /srv/ia/modelos:/models:ro
      - /srv/ia/chaves:/chaves:ro
    command: >
      -m /models/Qwen3.8-27B-UD-Q4_K_M.gguf
      --alias qwen-codigo
      --host 0.0.0.0 --port 8080
      -ngl all
      -c 98304 -np 3
      --jinja
      --api-key-file /chaves/gateway.txt
      --metrics
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped
```

| Opção | Para quê |
| --- | --- |
| `-c 98304 -np 3` | 98.304 tokens divididos em 3 sessões de 32.768 |
| `-ngl all` | Modelo inteiro na GPU |
| `--jinja` | Chamadas de ferramenta usadas pelo agente |
| `--api-key-file` | Só o gateway, que tem a chave, usa o servidor |
| `--metrics` | Monitoramento |
| `--host 0.0.0.0` | Vale dentro do contêiner; a publicação limita a `127.0.0.1` |

> [!note]
> Exemplo montado a partir da documentação oficial, **não executado**. Para testar o cache em 8 bits: `--cache-type-k q8_0 --cache-type-v q8_0`.

### Agente no VS Code

No Cline, escolher um provedor **compatível com a API da OpenAI**, informar o endereço interno do gateway, a chave individual e o modelo `qwen-codigo`, com contexto de 32.768. A aprovação automática fica desligada.

## Quanto custa

| Despesa mensal | Valor |
| --- | --- |
| Suporte técnico (20 h × R$ 150) | R$ 3.000,00 |
| Reserva de manutenção | R$ 500,00 |
| Monitoramento | R$ 200,00 |
| Energia e refrigeração | R$ 158,40 |
| **Total** | **R$ 3.858,40** |

| Desenvolvimento | Investimento (com base de R$ 6.000) | Retorno | Mensal com investimento em 12 meses |
| --- | --- | --- | --- |
| 160 h | R$ 30.000 | 4,9 meses | R$ 6.358,40 |
| 240 h | R$ 42.000 | 6,8 meses | R$ 7.358,40 |
| 320 h | R$ 54.000 | 8,8 meses | R$ 8.358,40 |

Vale somente com **substituição total** das ferramentas externas (hoje, cerca de R$ 10.000). Horas não estimadas; nobreak, disco e GPU de teste não incluídos. Detalhes em [[02-solucao/custos|Custos]].

## O que mudou

| | Primeira versão | Atual |
| --- | --- | --- |
| Uso | Perguntas em interface própria | Agente no VS Code |
| Modelo | Qwen2.5-Coder 14B | Qwen3.8-27B |
| Servidor | Ollama | llama-server |
| Atendimento | 1 geração por vez | 3 sessões e fila |
| Memória projetada | 12,9 GiB | cerca de 23,8 dos 24 GiB, com a reserva |
| Custo | Local ou híbrido | Somente substituição total |

As 66 verificações do simulador, de 05/10/2026, referem-se à **primeira versão** e não validam estes números.
