# Registro de Aprendizado: DevOps na Nuvem com Agentes de IA

Participei do workshop **DevOps Nuvem** (23-24/05/2026), um curso intensivo onde
construímos infraestrutura cloud completa usando AWS, Terraform, Kubernetes,
Docker, GitHub Actions e ArgoCD — todo o ciclo apoiado por agentes de IA
(Claude Code / opencode).

Este repositório é meu **registro pessoal de aprendizado**: o que estudei, o
código que acompanhei, anotações e reflexões sobre como esse conhecimento me
prepara melhor para os desafios que enfrento no dia a dia.

[![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?logo=amazonwebservices&logoColor=white)]()
[![Terraform](https://img.shields.io/badge/Terraform-%235835CC.svg?logo=terraform&logoColor=white)]()
[![Kubernetes](https://img.shields.io/badge/Kubernetes-%23326CE5.svg?logo=kubernetes&logoColor=white)]()
[![Docker](https://img.shields.io/badge/Docker-%232496ED.svg?logo=docker&logoColor=white)]()
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-%232671E5.svg?logo=githubactions&logoColor=white)]()

---

## Sobre Mim

**Erick Guedes Ferreira** — Profissional multidisciplinar com 15+ anos de
experiência em pré-vendas, governança de TI, operações e consultoria, atuando
nos setores de Supply Chain, Varejo, Manufatura, Energia e Serviços de TI.

Acredito que um bom profissional de pré-vendas e consultoria precisa entender a
tecnologia por trás do que vende e aconselha. Por isso investi tempo em me
atualizar tecnicamente — esse repositório é parte desse investimento.

[LinkedIn](https://linkedin.com/in/erickguedes)

---

## Por que estudei isso?

No meu trabalho, converso com clientes sobre soluções SaaS, integrações,
disponibilidade e segurança. Sempre senti que faltava uma camada de
entendimento sobre **como as coisas funcionam por baixo dos panos**.

Este workshop me deu:
- **Vocabulário técnico** para conversar de igual para igual com times de
  infraestrutura e desenvolvimento
- **Visão de ponta a ponta** do ciclo de vida de uma aplicação: do código ao
  deploy em produção
- **Entendimento prático** de conceitos que aparecem em RFIs, RFPs e
  discussões de arquitetura com clientes

Não virei engenheiro de infra em dois dias — mas saí muito mais preparado
para entender, questionar e traduzir tecnicamente as necessidades dos meus
clientes.

---

## O que estudei

| Tecnologia | O que aprendi |
|---|---|
| **AWS (VPC, EKS, ECR, IAM, S3, OIDC)** | Criar e configurar infraestrutura cloud do zero: redes, clusters, armazenamento, identidade |
| **Terraform** | Infraestrutura como código (IaC): escrever, versionar e aplicar configurações de forma declarativa |
| **Docker** | Empacotar aplicações em containers com multi-stage builds e boas práticas de segurança |
| **Kubernetes (EKS)** | Orquestrar containers: deployments, services, health checks, escalabilidade, auto-recuperação |
| **GitHub Actions** | Pipeline CI/CD com autenticação OIDC, build multi-plataforma e deploy automatizado |
| **ArgoCD** | GitOps: sincronizar o cluster com o repositório para garantir que o estado real corresponda ao desejado |
| **Agentes de IA** | Usar Claude Code / opencode como assistentes para planejar (ADRs) e implementar IaC |

---

## O que fiz durante o workshop

Acompanhei a construção completa de:

1. **Rede AWS VPC** multi-AZ com subnets públicas/privadas, NAT Gateway,
   tabelas de roteamento e flow logs
2. **Remote State** com S3 (versionamento, criptografia, ciclo de vida)
3. **Cluster EKS** com node group, add-ons (vpc-cni, coredns, kube-proxy) e
   security groups
4. **Repositórios ECR** para armazenar imagens Docker do backend (.NET 8) e
   frontend (Next.js 14)
5. **Pipeline CI/CD** com GitHub Actions + OIDC: build, push para ECR e
   atualização dos manifestos Kubernetes
6. **Manifestos Kubernetes** com deployments, services, PDBs e kustomização
7. **Configuração ArgoCD** para GitOps

O código de cada etapa foi preservado em snapshots cronológicos para
referência futura.

---

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `tutorial-devops-nuvem-ia.md` | Tutorial completo do workshop (~3000 linhas) |
| `tutorial-devops-nuvem-ia.pdf` | Versão PDF do tutorial |
| `tutorial-devops-nuvem-ia-v0.1.pdf` | Versão anterior do PDF (mantida como referência histórica) |
| `analise-impacto-carreira.md` | Análise de como este conhecimento impacta diferentes posições de carreira |
| `historico-e-referencia/` | Código completo, snapshots e documentação do workshop |

---

## Como navegar no histórico

```
historico-e-referencia/
├── snapshots-workshop/      → 5 snapshots do código ao longo do workshop
│   ├── day01-01-almoco/     → Início: VPC + agentes
│   ├── day01-02-pre-cafe/   → VPC expandida + ADRs + skills
│   ├── day01-03-finalday/   → Remote state + detalhamento VPC
│   ├── day02-01-pos-almoco/ → EKS + apps + scripts
│   └── day02-02-finalday/   → CI/CD + K8s + ArgoCD + pipeline final
├── infra-completa/          → Terraform stacks finais (00 a 03)
├── kubernetes/              → Manifestos K8s + kustomização
├── apps/                    → Frontend Next.js + Backend .NET 8
├── pipeline/                → GitHub Actions workflow
├── agentes-ia/              → Definições de agentes, regras, skills, scripts
├── decisoes-arquitetura/    → ADRs + registros de implementação
├── diagramas/               → Diagramas arquiteturais (.drawio, .excalidraw)
├── .mcp.json                → Configuração MCP servers
└── CLAUDE.md                → Guia do repositório para agentes de IA
```

---

## Como este conhecimento me impacta

> Este repositório não é apenas um registro técnico. O conhecimento aqui
> adquirido me prepara melhor para **todas** as posições que já ocupei — de
> Suporte Técnico a Consultor Estratégico. Cada tecnologia estudada tem
> aplicação direta no meu trabalho com clientes.
>
> → [Leia a análise completa](analise-impacto-carreira.md)

---

## Licença

MIT
