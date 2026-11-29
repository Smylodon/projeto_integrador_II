---
title: Memória e limites
description: Conta de memória, perfis de uso e critérios de aceite do piloto.
tags:
  - revisao
  - modelos
  - capacidade
---

> [!info] Conexões
> Detalha a [[02-solucao/index|Solução revisada]]. Substitui, como escolha atual, a [[90-historico/referencias/modelos-candidatos|comparação anterior]]. Dados consultados em **29/11/2026**.

## Conta de memória

Premissas do cálculo:

- GPU: **24 GiB**;
- reserva para o executor: **2 GiB** (assumida);
- modelo: **15,4 GiB**;
- sobra para as sessões: **cerca de 6,6 GiB**;
- cada sessão: **64 KiB por token** (16 camadas de atenção completa × 2 × 4 cabeças × 256 × 2 bytes), mais **cerca de 0,15 GiB** de estado das outras 48 camadas.

| Contexto por sessão | Memória por sessão | Sessões simultâneas |
| --- | --- | --- |
| 16 mil | ≈ 1,15 GiB | 5 |
| **32 mil** | **≈ 2,15 GiB** | **3** |
| 64 mil | ≈ 4,15 GiB | 1 |

Origem dos 0,15 GiB: 48 camadas lineares × 48 cabeças × 128 × 128 × 4 bytes = **144 MiB** por sessão, calculado da configuração publicada (estado do cálculo linear; pequenos estados auxiliares não incluídos).

> [!danger] Cabe no limite
> Três sessões de 32 mil usam cerca de **6,42 dos 6,57 GiB** livres: folga de apenas **0,15 GiB**. A reserva de 2 GiB é **assumida**; se o servidor precisar de 0,2 GiB a mais, cabem **2 sessões**. O perfil de 3 sessões de 64 mil com cache em 8 bits tem folga igualmente pequena.

> [!warning] Imagens ficam fora do perfil adotado
> O componente de leitura de imagens publicado pela Unsloth ocupa cerca de **0,86 GiB**. Carregado na GPU, sobram cerca de 5,71 GiB: cabem **2 sessões** de 32 mil, não 3. O perfil de 3 sessões é **sem imagens**; mantê-lo na CPU é uma alternativa a testar.

### Plano com 2 sessões

| Se cada tarefa ocupar a vaga por | Tarefas por hora (máximo teórico) | Por pessoa (15) |
| --- | --- | --- |
| 5 minutos | 24 | 1,6 por hora |
| 10 minutos | 12 | 0,8 por hora |

Também falta medir quanto do contexto as instruções e ferramentas do próprio agente ocupam antes de ler o código.

> [!warning] Estimativa de planejamento
> Calculada a partir da configuração publicada do modelo. O consumo real depende do executor e precisa ser medido. A leitura de imagens, se ativada, usa memória adicional.

### Alavanca a testar: cache compactado

O `llama-server` permite guardar o cache em 8 bits (`--cache-type-k q8_0 --cache-type-v q8_0`), o que reduz **pela metade** a parte de 64 KiB por token.

| Contexto | Memória por sessão | Sessões |
| --- | --- | --- |
| 32 mil | ≈ 1,15 GiB | 5 |
| 64 mil | ≈ 2,15 GiB | 3 |

> [!warning] Não adotado ainda
> O efeito na qualidade das respostas não foi medido. Se o teste aprovar, o perfil passa a **3 sessões de 64 mil**.

## Perfis de uso

| Perfil | Configuração | Ganha | Perde |
| --- | --- | --- | --- |
| Qualidade | 1 sessão de 64 mil | O agente enxerga mais do projeto | Fila longa |
| **Equilíbrio (adotado)** | **3 sessões de 32 mil** | Atende mais pessoas | Menos contexto por tarefa |
| Volume | 5 sessões de 16 mil | Fila menor | Risco de o agente **não concluir** tarefas por falta de contexto |

## O limite, em números

**Sessão simultânea não é usuário.** As 15 a 18 pessoas têm acesso, mas dividem 3 vagas. A capacidade depende de quanto tempo cada tarefa ocupa uma vaga, o que **ainda não foi medido**. Exemplos hipotéticos:

| Se cada tarefa ocupar a vaga por | Tarefas por hora (3 vagas, máximo teórico) | Por pessoa (15) |
| --- | --- | --- |
| 2 minutos | 90 | 6 por hora |
| 5 minutos | 36 | 2,4 por hora |
| 10 minutos | 18 | 1,2 por hora |

Perto do máximo teórico a fila cresce muito, então o uso confortável fica abaixo desses valores. Dividir a GPU entre 3 sessões também pode deixar cada uma mais lenta.

## Critérios de aceite do piloto

Os critérios e a definição de inviabilidade estão em [[02-solucao/criterios-e-conclusao|Critérios e conclusão]].
