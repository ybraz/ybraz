# Yuri Braz

**Security Architect** · CISSP · PMP

> I design security architecture at banking scale. What I'm actually good at is seeing the whole system — not the control of the moment.

15+ years in security, the last five at the largest private bank in Latin America. Inside the same organization I've owned four distinct technical domains — application security, cloud security, vulnerability & exposure management, and pipeline security / cloud IAM governance — after coming up through networking, data center, cryptography and Kubernetes.

The breadth is the point, not an accident. Security architecture that actually holds gets written by someone who has owned each layer it has to stitch together.

Today I am a security architecture SME working across squads: I advise projects and write the standards other teams reuse. Most of what lands on my desk now involves AI agents, MCP and non-human identities.

**Working thesis:** as security operations get automated by AI, value migrates toward architecture, judgment, and the strategic communication of risk — the three things no pipeline replaces.

## What I work on

- **AI agent & MCP security** — agent identity · delegation through token exchange (OAuth 2.0) · authorization as code · prompt injection containment · risk in agent-driven journeys
- **Architecture & governance** — reference architectures · threat modeling (STRIDE) · Zero Trust (NIST 800-207) · ISO 27001 · NIST CSF · MITRE ATT&CK · arc42 · ATAM
- **Cloud security** — AWS · Azure · GCP · OCI · Huawei Cloud · secure landing zones · CSPM · CIEM · SCPs · multicloud governance
- **Identity & access** — IAM · non-human identity (NHI) governance · least privilege · permission boundaries · OIDC / OAuth 2.0 · workload identity (SPIFFE/SPIRE)
- **AppSec & DevSecOps** — SAST · DAST · SCA · SBOM · software supply chain · CI/CD guardrails · API security
- **Exposure management** — CTEM · risk-based prioritization · breach & attack simulation · purple team
- **Automation & platform** — Policy-as-Code (OPA/Rego) · Terraform · CloudFormation StackSets · Step Functions · Python · Kubernetes/Istio

## Selected work

- Authored a **reference architecture and blueprint for agent identities**, and define the security requirements for AI agents and MCP servers: the agent acts on someone's behalf without inheriting too much power.
- Structured a **taxonomy linking reference architecture, standard, requirement and baseline**, validated in the pipeline, so every rule has a verifiable origin.
- Built a **skill that brings security standards to coding agents**, and mentor security architects.
- As product manager, led the squad behind a **centralized cloud IAM governance platform** over a multi-account AWS estate: squads create their own roles and policies through Terraform, with automatic deny-policy enforcement and Access Analyzer validation — manual approval replaced by preventive control in code.
- Architected **automated role distribution across thousands of AWS accounts** with nested CloudFormation StackSets orchestrated by Step Functions, bringing account onboarding to zero manual intervention.
- Structured a **CTEM program** and migrated enterprise vulnerability management onto a single global platform — the first consolidated view of the group's attack surface.
- Built the **security foundation for two new cloud providers** from the ground up — landing zones, IAM baseline, network controls — without carving an exception into the security standard.
- Rebuilt the cloud guardrail estate as **Policy-as-Code across five providers**, replacing manual checks with automated validation.

## Writing

A technical series on identity, authorization, and the security of non-human identities and AI agents. The arguments I keep coming back to:

- Authorization is not enforcement — **the access token is not the final word**
- **Scopes are not least privilege**
- NHI governance is a **lifecycle**, not a product you buy
- Build-time and runtime are **not the same control** for an autonomous agent
- **Revocation is an anti-pattern** — it is the cleanup you pay for having no lifecycle

The articles are [on LinkedIn](https://www.linkedin.com/in/yuri-braz/recent-activity/articles/) (in Portuguese).

## Credentials

- **CISSP** — ISC² · **PMP** — PMI
- **Subject Matter Expert, ISC² (2024)** — invited to review and develop items for global certification exams, including the CISSP
- Post-graduate specialization, **Machine Learning Engineering** (FIAP, coursework completed in 2025) · MBA, **Project Management** (FGV)

## Stack

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Open Policy Agent](https://img.shields.io/badge/OPA%2FRego-7D9199?style=flat&logo=openpolicyagent&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

## Elsewhere

- **Site** — [ybraz.github.io](https://ybraz.github.io)
- **LinkedIn** — [in/yuri-braz](https://www.linkedin.com/in/yuri-braz/)
- **E-mail** — ybraz@proton.me
- **GPG** — `0201 F836 1EDD 3162 C7C0 68A6 C73F 60AA 26B6 FF75`

---

<details>
<summary><b>Versão em português</b></summary>

<br>

## Yuri Braz — Arquiteto de Segurança

> Desenho arquitetura de segurança em escala bancária. O que eu faço bem é enxergar o sistema inteiro — não o controle da vez.

15+ anos em segurança, os últimos cinco no maior banco privado da América Latina. Dentro da mesma organização já fui dono de **quatro domínios técnicos distintos** — segurança de aplicações, segurança em nuvem, gestão de vulnerabilidades e exposição, e segurança de pipelines / governança de IAM em nuvem —, depois de vir de redes, data center, criptografia e Kubernetes.

A amplitude é o ponto, não um acidente. Arquitetura de segurança que se sustenta é escrita por quem já foi dono de cada camada que ela precisa costurar.

Hoje sou SME de arquitetura de segurança, com atuação transversal às squads: consultoria a projetos e padrões que outros times reaproveitam. A maior parte do que chega à minha mesa envolve agentes de IA, MCP e identidades não humanas.

**Tese de trabalho:** à medida que a operação de segurança é automatizada por IA, o valor migra para arquitetura, julgamento e comunicação estratégica de risco — as três coisas que nenhum pipeline substitui.

### Onde atuo

- **Segurança de agentes de IA e MCP** — identidade do agente · delegação por token exchange (OAuth 2.0) · autorização como código · contenção de injeção de prompt · risco em jornadas conduzidas por agentes
- **Arquitetura e governança** — arquiteturas de referência · threat modeling (STRIDE) · Zero Trust (NIST 800-207) · ISO 27001 · NIST CSF · MITRE ATT&CK · arc42 · ATAM
- **Segurança em nuvem** — AWS · Azure · GCP · OCI · Huawei Cloud · landing zones seguras · CSPM · CIEM · SCPs · governança multicloud
- **Identidade e acesso** — IAM · governança de identidades não humanas (NHI) · least privilege · permission boundaries · OIDC / OAuth 2.0 · identidade de workload (SPIFFE/SPIRE)
- **AppSec e DevSecOps** — SAST · DAST · SCA · SBOM · cadeia de suprimentos · guardrails de CI/CD · segurança de APIs
- **Gestão de exposição** — CTEM · priorização baseada em risco · breach & attack simulation · purple team
- **Automação e plataforma** — Policy-as-Code (OPA/Rego) · Terraform · CloudFormation StackSets · Step Functions · Python · Kubernetes/Istio

### Trabalhos selecionados

- Elaborei a **arquitetura de referência e o blueprint de identidades para agentes** e defino os requisitos de segurança de agentes de IA e servidores MCP: o agente age em nome de alguém sem herdar poder demais.
- Estruturei a **taxonomia que liga arquitetura de referência, padrão, requisito e baseline**, com validação em pipeline, para que toda regra tenha origem verificável.
- Criei uma **skill que leva padrões de segurança a agentes de código** e faço mentoria de arquitetos de segurança.
- Liderei, como product manager, a squad da **plataforma centralizada de governança de IAM em nuvem** sobre um parque AWS multi-conta: as squads criam suas próprias roles e políticas via Terraform, com deny-policy automática e validação por Access Analyzer — aprovação manual substituída por controle preventivo em código.
- Arquitetei a **distribuição automatizada de roles por milhares de contas AWS** com StackSets aninhados orquestrados por Step Functions, levando o onboarding de conta a zero intervenção manual.
- Estruturei o programa de **CTEM** e migrei a gestão corporativa de vulnerabilidades para uma plataforma única global — a primeira visão consolidada da superfície de ataque do grupo.
- Construí a **fundação de segurança de dois novos provedores de nuvem** do zero — landing zones, baseline de IAM, controles de rede — sem abrir exceção no padrão de segurança.
- Reconstruí o parque de guardrails de nuvem como **Policy-as-Code em cinco provedores**, trocando verificação manual por validação automatizada.

### Escrevendo sobre

Série técnica sobre identidade, autorização e segurança de NHIs e agentes de IA. Os argumentos aos quais eu sempre volto:

- Autorização não é enforcement — **o access token não é a palavra final**
- **Scopes não são least privilege**
- Governança de NHI é **ciclo de vida**, não um produto que se compra
- Build e runtime **não são o mesmo controle** para um agente autônomo
- **Revogação é um anti-padrão** — é a limpeza que se paga por não ter ciclo de vida

Os artigos estão [no LinkedIn](https://www.linkedin.com/in/yuri-braz/recent-activity/articles/).

### Credenciais

- **CISSP** — ISC² · **PMP** — PMI
- **Subject Matter Expert da ISC² (2024)** — convidado para revisar e desenvolver itens de exames globais de certificação, incluindo o CISSP
- Pós-graduação em **Engenharia de Machine Learning** (FIAP, disciplinas concluídas em 2025) · MBA em **Gestão de Projetos** (FGV)

### Onde me encontrar

- **Site** — [ybraz.github.io](https://ybraz.github.io)
- **LinkedIn** — [in/yuri-braz](https://www.linkedin.com/in/yuri-braz/)
- **E-mail** — ybraz@proton.me
- **GPG** — `0201 F836 1EDD 3162 C7C0 68A6 C73F 60AA 26B6 FF75`

</details>
