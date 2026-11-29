---
title: Equipe, papéis e atividades
description: Papéis de responsabilidade e as cinco atividades do grupo, com responsáveis.
tags:
  - equipe
  - gestao
---

> [!info] Conexões
> Cada atividade abaixo tem uma página própria, e cada uma delas alimentou histórias do [[90-historico/requisitos/index|backlog da primeira versão]]. Os requisitos atuais estão em [[02-solucao/requisitos|Requisitos]].

## Papéis de responsabilidade

> [!note]
> Quadro de papéis definido no início do trabalho. A composição do grupo mudou ao longo da disciplina; os papéis não estão associados a nomes.

Os cargos são **papéis de responsabilidade**: cada integrante responde por uma frente, mas colabora com as demais.

| Nº | Papel no projeto | Principais atividades | Entregas |
| --- | --- | --- | --- |
| 1 | **Líder do projeto e analista de requisitos** | Cronograma e distribuição de tarefas; levantamento de necessidades do cliente; prioridades e limites; consolidar a análise de custos | Descrição do cliente, documento de requisitos, cronograma, acompanhamento, análise econômica |
| 2 | **Responsável por IA e arquitetura** | Comparar modelos; verificar licenças; definir critérios de escolha; desenhar a solução; avaliar qualidade das respostas com o responsável pelos testes | Quadro comparativo dos modelos, arquitetura, justificativa da escolha |
| 3 | **Infraestrutura e segurança** | Confirmar especificações da máquina; preparar o ambiente; configurar o serviço do modelo; acesso e permissões; acompanhar GPU, RAM e processamento; documentar instalação e recuperação | Ambiente configurado, registro de configurações, controles de acesso, manual de instalação |
| 4 | **Desenvolvedor de backend e integrações** | Receber solicitações e falar com o modelo; regras de acesso; erros e indisponibilidade; processamento das solicitações; registros técnicos para testes | Serviço de integração, documentação das interfaces, testes da comunicação |
| 5 | **Desenvolvedor de frontend e UX** | Configuração do agente no editor; estado da fila; mensagens de erro; usabilidade | Configuração padrão do agente e guia de uso |
| 6 | **Analista de testes, qualidade e validação** | Cenários de teste; avaliar respostas com exemplos de programação; medir tempo de resposta e usuários simultâneos; registrar falhas; reunir evidências | Plano de testes, registro de problemas, indicadores, relatório de validação |

**Backend** é a parte que processa as solicitações e conecta o sistema à IA. **Frontend** é a interface usada pelas pessoas.

### Como evitar uma divisão desequilibrada

- **Cada integrante documenta a própria frente**; o líder organiza a versão final.
- Todos participam dos testes de uso e conhecem o funcionamento geral para a apresentação.
- Entregas combinadas: quem pesquisa a IA trabalha com quem configura a infraestrutura; interface com integração; e o responsável pelos testes acompanha o projeto desde o início.

A concentração de atividades em um integrante reflete a mudança na composição do grupo.

## As cinco atividades do grupo

| Nº | Atividade | Responsável | Página | Situação |
| --- | --- | --- | --- | --- |
| 1ª | **Servidor padrão**: configuração e preparação do servidor | Félix | [[06-equipe/atividade-1-servidor-padrao\|Atividade 1: Servidor padrão]] | Entregue (doc. v1.1) |
| 2ª | **Custo e instalação da LLM**: custos e procedimentos de instalação | José | [[06-equipe/atividade-2-custos-e-instalacao-llm\|Atividade 2: Custo e instalação da LLM]] | Entregue |
| 3ª | **Infraestrutura e diferencial (distribuição)** | Félix e Vitória | [[06-equipe/atividade-3-infraestrutura-e-distribuicao\|Atividade 3: Infraestrutura e distribuição]] | Entregue (doc. v1.0) |
| 4ª | **Apresentação do produto** | Félix | [[06-equipe/atividade-4-apresentacao-do-produto\|Atividade 4: Apresentação do produto]] | Slides prontos |
| 5ª | **Segurança**: proteção de dados, controle de acesso, boas práticas | Matheus e Thiago | [[06-equipe/atividade-5-seguranca\|Atividade 5: Segurança]] | Entregue |

## Ordem lógica de dependência

```mermaid
flowchart LR
  A1["1ª Servidor padrão<br>(Félix)"] --> A2["2ª Custo e instalação LLM<br>(José)"]
  A2 --> A3["3ª Infraestrutura e distribuição<br>(Félix e Vitória)"]
  A5["5ª Segurança<br>(Matheus e Thiago)"] -.regras de acesso e logs.-> A3
  A1 --> A5
  A3 --> A4["4ª Apresentação<br>(Félix)"]
  A2 --> A4
```

A 1ª entrega a plataforma sobre a qual a 2ª instala o modelo. A 3ª usa a capacidade e o custo da 2ª para definir distribuição e diferenciais. A 5ª define a política final de acesso e registros que a 3ª deixou em aberto. A 4ª reúne tudo para apresentar.
