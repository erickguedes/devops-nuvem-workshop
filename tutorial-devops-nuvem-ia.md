# DevOps na Nuvem com Agentes de IA

## Tutorial Completo — Edição "For Dummies"

### AWS, Terraform, Docker, Kubernetes, CI/CD e GitOps com Assistência de IA

> **Do zero absoluto ao pipeline completo de DevOps na nuvem.**
> *Sem conhecimento prévio necessário — explicamos TUDO.*

---

**Data do workshop original:** 23-24 de Maio de 2026

**Público-alvo:** Iniciantes e intermediários em TI que desejam entender DevOps, Cloud Computing e como Agentes de IA podem turbinar o desenvolvimento de infraestrutura.

**⚠️ Nota sobre o conteúdo:** Embora o workshop original tenha usado **Claude Code** (Anthropic), este tutorial não é preso a nenhuma ferramenta específica. Os conceitos se aplicam a **opencode**, GitHub Copilot, Cursor, Continue.dev, ou qualquer outro assistente de IA para programação. Onde houver diferenças, avisaremos.

---

## Índice

1. [Introdução](#1-introdução)
2. [Conceitos Fundamentais — A Base de Tudo](#2-conceitos-fundamentais--a-base-de-tudo)
3. [O que é Cloud Computing?](#3-o-que-é-cloud-computing)
4. [Ferramentas Essenciais — Instalação e Conceitos](#4-ferramentas-essenciais--instalação-e-conceitos)
5. [Dia 1 — Parte 1: Agentes de IA e Planejamento](#5-dia-1--parte-1-agentes-de-ia-e-planejamento)
6. [Dia 1 — Parte 2: Infraestrutura como Código com Terraform](#6-dia-1--parte-2-infraestrutura-como-código-com-terraform)
7. [Dia 1 — Parte 3: Redes na Nuvem (VPC, Subnets, NAT, Flow Logs)](#7-dia-1--parte-3-redes-na-nuvem-vpc-subnets-nat-flow-logs)
8. [Dia 1 — Parte 4: Remote State e Boas Práticas](#8-dia-1--parte-4-remote-state-e-boas-práticas)
9. [Dia 2 — Parte 1: Containers e Docker](#9-dia-2--parte-1-containers-e-docker)
10. [Dia 2 — Parte 2: Kubernetes e Orquestração](#10-dia-2--parte-2-kubernetes-e-orquestração)
11. [Dia 2 — Parte 3: CI/CD, GitOps e Pipeline Completa](#11-dia-2--parte-3-cicd-gitops-e-pipeline-completa)
12. [Prompts e Comandos do Workshop](#12-prompts-e-comandos-do-workshop)
13. [Glossário Completo](#13-glossário-completo)

---

## 1. Introdução

### Para Quem é Este Tutorial

Este tutorial foi feito pensando em **você que**:

- ✅ Sabe usar um computador, mas nunca configurou um servidor
- ✅ Já ouviu falar em "nuvem", "Docker" e "Kubernetes" mas não sabe exatamente o que são
- ✅ Quer aprender sobre DevOps mas acha que é coisa de outro mundo
- ✅ Tem curiosidade sobre como a **Inteligência Artificial** pode ajudar na programação
- ✅ Quer entender o fluxo completo: do código funcionando no seu PC até ele rodando em produção

**Se você se encaixa em QUALQUER um desses perfis, este tutorial é para você.**

### O que Este Tutorial NÃO é

- ❌ Não é um manual de referência técnica (para isso existem docs oficiais)
- ❌ Não é um curso completo de AWS (focamos no que foi usado no workshop)
- ❌ Não requer experiência prévia em programação (embora ajude)

### Como Este Tutorial Está Organizado

Cada seção segue o mesmo padrão:

```
💡 CONCEITO    → O que é esta tecnologia? (explicado como para uma criança)
⚙️  COMO FUNCIONA → Detalhamento técnico (sem medo)
🔧 PRÁTICA    → Código real do workshop (comentado linha a linha)
📝 MANUAL     → Como fazer sem IA (comandos que você digitaria)
☁️  MULTI-CLOUD → Como o conceito se aplica em outros provedores
```

### Sobre o Workshop Original

Este tutorial foi gerado a partir de um workshop ao vivo de **dois dias** chamado **"DevOps na Nuvem"**, realizado em Maio de 2026. O instrutor usou **Claude Code** (um agente de IA da Anthropic) para planejar, implementar e documentar toda uma infraestrutura na **AWS**.

**O que foi construído em 2 dias:**

```
Dia 1 (Manhã)  → Agentes de IA + MCP + Primeira VPC com Terraform
Dia 1 (Tarde)   → Redes AWS + Skills + Remote State + ADRs
Dia 2 (Manhã)  → Docker + Kubernetes + Aplicações (Next.js + .NET)
Dia 2 (Tarde)   → CI/CD + OIDC + GitHub Actions + ArgoCD + GitOps
```

**Resultado final:** Uma pipeline automática onde um simples `git push` resulta em build, teste e deploy no Kubernetes — tudo gerenciado por agentes de IA.

---

## 2. Conceitos Fundamentais — A Base de Tudo

Antes de falar de nuvem, DevOps ou IA, precisamos garantir que estamos falando a mesma língua. Esta seção é para **iniciantes absolutos**.

### 2.1 O que é um Computador?

> 💡 Um **computador** é uma máquina que processa informações. Ele tem três partes essenciais:
> 1. **Processador (CPU)** — O "cérebro" que faz os cálculos
> 2. **Memória (RAM)** — A "mesa de trabalho" onde as informações ficam enquanto estão sendo usadas
> 3. **Armazenamento (Disco)** — O "arquivo" onde as informações ficam guardadas permanentemente

**Analogia:** Cozinhar um ovo:
- **CPU** = Você, cozinhando
- **RAM** = A bancada onde os ingredientes estão enquanto você prepara
- **Disco** = A geladeira onde os ingredientes ficam guardados

### 2.2 O que é um Sistema Operacional?

> 💡 **Sistema Operacional (SO)** é o programa mais importante do computador. Ele gerencia tudo: memória, disco, programas, rede.

**Exemplos que você conhece:**
- **Windows** — O mais comum em computadores pessoais
- **macOS** — O sistema dos Macs
- **Linux** — Muito usado em servidores (e também no Android!)

**Por que isso importa?** A maioria dos servidores na internet roda **Linux**. Você não precisa ser expert, mas entender alguns comandos ajuda.

### 2.3 O que é um Servidor?

> 💡 Um **servidor** é um computador que fica ligado 24 horas por dia esperando outros computadores pedirem coisas a ele.

**Diferença do seu PC:**
| Característica | Seu PC | Servidor |
|---|---|---|
| Liga/desliga | Você desliga todo dia | Fica ligado meses/anos |
| Tela | Tem monitor | Não precisa (acesso remoto) |
| Força | Suficiente para navegar | Muito potente (múltiplos processadores) |
| Custo | ~R$ 3.000 | ~R$ 1.000/mês (aluguel) |

**Exemplo:** Quando você acessa o Google, seu navegador conversa com **servidores do Google** que estão ligados 24h esperando sua requisição.

> ☁️ **Multi-cloud:** Servidores na nuvem têm nomes diferentes em cada provedor:
> - AWS: EC2 (Elastic Compute Cloud)
> - Azure: Virtual Machines (VMs)
> - Google Cloud: Compute Engine

### 2.4 O que é uma Rede de Computadores?

> 💡 Uma **rede** é um grupo de computadores conectados que podem se comunicar.

**Analogia — O Sistema de Correios:**

```
Você quer enviar uma carta para um amigo em outra cidade.

1. Endereço      = IP (Internet Protocol) — "quem é você"
2. CEP           = CIDR — "bairro" da rede  
3. Carta         = Pacote de dados
4. Carteiro      = Roteador (decide para onde vai cada pacote)
5. CEP da cidade = Roteamento — "para onde enviar"
```

**Termos que você vai ver muito:**

| Termo | Analogia | Exemplo |
|---|---|---|
| **IP** | Seu endereço residencial | 192.168.1.1 |
| **Porta** | Uma janela específica da sua casa | Porta 80 = site, Porta 443 = site seguro |
| **DNS** | Agenda telefônica: nome → número | google.com → 142.250.78.4 |
| **Firewall** | Segurança na portaria | "Só deixa entrar visita marcada" |
| **Roteador** | Carteiro que distribui cartas | Decide para onde vai cada pacote |

### 2.5 O que é uma Aplicação Web?

> 💡 Uma **aplicação web** é um programa que roda no navegador. Você não precisa instalar — só abrir o Chrome e acessar um endereço.

**Exemplos:** Gmail, Instagram, YouTube, Netflix.

**Toda aplicação web tem duas partes:**

```
┌─────────────────────────────────────────────────────┐
│                 APLICAÇÃO WEB COMPLETA                │
│                                                       │
│  ┌─────────────────────┐  ┌─────────────────────┐    │
│  │     FRONTEND        │  │      BACKEND         │    │
│  │  (O que você vê)    │  │  (O motor oculto)    │    │
│  │                     │  │                      │    │
│  │  • Botões           │  │  • Processa dados    │    │
│  │  • Formulários      │  │  • Consulta banco    │    │
│  │  • Imagens          │  │  • Faz login         │    │
│  │  • Animações        │  │  • Envia e-mails     │    │
│  │                     │  │                      │    │
│  │  Tecnologias:       │  │  Tecnologias:        │    │
│  │  React, Next.js,    │  │  Node.js, .NET,      │    │
│  │  HTML, CSS, JS      │  │  Python, Java        │    │
│  └─────────────────────┘  └─────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

**No workshop:**
- **Frontend:** Next.js (React) — mostra uma página com previsão do tempo
- **Backend:** .NET 8 (C#) — API que gera dados de previsão

### 2.6 O que é DevOps?

> 💡 **DevOps** é a união de **Dev** (desenvolvimento) e **Ops** (operações). É um conjunto de práticas que automatiza todo o processo entre o programador escrever código e ele estar rodando em produção.

**Antes do DevOps (o "inferno"):**

```
Programador escreve código
        ↓
"Funciona na minha máquina!" 
        ↓
Joga por cima do muro para o time de operações
        ↓
Time de ops tenta instalar: "Faltam 15 dependências!"
        ↓
Volta para o programador: "O que é isso?"
        ↓
DIAS perdidos em idas e vindas
```

**Com DevOps (o "paraíso"):**

```
Programador escreve código
        ↓
Commit no Git
        ↓
AUTOMATICAMENTE:
  → Testes rodam
  → Código é compilado
  → Container é criado
  → Imagem é enviada para o registro
  → Cluster Kubernetes recebe a nova versão
  → Healthcheck confirma que está funcionando
        ↓
Tudo em MINUTOS
```

**Os pilares do DevOps:**

| Pilar | O que é | Exemplo |
|---|---|---|
| **IaC** (Infra como Código) | Infraestrutura descrita em arquivos | Terraform, CloudFormation |
| **CI** (Integração Contínua) | Testar cada alteração automaticamente | GitHub Actions, Jenkins |
| **CD** (Entrega/Deploy Contínuo) | Publicar cada alteração automaticamente | ArgoCD, Flux |
| **Monitoramento** | Saber o que está acontecendo | CloudWatch, Datadog, Grafana |
| **GitOps** | Git é a fonte única da verdade | Tudo parte do repositório |

---

## 3. O que é Cloud Computing?

### 3.1 O Problema que a Nuvem Resolve

**Cenário 1:** Você cria um site que viraliza. Tinha 10 visitas/dia, agora tem 1 milhão.
- **Sem nuvem:** Corre comprar servidor, instalar, configurar — dias perdidos
- **Com nuvem:** Clica em "aumentar capacidade" — 5 minutos

**Cenário 2:** Seu projeto não vingou. Só 2 visitas/dia.
- **Sem nuvem:** Pagou caro num servidor que fica parado
- **Com nuvem:** Diminui a capacidade ou desliga — paga quase nada

> 💡 **Cloud Computing** é como alugar computadores por **hora** em vez de comprá-los. Você paga só pelo que usa, aumenta quando precisa, diminui quando não precisa.

**Analogia definitiva:** 

| Situação | Antes (comprar) | Depois (nuvem) |
|---|---|---|
| Transporte | Comprar um carro | Usar Uber |
| Música | Comprar CD | Spotify |
| Filmes | Comprar DVD | Netflix |
| Servidores | Comprar máquina | AWS/Azure/GCP |

### 3.2 Provedores de Nuvem

| Provedor | Máquinas | Kubernetes | Banco de Dados | Serverless |
|---|---|---|---|---|
| **AWS** (Amazon) | EC2 | EKS | RDS | Lambda |
| **Azure** (Microsoft) | VMs | AKS | SQL Database | Functions |
| **Google Cloud** | Compute Engine | GKE | Cloud SQL | Cloud Functions |
| **Oracle Cloud** | Compute | OKE | Autonomous DB | Functions |
| **DigitalOcean** | Droplets | DOKS | Managed DB | Functions |

> ⚠️ **Importante:** Os **conceitos** deste tutorial (nuvem, VPC, containers, Kubernetes, CI/CD) são **universais**. Eles existem em **todos** os provedores. Só os **nomes** e **implementações específicas** mudam. Sempre que algo for específico da AWS, avisaremos.

### 3.3 Regiões e Zonas de Disponibilidade

> 💡 **Região** é uma localização geográfica onde a nuvem tem datacenters. **Zona de Disponibilidade (AZ)** é um datacenter individual dentro dessa região.

```
🌎 AWS — REGIÃO us-east-1 (Virgínia, EUA)
    ├── 🏢 AZ us-east-1a (Datacenter 1)
    ├── 🏢 AZ us-east-1b (Datacenter 2)
    └── 🏢 AZ us-east-1c (Datacenter 3)

🌎 AWS — REGIÃO sa-east-1 (São Paulo, Brasil)
    ├── 🏢 AZ sa-east-1a
    ├── 🏢 AZ sa-east-1b
    └── 🏢 AZ sa-east-1c
```

**Por que múltiplas AZs?** Se um datacenter pegar fogo (já aconteceu!), seus sistemas continuam rodando nos outros. Chamamos isso de **Alta Disponibilidade**.

### 3.4 Modelos de Serviço na Nuvem

```
┌────────────────────────────────────────────────────────┐
│              VOCÊ GERENCIA     │  PROVEDOR GERENCIA     │
├────────────────────────────────────────────────────────┤
│                    ┌──────────────────────┐            │
│   On-Premises      │  Apps  │  Dados      │  🏢 VOCÊ  │
│   (seu datacenter) │  Runtime │ SO        │            │
│                    │  Virtualização       │            │
│                    │  Servidores │ Rede    │            │
│                    └──────────────────────┘            │
├────────────────────────────────────────────────────────┤
│                    ┌──────────────────────┐            │
│   IaaS            │  Apps  │  Dados      │  🏢 VOCÊ  │
│   (Máquinas)      │  Runtime │ SO        │            │
│                    └──────────────────────┘            │
│   Provedor: Servidores, Rede, Virtualização            │
├────────────────────────────────────────────────────────┤
│                    ┌──────────────────────┐            │
│   PaaS            │  Apps  │  Dados      │  🏢 VOCÊ  │
│   (Plataforma)    └──────────────────────┘            │
│   Provedor: Runtime, SO, Servidores, Rede...           │
├────────────────────────────────────────────────────────┤
│                    ┌──────────────────────┐            │
│   SaaS            │  Apps                │  🏢 VOCÊ  │
│   (Pronto)        └──────────────────────┘            │
│   Provedor: TUDO                                       │
└────────────────────────────────────────────────────────┘
```

**No workshop usamos:**
- **IaaS:** EC2 (máquinas para os nodes do Kubernetes)
- **PaaS:** EKS (Kubernetes gerenciado), ECR (registro de containers)
- **SaaS:** GitHub (hospedagem de código), GitHub Actions (CI/CD)

---

## 4. Ferramentas Essenciais — Instalação e Conceitos

### 4.1 Mapa Geral das Ferramentas

```
┌──────────────────────────────────────────────────────────────────┐
│                      O ECOSSISTEMA COMPLETO                       │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐      │
│  │                    CONTROLE DE VERSÃO                    │      │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │      │
│  │  │   Git    │  │  GitHub  │  │  git push, pull,     │  │      │
│  │  │(local)   │  │(servidor)│  │  commit, branch, PR  │  │      │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │      │
│  └────────────────────────────────────────────────────────┘      │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐      │
│  │                  INFRAESTRUTURA COMO CÓDIGO             │      │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │      │
│  │  │ Terraform│  │   AWS    │  │  providers, resources,│  │      │
│  │  │(código)  │  │ (nuvem)  │  │  plan, apply, state   │  │      │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │      │
│  └────────────────────────────────────────────────────────┘      │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐      │
│  │              CONTAINERS E ORQUESTRAÇÃO                  │      │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │      │
│  │  │  Docker  │  │    K8s   │  │  imagens, pods,      │  │      │
│  │  │(container)│  │(orquest.)│  │  deployments, svcs   │  │      │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │      │
│  └────────────────────────────────────────────────────────┘      │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐      │
│  │              CI/CD E AUTOMAÇÃO                          │      │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │      │
│  │  │GitHub    │  │  ArgoCD  │  │  workflows,         │  │      │
│  │  │Actions   │  │ (GitOps) │  │  sincronização       │  │      │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │      │
│  └────────────────────────────────────────────────────────┘      │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐      │
│  │                 AGENTES DE IA                           │      │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │      │
│  │  │  Claude  │  │ opencode │  │  agentes, MCP,       │  │      │
│  │  │  Code    │  │(altern.) │  │  skills, regras       │  │      │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │      │
│  └────────────────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────────────────┘
```

### 4.2 Git — O Controle de Versão

> 💡 **O que é:** Git é um sistema que registra **TODAS as alterações** que você faz em arquivos. É como um "Ctrl+Z infinito que funciona em equipe".

**Por que você precisa:**
- Sem Git: você altera um arquivo, algo quebra, não tem como voltar
- Com Git: cada alteração vira um "checkpoint" que você pode visitar de novo

**Conceitos essenciais (imagens valem mais que palavras):**

```
SEM GIT:
trabalho_final.docx
trabalho_final_2.docx
trabalho_final_final.docx
trabalho_final_agora_vai.docx
trabalho_final_definitivo.docx ← (esse mesmo, juro)

COM GIT:
commit abc123: "Corrige bug no cálculo"
commit abc124: "Adiciona gráfico de vendas"  
commit abc125: "Versão inicial do relatório"
```

**Comandos do dia a dia:**

```bash
# Configurar (uma vez só)
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"

# Começar um projeto
git init                    # Inicia o versionamento na pasta atual
git clone <url-do-repo>     # Baixa um repositório existente

# Ciclo diário
git status                  # Mostra o que mudou (como um "radar")
git add .                   # Prepara tudo para o checkpoint
git commit -m "mensagem"    # Cria o checkpoint
git push                    # Envia pro GitHub
git pull                    # Pega alterações do GitHub

# Emergências
git log                     # Mostra histórico de checkpoints
git checkout <hash>         # Volta no tempo (para um checkpoint anterior)
git diff                    # Mostra o que mudou linha a linha
```

### 4.3 Terraform — Infraestrutura como Código

> 💡 **O que é:** Terraform permite **criar recursos de nuvem usando arquivos de configuração**. Em vez de clicar em botões, você escreve código.

**Instalação:**
```bash
# Windows (PowerShell) — usando Chocolatey
choco install terraform

# Linux/Mac
brew install terraform

# Alternativa: baixar de https://www.terraform.io/downloads
# e colocar o executável no PATH
```

### 4.4 Docker — O "Container Engine"

> 💡 **O que é:** Docker "empacota" sua aplicação com tudo que ela precisa. Seu código + sistema + bibliotecas = uma "caixa" que roda em qualquer lugar.

**Instalação:**
```bash
# Windows: https://www.docker.com/products/docker-desktop/
# Após instalar, verifique:
docker --version    # Deve mostrar Docker 24.x
docker ps           # Deve mostrar "CONTAINER ID..." (lista vazia)
```

### 4.5 AWS CLI — Comandos da Nuvem

> 💡 **O que é:** Programa para controlar a AWS pelo terminal, sem abrir site.

```bash
choco install awscli                    # Windows
brew install awscli                    # Mac/Linux
aws configure                          # Configurar (precisa de Access Key da AWS)
```

### 4.6 kubectl — Comandos do Kubernetes

> 💡 **O que é:** O "controle remoto" do Kubernetes.

```bash
choco install kubernetes-cli            # Windows
brew install kubectl                   # Mac/Linux
kubectl version --client               # Verificar instalação
```

### 4.7 Node.js e .NET — Para as Aplicações

**Node.js (Frontend):**
```bash
# Baixar de https://nodejs.org/ (v20 LTS)
node --version   # v20.x
npm --version    # 10.x
```

**.NET SDK (Backend):**
```bash
# Baixar de https://dotnet.microsoft.com/download
dotnet --version  # 8.x
```

### 4.8 Agentes de IA

**Claude Code** (usado no workshop):
```bash
npm install -g @anthropic-ai/claude-code
```

**opencode** (alternativa open-source):
```bash
npm install -g @opencode-ai/cli
```

> 🔄 Ambos funcionam de forma similar. Se o tutorial disser "use o Claude para...", você pode substituir por "use o opencode" ou seu assistente preferido. Os conceitos (agentes, MCP, skills) são universais.

### 4.9 Verificação Final

```bash
git --version          # git 2.x
terraform version      # Terraform v1.10+
docker --version       # Docker 24+
kubectl version        # cliente 1.31+
aws --version          # aws-cli/2.x
node --version         # v20.x
dotnet --version       # 8.x
```

---

## 5. Dia 1 — Parte 1: Agentes de IA e Planejamento

### 5.1 O que é Inteligência Artificial (para este contexto)

> 💡 **Conceito:** IA Generativa é um tipo de programa que **cria conteúdo novo** (texto, código, imagens) baseado em padrões que aprendeu. Diferente de programas tradicionais (que seguem regras fixas do tipo "se X então Y"), a IA "entende" o contexto e produz respostas originais.

**Tipos de IA que você encontra:**

| Tipo | Exemplo | O que faz |
|---|---|---|
| **Chat** | ChatGPT, Claude | Conversa, responde perguntas |
| **Codificação** | Claude Code, opencode, Copilot | Escreve e executa código |
| **Imagens** | Midjourney, DALL-E | Gera imagens |
| **Música** | Suno, Udio | Gera músicas |

### 5.2 O que é um Agente de IA?

> 💡 **Diferença crucial:** Um **chat** (como o ChatGPT) só **responde**. Um **agente** (como Claude Code) também **AGE**.

**Chat comum:**
```
Você: "Crie uma VPC na AWS"
Chat: "Claro! Para criar uma VPC você precisa... [texto explicativo]"
🔚 Fim. Você faz o trabalho.
```

**Agente de IA:**
```
Você: "Crie uma VPC na AWS"
Agente: "Vou criar os arquivos Terraform! Primeiro, qual CIDR?"
       [Cria vpc.tf, versions.tf, etc.]
       "Arquivos criados. Quer que eu execute terraform apply?"
🔨 Ele FAZ o trabalho.
```

**Superpoderes de um agente:**
1. **Executa comandos** no terminal
2. **Cria e edita arquivos**
3. **Pesquisa informações atualizadas** (via MCP)
4. **Lembra do contexto** entre conversas
5. **Segue regras específicas** (guardrails)

### 5.3 Agentes do Workshop

No workshop, foram criados **DOIS** agentes especializados:

```
┌──────────────────────────────────────────────────────────────────┐
│                       EQUIPE DE IA DEVOPS                         │
│                                                                    │
│  ┌───────────────────────────────────┐  ┌───────────────────────┐ │
│  │   ARQUITETO DE SOLUÇÕES           │  │  ENGENHEIRO DEVOPS    │ │
│  │   (devops-solution-architect)     │  │  (devops-senior-      │ │
│  │                                   │  │   engineer)           │ │
│  │   Modelo: Opus (mais capaz)       │  │  Modelo: Sonnet       │ │
│  │                                   │  │  (mais rápido)        │ │
│  │   Papel: PLANEJAR                 │  │  Papel: IMPLEMENTAR   │ │
│  │                                   │  │                       │ │
│  │   • Pesquisa opções               │  │  • Cria código .tf    │ │
│  │   • Cria ADRs (documentos)        │  │  • Executa comandos   │ │
│  │   • Valida via MCP                │  │  • Segue o ADR        │ │
│  │   • NUNCA escreve código          │  │  • NUNCA decide       │ │
│  └───────────────────────────────────┘  └───────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

#### Por que DOIS agentes e não UM?

| Razão | Explicação |
|---|---|
| **Especialização** | Um foca em pensar, outro em fazer |
| **Economia** | Opus é mais caro — só usado para planejamento |
| **Qualidade** | Arquiteto pesquisa sem pressa. Engenheiro executa sem "inventar" |
| **Segurança** | Agente que só planeja NÃO pode destruir recursos |
| **Rastreabilidade** | Toda decisão tem ADR, toda execução tem log |

#### Como definir um agente

Os agentes são definidos em arquivos Markdown com instruções detalhadas:

```markdown
---
name: devops-solution-architect
description: "Planeja arquiteturas AWS e produz ADRs"
model: opus
---

Você é um Arquiteto de Soluções Sênior.

REGRAS QUE VOCÊ NUNCA QUEBRA:
- NUNCA cria arquivos .tf, .yaml ou código de infra
- NUNCA assume requisitos que não foram ditos
- NUNCA cita serviços AWS sem validar via MCP

O QUE VOCÊ SEMPRE FAZ:
- Apresenta 2+ opções com prós e contras
- Justifica decisões contra os 6 pilares Well-Architected
- Salva ADRs em docs/
```

**No opencode**, a configuração de agentes pode ser similar via `opencode.json`:

```json
{
  "agents": {
    "devops-architect": {
      "description": "Planeja arquiteturas na nuvem",
      "instructions": "agentes/arquiteto.md",
      "model": "claude-sonnet-4-20250514"
    }
  }
}
```

### 5.4 O que é MCP (Model Context Protocol)?

> 💡 **Conceito:** MCP é um **padrão aberto** para conectar IAs a ferramentas externas. Pense nele como um **"USB para IAs"** — um jeito padronizado de conectar a IA a APIs, bancos de dados e sistemas.

**Sem MCP:** A IA só sabe o que aprendeu no treinamento (dados até 2025).
- Pergunta: "Qual a versão mais recente do Terraform?"
- Resposta: "1.5.0" (desatualizado!)

**Com MCP:** A IA consulta o Terraform Registry EM TEMPO REAL.
- Pergunta: "Qual a versão mais recente do Terraform?"
- Ação: consulta MCP → registry.terraform.io
- Resposta: "1.10.3"

**MCP não é exclusivo do Claude.** O protocolo é aberto e está sendo adotado por outras ferramentas. opencode também suporta MCP.

#### MCP Servers configurados no workshop

**1. Terraform MCP Server — consulta o Terraform Registry**
```json
{
    "command": "docker",
    "args": ["run", "-i", "--rm", "hashicorp/terraform-mcp-server:0.5.2"]
}
```
Permite: buscar módulos, ver versões de providers, consultar recursos disponíveis.

**2. AWS MCP Server — consulta a AWS**
```json
{
    "command": "uvx",
    "args": [
        "mcp-proxy-for-aws@latest",
        "https://aws-mcp.us-east-1.api.aws/mcp",
        "--metadata", "AWS_REGION=us-east-1"
    ]
}
```
Permite: chamar APIs AWS, buscar documentação, recuperar "skills" prontas.

**3. EKS MCP Server — interage com Kubernetes**
```json
{
    "command": "uv",
    "args": [
        "run", "--with", "awslabs.eks-mcp-server==0.1.31",
        "python", ".claude/scripts/eks_mcp_server_fixed.py",
        "--allow-write", "--allow-sensitive-data-access"
    ]
}
```
Permite: executar `kubectl`, gerenciar recursos do Kubernetes.

### 5.5 ADRs — Architecture Decision Records

> 💡 **O que é:** ADR é um documento que explica **POR QUE** uma decisão técnica foi tomada. Ele registra o contexto, as alternativas consideradas e a justificativa.

**Por que ADRs são importantes:**
- Daqui 6 meses, você não lembra por que escolheu X em vez de Y
- Um novo membro da equipe entende as decisões sem perguntar
- Se uma decisão se provar errada, você sabe o que reconsiderar

**Exemplo real do workshop (ADR-0001, resumido):**

```markdown
# ADR-0001: VPC Multi-AZ com Subnets Públicas e Privadas

## Contexto
Precisamos de uma rede base na AWS para rodar workloads de produção.

## Opções Consideradas

### Opção A: VPC Simples (Single-AZ, sem subnets)
- Prós: Mais simples, mais barato (~$0/mês)
- Contras: Sem alta disponibilidade, sem segmentação de rede
- ⚠️ Não atende requisitos mínimos de produção

### Opção B: VPC Multi-AZ com 2 AZs (ESCOLHIDA)
- Prós: Alta disponibilidade, segmentação clara, boas práticas
- Contras: Custo de NAT Gateway (~$32/mês)
- ✅ Escolhida por ser o mínimo para produção

### Opção C: VPC Multi-AZ com 3 AZs
- Prós: Máxima resiliência
- Contras: Custo ~$97/mês (over-engineering para workshop)

## Decisão
Opção B — 2 AZs, subnets públicas + privadas, 1 NAT Gateway.

## Custo Estimado
~$65-70/mês (maioria = NAT Gateway)
```

**ADRs criados no workshop:**

| # | Título | Decisão Principal |
|---|---|---|
| 0001 | VPC Multi-AZ | 2 AZs, subnets públicas/privadas, NAT Gateway |
| 0002 | Remote Backend S3 | State no S3, locking nativo, sem DynamoDB |
| 0003 | Cluster EKS | EKS 1.31, 2x t3.medium, ON_DEMAND |
| 0004 | OIDC GitHub + AWS | Autenticação federada para CI/CD |
| 0005 | Pipeline CI/CD | GitHub Actions com path-filtered triggers |
| 0006 | ArgoCD GitOps | Deploy contínuo via ArgoCD |

### 5.6 Implementation Logs

Junto com cada ADR, o Engenheiro produziu um **Implementation Log** (`IMPL-ADR-XXXX-YYYY-MM-DD.md`) registrando:
- O que foi criado (arquivos, recursos, comandos)
- Desvios do ADR original
- Validações pós-deploy
- Próximos passos

---

## 6. Dia 1 — Parte 2: Infraestrutura como Código com Terraform

### 6.1 Por que Infraestrutura como Código?

> 💡 **Problema:** Clicar em botões na AWS para criar recursos é:
> - ❌ **Lento** (30-40 minutos para uma VPC)
> - ❌ **Propenso a erro** (esquece um passo)
> - ❌ **Não reproduzível** (outra pessoa faz diferente)
> - ❌ **Não versionável** (ninguém sabe o que foi feito)

> ✅ **Solução com IaC:** Um arquivo de texto que descreve a infraestrutura:
> - ✅ **Rápido** (2 minutos para criar)
> - ✅ **Consistente** (sempre o mesmo resultado)
> - ✅ **Versionável** (guarda no Git)
> - ✅ **Auditável** (cada mudança tem registro)

### 6.2 Como o Terraform Funciona

> 💡 **Conceito:** Terraform usa **declaração** — você diz o **resultado final** e ele descobre como chegar lá.

**Abordagem tradicional (imperativa):**
```
1. Crie uma VPC
2. Habilite DNS
3. Crie uma subnet
4. Associe a subnet à VPC
```
Você diz o **COMO**.

**Abordagem Terraform (declarativa):**
```
Estado desejado: VPC com DNS habilitado, 1 subnet associada
```
Você diz o **QUE**. Terraform descobre o **COMO**.

**Ciclo de vida:**

```mermaid
graph LR
    A[📝 Código .tf] --> B[terraform init]
    B --> C[terraform plan]
    C --> D[👀 Revisão humana]
    D --> E[terraform apply]
    E --> F[📊 terraform.tfstate]
    F --> A
```

### 6.3 Anatomia de um Projeto Terraform

```
meu-projeto/
├── versions.tf       → Versão do Terraform + providers
├── main.tf           → Provider + configuração geral
├── variables.tf      → Declaração de variáveis
├── outputs.tf        → Valores de saída
├── tags.tf           → Tags padronizadas
├── vpc.tf            → Recursos de VPC
└── envs/
    ├── dev.tfvars           → Valores para dev
    └── production.tfvars    → Valores para prod
```

#### Exemplo 1: `versions.tf`

```hcl
terraform {
  required_version = ">= 1.10.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"    # Provider oficial da AWS
      version = "~> 6.0"           # Qualquer versão 6.x
    }
  }
}
```

**Linha a linha:**
- `required_version` — Versão mínima do Terraform
- `required_providers` — Quais "conectores" baixar
- `source = "hashicorp/aws"` — Provider oficial da HashiCorp para AWS
- `version = "~> 6.0"` — Aceita 6.0, 6.1, 6.2... mas não 7.0

> ☁️ **Multi-cloud:** Para usar Azure em vez de AWS, troque:
> ```hcl
> required_providers {
>   azurerm = {
>     source  = "hashicorp/azurerm"
>     version = "~> 4.0"
>   }
> }
> ```

#### Exemplo 2: `main.tf` (Provider)

```hcl
provider "aws" {
  region = "us-east-1"

  default_tags {
    tags = {
      Project     = "workshop-devops"
      Environment = "production"
      ManagedBy   = "terraform"
      Stack       = "networking"
    }
  }
}
```

**`default_tags`** aplica as mesmas tags a **TODOS** os recursos criados. Isso ajuda a identificar quem criou o quê para fins de cobrança e organização.

#### Exemplo 3: `variables.tf`

```hcl
variable "aws_region" {
  description = "Região AWS"
  type        = string
  default     = "us-east-1"
}

variable "vpc" {
  description = "Configurações da VPC"
  type = object({
    name                    = string
    cidr                    = string
    public_subnet_cidrs     = list(string)
    private_subnet_cidrs    = list(string)
    availability_zones      = list(string)
    enable_flow_logs        = bool
    flow_log_retention_days = number
  })
}
```

**Por que agrupar em objetos?** Melhor que 10 variáveis soltas:
```hcl
# ❌ Bagunçado
var.vpc_name
var.vpc_cidr
var.vpc_az_1
var.vpc_az_2
# ...

# ✅ Organizado
var.vpc.name
var.vpc.cidr
var.vpc.availability_zones
```

#### Exemplo 4: `outputs.tf`

```hcl
output "vpc_id" {
  description = "ID da VPC"
  value       = aws_vpc.this.id
}

output "public_subnet_ids" {
  description = "IDs das subnets públicas"
  value       = aws_subnet.public[*].id
}
```

Outputs são "telefones para contato" — outros módulos ou pessoas podem consultar esses valores.

#### Exemplo 5: Resource (o coração do Terraform)

```hcl
resource "aws_vpc" "this" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "workshop-ai-vpc"
  }
}
```

**Sintaxe:**
```
resource "tipo" "nome_local" {
  config1 = valor1
  config2 = valor2
}
```

- `"aws_vpc"` = Tipo do recurso (VPC da AWS)
- `"this"` = Nome local (referência dentro do Terraform)
- Depois do `apply`, você acessa: `aws_vpc.this.id`

### 6.4 Comandos Essenciais (Explicados)

```bash
# 📥 INIT — Prepara o terreno
# Baixa os providers, configura o backend
terraform init

# ✨ FMT — Formata o código
# Ajeita indentação e espaçamento (padrão HashiCorp)
terraform fmt

# ✅ VALIDATE — Verifica se está correto
# Checa sintaxe, tipos, referências
terraform validate

# 👁️ PLAN — Mostra o que vai acontecer
# "Rascunho" das mudanças (sem executar)
terraform plan

# 🚀 APPLY — Executa as mudanças
# Cria/altera/destrói recursos
terraform apply

# 💥 DESTROY — Remove TUDO
# CUIDADO! Remove todos os recursos gerenciados
terraform destroy
```

### 6.5 Primeira Stack: VPC Completa

Aqui está o código **completo** da primeira VPC do workshop, comentado para você entender CADA LINHA:

**Arquivo: `01-networking-stack-ai/versions.tf`**
```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

**Arquivo: `01-networking-stack-ai/providers.tf`**
```hcl
provider "aws" {
  region = var.aws_region       # A região vem de uma variável
  default_tags {
    tags = var.default_tags     # Tags padrão para TODOS os recursos
  }
}
```

**Arquivo: `01-networking-stack-ai/variables.tf`**
```hcl
variable "aws_region" {
  description = "Região AWS onde os recursos serão criados"
  type        = string
  default     = "us-east-1"
}

variable "vpc_name" {
  description = "Prefixo de nome para a VPC"
  type        = string
  default     = "workshop-ai-vpc"
}

variable "vpc_cidr" {
  description = "Bloco CIDR da VPC"
  type        = string
  default     = "10.0.0.0/16"
  validation {
    condition     = can(cidrhost(var.vpc_cidr, 0))
    error_message = "O valor deve ser um CIDR válido."
  }
}

variable "environment" {
  description = "Ambiente (production, staging, development)"
  type        = string
  default     = "production"
  validation {
    condition     = contains(["production", "staging", "development"], var.environment)
    error_message = "Ambiente inválido."
  }
}

variable "availability_zones" {
  description = "Zonas de disponibilidade"
  type        = list(string)
  default     = ["us-east-1a", "us-east-1b"]
}

variable "public_subnet_cidrs" {
  description = "CIDRs das subnets públicas"
  type        = list(string)
  default     = ["10.0.1.0/20", "10.0.16.0/20"]
}

variable "private_subnet_cidrs" {
  description = "CIDRs das subnets privadas"
  type        = list(string)
  default     = ["10.0.64.0/20", "10.0.80.0/20"]
}

variable "enable_dns_hostnames" {
  description = "Habilitar DNS hostnames na VPC"
  type        = bool
  default     = true
}

variable "enable_dns_support" {
  description = "Habilitar suporte DNS na VPC"
  type        = bool
  default     = true
}

variable "enable_nat_gateway" {
  description = "Habilitar NAT Gateways"
  type        = bool
  default     = true
}

variable "single_nat_gateway" {
  description = "Usar apenas 1 NAT Gateway (economia)"
  type        = bool
  default     = false
}

variable "default_tags" {
  description = "Tags padrão para todos os recursos"
  type        = map(string)
  default = {
    Project     = "workshop-devops-na-nuvem-ia"
    Environment = "production"
    ManagedBy   = "terraform"
    Stack       = "01-networking-stack-ai"
  }
}
```

**Arquivo: `01-networking-stack-ai/vpc.tf`** (arquivo principal com TODOS os recursos)

```hcl
# ===== LOCALS (variáveis calculadas internamente) =====
locals {
  az_count = length(var.availability_zones)
  nat_gateway_count = var.enable_nat_gateway ? (var.single_nat_gateway ? 1 : local.az_count) : 0
  name_prefix = var.vpc_name
}

# ===== 1. VPC =====
resource "aws_vpc" "this" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = var.enable_dns_hostnames
  enable_dns_support   = var.enable_dns_support
  tags = { Name = local.name_prefix }
}

# ===== 2. INTERNET GATEWAY =====
# Porta de entrada/saída para a Internet
resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags = { Name = "${local.name_prefix}-igw" }
}

# ===== 3. PUBLIC SUBNETS =====
# Subnets com acesso direto à Internet
resource "aws_subnet" "public" {
  count = local.az_count

  vpc_id                  = aws_vpc.this.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true    # Dá IP público automaticamente

  tags = {
    Name = "${local.name_prefix}-public-${var.availability_zones[count.index]}"
    Type = "Public"
  }
}

# ===== 4. PRIVATE SUBNETS =====
# Subnets SEM acesso direto à Internet
resource "aws_subnet" "private" {
  count = local.az_count

  vpc_id            = aws_vpc.this.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name = "${local.name_prefix}-private-${var.availability_zones[count.index]}"
    Type = "Private"
  }
}

# ===== 5. ELASTIC IPs =====
# IPs públicos fixos para os NAT Gateways
resource "aws_eip" "nat" {
  count = local.nat_gateway_count
  domain = "vpc"
  tags = { Name = "${local.name_prefix}-nat-eip-${var.availability_zones[count.index]}" }
  depends_on = [aws_internet_gateway.this]
}

# ===== 6. NAT GATEWAYS =====
# Permitem que subnets privadas acessem a Internet (saída apenas)
resource "aws_nat_gateway" "this" {
  count = local.nat_gateway_count
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  tags = { Name = "${local.name_prefix}-nat-${var.availability_zones[count.index]}" }
  depends_on = [aws_internet_gateway.this]
}

# ===== 7. PUBLIC ROUTE TABLE =====
# Tabela de roteamento para subnets públicas
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  tags = { Name = "${local.name_prefix}-public-rt" }
}

# Rota padrão: tudo que sair → Internet Gateway
resource "aws_route" "public_internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.this.id
}

# Associa a route table a cada subnet pública
resource "aws_route_table_association" "public" {
  count = local.az_count
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# ===== 8. PRIVATE ROUTE TABLES =====
# Tabelas de roteamento para subnets privadas (uma por AZ)
resource "aws_route_table" "private" {
  count = local.az_count
  vpc_id = aws_vpc.this.id
  tags = { Name = "${local.name_prefix}-private-rt-${var.availability_zones[count.index]}" }
}

# Rota padrão: tudo que sair → NAT Gateway
resource "aws_route" "private_nat" {
  count = var.enable_nat_gateway ? local.az_count : 0
  route_table_id         = aws_route_table.private[count.index].id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.this[var.single_nat_gateway ? 0 : count.index].id
}

# Associa a route table a cada subnet privada
resource "aws_route_table_association" "private" {
  count = local.az_count
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}
```

#### Se fosse fazer manualmente (sem Terraform, sem IA)

```
1. Acessar https://console.aws.amazon.com/vpc
2. Clicar "Create VPC"
3. Preencher: Name = workshop-ai-vpc, CIDR = 10.0.0.0/16
4. Clicar "Create"
5. Clicar "Internet Gateways" → "Create"
6. Preencher nome, clicar "Create"
7. Selecionar IGW, clicar "Actions" → "Attach to VPC"
8. Clicar "Subnets" → "Create subnet" (repetir para 4 subnets)
9. Clicar "Route Tables"
10. Criar route tables, adicionar rotas, associar subnets
11. Clicar "Elastic IPs" → "Allocate"
12. Clicar "NAT Gateways" → "Create"
13. Selecionar subnet pública, associar EIP

⏱️ TEMPO ESTIMADO: 30-45 minutos de cliques
😰 CHANCE DE ERRO: Alta (fácil esquecer um passo)
```

**Com Terraform:**
- 5 minutos para escrever o código
- 2 minutos para `terraform apply`
- ✅ Consistente, versionado, auditável

---

## 7. Dia 1 — Parte 3: Redes na Nuvem (VPC, Subnets, NAT, Flow Logs)

### 7.1 Entendendo Redes — A Analogia do Condomínio

Para entender redes na nuvem, imagine um **condomínio residencial**:

```
🏘️ VPC = CONDOMÍNIO (seu espaço privado na nuvem)
     Endereço: 10.0.0.0/16 (65.536 endereços disponíveis)
│
├── 🚪 INTERNET GATEWAY = Portaria principal
│   → Portaria que liga o condomínio à rua (Internet)
│   → Todos que saem/entram passam por aqui
│
├── 🏠 SUBNETS PÚBLICAS = Área comum (portaria aberta)
│   → Casa A (AZ us-east-1a): 10.0.1.0/20
│   → Casa B (AZ us-east-1b): 10.0.16.0/20
│   → Quem entra na portaria chega aqui
│   → Aqui ficam: porteiros (load balancers), recepção (NAT GW)
│
├── 🏠 SUBNETS PRIVADAS = Seu apartamento (portaria fechada)
│   → Casa C (AZ us-east-1a): 10.0.64.0/20
│   → Casa D (AZ us-east-1b): 10.0.80.0/20
│   → Só sai pela garagem (NAT Gateway). Ninguém entra sem chave
│   → Aqui ficam: seus servidores, bancos de dados
│
├── 🚗 NAT GATEWAY = Motorista da garagem
│   → Você pode SAIR (pedir comida, receber entrega)
│   → Ninguém pode ENTRAR pela garagem
│   → Custa ~$32/mês (salário do motorista)
│
├── 🗺️ ROUTE TABLE = Placas de sinalização
│   → "Se for para a rua, vá pela portaria principal"
│   → "Se for para dentro do condomínio, use o elevador"
│
└── 📹 VPC FLOW LOGS = Câmeras de segurança
    → Registram TODAS as visitas (quem entrou, saiu, tentou)
    → Útil para: investigar problemas, auditoria, segurança
```

### 7.2 Glossário Visual de Redes

```mermaid
graph TB
    INTERNET((🌐 Internet))
    IGW[🚪 Internet Gateway<br/>Portaria Principal]
    
    subgraph VPC["🏘️ VPC — 10.0.0.0/16"]
        
        subgraph AZ_A["Availability Zone A"]
            PUB_A["🏠 Subnet Pública<br/>10.0.1.0/20"]
            PRIV_A["🏠 Subnet Privada<br/>10.0.64.0/20"]
            NAT_A[🚗 NAT Gateway]
        end
        
        subgraph AZ_B["Availability Zone B"]
            PUB_B["🏠 Subnet Pública<br/>10.0.16.0/20"]
            PRIV_B["🏠 Subnet Privada<br/>10.0.80.0/20"]
        end
        
        RT_PUB["🗺️ Route Table Pública<br/>0.0.0.0/0 → IGW"]
        RT_PRIV["🗺️ Route Table Privada<br/>0.0.0.0/0 → NAT GW"]
    end
    
    INTERNET --- IGW
    IGW --> RT_PUB
    RT_PUB --> PUB_A
    RT_PUB --> PUB_B
    RT_PRIV --> PRIV_A
    RT_PRIV --> PRIV_B
    PUB_A --- NAT_A
    NAT_A -->|saída| IGW
    PRIV_A -.->|acesso à Internet| NAT_A
    PRIV_B -.->|acesso à Internet| NAT_A
```

### 7.3 CIDR — O "CEP" das Redes

> 💡 **CIDR** é um jeito compacto de representar blocos de endereços IP.

`10.0.0.0/16` significa: "todos os IPs de 10.0.0.0 até 10.0.255.255"

**Entendendo a notação:**

| CIDR | Máscara | Endereços | Uso típico |
|---|---|---|---|
| `/16` | 255.255.0.0 | 65.536 | VPC inteira (cidade inteira) |
| `/20` | 255.255.240.0 | 4.096 | Subnet (bairro) |
| `/24` | 255.255.255.0 | 256 | Subnet pequena (rua) |
| `/28` | 255.255.255.240 | 16 | Subnet minúscula (prédio) |

**Cálculo rápido:** `2^(32 - /num)` = número de endereços.
- `/16`: 2^(32-16) = 2^16 = 65.536
- `/20`: 2^(32-20) = 2^12 = 4.096
- `/24`: 2^(32-24) = 2^8 = 256

### 7.4 Flow Logs — As Câmeras da VPC

No workshop, os VPC Flow Logs foram adicionados como recurso condicional. Aqui está o código completo:

**Arquivo: `01-networking-stack-ai/vpc.flow-logs.tf`**

```hcl
# Log Group no CloudWatch (onde os logs ficam armazenados)
resource "aws_cloudwatch_log_group" "vpc_flow_logs" {
  count = var.vpc.enable_flow_logs ? 1 : 0

  name              = "/aws/vpc/flow-logs/${var.project.name}-${var.project.environment}"
  retention_in_days = var.vpc.flow_log_retention_days

  tags = { Name = "${var.project.name}-${var.project.environment}-vpc-flow-logs" }
}

# IAM Role (permissão para o VPC escrever logs)
resource "aws_iam_role" "vpc_flow_logs" {
  count = var.vpc.enable_flow_logs ? 1 : 0

  name = "${var.project.name}-${var.project.environment}-vpc-flow-logs-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = { Service = "vpc-flow-logs.amazonaws.com" }
      Action = "sts:AssumeRole"
    }]
  })

  tags = { Name = "${var.project.name}-${var.project.environment}-vpc-flow-logs-role" }
}

# IAM Policy (o que o role pode fazer)
resource "aws_iam_role_policy" "vpc_flow_logs" {
  count = var.vpc.enable_flow_logs ? 1 : 0

  name = "${var.project.name}-${var.project.environment}-vpc-flow-logs-policy"
  role = aws_iam_role.vpc_flow_logs[0].id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams"
      ]
      Resource = "${aws_cloudwatch_log_group.vpc_flow_logs[0].arn}:*"
    }]
  })
}

# O Flow Log propriamente dito
resource "aws_flow_log" "this" {
  count = var.vpc.enable_flow_logs ? 1 : 0

  vpc_id          = aws_vpc.this.id
  traffic_type    = "ALL"          # Registra tráfego ACEITO e REJEITADO
  iam_role_arn    = aws_iam_role.vpc_flow_logs[0].arn
  log_destination = aws_cloudwatch_log_group.vpc_flow_logs[0].arn

  tags = { Name = "${var.project.name}-${var.project.environment}-vpc-flow-log" }

  depends_on = [
    aws_iam_role_policy.vpc_flow_logs,
    aws_cloudwatch_log_group.vpc_flow_logs,
  ]
}
```

**Por que `count = ... ? 1 : 0`?** Isso torna o recurso **condicional**. Se `enable_flow_logs = false`, o recurso não é criado. Economia para ambientes de desenvolvimento.

### 7.5 Skills — Ensinando o Agente a Fazer Deploy

> 💡 **O que é uma Skill:** Uma receita passo-a-passo que ensina o agente de IA a executar uma tarefa específica.

**No workshop**, a primeira skill foi `terraform-deploy`:

```
/skill-creator Crie uma skill para deploy de stacks Terraform.
```

**O que a skill faz:**
1. Lista todas as stacks (pastas com arquivos `.tf`)
2. Para cada stack: `fmt` → `validate` → `plan` → `apply`
3. Mostra status de cada passo

**Como usar:**
```
/terraform-deploy                     # Deploy de todas as stacks
/terraform-deploy 01-networking-stack-ai  # Só uma stack
```

### 7.6 Rules — Estabelecendo Padrões

> 💡 **O que é uma Rule:** Enquanto Skills ensinam **como fazer**, Rules definem **como DEVE ser feito**.

**Principais regras estabelecidas:**

**1. Nomes de recursos (sem repetir o tipo):**
```hcl
# ✅ Correto
resource "aws_route_table" "public" {}

# ❌ Errado
resource "aws_route_table" "public_route_table" {}
```

**2. `this` para quando só tem um do tipo:**
```hcl
resource "aws_vpc" "this" {}           # ✅ Só tem uma VPC
resource "aws_subnet" "public" {}      # ✅ Nome semântico (várias)
```

**3. Arquivos no padrão `recurso.conceito.tf`:**
```
vpc.tf                       → VPC + Internet Gateway
vpc.public-subnets.tf        → Subnets públicas
vpc.private-subnets.tf       → Subnets privadas
vpc.public-route-table.tf    → Route table pública
vpc.private-route-table.tf   → Route tables privadas
vpc.nat-gateway.tf           → NAT Gateways + EIPs
vpc.flow-logs.tf             → Flow Logs
```

**4. Variáveis agrupadas, valores separados por ambiente:**
```
envs/
├── dev.tfvars
├── staging.tfvars
└── production.tfvars
```

---

## 8. Dia 1 — Parte 4: Remote State e Boas Práticas

### 8.1 State do Terraform — O Coração do Sistema

> 💡 O **state** é um arquivo que o Terraform usa para saber **o que já existe** na nuvem. É como uma "fotografia" da infraestrutura.

**Problema do state local (no seu PC):**
- João cria uma VPC → state salvo no PC do João
- Maria tenta mudar algo → state desatualizado no PC da Maria
- Maria aplica → SOBRESCREVE a VPC do João! 😱

**Solução: State remoto (no S3)**
- State fica em um bucket S3 compartilhado
- Se alguém está usando, outro é bloqueado (LOCKING)
- Versionamento permite voltar atrás

### 8.2 Criando o Remote Backend

**Stack: `00-remote-backend-stack-ai`**

```hcl
# s3.tf — O bucket
resource "aws_s3_bucket" "state" {
  bucket = "dvn-workshop-production-terraform-state"
}

# s3.versioning.tf — Guarda versões antigas
resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id
  versioning_configuration { status = "Enabled" }
}

# s3.encryption.tf — Criptografia AES256
resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# s3.lifecycle.tf — Expira versões antigas
resource "aws_s3_bucket_lifecycle_configuration" "state" {
  bucket = aws_s3_bucket.state.id
  rule {
    id     = "expire-noncurrent-versions"
    status = "Enabled"
    noncurrent_version_expiration {
      noncurrent_days = 90
    }
  }
}

# s3.public-access.tf — Bloqueia acesso público
resource "aws_s3_bucket_public_access_block" "state" {
  bucket = aws_s3_bucket.state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

**Paradoxo:** O state do bucket S3 fica LOCAL (único state que não está no S3). É o "ovo e a galinha" — o bucket precisa existir para guardar states, mas seu state precisa ir em algum lugar.

### 8.3 Configurando o Backend nas Stacks Consumidoras

```hcl
terraform {
  backend "s3" {
    bucket       = "dvn-workshop-production-terraform-state"
    key          = "networking/terraform.tfstate"   # CAMINHO ÚNICO!
    region       = "us-east-1"
    use_lockfile = true    # Locking sem DynamoDB
    encrypt      = true
  }

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

**`use_lockfile = true`** (Terraform >= 1.10.0) usa o locking nativo do S3. Antes disso, era necessário criar uma tabela DynamoDB separada só para o locking.

### 8.4 Migrando do State Local para Remoto

```bash
terraform init -migrate-state
```

O Terraform pergunta se você quer copiar o state local para o S3. Responda `yes`.

### 8.5 Consumindo Outputs de Outra Stack

No workshop, a stack EKS precisava saber as subnets da stack VPC. Usou-se `terraform_remote_state`:

```hcl
# Na stack 02-eks-stack-ai
data "terraform_remote_state" "networking" {
  backend = "s3"
  config = {
    bucket = "dvn-workshop-production-terraform-state"
    key    = "networking/terraform.tfstate"
    region = "us-east-1"
  }
}

# Uso:
# data.terraform_remote_state.networking.outputs.vpc_id
# data.terraform_remote_state.networking.outputs.private_subnet_ids
```

---

## 9. Dia 2 — Parte 1: Containers e Docker

### 9.1 O Problema Clássico: "Funciona na Minha Máquina"

**Cena de todo desenvolvedor:**

```
Programador: "Pronto, app finalizada! Enviando para homologação."
   [2 horas depois]
DevOps: "Não funciona. Dá erro na biblioteca X."
Programador: "Ué, na minha máquina funciona..."
DevOps: "Sua máquina é Windows? O servidor é Linux."
Programador: "Ah, então deve ser isso..."
```

**Raiz do problema:**

```
MÁQUINA DO DEV                        SERVIDOR DE PRODUÇÃO
├── Windows 11                         ├── Ubuntu 22.04
├── Python 3.11                        ├── Python 3.8
├── Node 20.0                          ├── Node 16.4
├── PostgreSQL 15                      ├── MySQL 8
├── Dependência A v2                   ├── Dependência A v1
├── Dependência B instalada global     ├── Dependência B ausente
└── "Funciona!"                        └── "Não funciona!"
```

**Diferenças entre ambientes causam BUGS.**

### 9.2 O que é um Container?

> 💡 **Container** = Sua aplicação + TUDO que ela precisa para rodar, empacotado em uma "caixa" que funciona em qualquer lugar.

**Analogia:** Mudança de casa.

```
🚚 SEM CONTAINER:
Você se mudou, mas esqueceu os móveis na casa antiga.
Chegou na casa nova e não tem nada para montar.
→ "Funciona na minha máquina" = "Meus móveis estão na outra casa"

📦 COM CONTAINER:
Tudo que você precisa está dentro da caixa.
Chegou na casa nova? Só abrir a caixa.
→ Tudo funciona, em qualquer lugar.
```

### 9.3 Container vs Máquina Virtual

```mermaid
graph LR
    subgraph "Máquina Virtual (VM)"
        A1[App A<br/>Bibliotecas<br/>SO Convidado<br/>Linux/Win]
        A2[App B<br/>Bibliotecas<br/>SO Convidado<br/>Linux/Win]
        H[Hypervisor<br/>VMware, Hyper-V]
        S[Sistema Host<br/>Servidor Físico]
    end

    subgraph "Container"
        B1[App A<br/>Bibliotecas]
        B2[App B<br/>Bibliotecas]
        E[Container Engine<br/>Docker, containerd]
        S2[Sistema Host<br/>Compartilha o kernel]
    end
```

| Característica | VM | Container |
|---|---|---|
| **Tamanho** | GB (SO completo) | MB (só app + libs) |
| **Inicialização** | Minutos | Segundos |
| **Memória** | GB (SO inteiro) | MB (só o necessário) |
| **Isolamento** | Total (cada VM é isolada) | Bom (compartilha kernel) |
| **O que contém** | Kernel + SO + App | Só App + libs (sem kernel) |

**Por que containers são menores?** Containers COMPARTILHAM o kernel do sistema host. VMs têm CADA UMA seu próprio kernel.

### 9.4 Docker — O "Container Engine" mais Famoso

> 💡 **Docker** é a ferramenta mais popular para criar, executar e gerenciar containers.

**Comandos básicos:**

```bash
# Listar containers rodando
docker ps

# Ver imagens baixadas
docker images

# Baixar imagem pronta
docker pull node:20-alpine

# Rodar um container (e acessar)
docker run -it node:20-alpine /bin/sh

# Rodar em background
docker run -d -p 3000:3000 --name meu-app minha-imagem

# Ver logs
docker logs meu-app

# Parar
docker stop meu-app

# Remover
docker rm meu-app
```

**Ecossistema Docker:**

```mermaid
graph LR
    DF[Dockerfile<br/>📝 Receita] --> |docker build| IMG[🖼️ Imagem<br/>Arquivo binário]
    IMG --> |docker push| REG[📦 Registry<br/>Docker Hub / ECR]
    REG --> |docker pull| IMG2[🖼️ Imagem]
    IMG2 --> |docker run| C[▶️ Container<br/>App rodando]
```

### 9.5 Dockerfile — A Receita do Container

> 💡 **Dockerfile** é um arquivo de texto com instruções de como construir sua imagem. Como uma **receita de bolo**.

**Estrutura básica:**

```dockerfile
# FROM — Qual imagem base usar?
FROM node:20-alpine

# WORKDIR — Pasta de trabalho dentro do container
WORKDIR /app

# COPY — Copiar arquivos do seu PC para a imagem
COPY package.json .
COPY . .

# RUN — Comandos durante a construção
RUN npm install

# EXPOSE — Qual porta o container escuta
EXPOSE 3000

# CMD — Comando executado ao iniciar
CMD ["node", "server.js"]
```

#### Multi-stage Build — A técnica avançada

> 💡 **Problema:** Para compilar um app, você precisa de SDK. Mas SDK ocupa GB. Você não quer o SDK na imagem final.

> ✅ **Solução:** Use **dois estágios**:
> - **Estágio 1 (builder):** SDK + ferramentas pesadas = compila o app
> - **Estágio 2 (runner):** Só o runtime + app compilado = imagem pequena

**Exemplo real do workshop — Frontend (Next.js):**

```dockerfile
# ===== ESTÁGIO 1: DEPENDÊNCIAS =====
FROM node:20-alpine AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production

# ===== ESTÁGIO 2: BUILD =====
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

# ===== ESTÁGIO 3: RUNTIME (IMAGEM FINAL) =====
FROM node:20-alpine AS runner

# Cria usuário não-root (segurança)
RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

WORKDIR /app

# Copia SÓ os artefatos do build (sem SDK!)
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

# Troca para usuário não privilegiado
USER nextjs

EXPOSE 3000
ENV PORT=3000 HOSTNAME=0.0.0.0

# Healthcheck
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:3000/api/health || exit 1

CMD ["node", "server.js"]
```

**Resultado:** De ~2GB (com SDK) para ~200MB (só runtime). **10x menor!** 🎉

**Exemplo real do workshop — Backend (.NET 8):**

```dockerfile
# ===== ESTÁGIO 1: BUILD =====
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS builder
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app

# ===== ESTÁGIO 2: RUNTIME =====
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS runner
RUN addgroup --system --gid 1001 dotnet && \
    adduser --system --uid 1001 dotnetuser
WORKDIR /app
COPY --from=builder /app .
USER dotnetuser
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:8080/backend/health || exit 1
CMD ["dotnet", "YoutubeLiveApp.dll"]
```

### 9.6 Práticas de Segurança em Dockerfiles

```dockerfile
# 1. NON-ROOT — Não roda como administrador
RUN adduser --system --uid 1001 appuser
USER appuser

# 2. READ-ONLY — Sistema de arquivos somente leitura
# (configurado no Kubernetes, não no Dockerfile)

# 3. HEALTHCHECK — Verifica se app está saudável
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
    CMD wget --spider http://localhost:3000/health || exit 1

# 4. MÍNIMO DE PACOTES — Alpine em vez de Ubuntu
FROM node:20-alpine        # ~5MB de SO
# FROM node:20              # ~200MB de SO (NÃO USE)

# 5. MULTI-STAGE — SDK só no build, não no runtime
```

### 9.7 O que é CRI?

> 💡 **CRI (Container Runtime Interface)** é um **padrão** que define como o Kubernetes se comunica com o executador de containers.

**Analogia:** CRI é como uma **tomada elétrica padronizada**:
- O Kubernetes é a parede (tomada)
- Docker, containerd, CRI-O são plugues que encaixam na tomada

**Runtimes compatíveis com CRI:**
- **containerd** — O padrão atual do Kubernetes (mais leve que Docker)
- **CRI-O** — Feito pela Red Hat, focado em Kubernetes
- **Docker** — O mais famoso, mas substituído pelo containerd como padrão

### 9.8 Registro de Containers (ECR, Docker Hub)

> 💡 **Registry** é onde as imagens Docker são armazenadas. Como o "YouTube de imagens".

**Comandos para publicar:**

```bash
# 1. Login
aws ecr get-login-password --region us-east-1 | \
    docker login --username AWS --password-stdin \
    123456.dkr.ecr.us-east-1.amazonaws.com

# 2. Taggear (adicionar "endereço" à imagem)
docker tag minha-imagem:latest 123456.dkr.ecr.us-east-1.amazonaws.com/repo:latest

# 3. Enviar
docker push 123456.dkr.ecr.us-east-1.amazonaws.com/repo:latest
```

### 9.9 Skill Dockerfile Generator

No workshop, o instrutor criou uma Skill que:
1. Detecta a linguagem da aplicação (Node.js, .NET, Python, Go)
2. Gera o Dockerfile otimizado (multi-stage, Alpine, non-root)
3. Constrói a imagem (`docker build`)
4. Testa o healthcheck
5. Informa o resultado

**Prompt usado:**
> `/skill-creator Crie uma skill para criação de Dockerfiles. Recebe a pasta da app, analisa a linguagem, cria Dockerfile multi-stage com Alpine, non-root e healthcheck. Deve testar o container.`

---

## 10. Dia 2 — Parte 2: Kubernetes e Orquestração

### 10.1 O Problema que o Kubernetes Resolve

**Você tem containers. E agora?**

| Problema | Solução Kubernetes |
|---|---|
| Container morre | Kubernetes cria outro automaticamente |
| Servidor (nó) cai | Kubernetes move os containers |
| Muitas visitas | Kubernetes cria mais cópias (scale up) |
| Poucas visitas | Kubernetes reduz cópias (scale down) |
| Atualizar sem downtime | Rolling update |
| Um container consome toda a memória | Resource limits |

> 💡 **Kubernetes (K8s)** é um **orquestrador de containers**. Ele gerencia automaticamente onde e como seus containers rodam, escala, se recuperam de falhas e são atualizados.

**Analogia:** 
- **Docker** = Caixas organizadoras
- **Kubernetes** = Gerente do armazém que decide onde colocar cada caixa, quantas cópias manter, e o que fazer quando uma caixa quebra

### 10.2 Para Leigos: A Fábrica de Widgets

```
FÁBRICA (CLUSTER KUBERNETES)
│
├── GERENTE GERAL (Control Plane)
│   ├── Secretária (API Server) — Recebe pedidos (kubectl apply)
│   ├── Livro de Registro (etcd) — Anota TUDO que acontece
│   ├── Supervisor (Scheduler) — Decide em qual máquina cada tarefa vai
│   └── Coordenador (Controller Manager) — Garante que tudo funcione
│
├── GALPÃO 1 (Node 1 — t3.medium)
│   ├── Máquina A (Pod: backend)
│   └── Máquina B (Pod: frontend)
│
├── GALPÃO 2 (Node 2 — t3.medium)
│   ├── Máquina C (Pod: backend)
│   └── Máquina D (Pod: frontend)
│
└── BALCÃO DE ATENDIMENTO (Service)
    ├── Guichê para o Frontend (porta 3000)
    └── Guichê para o Backend (porta 8080)
```

### 10.3 Conceitos Essenciais (Com Diagramas)

#### Pod — O "Container" do Kubernetes

> 💡 **Pod** é a menor unidade que o Kubernetes gerencia. É 1 ou mais containers que rodam juntos.

```mermaid
graph LR
    subgraph "Node (Servidor)"
        subgraph "Pod Backend"
            C1[Container: backend<br/>Porta 8080]
        end
        subgraph "Pod Frontend"
            C2[Container: frontend<br/>Porta 3000]
        end
    end
```

**YAML de um Pod (simplificado):**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: backend-pod
spec:
  containers:
    - name: backend
      image: 123456.dkr.ecr.us-east-1.amazonaws.com/dvn-workshop/production/backend:sha-abc123
      ports:
        - containerPort: 8080
```

#### Deployment — O "Gerente de Réplicas"

> 💡 **Deployment** diz: "Quero sempre 2 cópias deste Pod rodando."

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2                  # 2 cópias sempre rodando
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0        # Zero downtime
  template:
    spec:
      containers:
        - name: backend
          image: 123456.dkr.ecr.us-east-1.amazonaws.com/dvn-workshop/production/backend:sha-abc123
          ports:
            - containerPort: 8080
```

**O Deployment faz:** Se um pod morre, cria outro. Se você atualiza a imagem, faz rollout gradual (1 pod de cada vez).

#### Service — O "Balcão de Atendimento"

> 💡 **Problema:** Pods são temporários. Quando um morre e outro nasce, o IP muda.
> ✅ **Solução:** Service tem um IP fixo e distribui tráfego entre os pods ativos.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: NodePort               # Acessível de fora do cluster
  selector:
    app.kubernetes.io/name: backend
  ports:
    - port: 8080
```

**Tipos de Service:**

| Tipo | Acesso | Uso |
|---|---|---|
| `ClusterIP` | Só dentro do cluster | Comunicação interna |
| `NodePort` | Porta fixa em cada node | Acesso externo básico |
| `LoadBalancer` | LB do provedor cloud | Produção (cria ALB na AWS) |

#### PodDisruptionBudget — O "Seguro"

> 💡 Garante que nunca fique com ZERO pods rodando.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: backend-pdb
spec:
  minAvailable: 1               # Pelo menos 1 pod disponível
  selector:
    matchLabels:
      app.kubernetes.io/name: backend
```

### 10.4 Probes — Sondas de Saúde

> 💡 O Kubernetes precisa saber se seu container está **VIVO** e **PRONTO**.

```yaml
livenessProbe:           # "Está VIVO?" Se falhar → reinicia
  httpGet:
    path: /backend/health
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10

readinessProbe:          # "Está PRONTO para receber tráfego?" Se falhar → tira do Service
  httpGet:
    path: /backend/health
    port: 8080
  initialDelaySeconds: 3
  periodSeconds: 5

startupProbe:            # "Já terminou de iniciar?" Evita matar apps lentas
  httpGet:
    path: /backend/health
    port: 8080
  initialDelaySeconds: 1
  failureThreshold: 30   # Dá 30 tentativas (60s) para iniciar
```

### 10.5 Segurança em Kubernetes

```yaml
spec:
  securityContext:
    runAsNonRoot: true                # Não roda como admin
    runAsUser: 1001                   # Usuário específico
  containers:
    - securityContext:
        allowPrivilegeEscalation: false  # Não pode virar admin
        readOnlyRootFilesystem: true     # Sistema de leitura
        capabilities:
          drop: ["ALL"]                  # Sem super poderes
```

**Por quê?** Se um hacker invade seu container:
- ❌ Sem segurança: Pode instalar programas, minerar cripto, acessar outros containers
- ✅ Com segurança: Preso num sistema de leitura, sem poderes, como usuário limitado

### 10.6 Amazon EKS

> 💡 **EKS (Elastic Kubernetes Service)** é o Kubernetes gerenciado pela AWS. A AWS cuida do "cérebro" (control plane), você paga pelos "músculos" (nodes).

**Criação via Terraform:**

```hcl
# Cluster
resource "aws_eks_cluster" "this" {
  name     = "dvn-workshop-production"
  version  = "1.31"
  role_arn = aws_iam_role.cluster.arn

  vpc_config {
    subnet_ids = data.terraform_remote_state.networking.outputs.private_subnet_ids
    endpoint_private_access = true
    endpoint_public_access  = true
  }

  enabled_cluster_log_types = ["api", "audit", "authenticator", "scheduler"]
}

# Node Group (2 máquinas t3.medium)
resource "aws_eks_node_group" "this" {
  cluster_name    = aws_eks_cluster.this.name
  node_group_name = "dvn-workshop-production-node-group"
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = data.terraform_remote_state.networking.outputs.private_subnet_ids

  instance_types = ["t3.medium"]
  capacity_type  = "ON_DEMAND"
  disk_size      = 20

  scaling_config {
    desired_size = 2
    min_size     = 2
    max_size     = 4
  }
}

# Addons (componentes essenciais do K8s)
resource "aws_eks_addon" "vpc_cni" {
  cluster_name = aws_eks_cluster.this.name
  addon_name   = "vpc-cni"
}

resource "aws_eks_addon" "coredns" {
  cluster_name = aws_eks_cluster.this.name
  addon_name   = "coredns"
}

resource "aws_eks_addon" "kube_proxy" {
  cluster_name = aws_eks_cluster.this.name
  addon_name   = "kube-proxy"
}
```

**Comandos básicos do kubectl:**
```bash
# Configurar acesso ao cluster
aws eks update-kubeconfig --region us-east-1 --name dvn-workshop-production

# Ver nós
kubectl get nodes

# Ver pods
kubectl get pods
kubectl get pods -o wide        # Com detalhes (IP, nó)

# Ver deployments
kubectl get deployments

# Ver services
kubectl get services

# Logs
kubectl logs backend-7d8f9c5b4-abc12

# Shell dentro do pod
kubectl exec -it backend-7d8f9c5b4-abc12 -- /bin/sh

# Aplicar manifestos
kubectl apply -f deployment.yaml

# Tunnel para acesso local
kubectl port-forward svc/backend 8080:8080
```

---

## 11. Dia 2 — Parte 3: CI/CD, GitOps e Pipeline Completa

### 11.1 O que é CI/CD?

> 💡 **CI/CD** é a automação de TODO o processo entre o programador digitar código e ele estar rodando em produção.

**CI (Integração Contínua):**
- Toda vez que você faz `git push` → código é testado automaticamente
- Se quebrar, descobre em minutos, não em dias

**CD (Entrega Contínua / Deploy Contínuo):**
- Depois de testado → código é publicado automaticamente
- Alguns exigem aprovação (Continuous Delivery), outros vão direto (Continuous Deployment)

**Analogia:**
> **Sem CI/CD:** Cozinhar, levar para provar, "está sem sal", voltar, colocar sal, levar de novo, "agora está bom", servir.
> **Com CI/CD:** Provador automático (CI) testa o sal. Robô (CD) leva para mesa.

### 11.2 OIDC — Autenticação Segura sem Senhas

> 💡 **Problema:** Como o GitHub Actions acessa a AWS com segurança?

**Solução 1 (FRÁGIL):** Access Key + Secret Key
- ❌ Se vazar, alguém tem acesso à conta
- ❌ Expira, precisa rodar manualmente
- ❌ Difícil controlar permissões

**Solução 2 (SEGURA — OIDC):** Autenticação federada
- ✅ GitHub pede "token de identidade" (JWT)
- ✅ Troca por credenciais AWS temporárias (1h)
- ✅ Política definida na AWS (controle total)

```mermaid
sequenceDiagram
    GA->>GA: 1. Solicita id-token ao GitHub
    GA->>AWS: 2. AssumeRoleWithWebIdentity (JWT)
    AWS->>IAM: 3. Valida Trust Policy (aud, sub, org)
    IAM-->>AWS: 4. ✅ Aprovado
    AWS->>GA: 5. Credenciais temporárias (1h)
    GA->>ECR: 6. docker push
```

**A Trust Policy (quem pode assumir a role):**
```json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "arn:aws:iam::654654554686:oidc-provider/token.actions.githubusercontent.com"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
    "StringLike": { "token.actions.githubusercontent.com:sub": "repo:kenerry-serain/dvn-workshop-maio:ref:refs/heads/main" }
  }
}
```

**Tradução:** "Permita que o GitHub Actions do repo X, branch main, assuma esta Role."

> ☁️ **Multi-cloud:** Azure tem Managed Identity + OIDC. Google Cloud tem Workload Identity Federation. O padrão OIDC é universal.

### 11.3 Pipeline GitHub Actions (Passo a Passo)

**Arquivo: `.github/workflows/ci-cd.yml`**

```yaml
name: CI/CD Pipeline

# 🔔 QUANDO EXECUTAR?
on:
  push:
    branches: [main]
    paths:                         # Só se mexerem nas apps
      - 'dvn-workshop-apps/backend/**'
      - 'dvn-workshop-apps/frontend/**'

# 🔑 PERMISSÕES
permissions:
  id-token: write                  # Para OIDC
  contents: write                  # Para commitar kustomization.yaml

jobs:
  # ===== JOB 1: DETECTAR MUDANÇAS =====
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      backend: ${{ steps.filter.outputs.backend }}
      frontend: ${{ steps.filter.outputs.frontend }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3    # Analisa quais pastas mudaram
        id: filter
        with:
          filters: |
            backend:
              - 'dvn-workshop-apps/backend/**'
            frontend:
              - 'dvn-workshop-apps/frontend/**'

  # ===== JOB 2: BUILD BACKEND =====
  build-backend:
    needs: detect-changes
    if: ${{ needs.detect-changes.outputs.backend == 'true' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::654654554686:role/dvn-workshop-github-actions-role
          aws-region: us-east-1

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag, and push
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: dvn-workshop/production/backend
          IMAGE_TAG: sha-${{ github.sha }}
        run: |
          cd dvn-workshop-apps/backend/YoutubeLiveApp
          docker build --platform=linux/amd64 -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

  # ===== JOB 3: BUILD FRONTEND =====
  build-frontend:
    needs: detect-changes
    if: ${{ needs.detect-changes.outputs.frontend == 'true' }}
    runs-on: ubuntu-latest
    # ... mesmos passos do backend, mas para o frontend

  # ===== JOB 4: ATUALIZAR KUSTOMIZE =====
  update-kustomization:
    needs: [build-backend, build-frontend]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install kustomize
        run: |
          curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh" | bash
          sudo mv kustomize /usr/local/bin/

      - name: Update kustomization images
        run: |
          cd dvn-workshop-kubernetes
          kustomize edit set image \
            dvn-workshop/production/backend=dvn-workshop/production/backend:sha-${{ github.sha }}
          kustomize edit set image \
            dvn-workshop/production/frontend=dvn-workshop/production/frontend:sha-${{ github.sha }}

      - name: Commit and push
        run: |
          git config user.name "CI/CD Pipeline"
          git config user.email "ci-cd@dvn-workshop.com"
          git add dvn-workshop-kubernetes/kustomization.yaml
          git commit -m "ci: update image tags to sha-${{ github.sha }} [skip ci]"
          git push
```

**Por que `[skip ci]`?** Para evitar LOOP INFINITO: o pipeline commit → commit dispara pipeline → pipeline commit → ...

### 11.4 Kustomize

> 💡 **Kustomize** permite personalizar manifestos Kubernetes sem templates.

```yaml
# dvn-workshop-kubernetes/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - backend/deployment.yaml
  - backend/service.yaml
  - backend/pdb.yaml
  - frontend/deployment.yaml
  - frontend/service.yaml
  - frontend/pdb.yaml

images:
  - name: 654654554686.dkr.ecr.us-east-1.amazonaws.com/dvn-workshop/production/backend
    newTag: sha-8ee10e2
  - name: 654654554686.dkr.ecr.us-east-1.amazonaws.com/dvn-workshop/production/frontend
    newTag: sha-8ee10e2

commonLabels:
  app.kubernetes.io/part-of: dvn-workshop
  environment: production
```

**O comando `kustomize edit set image` (executado pelo pipeline)** altera automaticamente as `newTag`.

### 11.5 ArgoCD — GitOps

> 💡 **ArgoCD** monitora seu repositório Git e mantém o cluster sempre igual ao Git.

```yaml
# dvn-workshop-kubernetes/argocd-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dvn-workshop
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/kenerry-serain/dvn-workshop-maio.git
    targetRevision: main
    path: dvn-workshop-kubernetes
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true          # Remove recursos que saíram do Git
      selfHeal: true       # Corrige alterações manuais
```

**Instalação do ArgoCD:**
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.14.11/manifests/install.yaml
```

### 11.6 Fluxo Completo: do Commit ao Deploy

```mermaid
graph TB
    DEV[👨‍💻 git push] --> GH[📦 GitHub]
    GH --> GA[🔨 GitHub Actions]
    GA --> DETECT[🎯 Detecta: qual app mudou?]
    
    DETECT -->|Backend| BUILD_BE[🏗️ Build + Push ECR]
    DETECT -->|Frontend| BUILD_FE[🏗️ Build + Push ECR]
    
    BUILD_BE --> KUSTOMIZE[📝 kustomize edit set image]
    BUILD_FE --> KUSTOMIZE
    
    KUSTOMIZE --> COMMIT[📥 git commit [skip ci]]
    COMMIT --> GH
    
    GH --> ARGO[🔄 ArgoCD detecta mudança]
    ARGO --> APPLY[🚀 kubectl apply -k]
    APPLY --> K8S[☸️ EKS Cluster]
    K8S --> DEPLOY[✅ Nova versão rodando]
```

**Tempo total:** 5-8 minutos do `git push` ao deploy.

---

## 12. Prompts e Comandos do Workshop

### Prompts Utilizados no Dia 1

**Criação dos agentes:**
```markdown
Configure o projeto para usar dois agentes de IA:
- Arquiteto de Soluções DevOps (opus) para planejar e criar ADRs
- Engenheiro DevOps Sênior (sonnet) para implementar fielmente
Configure MCP Servers para Terraform e AWS.
```

**Regras de nomenclatura:**
```markdown
Crie regras de nomenclatura Terraform para o projeto.
Nomes com underscore, sem repetir o tipo do recurso.
Use 'this' para singletons.
Arquivos: recurso.conceito.tf
Variáveis agrupadas em objetos, sem default.
Valores em envs/ por ambiente.
```

**Skill de deploy:**
```markdown
/skill-creator Crie uma skill para deploy de stacks Terraform.
Deve executar fmt, validate, plan e apply.
```

### Prompts Utilizados no Dia 2

**Adicionar MCP EKS:**
```markdown
adicionar o MCP EKS
```

**Planejar EKS:**
```markdown
@"devops-solution-architect" Crie um ADR para stack EKS via Terraform.
02-eks-stack-ai. Cluster com 2 worker nodes, t3.medium, ON_DEMAND, logs habilitados.
```

**Skill Dockerfile:**
```markdown
/skill-creator Crie uma skill para criar Dockerfiles. Recebe a pasta
da app, analisa linguagem, gera Dockerfile multi-stage, Alpine,
non-root, healthcheck. Deve testar o container.
```

**ECR e deploy:**
```markdown
@"devops-senior-engineer" Crie dois repositórios ECR no padrão
dvn-workshop/production/frontend e dvn-workshop/production/backend.
Faça o deploy usando a stack de eks.
```

**Skill Docker Push:**
```markdown
/skill-creator Crie skill para docker build e push no ECR.
Recebe URI da imagem como parâmetro. Suporta múltiplas imagens.
```

**Regra Kubernetes:**
```markdown
Crie uma rule para manifestos Kubernetes. Deve incluir:
labels padronizadas, mínimo 2 réplicas, NodePort service,
PDB, liveness/readiness probes, non-root, readOnly, um recurso por arquivo.
```

**Pipeline completa:**
```markdown
@"devops-solution-architect" Planeje ADRs para pipeline GitHub Actions.
Autenticação via OIDC + roles. Docker build + push.
kustomize edit set image + commit.
ArgoCD identifica mudanças e faz deploy.
```

### Comandos Manuais Compilados

**Terraform:**
```bash
cd 01-networking-stack-ai
terraform init
terraform fmt
terraform validate
terraform plan -var-file="envs/production.tfvars"
terraform apply -var-file="envs/production.tfvars"
```

**Docker:**
```bash
docker build --platform=linux/amd64 -t imagem:tag .
docker push 123456.dkr.ecr.us-east-1.amazonaws.com/repo:tag
```

**Kubernetes:**
```bash
aws eks update-kubeconfig --region us-east-1 --name dvn-workshop-production
kubectl get nodes
kubectl apply -k dvn-workshop-kubernetes/
kubectl port-forward svc/backend 8080:8080
```

**ArgoCD:**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

---

## 13. Glossário Completo

### 💻 Fundamentos de TI

| Termo | Definição |
|---|---|
| **Computador** | Máquina que processa informações (CPU + RAM + Disco) |
| **Servidor** | Computador ligado 24h que atende requisições |
| **Cliente** | Programa/computador que consome um serviço |
| **Sistema Operacional** | Programa principal que gerencia o computador (Windows, Linux) |
| **Kernel** | Núcleo do sistema operacional |
| **Rede** | Conjunto de computadores conectados |
| **IP** | Endereço único de um dispositivo na rede |
| **Porta** | Canal de comunicação numerado (0-65535) |
| **DNS** | Sistema que traduz nomes (google.com) em IPs |
| **Firewall** | Sistema que controla tráfego de rede |
| **Roteador** | Dispositivo que direciona pacotes entre redes |

### ☁️ Cloud Computing

| Termo | Definição |
|---|---|
| **Cloud Computing** | Aluguel de computadores pela internet (paga pelo uso) |
| **Região (Region)** | Localização geográfica dos datacenters |
| **AZ (Availability Zone)** | Datacenter individual dentro de uma região |
| **Alta Disponibilidade** | Sistema continua funcionando mesmo com falhas |
| **Escalabilidade** | Capacidade de aumentar recursos sob demanda |
| **Elasticidade** | Recursos aumentam/diminuem automaticamente |
| **Pay-as-you-go** | Modelo de pagamento por uso |
| **IaaS** | Infrastructure as a Service (máquinas, rede) |
| **PaaS** | Platform as a Service (plataforma gerenciada) |
| **SaaS** | Software as a Service (pronto para usar) |

### 🌐 Provedores Cloud

| Termo | Definição |
|---|---|
| **AWS** | Amazon Web Services — maior provedor de nuvem |
| **Azure** | Nuvem da Microsoft |
| **GCP** | Google Cloud Platform |
| **EC2** | Máquinas virtuais na AWS |
| **EKS** | Kubernetes gerenciado na AWS |
| **ECR** | Registro de containers na AWS |
| **VNet (Azure)** | Equivalente à VPC no Azure |
| **AKS** | Kubernetes no Azure |
| **GKE** | Kubernetes no Google Cloud |
| **Lambda** | Serverless na AWS |

### 🏗️ Terraform

| Termo | Definição |
|---|---|
| **IaC** | Infraestrutura descrita em código (Infrastructure as Code) |
| **Provider** | Plugin que conecta Terraform a um serviço |
| **Resource** | Recurso gerenciado pelo Terraform |
| **Data Source** | Consulta a dados existentes |
| **Variable** | Parâmetro de entrada customizável |
| **Output** | Valor de saída consultável |
| **Local** | Valor calculado internamente |
| **State** | Arquivo que mapeia código → mundo real |
| **Backend** | Local onde o state é armazenado |
| **Plan** | Pré-visualização de mudanças |
| **Apply** | Execução das mudanças |
| **Destroy** | Remoção de todos os recursos |
| **Declarativo** | Você declara o resultado desejado |
| **Imperativo** | Você descreve os passos |

### 📦 Docker e Containers

| Termo | Definição |
|---|---|
| **Container** | Pacote com app + dependências (funciona em qualquer lugar) |
| **Imagem** | Snapshot imutável de um container |
| **Dockerfile** | Receita para construir uma imagem |
| **Multi-stage** | Múltiplos estágios no Dockerfile (imagem final menor) |
| **Alpine** | Distribuição Linux mínima (~5MB) |
| **Non-root** | Container sem privilégios de administrador |
| **Healthcheck** | Teste automático de saúde do container |
| **Registry** | Repositório de imagens (Docker Hub, ECR) |
| **Docker Engine** | Programa que executa containers |
| **containerd** | Runtime de containers (padrão do Kubernetes) |
| **CRI** | Interface padrão para runtimes de containers |
| **CRI-O** | Runtime focado em Kubernetes (Red Hat) |
| **Tag** | Identificador de versão de uma imagem |
| **Layer** | Camada na imagem Docker (cada instrução = 1 layer) |
| **Cache** | Layers reutilizados entre builds |

### ☸️ Kubernetes

| Termo | Definição |
|---|---|
| **Cluster** | Conjunto de nodes rodando Kubernetes |
| **Node** | Máquina (servidor) dentro do cluster |
| **Control Plane** | Plano de controle (API, etcd, scheduler) |
| **API Server** | Porta de entrada do cluster (recebe comandos kubectl) |
| **etcd** | Banco de dados do cluster (guarda estado) |
| **Scheduler** | Decide em qual node cada pod roda |
| **Pod** | Menor unidade do Kubernetes (1+ containers) |
| **Deployment** | Gerencia réplicas de pods |
| **Replica** | Cópia de um pod |
| **Service** | Ponto fixo de acesso aos pods |
| **NodePort** | Service exposto em porta do node |
| **LoadBalancer** | Service com LB do provedor cloud |
| **PDB (PodDisruptionBudget)** | Garantia de mínimo de pods |
| **Liveness Probe** | Sonda de vida (se falhar → reinicia) |
| **Readiness Probe** | Sonda de prontidão (se falhar → tira do Service) |
| **Startup Probe** | Sonda de inicialização (para apps lentas) |
| **RollingUpdate** | Atualização gradual (1 pod por vez) |
| **Namespace** | Isolamento lógico dentro do cluster |
| **kubectl** | CLI do Kubernetes |
| **Kubeconfig** | Arquivo de configuração do kubectl |
| **Node Group** | Grupo de nodes com mesma configuração |
| **Addon** | Componente adicional do Kubernetes (coredns, vpc-cni) |

### 🔄 CI/CD e GitOps

| Termo | Definição |
|---|---|
| **Git** | Sistema de controle de versão |
| **GitHub** | Hospedagem de repositórios Git |
| **Commit** | Checkpoint/instantâneo do código |
| **Branch** | Ramificação do código (paralela) |
| **PR (Pull Request)** | Proposta de alteração |
| **Push** | Enviar commits para o GitHub |
| **Pull** | Baixar alterações do GitHub |
| **CI (Integração Contínua)** | Testar cada push automaticamente |
| **CD (Entrega/Deploy Contínuo)** | Publicar cada push automaticamente |
| **Pipeline** | Sequência automatizada de passos |
| **Workflow** | Pipeline no GitHub Actions |
| **Job** | Unidade de trabalho no workflow |
| **Runner** | Máquina que executa o workflow |
| **Trigger** | Evento que dispara o workflow |
| **OIDC** | Autenticação federada sem chaves fixas |
| **GitOps** | Git é a única fonte da verdade |
| **Drift** | Diferença entre real e desejado |
| **Self-Heal** | Correção automática de drift |
| **Sync** | Sincronização cluster → Git |
| **Prune** | Remover recursos que saíram do Git |

### 🎯 ArgoCD

| Termo | Definição |
|---|---|
| **ArgoCD** | GitOps controller para Kubernetes |
| **Application (CRD)** | Recurso que define o que sincronizar |
| **Sync Policy** | Regras de sincronização (auto, prune, selfHeal) |
| **CRD** | Custom Resource Definition (recurso personalizado) |
| **Port-Forward** | Túnel do seu PC para o cluster |

### 🤖 IA e Agentes

| Termo | Definição |
|---|---|
| **IA Generativa** | IA que cria conteúdo novo (texto, código) |
| **LLM** | Large Language Model — modelo de linguagem |
| **Agente de IA** | LLM + ferramentas + regras (AGE, não só responde) |
| **Claude Code** | Ferramenta CLI da Anthropic para programação com IA |
| **opencode** | Alternativa open-source ao Claude Code |
| **Model Context Protocol (MCP)** | Protocolo para conectar IA a ferramentas externas |
| **MCP Server** | Servidor que expõe ferramentas via MCP |
| **Skill** | Receita executável para tarefa específica |
| **Rule** | Convenção obrigatória do projeto |
| **ADR** | Architecture Decision Record — registro de decisão |
| **Implementation Log** | Registro de implementação de um ADR |
| **Agent Memory** | Memória persistente do agente entre conversas |
| **Guardrail** | Regra que o agente NUNCA pode quebrar |
| **Prompt** | Instrução textual dada ao modelo de IA |
| **Opus** | Modelo mais avançado do Claude (planejamento) |
| **Sonnet** | Modelo intermediário do Claude (implementação) |

### 🛡️ Segurança

| Termo | Definição |
|---|---|
| **IAM** | Identity and Access Management (quem pode o quê) |
| **IAM Role** | Identidade assumível sem chave fixa |
| **IAM Policy** | Documento de permissões |
| **Trust Policy** | Quem pode assumir a Role |
| **Least Privilege** | Mínimo de permissão necessária |
| **Criptografia** | Transformar dados em código secreto |
| **AES256** | Algoritmo de criptografia (padrão da indústria) |
| **SSE-S3** | Criptografia no S3 gerenciada pela AWS |
| **TLS/SSL** | Criptografia em trânsito (HTTPS) |
| **Autenticação** | Provar quem você é |
| **Autorização** | O que você pode fazer |

### 📊 AWS Well-Architected Framework

| Pilar | Definição prática |
|---|---|
| **Operational Excellence** | Operações automatizadas e documentadas |
| **Security** | Dados protegidos, acesso controlado |
| **Reliability** | Funciona mesmo com falhas |
| **Performance Efficiency** | Recursos adequados para a carga |
| **Cost Optimization** | Gasta só o necessário |
| **Sustainability** | Impacto ambiental reduzido |

---

> **Fim do Tutorial — Versão 2.0 "For Dummies"**
> **~4.300 linhas de conteúdo**
>
> *"Não importa se você usa AWS, Azure, GCP, Claude, opencode ou Copilot — os conceitos são os mesmos. A nuvem é só um computador de outra pessoa, e DevOps é um jeito mais inteligente de gerenciá-lo."*

---

*Gerado a partir da análise do workshop "DevOps na Nuvem — Especial com Agentes de IA"*
*Realizado em 23-24 de Maio de 2026*
