---
title: Requisitos
description: Documento de requisitos atual - histórias com critérios de aceitação, requisitos não funcionais e rastreabilidade.
tags:
  - requisitos
  - backlog
---

> [!info] Conexões
> Deriva da [[02-solucao/visao-do-produto|Visão do Produto]]. Priorização em [[04-planejamento/priorizacao-e-estimativa|Priorização e estimativa]]. Substitui o [[90-historico/requisitos/index|backlog da primeira versão]].

Formato: **Backlog do Produto em histórias**, com requisitos não funcionais à parte. *(híbrido)* indica itens que só valem no cenário de comparação.

## Histórias e critérios de aceitação

### R-12: Testar memória e reprocessamento
> Como **líder**, quero testar cedo o maior risco, para não construir sobre uma base que não funciona.

- 3 sessões de 32 mil tokens carregadas, com o uso de memória registrado.
- Tempo da primeira e da segunda mensagem em diante registrado; há reprocessamento completo ou não.
- Tokens consumidos pelo agente **antes de ler o primeiro arquivo** registrados.
- Decisão escrita: manter, mudar de perfil ou trocar a escolha.

### R-01: Servidor com GPU pronto
> Como **administrador**, quero o servidor com a GPU acessível em contêiner, para executar o modelo.

- Checklist da [[06-equipe/atividade-1-servidor-padrao|Atividade 1]] aprovado.

### R-02: Modelo em execução
> Como **administrador**, quero o `llama-server` com o modelo de código, para responder aos pedidos.

- Versão do servidor e arquivo do modelo **fixados** e registrados.
- Acessível apenas pela própria máquina (`127.0.0.1`).

### R-03: Chave por usuário
> Como **administrador**, quero uma chave individual no gateway, para controlar quem usa.

- Pedido sem chave válida é recusado; chave revogada deixa de funcionar.

### R-04: Registro de uso sem conteúdo
> Como **líder**, quero registrar o uso sem o conteúdo, para acompanhar.

- Cada pedido registra usuário, horário e duração.
- Inspeção de logs e do cache do servidor mostra o que é retido; nenhum texto vai para disco.

### R-05: Agente no VS Code
> Como **desenvolvedor**, quero o agente no editor, para ele escrever e alterar o código.

- O agente lê o projeto, propõe alterações e as aplica após aprovação.

### R-13: Blindagem do agente
> Como **responsável por segurança**, quero travar o agente no servidor interno, para o código não sair.

- Estações de trabalho com provedor fixado no gateway interno.
- Saída de rede bloqueada para provedores externos de IA; tentativa gera registro.
- Telemetria do agente desativada e **aprovação automática** de comandos desligada.
- Lista de extensões do editor permitidas.
- Teste: apontar o agente para um provedor externo **falha**.

### R-06: Fila e limite de sessões
> Como **desenvolvedor**, quero uma fila com limite de sessões, para o serviço não travar.

- Pedidos acima das vagas aguardam, com estado visível; há prazo máximo e aviso de falha.

### R-07: Validação de carga e qualidade
> Como **líder**, quero testar carga e qualidade, para decidir a viabilidade.

- 10 tarefas definidas **antes** do teste, a partir de trabalhos reais sem dados de clientes.
- Avaliador que não executou a tarefa julga: concluída ou não.
- As mesmas tarefas são feitas com a ferramenta externa atual, para comparação.
- Resultados registrados contra os [[02-solucao/criterios-e-conclusao|critérios]].

### R-14: Contingência e backup
> Como **administrador**, quero um plano de parada, para a equipe continuar trabalhando.

- Procedimento escrito, backup restaurado em teste e tempo de recuperação medido.

### R-08: Especificar e testar o classificador
> Como **líder**, quero um classificador de uso testado, para não bloquear trabalho legítimo.

- Modelo escolhido e conjunto de exemplos rotulados montado.
- Meta proposta: no máximo **5%** de pedidos de trabalho marcados como "fora".
- Tempo adicional por pedido medido.

### R-15: Implantar a auditoria
> Como **líder**, quero identificar uso fora do trabalho, para coibir o uso indevido.

- Só entra em operação se o R-08 atingir a meta; começa apenas **avisando**.
- Política comunicada aos funcionários antes da ativação, com prazo de retenção definido.
- Há canal de contestação e revisão por uma pessoa.

### R-11: Painel de uso
> Como **líder**, quero um painel por equipe, para ter visibilidade.

- Pedidos e categorias por equipe, sem conteúdo.

### R-09: Regra de dado sensível *(híbrido)*
> Como **responsável por segurança**, quero classificar cada projeto, para nada sigiloso sair.

- Regra escrita por projeto; projeto sem classificação é tratado como sigiloso.

### R-10: Rota para API externa *(híbrido)*
> Como **desenvolvedor**, quero usar uma API externa em projetos liberados, para ter mais qualidade.

- Só projetos liberados saem; cada envio é registrado.

## Requisitos não funcionais

| ID | Categoria | Requisito e meta | Verificado em |
| --- | --- | --- | --- |
| N-01 | Desempenho | Espera na fila de até 2 minutos em 90% dos pedidos | R-07 |
| N-02 | Capacidade | 15 a 18 pessoas com acesso; 3 sessões de 32 mil (plano com 2) | R-12, R-07 |
| N-03 | Qualidade | Pelo menos 70% das tarefas concluídas (7 de 10) | R-07 |
| N-04 | Disponibilidade | Pelo menos 98% no horário comercial | R-07, R-14 |
| N-05 | Sigilo | Nenhum envio de código a provedor externo no cenário local | R-13 |
| N-06 | Segurança | Nenhum incidente no piloto; comandos só com aprovação | R-13 |
| N-07 | Privacidade | Texto dos pedidos não armazenado em disco | R-04 |
| N-08 | Auditoria | Falso positivo de até 5% | R-08 |
| N-09 | Custo | Custo mensal total, com desenvolvimento diluído em 12 meses, abaixo de R$ 10.000 | [[02-solucao/custos]] |
| N-10 | Licença | Componentes com licença que permita uso comercial | R-02 |
| N-11 | Manutenção | Versões fixadas e instalação documentada | R-02, R-14 |

## Rastreabilidade

| Necessidade | Histórias | Requisitos | Como se comprova |
| --- | --- | --- | --- |
| Agente que escreve código | R-02, R-05 | N-03 | 10 tarefas |
| Solução melhor que a anterior | R-12, R-07 | N-01, N-02 | Medição no piloto |
| Código dentro da empresa | R-13, R-04 | N-05, N-07 | Teste de envio externo e inspeção |
| Controle de uso | R-03, R-08, R-15, R-11 | N-08 | Conjunto rotulado |
| Continuidade | R-14 | N-04 | Restauração testada |
| Custo menor que o atual | R-07 | N-09 | Custo real do piloto |
