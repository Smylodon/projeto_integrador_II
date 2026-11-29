---
title: "Atividade 3: Infraestrutura e distribuição"
description: Infraestrutura, distribuição aos desenvolvedores, capacidade, diferenciais e limitações da solução atual.
tags:
  - atividade
  - infraestrutura
  - distribuicao
---

**Responsáveis pela atividade:** Vitória e Félix · **Revisão para a solução atual:** 29/11/2026

> [!info] Sobre esta versão
> Atualiza a entrega para a solução atual. A entrega original está em [[90-historico/atividades/atividade-3-primeira-versao|Atividade 3 (primeira versão)]].

> [!warning] Situação
> Desenho **pronto**; implantação **ainda não executada**; capacidade **estimada**.

## Resumo

| Pergunta | Resposta curta |
| --- | --- |
| **Infraestrutura** | A máquina informada (24 GB de VRAM, 128 GB de RAM) comporta o Qwen3.8-27B **no limite**, por estimativa. Nobreak e disco de dados a definir com o cliente. |
| **Distribuição** | Agente no VS Code de cada desenvolvedor, sempre através de um gateway. Piloto com uma equipe antes das demais. |
| **Diferencial** | Código dentro da empresa, controle de acesso e auditoria de uso. |
| **Principal risco** | Fila, reprocessamento do pedido pelo servidor e servidor único. |

## Arquitetura

```mermaid
flowchart TB
  U["Desenvolvedores<br>VS Code + Cline<br>rede interna ou VPN"] -->|HTTPS 443| G["Gateway<br>chave por usuário, fila, registro"]
  G --> S["llama-server · 127.0.0.1:8080<br>Qwen3.8-27B · GPU 24 GB"]
  G -.-> A["Auditoria de uso<br>categoria, sem o texto"]
```

## Infraestrutura necessária

### Hardware

| Item | Situação | Por que é necessário |
| --- | --- | --- |
| GPU com 24 GB de VRAM | Informada; confirmar | Executa o modelo (15,4 GiB) e as sessões |
| 128 GB de RAM | Informada; confirmar | Cache de pedidos do servidor e classificador de uso na CPU |
| Disco NVMe (≥ 500 GB; 1 TB recomendado) | **Compra a definir com o cliente** | Modelo, imagens e backups |
| Nobreak senoidal (1.200 W reais) | **Compra a definir com o cliente** | O sistema passa de 800 W no pico |
| Rede cabeada gigabit e refrigeração | Confirmar | Uso contínuo |
| GPU provisória de 24 GB | Alugar ou emprestar | Teste do maior risco no Sprint 1 |

### Software

| Componente | Função | Licença |
| --- | --- | --- |
| Ubuntu Server 24.04, Docker, NVIDIA Container Toolkit | Plataforma | Código aberto |
| llama.cpp (`llama-server`) | Executa o modelo | MIT |
| Qwen3.8-27B | Modelo | Apache 2.0 |
| Cline | Agente no VS Code | Apache 2.0 |
| LiteLLM (candidato) | Gateway com chaves | A conferir, incluindo recursos pagos |
| Prometheus, restic, NUT | Monitoramento, backup, nobreak | Código aberto |

### Capacidade

| Sessões | Contexto | Situação |
| --- | --- | --- |
| **3** | 32 mil | Perfil adotado; folga de 0,15 GiB; sem imagens |
| 2 | 32 mil | Plano alternativo |
| 1 | 64 mil | Perfil de qualidade |
| 3 | 64 mil | Só com cache em 8 bits, **a testar** |

Conta completa em [[03-escolhas-tecnicas/memoria-e-limites|Memória e limites]].

### Espera

As 15 a 18 pessoas **dividem as vagas**. A duração de uma tarefa ainda não foi medida; os valores são hipóteses, no máximo teórico.

| Duração da tarefa | Tarefas por hora, 3 vagas | Tarefas por hora, 2 vagas |
| --- | --- | --- |
| 5 minutos | 36 | 24 |
| 10 minutos | 18 | 12 |

## Distribuição

### Canais

| Canal | Como funciona |
| --- | --- |
| **VS Code** | Extensão Cline apontando para o gateway, com chave individual; sem autocompletar |
| **VPN** | Mesmo endereço interno, para trabalho remoto; o servidor não fica exposto na internet |

### Regras de acesso

- **Quem:** integrantes das três equipes, com chave individual.
- **Por onde:** rede interna ou VPN, pela porta 443 do gateway. A porta 8080 do servidor não é acessível pela rede.
- **Quanto:** uma sessão aberta por usuário; as demais aguardam na fila.
- **O que fica registrado:** usuário, equipe, horário, duração e categoria. **O texto não é guardado.**
- **Agente:** provedor fixado, saída para IA externa bloqueada e aprovação de cada alteração e comando.
- **Desligamento:** chave revogada.

### Implantação

| Sprint | O que acontece |
| --- | --- |
| 1 | Teste de risco em ambiente provisório e preparação do servidor |
| 2 | Modelo, acesso e agente, só com código de exemplo |
| 3 | Blindagem, fila e contingência |
| 4 | Piloto de validação com uma equipe |
| 5 | Auditoria e painel |

Detalhe em [[04-planejamento/sprints-e-acompanhamento|Sprints e acompanhamento]]. A extensão às três equipes e o encerramento dos contratos externos só ocorrem se os [[02-solucao/criterios-e-conclusao|critérios]] forem atendidos.

### Continuidade

Se o servidor parar, um alerta avisa a infraestrutura e as equipes, e o trabalho segue **sem o agente**: não há ferramenta externa de reserva. Recuperação por backup, com meta proposta de 1 dia útil.

## Diferenciais

| Critério | Ferramentas externas (hoje) | Hub local (proposta) |
| --- | --- | --- |
| **Sigilo** | Código enviado a terceiros | **Fica na empresa**, com a blindagem aplicada |
| **Custo mensal** | cerca de R$ 10.000 | R$ 3.858,40 de operação, mais o investimento |
| **Controle de uso** | Depende do fornecedor | Chave por usuário e auditoria |
| **Controle do modelo** | Fornecedor muda | A empresa escolhe modelo e versão |
| **Internet** | Depende | Funciona na rede interna |

### Limitações e tratamento

- **Modelo menor que os comerciais:** qualidade e produtividade comparadas no piloto.
- **Poucas vagas:** fila visível e perfis de uso.
- **Reprocessamento em modelos híbridos:** primeiro teste do projeto.
- **Servidor único:** plano de contingência.

## Premissas a validar

| Premissa | Meta | Como será medida |
| --- | --- | --- |
| Sessões estáveis | Pelo menos 2; alvo de 3 | Memória durante o teste |
| Resposta da segunda mensagem em diante | Começa em até 30 s | Teste de risco |
| Espera na fila | Até 2 minutos em 90% | Gateway |
| Qualidade | 7 de 10 e no máximo 1 a menos que a ferramenta atual | Tarefas do piloto |
| Disponibilidade | 98% no horário comercial | Monitoramento |

## Anexo

*Infraestrutura e Distribuição da Solução de IA – v1.0 (6 páginas)*, em [[Anexos/index|Anexos]]. O PDF é o documento **anterior à revisão**; onde divergir, vale esta página.
