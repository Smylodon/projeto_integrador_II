---
title: "Arquitetura da solução (primeira versão)"
description: Componentes do Hub de IA Local e o caminho de um pedido, do desenvolvedor ao modelo.
tags:
  - visao
  - arquitetura
---

> [!danger] Esta página é antiga. Hoje usamos llama-server, não Ollama
> Primeira versão, mantida como registro. A solução atual usa [[03-escolhas-tecnicas/llama-server|llama-server]] com [[03-escolhas-tecnicas/modelo-qwen|Qwen3.8-27B]] e um agente no VS Code: ver [[02-solucao/index|Solução]].

> [!info] Conexões
> Detalha [[90-historico/visao-do-produto/index|Visão do Produto (primeira versão)]]. Origem: [[90-historico/atividades/atividade-3-primeira-versao|Atividade 3: Infraestrutura e distribuição (primeira versão)]] (arquitetura) e [[90-historico/atividades/atividade-1-primeira-versao|Atividade 1: Servidor padrão]] (plataforma). Requisitos de acesso: [[90-historico/requisitos/backlog-do-produto#Épico E1: Acesso e autenticação|E1]].

## Visão geral

O desenvolvedor **nunca fala direto com o modelo**.

```mermaid
flowchart LR
  U["Desenvolvedores<br>3 equipes · 15 a 18 pessoas<br>navegador · IDE · VPN"] -->|HTTPS 443| G["Gateway (nginx)<br>login / token<br>limite por usuário"]
  G --> A["Aplicação<br>chat + fila<br>Na fila → Em processamento → Concluído"]
  A --> O["Ollama · 127.0.0.1:11434<br>Qwen2.5-Coder 14B<br>GPU 24 GB"]
```

## Componentes

| Componente | Função | Responsável |
| --- | --- | --- |
| **Gateway (nginx, HTTPS)** | Login ou token, limite por usuário, registro de metadados | Equipe de LLM / segurança |
| **Aplicação (chat + fila)** | Interface de conversa, fila, estados do pedido | Backend e frontend |
| **Ollama** | Carrega e serve o modelo; só aceita conexões locais | Equipe de LLM |
| **Qwen2.5-Coder 14B** | Modelo de linguagem para código | Equipe de LLM |
| **Servidor Ubuntu + Docker + NVIDIA Toolkit** | Plataforma, GPU em container | Infraestrutura |
| **Prometheus, restic, NUT** | Monitoramento, backup, nobreak | Infraestrutura |

## Caminho de um pedido

```mermaid
sequenceDiagram
  actor Dev as Desenvolvedor
  participant GW as Gateway
  participant App as Aplicação
  participant OL as Ollama
  Dev->>GW: Pedido (HTTPS 443)
  GW->>GW: Autentica e confere limite
  GW->>App: Encaminha
  App->>App: Entra na fila (Na fila)
  App->>OL: Envia quando há vaga (Em processamento)
  OL-->>App: Resposta gerada
  App-->>Dev: Mostra a resposta (Concluído)
```

Regras: **um pedido aberto por usuário**; o gateway e a aplicação **não gravam o conteúdo** do pedido nos logs.

## Decisões de arquitetura

| Decisão | Motivo |
| --- | --- |
| Ollama restrito a `127.0.0.1` | A API não exige senha; acesso só pelo gateway |
| Ollama em container, modelos em `/srv/ia` | Nada no host; reprodutível e fácil de recuperar |
| Uma geração por vez no início | Ponto de partida seguro (12,9 GiB); ampliar com medição |
| IDE só com chat | Autocompletar geraria muitos pedidos por minuto |

Mais em [[05-metodo/aplicacao-no-projeto#Registro de decisões|registro de decisões]].

## Capacidade resumida

| Gerações simultâneas | VRAM estimada | Situação |
| --- | --- | --- |
| 1 | 12,9 GiB | Ponto de partida |
| 2 | 14,4 GiB | Testar no piloto |
| 4 | 17,4 GiB | Alvo para as três equipes |
| 6 | 20,4 GiB | Limite teórico |

Valores para contexto de 8.192 tokens; ver o alerta sobre 16.384 tokens em [[90-historico/atividades/atividade-3-primeira-versao#Capacidade|Capacidade]].
