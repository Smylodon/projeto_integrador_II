---
title: Caracterização da empresa e do problema
description: Quem é a empresa analisada, qual é o cenário atual de uso de IA e qual problema o projeto investiga.
tags:
  - contexto
  - problema
---

> [!info] Onde esta página se encaixa
> Ponto de partida de todo o trabalho. O problema descrito aqui alimenta a [[05-metodo/index|documentação BMAD]], que leva à [[02-solucao/visao-do-produto|Visão do Produto]] e aos [[02-solucao/requisitos|Requisitos]].

> [!note]
> A **Descrição do Cliente** é o enunciado do trabalho. O [[01-problema/empresa-e-problema#Texto original da Descrição do Cliente|texto original]] está no fim desta página; o restante é a nossa organização dele.

## A empresa

Fábrica de software com cerca de **20 anos de mercado**. Desenvolve sistemas sob demanda para outras organizações e, ao final de cada projeto, **entrega o sistema e o código-fonte ao cliente**, que passa a ser responsável pela manutenção.

| Característica | Dado informado |
| --- | --- |
| Modelo de negócio | Fábrica de software (sistemas sob demanda) |
| Clientes | Instituições bancárias, uma universidade, uma empresa do setor de acervos e uma agência de viagens |
| Equipes de desenvolvimento | 3, com cerca de 5 a 6 profissionais cada (15 a 18 pessoas) |
| Faturamento | Cerca de **R$ 1 milhão por mês** |
| Gasto com IA | Cerca de **R$ 10 mil por mês** (ferramentas externas, em uso há aproximadamente 1 ano) |
| Hardware informado (confirmar no levantamento) | Máquina com GPU de alto desempenho (**RTX 4090, 24 GB de VRAM**) e **128 GB de RAM**. **Nobreak** e **disco de dados** não estão garantidos: a compra será definida com o cliente |

## O cenário

Há cerca de um ano as equipes passaram a usar ferramentas de Inteligência Artificial para ganhar produtividade e reduzir custos operacionais. Esse uso hoje representa um gasto recorrente de aproximadamente R$ 10 mil por mês. Como a empresa já possui uma máquina com GPU potente, surgiu o interesse em avaliar uma **solução interna de IA** que aproveite essa infraestrutura e atenda as três equipes.

## O problema

> [!question] Desafio do projeto
> Analisar a **viabilidade técnica e econômica** de uma solução interna de IA, considerando a capacidade do equipamento, a qualidade das respostas, o atendimento a múltiplos usuários e os custos de implantação, operação e manutenção.

O problema tem três dimensões, que reaparecem em todo o projeto:

1. **Custo.** Há uma despesa recorrente com ferramentas externas e uma infraestrutura própria parcialmente ociosa.
2. **Sigilo.** Os clientes incluem bancos. Trechos de código enviados a ferramentas externas saem da rede da empresa (ver [[06-equipe/atividade-5-seguranca|segurança]]).
3. **Capacidade e qualidade.** Não se sabe se uma única GPU atende 15 a 18 pessoas com respostas boas o suficiente (ver [[02-solucao/criterios-e-conclusao|critérios de viabilidade]]).

## Como dimensionar o gasto de forma honesta

R$ 10 mil por mês correspondem a **1% do faturamento mensal** informado. Portanto o argumento do projeto **não** é que essa despesa ameace a empresa. O argumento é que existe uma **oportunidade de otimização** a investigar, com benefícios adicionais de sigilo e controle.

## Texto original da Descrição do Cliente

> A empresa analisada atua há aproximadamente 20 anos no desenvolvimento de software, prestando serviços para outras organizações no modelo de fábrica de software. Seu trabalho consiste no desenvolvimento de sistemas sob demanda, de acordo com as necessidades de cada cliente. Entre os clientes atendidos estão instituições bancárias, uma universidade, uma empresa do setor de acervos e uma agência de viagens.
>
> Atualmente, a empresa possui três equipes de desenvolvimento, compostas por aproximadamente cinco a seis profissionais cada, e apresenta faturamento mensal de cerca de **R$ 1 milhão**. Após a conclusão dos projetos, os sistemas e seus respectivos códigos-fonte são entregues aos clientes, que passam a assumir a responsabilidade pela manutenção e continuidade das soluções.
>
> Há aproximadamente um ano, as equipes passaram a utilizar ferramentas de Inteligência Artificial como apoio às atividades de desenvolvimento, buscando aumentar a produtividade e reduzir os custos operacionais. Entretanto, a utilização dessas ferramentas representa, atualmente, um gasto recorrente de aproximadamente **R$ 10 mil por mês**.
>
> A empresa já dispõe de uma máquina com GPU de alto desempenho, equipada com 24 GB de memória de vídeo — VRAM —, além de 128 GB de memória RAM, cuja configuração exata deverá ser confirmada no levantamento técnico.
>
> Diante desse cenário, surgiu o interesse em avaliar a implantação de uma solução interna de Inteligência Artificial que aproveite a infraestrutura disponível e ofereça suporte às três equipes de desenvolvimento. A proposta busca reduzir a dependência de ferramentas externas e avaliar possibilidades de economia, sem comprometer a produtividade dos profissionais ou a qualidade dos sistemas entregues.
>
> O desafio do projeto consiste em analisar a viabilidade técnica e econômica dessa solução, considerando a capacidade do equipamento, a qualidade das respostas, o atendimento a múltiplos usuários e os custos de implantação, operação e manutenção.

## Próximo passo

Delimitação do que será feito: [[01-problema/proposta-e-delimitacao|Proposta e delimitação]].
