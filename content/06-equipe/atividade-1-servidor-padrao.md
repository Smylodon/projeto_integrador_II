---
title: "Atividade 1: Servidor padrão"
description: Roteiro em 9 etapas para transformar a máquina da empresa em um servidor Ubuntu seguro com GPU em containers.
tags:
  - atividade
  - infraestrutura
---

**Responsável:** Félix · **Revisão para a solução atual:** 29/11/2026 · **Documento-base:** v1.1 (17 páginas)

> [!info] Sobre esta versão
> O roteiro do servidor continua o mesmo; muda o que roda sobre ele. A entrega original está em [[90-historico/atividades/atividade-1-primeira-versao|Atividade 1 (primeira versão)]].

> [!success] Roteiro pronto · execução pendente
> Roteiro completo para transformar a máquina (GPU de 24 GB + 128 GB de RAM) em um servidor **Ubuntu seguro**, com GPU utilizável em containers, pronto para a equipe de LLM instalar a IA.

> [!info] Conexões
> Fornece a plataforma para a [[06-equipe/atividade-2-custos-e-instalacao-llm|Atividade 2]]. Os controles de segurança se completam na [[06-equipe/atividade-5-seguranca|Atividade 5]] e em [[02-solucao/riscos-e-contingencia|Riscos e contingência]]. Requisitos: [[02-solucao/requisitos|R-01, R-12, R-13 e R-14]].

## O que a entrega contém

- **Roteiro em 9 etapas**, do pendrive de instalação à entrega formal à equipe de LLM, com comandos prontos.
- **Critérios objetivos de aprovação:** 24 horas de estresse com CPU, memória e GPU em carga máxima antes de liberar o servidor.
- **Segurança desde a instalação:** login só por chave SSH, firewall, proteção contra força bruta e atualizações automáticas que nunca quebram o driver da GPU.
- **Integração com a Atividade 2:** o `llama-server` roda em container, acessível só pela própria máquina e com chave.
- **Cronograma de 8 dias úteis** + 2 semanas de suporte, e tabela de riscos com mitigação.

## Divisão de responsabilidades

A infraestrutura cuida da **plataforma**; a equipe de LLM cuida do **serviço de IA**. A fronteira é verificável: o checklist final só é assinado quando a equipe de LLM roda um container com GPU por conta própria.

| Camada (de cima para baixo) | Responsável | Etapa |
| --- | --- | --- |
| `llama-server`, modelo, gateway, fila, auditoria e agente | Equipe de LLM | — |
| **Entrega:** GPU em container, contas SSH, `/srv/ia`, portas liberadas | Ambas | 9 |
| Monitoramento, contas e backup | Infraestrutura | 8 |
| Docker + NVIDIA Container Toolkit | Infraestrutura | 6 |
| Driver NVIDIA (versão fixada) | Infraestrutura | 5 |
| SSH por chave, firewall, atualizações automáticas | Infraestrutura | 4 |
| Ubuntu Server 24.04 LTS, rede, disco de dados em `/srv` | Infraestrutura | 1 a 3 |

```mermaid
flowchart TB
  A["Máquina montada<br>GPU 24 GB · 128 GB RAM"] --> B["Etapas 1-3<br>Ubuntu, rede, /srv"]
  B --> C["Etapa 4<br>Segurança"]
  C --> D["Etapas 5-6<br>Driver + Docker com GPU"]
  D --> E["Etapas 7-8<br>Testes 24 h + monitoramento"]
  E --> F["Etapa 9<br>Entrega à equipe de LLM"]
  F --> G["llama-server + Qwen3.8-27B<br>(Atividade 2)"]
```

## As 9 etapas

| Etapa | O que é feito | Duração | Entregável |
| --- | --- | --- | --- |
| **1. Preparação** | Reunir IP, DNS, versões, portas e discos; pendrive conferido por SHA256; checagem da BIOS (UEFI, Secure Boot, religar após queda de energia) | dia 1 | Formulário preenchido |
| **2. Instalação do Ubuntu** | Ubuntu Server 24.04 LTS com IP fixo, LVM e OpenSSH; **sem** Docker via snap e **sem** driver automático | dia 2 | Sistema acessível no IP fixo |
| **3. Configuração inicial** | Rede definitiva, NTP, pacotes base, swap de 16 GB, disco de dados em `/srv` | dia 3 | Reinício sem erros |
| **4. Segurança** | SSH só por chave, firewall (ufw) só para a rede interna, fail2ban, atualizações automáticas que excluem driver e Docker | dia 4 | Conferido pelo revisor |
| **5. Driver NVIDIA** | Driver da linha `-server`, modo de persistência, versão fixada (`apt-mark hold`) | dia 5 | `nvidia-smi` sem erros |
| **6. Docker + toolkit** | Docker oficial com dados em `/srv/docker`, portas só em `127.0.0.1`, NVIDIA Container Toolkit | dia 6 | GPU visível dentro de container |
| **7. Testes de carga** | gpu-burn, stress-ng, disco, 24 h combinadas, reinício e queda de energia simulada | dias 7–8 | Relatório de testes |
| **8. Monitoramento e contas** | Métricas de host e GPU, alertas, nobreak (NUT), contas da equipe de LLM, backup com restic | dias 7–8 | Alertas e restauração testados |
| **9. Entrega** | Reunião de 1 h conferindo o checklist na máquina, com as duas equipes | fim do dia 8 | Checklist assinado |

## Integração com a Atividade 2

A [[06-equipe/atividade-2-custos-e-instalacao-llm|Atividade 2]] usa o **llama-server** com o **Qwen3.8-27B** em 4 bits (15,4 GiB), em 3 sessões de 32 mil tokens, no limite dos 24 GB. No servidor, ele roda **em container**, seguindo as regras da infraestrutura: nada instalado direto no host, modelo em `/srv/ia`, porta só em `127.0.0.1`.

> [!tip] Acesso protegido
> A porta 8080 é publicada só em `127.0.0.1` e exige chave. Os usuários chegam ao modelo apenas pelo **gateway**, com chave individual.

A configuração de referência está em [[06-equipe/atividade-2-custos-e-instalacao-llm#Configuração de referência do servidor|Atividade 2]].

### O que a solução atual acrescenta ao servidor

| Acréscimo | Para quê | Requisito |
| --- | --- | --- |
| Bloqueio de saída para provedores externos de IA nas estações | Código não sair | R-13 |
| Ambiente provisório com GPU de 24 GB para o teste | Testar o maior risco em paralelo à preparação | R-12 |
| Plano de parada e restauração testada, meta de 1 dia útil | Não há ferramenta de reserva | R-14 |

## Segurança aplicada no servidor

| Ameaça | Controle |
| --- | --- |
| Senha fraca ou vazada | Login só por chave SSH; root bloqueado; apenas o grupo `ssh-users` entra |
| Acesso de fora da empresa | Firewall nega tudo por padrão; SSH só para a rede interna |
| Tentativas repetidas de login | fail2ban bloqueia o IP por 1 h após 5 erros |
| Docker expondo portas por cima do firewall | `"ip": "127.0.0.1"` no Docker: serviços ficam só na máquina |
| Acesso direto ao modelo | Porta restrita a `127.0.0.1` e com chave; acesso apenas pelo gateway |
| Falhas de segurança no sistema | Atualizações automáticas diárias, sem mexer em driver e Docker |
| Grupo `docker` = acesso de administrador | Concedido só a quem opera containers, com registro por escrito |

## Testes e critérios de aprovação

O servidor **só é entregue** depois de 24 horas com CPU, memória e GPU em carga máxima, sem erro, travamento ou superaquecimento.

| Teste | Critério para aprovar |
| --- | --- |
| gpu-burn (2 h) | Resultado OK, sem erros Xid |
| Temperatura da GPU | Estável, sem redução de clock por temperatura sustentada |
| CPU e memória (2 h) | Sem travamento e sem erros de hardware (MCE) |
| Disco | SMART sem alertas; leitura compatível com o NVMe |
| 24 h combinadas | Nenhum reinício, travamento ou erro no log |
| Reinício e queda de energia | Volta sozinho, com GPU, `/srv` e Docker funcionando |

## Riscos principais

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Atualização automática troca driver ou Docker | Serviços de IA param | Versões fixadas e excluídas das atualizações automáticas |
| Kernel novo sem módulo NVIDIA | GPU some após reinício | `linux-headers-generic` e conferência com `dkms status` |
| Secure Boot bloqueia o driver | GPU invisível | Checagem na BIOS (Etapa 1) e registro da chave MOK (Etapa 5) |
| GPU superaquece em uso contínuo | Perda de desempenho ou desligamento | Teste de 24 h, limite de potência opcional, alerta acima de 85 °C |
| Queda de energia | Parada e risco de corromper dados | Nobreak com desligamento seguro; religamento testado |
| Discos diferentes do previsto | Retrabalho na Etapa 3 | Discos levantados na Etapa 1; alternativa para disco único |

A tabela completa (11 riscos) e o gráfico do cronograma estão nas pp. 16–17 do documento anexo.

## Checklist de entrega à equipe de LLM

- [ ] Integrante da equipe de LLM entra por SSH com a própria chave
- [ ] O mesmo integrante roda um container com GPU (`docker run --gpus all ... nvidia-smi`) sem sudo
- [ ] `/srv/ia` gravável pelo grupo `equipe-llm`, com espaço livre informado
- [ ] Versões de Ubuntu, kernel, driver, CUDA, Docker e toolkit conferidas
- [ ] Portas liberadas só para a rede interna; porta do `llama-server` (8080) restrita a `127.0.0.1`
- [ ] Relatório de testes de 24 h aprovado
- [ ] Alertas de hardware chegando à infraestrutura
- [ ] Backup executado e restauração testada
- [ ] Reinício e queda de energia testados

## Suposições a confirmar

- **Discos:** um para o sistema e um NVMe de dados (mín. 500 GB para `/srv`). Com disco único, a Etapa 3 traz alternativa com LVM. A compra do disco de dados e do nobreak será **definida com o cliente**.
- **Rede:** IPs, DNS e nomes (`ia-srv01`, `10.0.10.0/24`) são exemplos.
- **Hardware:** GPU de 24 GB (RTX 4090 no estudo da Atividade 2) e **128 GB de RAM (informado; confirmar no levantamento)**.

## Anexo

*Preparação do Servidor de IA – v1.1 (17 páginas).* Arquivo em [[Anexos/index|Anexos]] (`Preparacao_Servidor_IA.pdf`).

O PDF é o documento-base **anterior à revisão**: onde ele cita vLLM ou Ollama como servidor do modelo, vale o que está nesta página.
