---
title: Aplicação do BMAD no projeto
description: Mapa entre as fases do BMAD e os documentos do trabalho, com registro de decisões e quadro de uso para preencher.
tags:
  - bmad
  - rastreabilidade
---

> [!info] Conexões
> Continua [[05-metodo/o-que-e-bmad|O que é o BMAD]]. Resume em [[05-metodo/index|Método (BMAD)]]. Alimenta [[02-solucao/visao-do-produto|Visão do Produto]] e [[02-solucao/requisitos|Requisitos]].

## Ciclo de revisão (29/11/2026)

O retorno recebido sobre a primeira versão reabriu as fases do método.

```mermaid
flowchart TB
  F["Retorno recebido"] --> A["Análise<br>modelos, servidores, riscos"] --> V["Visão atual"] --> D["Decisões<br>D9 a D17"] --> R["Requisitos<br>R-01 a R-15"] --> P["Plano de sprints"] --> T["Validação<br>no piloto"]
```

| Fase BMAD | Documento atual | Situação |
| --- | --- | --- |
| Análise | [[03-escolhas-tecnicas/index\|Escolhas técnicas]] | Feita, sem testes próprios |
| Brief | [[02-solucao/visao-do-produto\|Visão do Produto]] | Feita |
| Planejamento | [[02-solucao/requisitos\|Requisitos]] | A validar |
| Solução | [[02-solucao/arquitetura\|Arquitetura]], [[02-solucao/custos\|Custos]] | Feita; custos em cenários |
| Priorização | [[04-planejamento/index\|Planejamento]] | Estimativa preliminar |
| Implementação e validação | [[02-solucao/criterios-e-conclusao\|Critérios e conclusão]] | Não iniciada |

| # | Decisão | Motivo | Substitui |
| --- | --- | --- | --- |
| D9 | Agente de código no editor | Escrever e alterar código sem copiar e colar | D2 e o chat no navegador |
| D10 | `llama-server` | Exigência recebida de substituir o Ollama; mais sessões que o vLLM | Ollama (D3, D5) |
| D11 | Qwen3.8-27B em 4 bits | Cabe nos 24 GB | D3 |
| D12 | Cenário principal 100% local | Código permanece na empresa | D7 |
| D13 | Auditoria de uso por categoria | Coibir uso alheio ao trabalho | Registro só de metadados |
| D14 | Critérios revistos para o agente | Tarefas mais longas e poucas vagas | Metas de D6 |
| D15 | Blindagem do agente | Garantir que o uso seja de fato local | — |
| D16 | Testar o maior risco no primeiro sprint | Evitar construir sobre base não comprovada | — |
| D17 | Só substituição total é aprovável, com custo em 12 meses | Sigilo dos clientes; delimitação do grupo, mais estrita que o enunciado | Substituição parcial e híbrido |

A revisão também foi feita com o **Claude** como assistente (pesquisa, cálculos e redação). As fontes estão citadas em [[03-escolhas-tecnicas/index|Escolhas técnicas]] e em [[02-solucao/referencias|Referências]].

## Mapa fase a fase

> [!caution] Primeiro ciclo
> O mapa, o exemplo e as decisões D1 a D8 abaixo são da primeira versão.

| Fase BMAD | Papel | Pergunta | Documento do projeto | Situação |
| --- | --- | --- | --- | --- |
| **Análise** | Analista | Qual é o problema e o contexto? | [[01-problema/empresa-e-problema\|Caracterização da empresa e do problema]] | Pronto |
| **Análise** | Analista | O que será e o que não será feito? | [[01-problema/proposta-e-delimitacao\|Proposta e delimitação]] | Pronto |
| **Análise** | Analista | Que alternativas técnicas existem? | [[90-historico/referencias/modelos-candidatos\|Modelos candidatos (primeira versão)]] | Pronto; modelo adotado justificado ([[90-historico/referencias/modelos-candidatos#Justificativa da escolha\|ver]]) |
| **Análise → Brief** | Analista | Qual é a visão resumida? | [[90-historico/visao-do-produto/index\|Visão do Produto (primeira versão)]] | Pronto |
| **Planejamento** | PM | O que o produto deve fazer? | [[90-historico/requisitos/backlog-do-produto\|Backlog do Produto (histórias de usuário) (primeira versão)]] | Pronto (rascunho a validar) |
| **Planejamento** | PM | Com que qualidade? | [[90-historico/requisitos/requisitos-nao-funcionais\|Requisitos não funcionais (primeira versão)]] | Pronto (rascunho a validar) |
| **Solução** | Arquiteto | Como será construído? | [[90-historico/visao-do-produto/arquitetura-da-solucao\|Arquitetura da solução (primeira versão)]], [[90-historico/atividades/atividade-1-primeira-versao\|Atividade 1: Servidor padrão]], [[90-historico/atividades/atividade-3-primeira-versao\|Atividade 3: Infraestrutura e distribuição (primeira versão)]] | Pronto |
| **Solução** | PO/SM | Em que ordem e com que critérios? | [[90-historico/requisitos/backlog-do-produto\|Backlog do Produto (histórias de usuário) (primeira versão)]] (prioridades e fases) | Pronto |
| **Solução** | Arquiteto | Quanto custa? | [[90-historico/atividades/atividade-2-primeira-versao\|Atividade 2: Custo e instalação (primeira versão)]], [[90-historico/visao-do-produto/analise-economica\|Análise econômica (primeira versão)]] | Pronto |
| **Implementação** | Dev | Servidor e modelo instalados | Atividades 1 e 2 (roteiros) | Roteiros entregues; execução pendente |
| **Implementação** | Dev | Interface, fila, gateway | Histórias E2, E3, E1 | Protótipo ainda sem registro |
| **Validação** | QA | A solução funciona e compensa? | [[90-historico/requisitos/backlog-do-produto#Épico E7: Medição e validação do piloto\|Épico E7]] e [[90-historico/referencias/criterios-de-avaliacao\|Critérios de avaliação do resultado (primeira versão)]] | Depende do piloto |

## Rastreabilidade: do problema à história

> [!danger] Primeira versão: Ollama não é mais usado
> Registro do primeiro ciclo. Hoje: [[03-escolhas-tecnicas/llama-server|llama-server]] e [[03-escolhas-tecnicas/modelo-qwen|Qwen3.8-27B]]; decisões atuais no [[05-metodo/aplicacao-no-projeto#Ciclo de revisão (29/11/2026)|ciclo de revisão]].

Exemplo de cadeia completa:

```mermaid
flowchart TB
  P["Problema<br>código bancário sai da rede"] --> V["Visão<br>IA local sigilosa"]
  V --> D["Decisão D5<br>Ollama só em 127.0.0.1"]
  D --> R["Requisito RNF-04<br>API não acessível na rede"]
  R --> H["História US-21<br>Ollama inacessível pela rede"]
  H --> T["Teste<br>porta 11434 fechada de outra máquina"]
```

## Registro de decisões

> [!danger] Primeira versão: Ollama não é mais usado
> Registro do primeiro ciclo. Hoje: [[03-escolhas-tecnicas/llama-server|llama-server]] e [[03-escolhas-tecnicas/modelo-qwen|Qwen3.8-27B]]; decisões atuais no [[05-metodo/aplicacao-no-projeto#Ciclo de revisão (29/11/2026)|ciclo de revisão]].

| # | Decisão | Motivo | Alternativas | Fonte |
| --- | --- | --- | --- | --- |
| D1 | IA própria = modelo pré-treinado | Treinar do zero é inviável para o prazo e o hardware | Treino próprio | [[01-problema/proposta-e-delimitacao\|Proposta e delimitação]] |
| D2 | Foco em perguntas, explicação e correção | Manter viável; não prometer substituição total | Cobertura completa | [[01-problema/proposta-e-delimitacao\|Proposta e delimitação]] |
| D3 | Qwen2.5-Coder 14B via Ollama | Cabe na GPU de 24 GB com margem (≈ 12,9 GiB), licença Apache 2.0 e qualidade próxima à do 32B (48,4% contra 49,6% no BigCodeBench) | Modelos de 15 a 19 GB | [[90-historico/atividades/atividade-2-primeira-versao\|Atividade 2: Custo e instalação (primeira versão)]] |
| D4 | Fila com uma geração por vez | Atende 15 usuários com previsibilidade | Paralelismo imediato | [[90-historico/atividades/atividade-2-primeira-versao\|Atividade 2: Custo e instalação (primeira versão)]] |
| D5 | Gateway autenticado + Ollama em `127.0.0.1` | A API do Ollama não exige senha | Expor a API | [[90-historico/atividades/atividade-1-primeira-versao\|Atividade 1: Servidor padrão]] |
| D6 | Fases: piloto → 3 equipes → IDE | Reduzir risco e medir antes de ampliar | Implantação única | [[90-historico/atividades/atividade-3-primeira-versao\|Atividade 3: Infraestrutura e distribuição (primeira versão)]] |
| D7 | Externas mantidas como contingência | Servidor único precisa de plano B | Desligar as externas | [[90-historico/atividades/atividade-3-primeira-versao\|Atividade 3: Infraestrutura e distribuição (primeira versão)]] |
| D8 | Backlog de histórias | Combina com BMAD e permite priorizar por fase | Requisitos tradicionais | [[90-historico/requisitos/index\|Requisitos (primeira versão)]] |

## Como a IA foi usada

A técnica foi aplicada **principalmente com o Claude** como assistente, ao longo das fases de análise, planejamento e solução: pesquisa, estruturação dos documentos, cálculos e redação.

> [!warning] Limitação declarada
> **Não há registro dos prompts** usados. Por isso este trabalho **não** apresenta um histórico de conversas como prova do método. O mapa acima foi montado **depois**, a partir dos documentos produzidos, e mostra onde cada fase do BMAD se reflete neles.

### Como a confiabilidade é sustentada mesmo sem o registro de prompts

A saída da IA não foi aceita sem conferência. As evidências estão nos próprios documentos:

| Verificação | Evidência |
| --- | --- |
| Cálculos reproduzíveis | Simulador com 66 verificações e 20 cenários de memória, registrado em 05/10/2026 ([[90-historico/atividades/atividade-2-primeira-versao#Evidências\|Evidências da Atividade 2]]) |
| Fontes citadas | Relatório técnico do Qwen2.5-Coder, documentação do Ollama e da NVIDIA ([[90-historico/referencias/modelos-candidatos#Justificativa da escolha\|justificativa do modelo]]) |
| Revisão humana | A Atividade 3 foi revisada por Vitória; a Atividade 1 teve nova versão (v1.1) com correções |
| Correção de erros da IA | Um rascunho dizia "12% do faturamento anual", mas o faturamento de R$ 1 milhão é mensal e o gasto é **1%**; o texto do site já usa o valor correto |
| Fronteira do que foi medido | Os números de desempenho só valem após o piloto ([[90-historico/referencias/criterios-de-avaliacao\|Critérios de avaliação do resultado (primeira versão)]]) |

### Boa prática para as próximas etapas

Se o grupo continuar com o BMAD, vale **guardar o prompt e a versão do documento gerado** em cada uso relevante, para que a rastreabilidade inclua também o diálogo com a IA, e não só o resultado.
