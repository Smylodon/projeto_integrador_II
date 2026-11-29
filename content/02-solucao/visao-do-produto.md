---
title: Visão do Produto
description: Visão atual do Hub de IA Local - para quem é, o que entrega, escopo e limites.
tags:
  - produto
  - visao
---

> [!info] Conexões
> Parte da [[02-solucao/index|Solução]]. Origem: [[01-problema/proposta-e-delimitacao|Proposta e delimitação]]. Desdobra-se nos [[02-solucao/requisitos|Requisitos]].

## Declaração de visão

> **Para** fábricas de software que entregam sistemas a bancos, universidades e outras instituições que exigem confidencialidade, **cujos** desenvolvedores precisam de um assistente que escreva código sem enviar o projeto para fora, **o Hub de IA Local é** um agente de código no editor, atendido pela máquina da própria empresa, **que** lê o projeto, propõe e aplica alterações com aprovação do desenvolvedor e registra o uso. **Diferentemente** das ferramentas externas por assinatura, o código **permanece na empresa** e a empresa **controla** modelo, versão, acesso e finalidade do uso.

## Para quem é

| Perfil | Necessidade | O que o produto oferece |
| --- | --- | --- |
| **Desenvolvedor** (15 a 18 pessoas, 3 equipes) | Escrever, corrigir e testar código no editor | Agente no VS Code, sem copiar e colar |
| **Liderança** | Saber quem usa e para quê | Registro por usuário e auditoria de uso |
| **Infraestrutura e segurança** | Operar com previsibilidade e sem vazamento | Acesso por chave, saída de rede restrita e plano de contingência |
| **Clientes finais** | Confidencialidade do código | Processamento na rede interna |

## O que entrega

1. Agente no editor, que altera arquivos e executa comandos **com aprovação**.
2. Modelo executado na empresa ([[03-escolhas-tecnicas/modelo-qwen|Qwen3.8-27B]] no [[03-escolhas-tecnicas/llama-server|llama-server]]).
3. Acesso individual, fila e limite de sessões.
4. [[02-solucao/auditoria-de-uso|Auditoria de uso]] sem armazenar o texto dos pedidos.

## Escopo

| Dentro | Fora (nesta etapa) |
| --- | --- |
| Agente no VS Code | Autocompletar durante a digitação |
| Execução 100% local, substituindo as ferramentas externas | Substituição parcial e híbrido (descartados como resultado) |
| Fila e controle de acesso | Treinar ou ajustar um modelo |
| Auditoria de uso por categoria | Indexar o acervo de 20 anos |
| Teste de viabilidade no piloto | Compra de GPU |

## Limites assumidos

- Poucas sessões simultâneas: as pessoas **dividem vagas** e esperam na fila.
- Qualidade da versão compactada **ainda não medida**.
- Uma parada do servidor interrompe o agente ([[02-solucao/riscos-e-contingencia|contingência]]).

## Como saberemos se deu certo

Pelos [[02-solucao/criterios-e-conclusao|critérios de viabilidade]], definidos antes do piloto.
