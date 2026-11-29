---
title: Priorização e estimativa
description: Backlog revisado com MoSCoW, valor de negócio, story points e razão VN/SP.
tags:
  - planejamento
  - priorizacao
---

> [!info] Conexões
> Parte de [[04-planejamento/index|Planejamento]].

## Técnicas

- **MoSCoW:** *Must* (essencial), *Should* (importante), *Could* (desejável), *Won't* (não agora).
- **Planning Poker:** cartas 1, 2, 3, 5, 8, 13, 20, 40 e 100. Cada pessoa escolhe em segredo, as diferenças são discutidas e vota-se de novo.
- **VN/SP:** valor de negócio dividido por story points. Quanto maior, mais valor por esforço.

## Backlog revisado

Descrições completas e critérios de aceitação em [[02-solucao/requisitos|Requisitos]].

| IBL | Tema | Item | MoSCoW | VN | SP | VN/SP | Sprint local | Sprint híbrido |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-12 | Risco | Testar memória e reprocessamento | Must | 400 | 5 | 80 | 1 | 1 |
| R-01 | Plataforma | Servidor com GPU pronto | Must | 400 | 8 | 50 | 1 | 1 |
| R-02 | Modelo | Modelo em execução no llama-server | Must | 400 | 5 | 80 | 1 | 1 |
| R-03 | Acesso | Chave por usuário no gateway | Must | 300 | 5 | 60 | 2 | 2 |
| R-04 | Registro | Registro de uso sem conteúdo | Must | 200 | 3 | 67 | 2 | 2 |
| R-05 | Agente | Agente no VS Code | Must | 400 | 5 | 80 | 2 | 2 |
| R-13 | Blindagem | Agente travado no servidor interno | Must | 400 | 5 | 80 | 2 | 2 |
| R-06 | Fila | Fila e limite de sessões | Must | 300 | 8 | 38 | 3 | 3 |
| R-07 | Validação | Teste de carga e qualidade | Must | 300 | 8 | 38 | 3 | 3 |
| R-14 | Contingência | Plano de parada e backup | Should | 200 | 3 | 67 | 3 | 3 |
| R-08 | Classificador | Especificar e testar o classificador | Must | 200 | 8 | 25 | 4 | 4 |
| R-15 | Auditoria | Implantar a auditoria de uso | Must | 300 | 8 | 38 | 4 | 4 |
| R-09 | Sigilo (híbrido) | Regra de dado sensível por projeto | Must | 300 | 5 | 60 | — | 4 |
| R-10 | Rota (híbrido) | Rota para API externa | Should | 300 | 13 | 23 | — | 5 |
| R-11 | Painel | Painel de uso por equipe | Could | 100 | 8 | 13 | 5 | 5 |

**Won't (nesta etapa):** autocompletar no editor; treinar ou ajustar um modelo próprio.

## Escala de valor de negócio

| VN | Critério |
| --- | --- |
| 400 | Sem o item não há solução, ou há risco crítico |
| 300 | Atende diretamente um pedido recebido |
| 200 | Sustenta a operação |
| 100 | Conveniência |

## Quadro MoSCoW (cenário local)

| Must | Should | Could | Won't |
| --- | --- | --- | --- |
| R-01 a R-08, R-12, R-13, R-15 | R-14 | R-11 | Autocompletar; treino de modelo |

> [!warning] Concentração de Must
> Os itens *Must* somam **68 de 79 pontos (86%)**, acima da referência usual de cerca de 60% do esforço. Há pouca folga para cortes.

## Como a ordem foi definida

1. **Risco:** o teste de memória e reprocessamento (R-12) vem primeiro.
2. **Dependências:** o agente só funciona depois de servidor, modelo e acesso.
3. **MoSCoW:** *Must* antes de *Should* e *Could*.
4. **VN/SP:** desempata itens independentes.

## Definição de pronto

Um item está pronto quando seus critérios de aceitação foram verificados, a evidência foi registrada e a documentação atualizada. **Responsáveis por item:** a definir no planejamento de cada sprint.
