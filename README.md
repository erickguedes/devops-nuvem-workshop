# DevOps na Nuvem com Agentes de IA

Workshop prático de infraestrutura em cloud utilizando AWS, Terraform, Kubernetes,
Docker, GitHub Actions e ArgoCD — todo o ciclo conduzido com auxílio de agentes
de IA (Claude Code / opencode).

[![Status: Concluído](https://img.shields.io/badge/status-conclu%C3%ADdo-green)]()
[![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?logo=amazonwebservices&logoColor=white)]()
[![Terraform](https://img.shields.io/badge/Terraform-%235835CC.svg?logo=terraform&logoColor=white)]()
[![Kubernetes](https://img.shields.io/badge/Kubernetes-%23326CE5.svg?logo=kubernetes&logoColor=white)]()
[![Docker](https://img.shields.io/badge/Docker-%232496ED.svg?logo=docker&logoColor=white)]()
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-%232671E5.svg?logo=githubactions&logoColor=white)]()

---

## Sobre o Autor

**Erick Guedes Ferreira** — Profissional multidisciplinar com 15+ anos de
experiência em pré-vendas, governança de TI, operações e consultoria, atuando
nos setores de Supply Chain, Varejo, Manufatura, Energia e Serviços de TI.

[LinkedIn](https://linkedin.com/in/erickguedes)

---

## Conteúdo

| Arquivo | Descrição |
|---|---|
| `tutorial-devops-nuvem-ia.md` | Tutorial completo do workshop (~3000 linhas) |
| `tutorial-devops-nuvem-ia.pdf` | Versão PDF do tutorial |
| `tutorial-devops-nuvem-ia-v0.1.pdf` | Versão anterior do PDF (mantida como referência histórica) |
| `analise-impacto-carreira.md` | Análise de como este conhecimento impacta diferentes posições de carreira |
| `historico-e-referencia/` | Código-fonte completo, snapshots e documentação do workshop |

---

## Stack Utilizada

- **Cloud:** AWS (VPC, EKS, ECR, IAM, S3, OIDC)
- **IaC:** Terraform (estrutura multi-stack, remote state)
- **Container:** Docker (multi-stage, Alpine, non-root)
- **Orquestração:** Kubernetes (EKS, services, PDBs, rolling updates)
- **CI/CD:** GitHub Actions (path-filtering, OIDC auth)
- **GitOps:** ArgoCD (via Application manifest)
- **Agentes de IA:** Claude Code / opencode (agentes especializados)

---

## Habilidades Demonstradas

| Habilidade | Tecnologia | Aplicação |
|---|---|---|
| Infraestrutura como Código | Terraform | VPC, subnets, NAT, EKS, ECR, IAM |
| Cloud Networking | AWS VPC | Multi-AZ, flow logs, route tables |
| Containerização | Docker | Multi-stage builds, segurança |
| Orquestração | Kubernetes | Deployments, services, PDBs |
| Pipelines | GitHub Actions | Build, test, push, kustomize |
| GitOps | ArgoCD | Declarative application manifest |
| Segurança | OIDC / IAM | GitHub-AWS trust, least privilege |
| Agentes de IA | Claude Code | ADRs, IaC generation, skills |

---

## Como Navegar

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

## Análise de Impacto na Carreira

> Este repositório não é apenas um registro técnico. O conhecimento aqui contido
> impacta positivamente **todas** as posições que um profissional multidisciplinar
> pode ocupar — de Suporte Técnico a Consultor Estratégico.
>
> → [Leia a análise completa](analise-impacto-carreira.md)

---

## Licença

MIT
