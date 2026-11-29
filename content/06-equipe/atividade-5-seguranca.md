---
title: "Atividade 5: Segurança"
description: Controles de segurança do Hub de IA Local com agente de código - acesso, rede, agente, dados, registros, servidor e backup.
tags:
  - atividade
  - seguranca
---

**Responsáveis pela atividade:** Matheus e Thiago · **Revisão para a solução atual:** 29/11/2026

> [!info] Sobre esta versão
> Atualiza a entrega para a solução com **agente de código**. A entrega original está em [[90-historico/atividades/atividade-5-primeira-versao|Atividade 5 (primeira versão)]].

> [!warning] Situação
> Controles **definidos**; **ainda não aplicados** nem testados.

## Objetivo

Proteger o código e controlar o uso de uma IA local destinada às três equipes: **confidencialidade, controle de acesso, auditoria e redução da exposição de dados**.

> [!important] Princípio central: Security by Design
> Processar localmente **reduz a exposição, mas não torna o sistema automaticamente seguro**. A segurança depende da arquitetura, da configuração e dos controles aplicados.

## 1. Controle de acesso

- **Chave individual** para cada desenvolvedor; sem contas compartilhadas.
- **Autenticação** no gateway antes de qualquer pedido.
- **Menor privilégio**, com controle por equipe.
- **Revogação imediata** em desligamento ou mudança de função.
- Validade das chaves e bloqueio de tentativas repetidas.

## 2. Rede e servidor do modelo

- Servidor **fora da exposição direta à internet**; trabalho remoto só por VPN.
- **Firewall** permitindo apenas o necessário.
- O **llama-server** escuta só na própria máquina (`127.0.0.1:8080`) e exige chave; ninguém o acessa direto.
- Acesso administrativo restrito.

## 3. Arquitetura de acesso

```mermaid
flowchart TB
  D["Desenvolvedor<br>VS Code + Cline"] --> G["Gateway<br>autenticação e autorização"]
  G --> F["Fila e limites"]
  F --> S["llama-server"]
  S --> M["Modelo"]
  G -.-> A["Auditoria de uso"]
```

Os controles ficam **antes do modelo**.

## 4. Segurança do agente de código

O agente **lê o projeto, altera arquivos e executa comandos**. É o ponto de maior risco.

| Risco | Controle |
| --- | --- |
| Ser apontado para um provedor externo | Provedor fixado no gateway e **saída de rede bloqueada** para IA externa |
| Telemetria e outras extensões enviarem código | Telemetria desativada e lista de extensões permitidas |
| Comando destrutivo | **Aprovação** de cada alteração e comando; aprovação automática desligada |
| Instrução escondida em arquivo (prompt injection) | Tratar o conteúdo como **dado**, revisar antes de aprovar |
| Perda de trabalho | Projeto versionado em Git |
| Acesso a segredos locais | Menor privilégio; segredos fora das pastas do projeto |

> [!warning]
> Sem esses controles, **"100% local" não está garantido**. Teste obrigatório: apontar o agente para um provedor externo deve **falhar**.

## 5. Proteção de código e histórico

- **Política clara** do que pode ser enviado à IA.
- **Não armazenar** o texto dos pedidos, inclusive em logs e no cache do servidor em disco.
- Definir **prazo de retenção** e restringir o acesso aos registros.
- **Nunca registrar** senhas, tokens, chaves ou outros segredos.

## 6. Dados sensíveis (evolução)

| Categoria | Exemplos | Ação sugerida |
| --- | --- | --- |
| Credenciais | senhas, API keys, tokens | alertar ou mascarar |
| Chaves | chaves privadas, certificados | bloquear ou mascarar |
| Dados pessoais | CPF, e-mail, identificadores | avaliar necessidade e mascarar |
| Banco / infraestrutura | strings de conexão, credenciais | alertar ou bloquear |

Ainda **sem história no plano atual**.

## 7. Registros e auditoria de uso

| Evento | Recomendação |
| --- | --- |
| Acesso, usuário e equipe | Registrar |
| Data, horário, quantidade e duração | Registrar |
| Categoria do pedido (trabalho, duvidoso, fora) | Registrar |
| Erros e falhas | Registrar |
| Tentativas de acesso indevido e de envio externo | **Registrar e alertar** |
| Texto do pedido e código | **Não armazenar** |

Regras da classificação em [[02-solucao/auditoria-de-uso|Auditoria de uso]].

## 8. Segurança do servidor

- Atualizações de segurança, firewall e serviços mínimos.
- SSH só por chave; **contas administrativas separadas**.
- Considerar **criptografia do armazenamento**.
- Monitoramento e antivírus quando aplicável.
- Mudanças de configuração documentadas; versões fixadas.

Aplicação no roteiro da [[06-equipe/atividade-1-servidor-padrao|Atividade 1]].

## 9. Backup e recuperação

- Definir o que precisa de backup e mantê-lo **fora do servidor**, com acesso restrito.
- **Testar a restauração** periodicamente.
- Meta proposta de recuperação: 1 dia útil. Não há ferramenta externa de reserva: ver [[02-solucao/riscos-e-contingencia|Riscos e contingência]].

## 10. LGPD e confidencialidade

Há clientes como bancos e universidades, com código possivelmente confidencial. O processamento local reduz o envio a terceiros, mas **políticas internas, contratos e requisitos de cada cliente continuam valendo**. O monitoramento de funcionários exige comunicação prévia, base legal e retenção definidas com o jurídico.

## 11. Controles prioritários

| Prioridade | Controle | Requisito |
| --- | --- | --- |
| **Alta** | Servidor protegido: SSH, firewall e portas mínimas | [[02-solucao/requisitos\|R-01]] |
| **Alta** | Modelo acessível só pela própria máquina | R-02 |
| **Alta** | Chave individual e revogação | R-03 |
| **Alta** | Registro sem conteúdo e sem segredos | R-04 |
| **Alta** | Blindagem do agente | R-13 |
| Média | Backup e restauração testada | R-14 |
| Média | Classificador testado e auditoria | R-08 e R-15 |
| Média | Painel de uso | R-11 |
| Evolução | Detecção e mascaramento de dados sensíveis | Sem história |

## Pontos em aberto

1. **Prazo de retenção** dos registros.
2. **Política de uso:** o que pode e o que não pode ser enviado à IA.
3. **Chaves:** emissão, validade e revogação.
4. **Criptografia do armazenamento** e **antivírus**.
5. **Contratos dos clientes:** cláusulas sobre uso de IA, mesmo local.
6. **Base legal** do monitoramento.

## Critério do piloto

**Nenhum incidente de segurança e nenhum código enviado para fora a partir das estações do Hub**, durante o piloto; após a aprovação, de todas as estações. Ver [[02-solucao/criterios-e-conclusao|Critérios e conclusão]].

## Anexo

*Instruções de Segurança, Hub de IA Local para Fábrica de Software* (3 páginas), em [[Anexos/index|Anexos]]. O PDF é **anterior à revisão**; onde divergir, vale esta página.
