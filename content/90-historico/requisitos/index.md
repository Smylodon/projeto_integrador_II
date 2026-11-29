---
title: "Requisitos (primeira versão)"
description: Backlog do Produto em histórias de usuário, requisitos não funcionais e rastreabilidade.
tags:
  - requisitos
  - backlog
---

> [!danger] Esta página é antiga. Hoje usamos llama-server, não Ollama
> Primeira versão, mantida como registro. A solução atual usa [[03-escolhas-tecnicas/llama-server|llama-server]] com [[03-escolhas-tecnicas/modelo-qwen|Qwen3.8-27B]] e um agente no VS Code: ver [[02-solucao/index|Solução]].

> [!abstract] O que esta seção responde
> **O que o sistema deve fazer** e **com que qualidade**, em forma de requisitos iniciais verificáveis.

> [!info] Conexões
> Nasce da [[90-historico/visao-do-produto/index|Visão do Produto]], com apoio da [[05-metodo/index|análise do BMAD]] e dos estudos das [[06-equipe/papeis-e-atividades|atividades 1 a 5]].

## Formato escolhido: Backlog do Produto (histórias)

Há dois formatos usuais: **Backlog do Produto (histórias)** ou **Requisitos Tradicionais**. A escolha foi o **Backlog**, pelos motivos:

1. O **BMAD** é um método ágil que produz épicos e histórias, e o backlog se encaixa direto no fluxo ([[05-metodo/aplicacao-no-projeto|Aplicação do BMAD no projeto]]).
2. O produto será entregue **em fases** (piloto, três equipes, IDE). O backlog permite priorizar e cortar por fase, o que requisitos tradicionais fazem com menos clareza.
3. As histórias carregam **critérios de aceitação**, que viram os testes do piloto.
4. Para não perder o que o backlog costuma deixar de lado, as qualidades do sistema (desempenho, segurança, disponibilidade, custo) foram registradas à parte, como **requisitos não funcionais**.

## Conteúdo da seção

| Página | O que traz |
| --- | --- |
| [[90-historico/requisitos/backlog-do-produto\|Backlog do Produto (histórias de usuário) (primeira versão)]] | 44 histórias em 8 épicos, com prioridade, fase, origem e critérios de aceitação |
| [[90-historico/requisitos/requisitos-nao-funcionais\|Requisitos não funcionais (primeira versão)]] | 21 requisitos de qualidade com meta e verificação |
| [[90-historico/requisitos/rastreabilidade\|Rastreabilidade (primeira versão)]] | Matrizes: épico → origem → critério; histórias por fase |

## Visão rápida dos épicos

```mermaid
flowchart TB
  V["Hub de IA Local"] --> E1["E1 Acesso e autenticação"]
  V --> E2["E2 Chat com a IA"]
  V --> E3["E3 Fila de atendimento"]
  V --> E4["E4 Plataforma e infraestrutura"]
  V --> E5["E5 Segurança e privacidade"]
  V --> E6["E6 Operação e monitoramento"]
  V --> E7["E7 Medição e validação do piloto"]
  V --> E8["E8 Evolução"]
```

| Épico | Link direto |
| --- | --- |
| E1 Acesso e autenticação | [[90-historico/requisitos/backlog-do-produto#Épico E1: Acesso e autenticação\|ver histórias]] |
| E2 Chat com a IA | [[90-historico/requisitos/backlog-do-produto#Épico E2: Chat com a IA\|ver histórias]] |
| E3 Fila de atendimento | [[90-historico/requisitos/backlog-do-produto#Épico E3: Fila de atendimento\|ver histórias]] |
| E4 Plataforma e infraestrutura | [[90-historico/requisitos/backlog-do-produto#Épico E4: Plataforma e infraestrutura\|ver histórias]] |
| E5 Segurança e privacidade | [[90-historico/requisitos/backlog-do-produto#Épico E5: Segurança e privacidade\|ver histórias]] |
| E6 Operação e monitoramento | [[90-historico/requisitos/backlog-do-produto#Épico E6: Operação e monitoramento\|ver histórias]] |
| E7 Medição e validação do piloto | [[90-historico/requisitos/backlog-do-produto#Épico E7: Medição e validação do piloto\|ver histórias]] |
| E8 Evolução | [[90-historico/requisitos/backlog-do-produto#Épico E8: Evolução\|ver histórias]] |

## Como o backlog foi construído

1. Partiu-se da **questão central** e do **foco do protótipo** ([[01-problema/proposta-e-delimitacao|Proposta e delimitação]]).
2. Cada **atividade entregue** foi lida em busca de comportamentos, regras e metas, que viraram histórias e requisitos.
3. As metas numéricas do piloto (30 s, 70%, 98%) viraram **critérios de aceitação**.
4. O que só aparece como ideia de evolução ficou como **Could**, em fases posteriores.

> [!warning] Rascunho a validar
> O backlog é uma **primeira versão**. Histórias com a marca *(proposta do grupo)* e as prioridades devem ser confirmadas por todos antes da entrega.
