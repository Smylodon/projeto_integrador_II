---
title: Arquitetura revisada
description: Desenho da solução 100% local e do cenário híbrido usado como comparação.
tags:
  - revisao
  - arquitetura
---

> [!info] Conexões
> Detalha a [[02-solucao/index|Solução revisada]]. A plataforma continua a da [[06-equipe/atividade-1-servidor-padrao|Atividade 1]].

## Cenário principal: 100% local

```mermaid
flowchart TB
  D["Desenvolvedor<br>VS Code + agente Cline"] -->|HTTPS| G["Gateway<br>chave por usuário<br>limites"]
  G --> F["Fila"]
  F --> S["llama-server<br>só em 127.0.0.1"]
  S --> M["Qwen3.8-27B 4 bits<br>RTX 4090 24 GB"]
  G -.-> A["Auditoria de uso<br>categoria, sem o texto"]
```

| Componente | Função |
| --- | --- |
| **Cline** (extensão do VS Code, Apache 2.0) | Lê o projeto, propõe e aplica alterações, executa comandos com aprovação do desenvolvedor |
| **Gateway** (LiteLLM é o candidato) | Autentica por chave individual, limita o uso e registra |
| **Fila** | Organiza os pedidos acima do número de sessões |
| **llama-server** (llama.cpp) | Executa o modelo com sessões paralelas e API compatível com a da OpenAI |
| **Auditoria** | Classifica o pedido da pessoa: trabalho, duvidoso ou fora |

> [!note] Cuidado com o agente
> O agente **altera arquivos e executa comandos**. Cada alteração e cada comando devem passar pela aprovação do desenvolvedor, e o trabalho deve ficar versionado em Git. O risco de instruções escondidas em arquivos (prompt injection) aumenta em relação ao chat.

## Como garantir que é local

O agente roda na estação do desenvolvedor e pode, em princípio, ser configurado para outros provedores. O desenho exige ([[02-solucao/requisitos|R-13]]):

- provedor fixado no gateway interno;
- bloqueio de saída de rede para provedores externos de IA;
- telemetria desativada e aprovação automática desligada;
- lista de extensões permitidas.

Sem esses controles, **"100% local" não está garantido**.

## Cenário híbrido (apenas comparação)

> [!note]
> Descartado como resultado; mantido para registrar o que foi comparado.


```mermaid
flowchart TB
  D["Desenvolvedor<br>VS Code + agente"] --> G["Gateway"]
  G --> R{"Regra de sigilo"}
  R -->|sigiloso| F["Fila"] --> S["llama-server<br>RTX 4090"]
  R -->|liberado| X["API externa"]
  G -.-> A["Auditoria de uso"]
```

| Critério | Local | Híbrido |
| --- | --- | --- |
| Código sigiloso | Fica na empresa | Fica, **se a regra funcionar** |
| Qualidade | Limitada pela máquina | Melhor nas tarefas liberadas |
| Fila | Maior | Menor |
| Custo mensal | Menor | Maior |
| Principal risco | Não dar conta da demanda | Classificar errado e enviar código sigiloso para fora |

O agente envia trechos do projeto automaticamente. Por isso, no híbrido, a regra de sigilo teria de ser definida **por projeto** (um projeto de banco fica sempre local), e não pela escolha de cada pedido.
