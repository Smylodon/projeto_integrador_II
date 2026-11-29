---
title: Priorização e estimativa
description: Backlog revisado com MoSCoW, valor de negócio, story points e razão VN/SP.
tags:
  - planejamento
  - priorizacao
---

> [!info] Conexões
> Parte de [[05-planejamento/index|Planejamento]].

## Técnicas

- **MoSCoW:** *Must* (essencial), *Should* (importante), *Could* (desejável), *Won't* (não agora).
- **Planning Poker:** cartas 1, 2, 3, 5, 8, 13, 20, 40 e 100. Cada pessoa escolhe em segredo, as diferenças são discutidas e vota-se de novo.
- **VN/SP:** valor de negócio dividido por story points. Quanto maior, mais valor por esforço.

## Backlog revisado

| IBL | Tema | Descrição do item | MoSCoW | VN | SP | VN/SP | Sprint local | Sprint híbrido |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-01 | Plataforma | Como administrador, quero o servidor com GPU pronto, para executar o modelo | Must | 400 | 8 | 50 | 1 | 1 |
| R-02 | Modelo | Como administrador, quero o `llama-server` com o modelo de código, para responder aos pedidos | Must | 400 | 5 | 80 | 1 | 1 |
| R-03 | Acesso | Como administrador, quero uma chave por usuário no gateway, para controlar quem usa | Must | 300 | 5 | 60 | 1 | 1 |
| R-04 | Registro | Como líder, quero registrar o uso sem o conteúdo, para acompanhar | Must | 200 | 3 | 67 | 1 | 1 |
| R-05 | Agente | Como desenvolvedor, quero o agente no VS Code, para ele escrever e alterar o código | Must | 400 | 5 | 80 | 2 | 2 |
| R-06 | Fila | Como desenvolvedor, quero uma fila com limite de sessões, para o serviço não travar | Must | 300 | 8 | 38 | 2 | 2 |
| R-07 | Validação | Como líder, quero testar carga e qualidade, para confirmar a viabilidade | Must | 300 | 8 | 38 | 2 | 2 |
| R-08 | Auditoria | Como líder, quero identificar uso fora do trabalho, para coibir o uso indevido | Must | 300 | 13 | 23 | 3 | 3 |
| R-09 | Sigilo (híbrido) | Como responsável por segurança, quero a regra de dado sensível por projeto, para nada sigiloso sair | Must | 300 | 5 | 60 | — | 3 |
| R-10 | Rota (híbrido) | Como desenvolvedor, quero enviar projetos liberados a uma API externa, para ter mais qualidade | Should | 300 | 13 | 23 | — | 4 |
| R-11 | Painel | Como líder, quero um painel de uso por equipe, para ter visibilidade | Could | 100 | 8 | 13 | 3 | 4 |

**Won't (nesta etapa):** autocompletar no editor; treinar ou ajustar um modelo próprio.

## Quadro MoSCoW (cenário local)

| Must | Should | Could | Won't |
| --- | --- | --- | --- |
| R-01 a R-08 | — | R-11 | Autocompletar; treino de modelo |

> [!warning] Concentração de Must
> No cenário local, os itens *Must* somam **55 de 63 pontos (87%)**, acima da referência usual de cerca de 60% do esforço. Há pouca folga: se algo atrasar, quase não existe item que possa ser cortado.

## Como a ordem foi definida

1. **Dependências:** o agente (R-05) tem VN/SP alto, mas só funciona depois de servidor, modelo e acesso.
2. **MoSCoW:** *Must* antes de *Should* e *Could*.
3. **VN/SP:** desempata itens que podem ser feitos em qualquer ordem.
