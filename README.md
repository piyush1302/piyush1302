<p align="center">
  <img src="assets/hero-banner.svg" alt="Piyush Pawar - Senior & Principal DevSecOps Architect, Azure Cloud, GitOps, MLOps & AIOps" width="100%" />
</p>

<div align="center">

[![Azure Architect](https://img.shields.io/badge/Microsoft_Azure-Enterprise_CAF_%26_Landing_Zones-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](#enterprise-governance-identity--caf-management-hierarchy)
[![Terraform & IaC](https://img.shields.io/badge/Terraform-Modular_IaC_%26_Drift_Control-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](#terraform-landing-zone-automation-gitops--devsecops)
[![GitOps & AKS](https://img.shields.io/badge/GitOps_%26_AKS-Argo_CD_%7C_Flux_%7C_Helm-326CE5?style=for-the-badge&logo=argo&logoColor=white)](#gitops-mlops--aiops-autonomous-operations)
[![MLOps & AIOps](https://img.shields.io/badge/MLOps_%26_AIOps-GenAI_%7C_AKS_Agents_%7C_Log_Triage-10A37F?style=for-the-badge&logo=openai&logoColor=white)](#gitops-mlops--aiops-autonomous-operations)
[![FinOps & Governance](https://img.shields.io/badge/FinOps_%26_Governance-SOW_%7C_RACI_%7C_Cloud_ROI-F59E0B?style=for-the-badge)](#vendor-management-pre-sales--delivery-governance)

</div>

<p align="center"><img src="assets/divider-pulse.svg" alt="" width="100%" /></p>

## Executive Summary

I am a **Senior & Principal DevSecOps Architect** with **13+ years of IT experience** specializing in **Microsoft Azure Cloud Architecture**, **Infrastructure as Code (Terraform)**, **GitOps (Argo CD / Flux / AKS)**, **DevSecOps Automation**, **MLOps**, and **AIOps**. I partner with engineering leadership and business stakeholders from **RFI/RFP and POC** through **100+ workload cloud migrations, zero-trust Landing Zones, production cutover, and 24x7 hypercare**.

| Value Pillar | What I Deliver to Organizations |
| :--- | :--- |
| **Business & Architecture Alignment** | Translating business KPIs and functional domains into scalable, zero-trust cloud & application architectures |
| **100+ Workload Cloud Migrations** | End-to-end Azure CAF Landing Zones, Hub-and-Spoke networking, ASR/Azure Migrate waves, and 24x7 hypercare governance |
| **DevSecOps & IaC Platform Engineering** | Modular Terraform with nightly drift detection, trunk-based Azure Repos governance, security gates, and automated rollbacks |
| **GitOps & Kubernetes (AKS)** | Declarative cluster & workload reconciliation via Argo CD / Flux, multi-AZ AKS, Helm, and zero-drift continuous delivery |
| **MLOps & Agentic AIOps** | Automated MLOps pipelines on Azure, intelligent AKS troubleshooting agents, anomaly detection, and AI-driven root cause analysis |
| **FinOps & Executive Governance** | 30-day percentile rightsizing, RI/Savings Plans, DCR log tuning, SOW negotiations, RACI ownership, and vendor sign-offs |

---

## The Senior Mindset: Business & Architecture Alignment

> **Core Principle:** Before choosing a single cloud service or Terraform module, a senior DevSecOps architect must answer:  
> **"What is the business? What is the functional domain? Where is the revenue, compliance risk, and latency sensitivity?"**

```mermaid
flowchart TD
    M["Experienced Senior Mindset"] --> Q["What is the Business & Functional Domain?"]
    Q --> I["Infrastructure Design & Implementation"]
    Q --> A["Application System Design & Implementation"]
    I --> I1["Cloud Architecture & Enterprise Landing Zones"]
    I --> I2["DevSecOps, GitOps & Modular IaC"]
    I --> I3["100+ Workload Migration & App Modernization"]
    I --> I4["Governance, Zero-Trust Security, DR & FinOps"]
    A --> A1["Microservices vs Monolith Trade-offs"]
    A --> A2["API Gateways, WAF & Service Mesh"]
    A --> A3["State Management & Caching Strategy"]
    A --> A4["Messaging, Event-Driven & AIOps Patterns"]
```

### Executive & Leadership Responsibilities

- **Leadership & Team Upskilling:** Designing and running **Knowledge Transfer (KT)** sessions, mentoring junior/mid engineers, and leading senior technical interview panels.
- **Pre-Sales & Proposals:** Delivering technical estimations, rapid **POC** execution, and winning **RFP / RFI** architecture responses.
- **Vendor & Service Management:** **SOW** negotiations, objective **Technical Evaluation Matrices**, deliverable sign-offs, and **SLA / RACI / Escalation** tracking.
- **Delivery Governance:** Authoring enterprise **SOPs**, leading blameless incident retrospectives, and enforcing architecture compliance.

---

## Flagship Blueprint: 100+ Enterprise Application Migration

**Problem Statement:** Migrating **100+ enterprise workloads** across **Dev, UAT, and Production** from an **On-Premises Datacenter** to **Microsoft Azure** with strict security, zero IP overlap, isolated blast radiuses, and measurable TCO ROI.

### The 10 Scalability & Quality Pillars

| # | Pillar | Architectural Implementation |
| :-: | :--- | :--- |
| **1** | **Scalable** | Multi-AZ Virtual Machine Scale Sets (VMSS), AKS autoscaling, and decoupled event-driven tiers |
| **2** | **Robust** | Idempotent Terraform modules, automated rollback pipelines, and fault-isolated spokes |
| **3** | **Secure** | Zero-trust Hub-and-Spoke inspection, Private Endpoints, Entra PIM, and Defender for Cloud |
| **4** | **Reliable** | Strict RTO/RPO targets backed by ZRS/GRS replication and Azure Site Recovery (ASR) |
| **5** | **Portable** | Containerized workloads (Docker/Helm/AKS) and cloud-init bootstrapped compute abstractions |
| **6** | **Governed** | CAF Management Group hierarchy, Azure Policy deny/audit guardrails, and RBAC separation |
| **7** | **High Availability** | Active-active Availability Zones, Azure Front Door / Application Gateway WAF load balancing |
| **8** | **Cost-Optimized** | FinOps rightsizing, 1-yr/3-yr RIs, Savings Plans, non-prod auto-shutdown, and DCR filtering |
| **9** | **Backed Up** | Automated immutable vault policies, cross-region GRS backups, and verified restore drills |
| **10** | **Compliant & Monitored** | CIS/MCSB/ISO27001 policy initiatives, AMA + Log Analytics, and real-time Teams/PagerDuty alerts |

### End-to-End 5-Phase Cloud Migration Strategy

```mermaid
flowchart LR
    P1["1. Discovery<br/>Inventory & Dependency Map"] --> P2["2. Assessment<br/>Compatibility & TCO ROI"]
    P2 --> P3["3. Readiness<br/>Landing Zone & Network Ready"]
    P3 --> P4["4. Cutover<br/>Replication Sync & DNS Switch"]
    P4 --> P5["5. Hypercare<br/>24x7 War Room & Benchmarking"]
```

<details>
<summary><strong>View Migration Wave Execution Checklists (Pre-Migration, Cutover, Hypercare)</strong></summary>

| Phase | Critical Execution Checklist |
| :--- | :--- |
| **Pre-Migration** | Azure Migrate discovery reports, application-to-DB dependency mapping, ExpressRoute/VPN bandwidth sizing, target Landing Zone & Private DNS verification, pre-cutover backup verification |
| **During-Migration (Cutover)** | Progressive DNS TTL reduction, database replication delta sync, controlled maintenance window cutover, traffic rerouting via Front Door / App Gateway, automated smoke & sanity validation |
| **Post-Migration & Hypercare** | Real-time health telemetry & error-budget verification, end-user UAT sign-off, latency & throughput benchmarking, **2–4 weeks dedicated 24x7 war room support** before BAU transition |

</details>

---

## Enterprise Governance, Identity & CAF Management Hierarchy

Guided by the **Microsoft Cloud Adoption Framework (CAF)** across all six iterative phases:  
**Strategy** *(Business justification & ROI)* → **Plan** *(Workload alignment & skill readiness)* → **Ready** *(Landing Zone & identity foundation)* → **Adopt** *(Migration & modernization sprints)* → **Govern** *(Azure Policy & compliance)* → **Secure & Manage** *(Continuous monitoring, patching & threat protection)*.

```mermaid
flowchart TD
    Entra["Microsoft Entra ID Tenant"] --> Root["Tenant Root Management Group"]
    Root --> Plat["Platform Management Group"]
    Root --> LZ["Landing Zones - Workloads"]
    Root --> Decom["Decommissioned & Sandbox"]

    Plat --> Id["Identity - Entra / AD / DNS"]
    Plat --> Mgmt["Management - Logs / Monitor / Automation"]
    Plat --> Conn["Connectivity - Hub VNet / Firewall / ER"]

    LZ --> Corp["Corp - Internal Only"]
    LZ --> Online["Online - Public / DMZ"]
    Corp --> SubD["Dev Subscriptions"]
    Corp --> SubU["UAT Subscriptions"]
    Online --> SubP["Prod Subscriptions"]

    Decom --> SB["Sandbox MG"]
    Decom --> DM["Decommissioned MG"]
```

### Governance & Identity Guardrails
- **Subscription Boundaries:** Strict isolation by **environment** (`Dev`, `UAT`, `Prod`) and **function** (`Platform` vs. `Application`) to eliminate noisy neighbors and isolate blast radiuses.
- **Azure Policy & Initiatives:** Built-in compliance baselines (**CIS Azure Benchmark**, **Microsoft Cloud Security Benchmark - MCSB**) enforced at the Management Group level using `Audit`/`Deny` effects with documented, time-bound exemptions.
- **RBAC & Privileged Identity Management (PIM):** Group-based RBAC integrated with Microsoft Entra ID; zero standing admin privileges via **PIM** enforcing **Just-In-Time (JIT)** elevation and multi-stage approvals.

---

## Enterprise Hub-and-Spoke Networking & Defense-in-Depth

<p align="center">
  <img src="assets/hub-spoke-animated.svg" alt="Animated Enterprise Hub-and-Spoke Networking and Zero-Trust Traffic Flow" width="100%" />
</p>

### Core Networking Controls
- **IPAM & CIDR Discipline:** Full assessment of on-premises CIDRs prior to provisioning to guarantee **zero overlapping IP address spaces** across Azure VNets.
- **Centralized Traffic Inspection:** User Defined Routes (**UDRs**) force `0.0.0.0/0` and all inter-spoke traffic through **Azure Firewall / NVA** for stateful inspection.
- **Controlled Ingress & Egress:** Outbound internet traffic flows centrally through Azure Firewall with **TLS inspection**; inbound web/API traffic enters via **Azure Application Gateway / Azure Front Door with WAF**.
- **Private PaaS Connectivity:** Zero public endpoints for **Key Vault, Storage Accounts, Azure SQL, and ACR**—all connected via **Private Endpoints** resolved through central **Private DNS Zones** linked to the Hub.

### Multi-Layered Defense-in-Depth Security

| Security Layer | Enterprise Controls & Technologies |
| :--- | :--- |
| **Identity Level** | Microsoft Entra ID, Conditional Access, MFA, Privileged Identity Management (PIM), Service Principals / Managed Identities |
| **Networking Level** | Hub-and-Spoke topology, NSG/ASG micro-segmentation, Azure Firewall Premium (IDPS/TLS inspection), Private Endpoints, DDoS Protection Standard |
| **Governance Level** | Azure Policy enforcement, CIS / ISO 27001 / MCSB compliance benchmarks, Microsoft Defender for Cloud Secure Score |
| **Compute Level** | Defender for Servers & Containers, automated vulnerability scanning, Disk Encryption with Customer Managed Keys (CMK), automated OS patch baselines |

---

## Terraform Landing Zone Automation, GitOps & DevSecOps

### Infrastructure as Code (IaC) & Drift Detection Pipeline

<p align="center">
  <img src="assets/devsecops-ai-pipeline.svg" alt="Animated Terraform Landing Zone, GitOps and DevSecOps Pipeline" width="100%" />
</p>

- **Zero-Trust Remote State:** State files stored in private Azure Storage Accounts with **blob lease locking**, encryption at rest, and accessed via **Least-Privilege Managed Identities** (zero static secrets).
- **Versioned Modularity:** Reusable, parameterized Terraform modules pinned with strict **semantic versioning** across Landing Zones.
- **Automated Drift Detection:** Nightly scheduled pipelines running `terraform plan -detailed-exitcode` to catch manual console mutations immediately.

### Azure Repos & DevSecOps Pipeline Governance
- **Trunk-Based Development:** Short-lived branches (`feature/*`, `fix/*`) merging into a strictly protected `main` trunk.
- **Hardened Branch Policies:** Mandatory Pull Requests with **minimum 2 senior reviewers**, enforced `CODEOWNERS` sign-offs, **"No Delete"**, and **"No Direct Push"** on production branches.
- **Standardized YAML Pipeline Flow:**
  1. **Validate & Test:** `terraform validate`, `tflint`, and module unit tests.
  2. **Security & Secrets:** `GitLeaks` secret scanning + `Checkov` & `Trivy` vulnerability scans.
  3. **Build & Plan:** Immutable plan artifact generation and Infracost diff reporting.
  4. **Approval Gate:** Manual peer approval for **UAT** and **Production**.
  5. **Deploy & Apply:** Idempotent execution with VM Custom Data / `cloud-init` scripts for baseline middleware & agent bootstrapping.
  6. **Automated Rollback:** Automated failure rollback plan on deployment or health-probe failure.

<p align="center"><img src="assets/divider-pulse.svg" alt="" width="100%" /></p>

## GitOps, MLOps & AIOps Autonomous Operations

Combining deterministic **GitOps** delivery with **MLOps** pipelines and **AIOps** intelligence to eliminate configuration drift, accelerate ML delivery, and slash Mean Time to Resolution (MTTR).

| Engineering Discipline | Production Architecture & Capabilities |
| :--- | :--- |
| **GitOps & Declarative K8s (AKS)** | **Argo CD & Flux** continuous reconciliation from Git single-source-of-truth repos, **App-of-Apps** multi-cluster patterns, Helm/Kustomize overlays, progressive canary/blue-green rollouts, and automated self-healing against cluster drift |
| **MLOps Pipelines on Azure** | End-to-end **MLOps** CI/CD/CT workflows (model training, dataset & artifact versioning, automated evaluation gates, container hardening with Trivy, and scalable AKS model serving behind Private Endpoints) |
| **AIOps & Intelligent Diagnostics** | **AI-powered AKS troubleshooting agents** and **log anomaly analyzers** correlating **Dynatrace, Datadog, Prometheus, Grafana & Azure Monitor** signals for automated root-cause analysis and incident triage |
| **Policy-as-Code & DevSecOps** | OPA Gatekeeper / Kyverno admission control in AKS, signed container images in ACR, zero-trust Workload Identity, and automated remediation workflows |

---

## Resilience, FinOps & Enterprise Observability

### FinOps (Cloud Financial Management)
- **Waste Elimination:** Automated detection and removal of unattached managed disks, obsolete snapshots, unassociated public IPs, and idle compute instances.
- **Data-Driven Rightsizing:** Resizing oversized VMs and AKS node pools based on **30-day CPU/Memory utilization percentiles**.
- **Commitment Discounts:** Strategic allocation of **1-Year / 3-Year Reserved Instances (RIs)** and **Azure Savings Plans** for steady-state workloads.
- **Automated Non-Prod Scheduling:** Automated start/stop schedules for Dev/UAT compute outside business hours.
- **Log Ingestion Tuning:** Auditing Azure Monitor log ingestion tables and configuring **Data Collection Rules (DCR)** to filter noisy diagnostic logs before ingestion.

### Backup, Disaster Recovery & High Availability
- **Storage Redundancy Engineering:** Selecting **LRS** (3 copies within a single datacenter), **ZRS** (3 copies across 3 Availability Zones), or **GRS** (geo-replicated to a secondary paired region).
- **Compute High Availability:** Stateless & stateful workloads deployed on **Virtual Machine Scale Sets (VMSS)** and **AKS** across multiple Availability Zones.
- **Strict RTO & RPO Alignment:** Engineering **Recovery Time Objectives (RTO)** and **Recovery Point Objectives (RPO)** (e.g., max 15 minutes of transactional data) with **Azure Site Recovery (ASR)** replicating from the primary active region to a secondary paired region.

### Enterprise Observability & Monitoring
- **Centralized Telemetry:** Dedicated **Log Analytics Workspaces** per Enterprise Landing Zone integrated with **Dynatrace, Datadog, Prometheus, Grafana, and Application Insights**.
- **Edge-Filtered Ingestion:** **Azure Monitor Agent (AMA)** paired with **DCRs** to filter telemetry at source, optimizing cost and performance.
- **Dynamic Incident Routing:** **Action Groups** routing critical alerts dynamically to **Microsoft Teams, Slack, and PagerDuty**.

---

## Vendor Management, Pre-Sales & Delivery Governance

Senior engineers and architects regularly evaluate, negotiate with, and govern external partners and vendors.

```mermaid
flowchart LR
    RFI["RFI<br/>Market Discovery"] --> RFP["RFP<br/>Solution & Pricing"]
    RFP --> EVAL["Technical Evaluation<br/>Matrix"]
    EVAL --> SOW["SOW & Commercial<br/>Negotiation"]
    SOW --> SPR["Project Sprints &<br/>Milestones"]
    SPR --> SIGN["Acceptance Sign-Off &<br/>Payment Release"]
```

- **Statement of Work (SOW):** Formalizing scope, deliverables, acceptance criteria, milestone timelines, and liabilities.
- **Technical Evaluation Matrix:** Scoring vendors objectively on architecture capability, security compliance, past delivery, and TCO.
- **RACI & Escalation Matrix:** Clear accountability (**R**esponsible, **A**ccountable, **C**onsulted, **I**nformed) paired with tiered **SLAs and Escalation Matrices** for blockers or contract breaches.
- **Transition & Knowledge Transfer:** Formal documentation handover, runbooks, architecture walk-throughs, and shadowing before sign-off.

<p align="center"><img src="assets/divider-pulse.svg" alt="" width="100%" /></p>

## Technical Arsenal & Signature Initiatives

### Core Engineering Stack

| Domain | Technologies & Platforms |
| :--- | :--- |
| **Cloud & Networking** | Microsoft Azure, CAF Landing Zones, Hub-and-Spoke, Azure Firewall Premium, ExpressRoute, Application Gateway WAF, Front Door, Private Link/DNS |
| **IaC & DevSecOps** | Terraform (Modular & Remote State), Azure DevOps YAML, GitHub Actions, GitLeaks, Checkov, Trivy, `tflint`, Infracost, Cloud-Init |
| **GitOps & Containers** | Kubernetes (AKS), Docker, Helm, Argo CD, Flux, Kustomize, OPA Gatekeeper, VMSS, API Gateways, Service Mesh |
| **AI, MLOps & AIOps** | Generative AI, Agentic AI, MLOps, AIOps, Intelligent Incident Triage, Predictive Anomaly Detection |
| **Observability & FinOps** | Azure Monitor (AMA/DCR), Log Analytics, Dynatrace, Datadog, Prometheus, Grafana, Application Insights, Azure Cost Management |
| **Scripting & Automation** | Python, Bash, PowerShell |

### Signature DevSecOps, GitOps, MLOps & AIOps Repositories

| Repository | Scope & Engineering Highlights |
| :--- | :--- |
| **[`azure-caf-terraform-landing-zone`](https://github.com/piyush1302/azure-caf-terraform-landing-zone)** | Modular multi-subscription Azure CAF Landing Zone with Hub-and-Spoke networking, Azure Policy (`CIS`/`MCSB`), Blob-locked Remote State, Checkov/Trivy/Infracost gates, and nightly drift detection |
| **[`aks-gitops-argocd-platform`](https://github.com/piyush1302/aks-gitops-argocd-platform)** | Declarative AKS multi-environment GitOps platform using Argo CD App-of-Apps, Helm/Kustomize, OPA Gatekeeper policies, Workload Identity, and automated rollbacks |
| **[`aiops-aks-troubleshooting-agent`](https://github.com/piyush1302/aiops-aks-troubleshooting-agent)** | Agentic AIOps assistant correlating Kubernetes pod events, Prometheus metrics, and container logs to automate root-cause diagnostics and remediation runbooks |
| **[`azure-mlops-devsecops-pipeline`](https://github.com/piyush1302/azure-mlops-devsecops-pipeline)** | End-to-end MLOps CI/CD/CT pipeline on Azure DevOps & AKS with dataset/model versioning, automated evaluation gates, Trivy container hardening, and private deployment |
| **[`aiops-log-anomaly-analyzer`](https://github.com/piyush1302/aiops-log-anomaly-analyzer)** | AI-powered telemetry analyzer ingesting Log Analytics, Dynatrace, and Datadog streams with DCR noise filtering to cluster anomalies and route Teams/Slack/PagerDuty triage summaries |
