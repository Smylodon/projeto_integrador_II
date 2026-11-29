---
title: Auditoria de uso
description: Como identificar o uso da IA para assuntos alheios ao trabalho sem armazenar o conteúdo.
tags:
  - revisao
  - seguranca
  - auditoria
---

> [!info] Conexões
> Detalha a [[02-solucao/index|Solução revisada]] e complementa a [[06-equipe/atividade-5-seguranca|Segurança]].

## Objetivo

Saber **quem usou** a IA e se o pedido tinha **relação com o trabalho**. Exemplo de uso indevido: pedir uma receita de comida.

## Como funciona

```mermaid
flowchart TB
  P["Pedido escrito<br>pela pessoa"] --> C["Classificador<br>modelo pequeno na CPU"]
  C -->|trabalho| OK["Segue para a fila"]
  C -->|duvidoso| M["Segue, com marcação"]
  C -->|fora| B["Aviso ou bloqueio"]
  C --> L["Registro:<br>usuário, horário, categoria"]
```

- Classifica o **pedido escrito pela pessoa**, e não cada chamada interna do agente.
- **Guarda** usuário, equipe, horário e categoria. **Não guarda o texto**, mantendo a regra anterior.
- Roda na CPU, aproveitando os 128 GB de RAM, para não disputar a memória da GPU. O modelo classificador e o atraso que ele causa ainda precisam ser definidos e medidos.
- O gateway precisa de um **componente próprio** para a classificação; não é um recurso pronto que possamos presumir.

## Reação proposta

Só vale se o classificador atingir **as duas metas**; caso contrário há apenas registro.

| Ocorrência | Ação |
| --- | --- |
| Primeira | Aviso ao usuário |
| Repetida | Pedido bloqueado |
| Recorrente | Relatório à liderança |

## Meta e ativação

Antes de bloquear alguém, o classificador precisa errar em no máximo **5%** dos pedidos de trabalho **e** detectar pelo menos **70%** do uso alheio ([[02-solucao/requisitos|R-08]]). Atingidas as metas, a operação começa **somente com aviso**. O modelo classificador ainda não foi escolhido, e o grupo não mediu se o uso indevido ocorre na empresa: o controle atende a um requisito recebido.

"Não guardar o texto" vale também para logs e para o cache de pedidos do servidor. A base legal, a retenção e a proporcionalidade do monitoramento devem ser definidas com o jurídico.

## Cuidados

- **Falso positivo:** um sistema de receitas pode ser um projeto legítimo. O classificador considera o projeto e o usuário pode contestar.
- **Revisão:** sem o texto armazenado, a contestação depende de a pessoa apresentar o pedido.
- **Transparência e LGPD:** política escrita, comunicada aos funcionários antes do uso, com prazo de retenção definido.
- **Alcance:** controla o uso **desta** ferramenta; não impede o uso de outras em celular ou computador pessoal.
