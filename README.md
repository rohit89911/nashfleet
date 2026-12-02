# NashFleet

**AI-enabled Kubernetes, GitOps and Azure operations management platform.** A NashTech client-demonstration pilot.

NashFleet gives operations teams one place to see Kubernetes clusters, Argo CD and Kargo state and Azure resource health. Access goes through Microsoft Entra ID with role-based permissions and an audit trail, and an evidence-first AI assistant helps explain what is wrong. It integrates with the tools customers already run. It does not replace Rancher, Argo CD, Kargo, Azure Monitor or Grafana.

| | |
|---|---|
| **Status** | Planning and architecture complete, awaiting approval. This repository holds the plan, architecture and diagrams. **Application code is not committed yet.** |
| **Pilot** | 9 working days, 8 people, 62.5 of 72 person-days planned |
| **Azure cost** | About USD 292 (reuse existing) to USD 1,011 (dedicated) for the pilot month. Japan East list prices, USD. |
| **Docs** | [Diagrams](docs/DIAGRAMS.md) - [Azure DevOps board plan](docs/AZURE-DEVOPS-BOARD.md) - [Work item import (CSV)](docs/azure-devops/work-items.csv) |

---

## 1. Goals and non-goals

**Goals**

- Show one working slice end to end that a client can judge: sign in, see clusters and Azure health, ask the AI why something is broken, and see who did what.
- Be read-only toward customer environments. Nothing in the pilot changes a cluster or an Azure resource.
- Make every AI statement traceable to evidence, and label how certain it is.
- Keep Azure spend low by reusing existing infrastructure wherever possible.

**Non-goals for the pilot**

- Replacing existing tools (Rancher, Argo CD, Kargo, Azure Monitor, Grafana).
- Automatic remediation. The AI suggests; people decide and act elsewhere.
- Multi-cloud, multi-tenant onboarding, high availability, compliance certification.

## 2. Scope of the 9 days

| In scope | Deferred (shown as roadmap, never as working) |
|---|---|
| Entra ID sign-in, token validation, **4 enforced roles**, audit log | The other 4 roles, full row-level tenant isolation |
| Kubernetes inventory for **Dev and QA** through an outbound-only agent | EKS, GKE, on-premises clusters |
| Azure monitoring for **AKS, Virtual Machines, Storage accounts, PostgreSQL** plus the Activity Log | The other 12 Azure resource types, cost and budget views |
| **Argo CD and Kargo read-only** views | Kargo promotion with approvals, Argo Rollouts |
| **AI use cases 1-3**: natural-language query, Kubernetes troubleshooting, Azure troubleshooting | AI use cases 4-12, runbook RAG, anomaly and capacity forecasting |
| One dashboard, cluster and Azure screens, AI chat panel | Prometheus, Grafana, OpenTelemetry, alert and incident engine |

The deferred work is about **417 person-days**. The first full-scope estimate was 479 person-days (about 20 weeks with 7 people).

---

## 3. Architecture

### 3.1 System context

```mermaid
flowchart LR
  users["<b>Operations users</b><br/>Platform Admin, DevOps,<br/>Developer (read), Auditor"]
  nf["<b>NashFleet</b><br/>web app + API + AI assistant"]
  entra["<b>Microsoft Entra ID</b><br/>sign-in, app roles, tokens"]
  azure["<b>Customer Azure subscription</b><br/>Resource Graph, Resource Health,<br/>Monitor metrics, Activity Log"]
  k8s["<b>Kubernetes clusters</b><br/>AKS Dev, AKS QA"]
  gitops["<b>Argo CD and Kargo</b><br/>GitOps and release state"]
  llm["<b>Azure OpenAI</b><br/>language model"]

  users -- "HTTPS" --> nf
  nf -- "OIDC, token validation" --- entra
  nf -- "read-only" --> azure
  k8s -- "agent pushes snapshots<br/>(outbound TLS)" --> nf
  nf -- "read-only" --> gitops
  nf -- "redacted evidence only" --> llm

  classDef core fill:#cfe0f3,stroke:#12355b,stroke-width:2px
  classDef ext fill:#fff3d6,stroke:#c77d0a
  classDef ai fill:#d9f0e3,stroke:#1b7f8c
  class nf core
  class entra,azure,k8s,gitops ext
  class llm ai
```

### 3.2 Containers

```mermaid
flowchart LR
  users["<b>Users</b>"]
  entra{{"<b>Microsoft Entra ID</b>"}}

  subgraph cp["NashFleet control plane (AKS)"]
    ui["<b>React + TypeScript</b><br/>MSAL.js, role-based UI"]
    api["<b>FastAPI backend</b><br/>token validation, RBAC, audit"]
    work["<b>Integration workers</b><br/>Azure, Argo CD, Kargo, agent intake"]
    ai["<b>AI orchestrator</b><br/>tools, redaction, guardrails"]
    llm["<b>LLM gateway</b><br/>token cap, model switch"]
    pg[("<b>PostgreSQL</b><br/>inventory, audit, AI history")]
    kv["<b>Key Vault</b><br/>secrets"]
  end

  subgraph az["Customer Azure subscription"]
    arm["<b>Azure management APIs</b><br/>read-only"]
    aks["<b>AKS Dev, AKS QA</b><br/>+ NashFleet agent"]
  end

  subgraph ext["Integrated tools"]
    argo["<b>Argo CD</b>"]
    kargo["<b>Kargo</b>"]
    aoai["<b>Azure OpenAI</b>"]
  end

  users --> ui
  entra -. "tokens" .- ui
  ui --> api
  api --> work
  api --> pg
  api --> ai
  ai --> llm --> aoai
  work --> kv
  work -- "read-only" --> arm
  aks -- "agent push (outbound TLS)" --> work
  work -- "read-only" --> argo
  work -- "read-only" --> kargo

  classDef core fill:#cfe0f3,stroke:#12355b,stroke-width:2px
  classDef ai fill:#d9f0e3,stroke:#1b7f8c,stroke-width:2px
  classDef data fill:#e8e2f5,stroke:#5b3fa0
  class api core
  class ai,llm,aoai ai
  class pg,kv data
```

### 3.3 Design principles

1. **Read-only by default.** Azure roles are Reader and Monitoring Reader. The Kubernetes agent holds a get/list/watch ClusterRole. Argo CD and Kargo use read-only credentials. No cluster-admin credential is stored centrally.
2. **Outbound-only agents.** Clusters connect out to NashFleet over TLS. No inbound firewall rule is needed on the customer side.
3. **Evidence first.** The AI only uses registered read-only tools. A finding that claims to be confirmed or likely must cite evidence the tools returned, or it is dropped.
4. **Identity from the token, never from the prompt.** Tenant, role and permissions come from the validated Entra token. Neither the user's text nor the model can widen them.
5. **Integrate, do not replace.** NashFleet reads from the systems of record and keeps only a snapshot for display and audit.
6. **Simplest thing that works.** One datastore, one backend language, reuse of existing Azure resources. Anything extra needs a reason recorded as an ADR.

### 3.4 Component responsibilities

| Component | Responsibility | Notes |
|---|---|---|
| React SPA | Sign-in (auth code + PKCE), role-aware navigation, dashboards, AI chat with evidence cards | No client secret in the browser |
| FastAPI backend | Token validation, RBAC, audit, REST API | Fails closed on any validation error |
| Integration workers | Azure, Argo CD, Kargo connectors; agent intake | Results cached; UI reads from the database, not live from Azure |
| Kubernetes agent | Watches nodes, namespaces, workloads, pods and events; pushes deltas every 30 s | Read-only ClusterRole; one-time registration token, only its hash is stored |
| AI orchestrator | Routes a question to a use case, runs read-only tools, applies guardrails | Falls back to a rules engine if the model is unavailable |
| LLM gateway | One internal door to the model: token cap, model switch | Azure OpenAI by default |
| PostgreSQL | Inventory snapshots, audit events, AI history | `tenant_id` on every table |
| Key Vault | Secrets (Argo CD token, model key) | Read through managed identity |

---

## 4. Key flows

### 4.1 Authentication and authorisation

Entra ID proves who the user is. NashFleet RBAC decides what they may do. Azure RBAC governs only NashFleet's own read access to Azure.

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant B as Browser (React SPA)
  participant E as Microsoft Entra ID
  participant A as NashFleet API
  participant D as PostgreSQL

  U->>B: Open NashFleet
  B->>E: Sign in (auth code + PKCE)
  E-->>B: ID token + access token (roles claim)
  B->>A: API call with bearer token
  A->>E: Fetch tenant signing keys (JWKS, cached)
  Note over A: Validate signature, issuer, audience,<br/>tenant and expiry. Map roles to permissions.
  alt token valid and permission granted
    A->>D: Audit row (actor, role, action, ok)
    A-->>B: 200
  else invalid or expired token
    A-->>B: 401
  else no role or missing permission
    A->>D: Audit row (actor, action, denied)
    A-->>B: 403
  end
```

### 4.2 Kubernetes agent data flow

```mermaid
sequenceDiagram
  autonumber
  participant Adm as Admin
  participant A as NashFleet API
  participant Ag as Agent in cluster
  participant K as Kubernetes API

  Adm->>A: Register cluster (needs cluster:register)
  A-->>Adm: One-time agent token (only the hash is stored)
  Adm->>Ag: Install agent with the token (Helm)
  loop every 30 seconds
    Ag->>K: List and watch nodes, namespaces, workloads, pods, events (read-only)
    Ag->>A: Push snapshot over outbound TLS
    A->>A: Check token hash, size limit, store snapshot
  end
```

### 4.3 AI investigation

```mermaid
flowchart TB
  q["1 Question<br/>caller needs ai:use"]
  route["2 Orchestrator<br/>route to use case 1, 2 or 3"]
  tools["3 Read-only tools<br/>K8s, Azure, Argo CD, scoped to the tenant"]
  ev[("4 Evidence store<br/>E1, E2 ... redacted")]
  llm{"5 LLM with tool calling"}
  rules["5b Rules engine<br/>fallback"]
  guard["6 Guardrails<br/>drop unsupported findings,<br/>normalise labels"]
  ans["7 Answer<br/>confirmed / likely / hypothesis<br/>commands marked not executed"]
  aud[("8 Audit<br/>question, tools, answer")]

  q --> route --> tools --> ev --> llm
  llm -- "model unavailable or token cap" --> rules
  llm --> guard
  rules --> guard
  guard --> ans --> aud

  classDef ai fill:#d9f0e3,stroke:#1b7f8c,stroke-width:2px
  classDef guard fill:#f9dcda,stroke:#b3261e,stroke-width:2px
  classDef data fill:#e8e2f5,stroke:#5b3fa0
  class route,llm,rules ai
  class guard guard
  class ev,aud data
```

---

## 5. Data architecture

The pilot schema has three tables. All carry `tenant_id`; queries always filter by the tenant from the validated token.

```mermaid
erDiagram
  CLUSTER {
    int id PK
    string tenant_id
    string name
    string env
    string token_hash
    datetime last_seen
    json snapshot
  }
  AUDIT_EVENT {
    int id PK
    datetime ts
    string tenant_id
    string actor
    json roles
    string action
    string target
    string result
    json detail
  }
  AI_INTERACTION {
    int id PK
    datetime ts
    string tenant_id
    string actor
    string question
    string mode
    json tools_used
    json answer
    int audit_id FK
  }
  AUDIT_EVENT ||--o{ AI_INTERACTION : "recorded by"
```

- **Audit is append-only.** The application never updates or deletes `AUDIT_EVENT` rows. Denied actions and every AI question are recorded.
- **Snapshots, not copies.** The cluster snapshot holds only what the screens and the AI need. Azure, Argo CD and Kargo data is cached and refreshed on a schedule.
- **Schema migrations** are versioned in the repository.
- **Tenant isolation** is enforced in the application for the pilot. PostgreSQL row-level security is a deferred hardening step.

---

## 6. Security architecture

### 6.1 Trust boundaries

```mermaid
flowchart LR
  subgraph internet["Untrusted: browser and internet"]
    b["Browser"]
  end
  subgraph nfz["NashFleet trust zone (AKS)"]
    api["API + RBAC"]
    ai["AI orchestrator"]
    db[("PostgreSQL")]
    kv["Key Vault"]
  end
  subgraph cust["Customer environments (read-only)"]
    agent["Cluster agent"]
    azr["Azure management APIs"]
  end
  subgraph model["External model provider"]
    llm["Azure OpenAI"]
  end

  b -- "TLS, bearer token" --> api
  agent -- "outbound TLS, per-cluster token" --> api
  api --> azr
  api --> db
  api --> kv
  ai -- "redacted evidence only" --> llm
```

### 6.2 Controls

| Area | Pilot control |
|---|---|
| Sign-in | Entra ID, auth code + PKCE, assignment required, no client secret in the browser |
| API authentication | Signature, issuer, audience, tenant and expiry validated on every call; fails closed |
| Authorisation | 4 app roles mapped to permission strings; 403 and an audit row when denied |
| Azure access | Managed identity with Reader and Monitoring Reader only, scoped to the pilot subscription |
| Kubernetes access | Outbound-only agent with get/list/watch; one-time registration token; no cluster-admin stored |
| Secrets | Key Vault, read through managed identity and Workload Identity; none in code or images |
| AI data protection | Secrets, tokens, connection strings and e-mail addresses redacted before storage and before any model call |
| AI behaviour | Read-only tools only, evidence rule, labels, no execution, daily token cap |
| Auditing | Append-only audit of denied actions, cluster registration and every AI question |
| Delivery | Branch protection, PR review (Tech Lead for auth, RBAC, agent and AI), SAST, dependency and container scans |
| Dev mode | Local dev tokens exist only when `NF_AUTH_MODE=dev`; the API refuses to start with that in production |

### 6.3 Roles

| Capability | Platform Admin | DevOps | Developer | Auditor |
|---|:---:|:---:|:---:|:---:|
| View clusters, Azure resources, GitOps | yes | yes | yes | yes |
| Register a cluster | yes | yes | no | no |
| Use the AI assistant | yes | yes | yes | read history only |
| View the audit log | all | own actions | own actions | all |
| Manage users and roles | yes | no | no | no |

The other four roles in the full plan (Organisation Admin, QA Engineer, Business Analyst, Security Administrator) are defined but not enforced in the pilot.

### 6.4 Main threats

| Threat | Mitigation |
|---|---|
| Stolen or forged token | Signature, audience, tenant and expiry checks; short-lived tokens; no secret in the browser |
| User reads another tenant's data | Tenant taken from the token, filtered in every query, covered by negative tests |
| Secret leaks into the model | Redaction before any call; tool output treated as data; logs from secret-bearing sources excluded |
| Prompt injection through logs or tags | Only allow-listed tools; arguments checked against schemas; instructions in data are ignored |
| Agent token misuse | One-time token, only its hash stored, read-only role, size limits on intake |
| Over-privileged Azure identity | Reader and Monitoring Reader only; reviewed by the Tech Lead on day 5 |
| AI gives a wrong answer with confidence | Evidence rule, confirmed / likely / hypothesis labels, seeded-fault evaluation, human review |

---

## 7. Azure monitoring coverage

Pilot coverage is **4 resource types plus the Activity Log**. Metric names must be confirmed against Microsoft's supported-metrics list before each collector is built.

| Resource | Inventory (Resource Graph) | Health | Metrics (Azure Monitor) | Needs extra setup |
|---|---|---|---|---|
| AKS | cluster, node pools, version | Resource Health | node CPU and memory | none for platform metrics; workload detail comes from the agent |
| Virtual Machines | size, state, tags | Resource Health | CPU | guest memory needs the Azure Monitor agent (deferred) |
| Storage accounts | SKU, tier, network rules | Resource Health | availability, transactions | error detail needs diagnostic settings |
| PostgreSQL Flexible Server | SKU, HA state | Resource Health | CPU, storage, connections | log detail needs diagnostic settings |
| Activity Log | resource changes and admin operations | n/a | n/a | none for 90-day API access |

A new or existing subscription is onboarded by assigning the read roles to the NashFleet identity (Terraform module), running a readiness check for missing providers and diagnostic settings, then registering the subscription. See the Entra and role details in the [board plan](docs/AZURE-DEVOPS-BOARD.md).

---

## 8. AI architecture

| Use case | Input | Output | Acceptance |
|---|---|---|---|
| 1 Natural-language query | inventory and health tables | filtered list with evidence | correct for at least 90% of a 30-question set |
| 2 Kubernetes troubleshooting | pod status, last termination, events, redacted log tail, last deployment | ranked causes with evidence and commands | top cause correct for at least 8 of 10 seeded faults |
| 3 Azure troubleshooting | resource health, metric breach, activity log | cause with linked change, az commands | seeded storage and VM faults diagnosed with cited evidence |

**Tools** (all read-only, permission-checked, tenant-scoped): `list_clusters`, `find_pods`, `get_pod_detail`, `list_azure_resources`, `get_azure_resource`, `list_argocd_apps`.

**Guardrails enforced in code:** nothing is executed; confirmed or likely findings need evidence ids that exist; labels are normalised; secrets are redacted on the way in and out; every question is audited; a daily token cap applies. If the model is unavailable the deterministic rules engine answers.

Open source and paid parts are kept separate on purpose. React, FastAPI, PostgreSQL, Argo CD, Kargo, Terraform and Helm are open source. AKS, ACR, PostgreSQL Flexible Server, Key Vault, Log Analytics and Entra ID are paid Azure services. Azure OpenAI is a paid AI service. NashFleet is **not** 100 percent open source.

---

## 9. Technology stack

| Layer | Choice | Why | Alternative considered |
|---|---|---|---|
| Frontend | React, TypeScript, MSAL.js | Common skills; MSAL is Microsoft's supported SPA library | Angular: no team advantage |
| Backend | Python, FastAPI | Fast delivery; mature Azure and Kubernetes SDKs; also hosts AI tooling | Go: faster agent but slower to build the API |
| Database | PostgreSQL | One store for relational data, audit and later vectors | Cosmos DB: extra cost and a second model |
| Identity | Microsoft Entra ID | Customer is Azure-focused | Keycloak: another system to run |
| Azure data | Resource Graph, Resource Health, Monitor, Activity Log APIs | Official, read-only, no agents needed | Prometheus for everything: duplicates Azure Monitor |
| Kubernetes data | Outbound agent with the official client | Safest practical option; no inbound access | Direct API access with stored credentials: higher risk |
| AI | Azure OpenAI behind an internal gateway | Enterprise terms, low cost start, swappable | Self-hosted model: GPU cost, weaker tool calling |
| Infrastructure as code | Terraform, Helm | Repeatable, reviewable | Bicep: fine, but team already knows Terraform |
| Pipeline | Azure DevOps with SAST, dependency and container scanning | Matches NashTech delivery tooling | GitHub Actions: equal, no reason to switch |

---

## 10. Deployment and delivery

### 10.1 Deployment topology

```mermaid
flowchart TB
  subgraph tenant["Entra tenant"]
    entra["App registrations<br/>NashFleet API and Web"]
  end
  subgraph sub["Azure subscription (Japan East)"]
    subgraph aks["AKS control plane"]
      web["nashfleet-web"]
      apis["nashfleet-api"]
      argo["Argo CD"]
      kargo["Kargo"]
    end
    pg[("PostgreSQL Flexible Server")]
    kv["Key Vault"]
    acr["Container Registry"]
    law["Log Analytics"]
    oai["Azure OpenAI"]
    aksdev["AKS Dev + agent"]
    aksqa["AKS QA + agent"]
  end
  ado["Azure DevOps pipelines"]

  ado --> acr
  ado --> aks
  apis --> pg
  apis --> kv
  apis --> oai
  aksdev -- "outbound TLS" --> apis
  aksqa -- "outbound TLS" --> apis
  web -. "sign-in" .- entra
```

New resources only are created by Terraform (PostgreSQL, Key Vault access, Azure OpenAI, budgets). AKS, ACR and Log Analytics are reused in Scenario A.

### 10.2 CI/CD pipeline

```mermaid
flowchart LR
  pr["Pull request"] --> build["Build + unit tests"]
  build --> sast["SAST"]
  sast --> dep["Dependency scan"]
  dep --> img["Build image"]
  img --> scan["Container scan"]
  scan --> push["Push to ACR"]
  push --> dev["Deploy to Dev"]
  dev --> gate{"Approval"}
  gate --> qa["Deploy to QA"]
  qa --> freeze["Demo freeze (day 8)"]
```

Critical scan findings fail the build. Merging to `main` needs a reviewed PR; the Tech Lead reviews auth, RBAC, agent and AI changes.

---

## 11. Non-functional requirements (pilot targets)

| Area | Target |
|---|---|
| Data freshness | Cluster data within 60 seconds of the agent push; Azure inventory every 15 minutes; metrics every 5 minutes |
| Responsiveness | Dashboard under 3 seconds and list calls under 1 second with demo data (smoke check on day 8; formal performance testing deferred) |
| Availability | Single instance, no high availability in the pilot |
| Recoverability | PostgreSQL built-in point-in-time restore; Terraform recreates the new resources; one restore rehearsal |
| Security | See section 6; no critical or high scanner findings open at demo |
| Auditability | Every denied action, cluster registration and AI question recorded |
| Cost | Within the budget alerts at 50, 80 and 100 percent of the scenario budget |
| Operability | Health endpoint; structured logs with a correlation id; pipeline deploys are repeatable |

Targets are pilot goals, not measured results.

## 12. Architecture decisions

| ADR | Decision | Consequence |
|---|---|---|
| 001 | Outbound agent for Kubernetes data | No inbound access or stored cluster credentials; agent must be installed per cluster |
| 002 | Entra ID is the only identity provider | One system to secure; customers on other IdPs need a later adapter |
| 003 | Read-only everywhere in the pilot | Lower risk and a simpler security review; no actions to demo except viewing |
| 004 | AI uses allow-listed read-only tools and an evidence rule | Answers are checkable; some questions get "not enough evidence" |
| 005 | LLM gateway with a rules-engine fallback | Demo still works without the model; model can be swapped |
| 006 | Resource Graph, Resource Health and Monitor APIs for Azure data | No agents on Azure resources; metrics that need diagnostic settings are marked as such |
| 007 | Application-level tenant filtering now, row-level security later | Faster pilot; the stronger control is a tracked follow-up |
| 008 | Reuse existing AKS, ACR, Key Vault and Log Analytics (Scenario A) | Lowest cost; shared resources need clear tagging and access |
| 009 | One datastore (PostgreSQL) | Simple operations; vectors can be added with pgvector when RAG is built |

---

## 13. Delivery plan

The 9-day plan, by phase:

```mermaid
gantt
  title NashFleet 9-day delivery plan (8 people, 62.5 of 72 person-days)
  dateFormat YYYY-MM-DD
  axisFormat Day %-d
  tickInterval 1day
  todayMarker off

  section Foundation
  Slice, ADRs, API contract, schema :a1, 2001-01-01, 2d
  Entra apps, login, token check, RBAC, audit :a2, 2001-01-01, 3d
  Terraform, pipeline, budgets :a3, 2001-01-01, 4d

  section Data
  K8s agent, Dev and QA, inventory :b1, 2001-01-01, 3d
  Argo CD and Kargo connectors and screens :b2, 2001-01-04, 3d
  Azure inventory, health, metrics, Activity Log :b3, 2001-01-03, 4d
  Dashboard and Azure screens :b4, 2001-01-04, 4d

  section AI
  Gateway, tools, redaction, audit :c1, 2001-01-01, 3d
  Use cases 1, 2, 3 :c2, 2001-01-04, 3d
  AI chat UI, guardrails, injection tests :c3, 2001-01-07, 3d

  section Quality and demo
  Test design, auth and RBAC tests :d1, 2001-01-01, 3d
  Seeded faults, API, K8s and Azure tests :d2, 2001-01-04, 4d
  Regression, UAT, release candidate :d3, 2001-01-08, 2d
  Rehearsals and demo :d4, 2001-01-09, 1d

  section Milestones
  Day 5 mid-point review :milestone, crit, m1, 2001-01-05, 0d
  Day 7 feature freeze :milestone, crit, m2, 2001-01-07, 0d
  Day 9 client demo :milestone, crit, m3, 2001-01-09, 0d
```

Full per-person plan: [docs/DIAGRAMS.md](docs/DIAGRAMS.md). Day-by-day tasks, owners and acceptance criteria: [docs/AZURE-DEVOPS-BOARD.md](docs/AZURE-DEVOPS-BOARD.md), which has 12 features, 16 user stories and 76 tasks and a CSV for Azure Boards.

**Team:** Business Analyst, Tech Lead / Architect, Frontend developer, three backend developers (platform, integrations, AI), DevOps, QA.

**Day 5 cut order if behind:** AI use case 3, then the Kargo views, then the QA cluster. **Feature freeze** is day 7, **UAT** day 8, **demo** day 9.

### Effort (person-days)

| Role | Planned | Available |
|---|---|---|
| Business Analyst | 7 | 9 |
| Tech Lead / Architect | 7.5 | 9 |
| Frontend | 8 | 9 |
| Backend (3 developers) | 24 | 27 |
| DevOps | 8 | 9 |
| QA | 8 | 9 |
| **Total** | **62.5** | **72** |

Optimistic 0.9x (about 56), pessimistic 1.3x (about 81, roughly 12 working days). These are multipliers on a bottom-up estimate, not three independent estimates. Confidence is medium-low (about 30 percent either way) because 9 days leaves almost no time for rework. Labour cost is not included (rate not supplied).

### Day-0 prerequisites

1. Azure subscription access for DevOps (role-assignment rights) and an Entra application administrator on call
2. Existing Dev and QA AKS clusters reachable; Argo CD and Kargo installed or installable on Dev
3. Azure OpenAI (or approved LLM) quota and endpoint approved by security
4. Test users in the 4 Entra groups
5. Repo, Azure DevOps project and pipeline agents ready
6. BA has client contact for 2 short validation calls

Each missing item moves the demo by about a day.

---

## 14. Azure cost

Region **Japan East**, **USD**, pay-as-you-go retail list prices from the Azure Retail Prices API (queried 2 December 2026), 730 hours a month. No reservations, savings plans, EA discounts, taxes or support plans.

| Resource | Scenario A: reuse existing | Scenario B: dedicated |
|---|---|---|
| AKS Dev and QA, 2 x D2s_v5 each | 0 (reuse) | 362 |
| NashFleet control-plane nodes | 91 (+1 x D2s_v5 on Dev AKS) | 362 (2 x D4s_v5) |
| Container Registry Standard | 0 (reuse) | 20 |
| PostgreSQL Flexible Server B2s (compute) | 76 | 76 |
| Key Vault | 0 (reuse) | 1 |
| Log Analytics ingestion (A 15 GB, B 30 GB) | 50 | 100 |
| Storage 100 GB and public IPs | 6 | 9 |
| Azure OpenAI (assumption) | 60 | 60 |
| Networking and misc (assumption) | 10 | 20 |
| **Total, pilot month** | **about 292** | **about 1,011** |
| If the pilot runs 2 months | about 584 | about 2,022 |

**Validate before approval in the Azure Pricing Calculator:** Azure OpenAI cost (USD 60 expected, USD 150 cap; the API returned only a cached-input price), log volumes, PostgreSQL storage, and Azure Managed Grafana (no price returned). Prometheus and Grafana are deferred, so they are not in these totals.

**Cost controls:** reuse first; budgets with 50/80/100 percent alerts on day 2; tag everything; stop Dev and QA node pools out of hours; delete dedicated resources after the demo; ingest logs only for the 4 resource types shown; cap AI tokens.

---

## 15. Risks and assumptions

| Risk | Mitigation |
|---|---|
| Day-0 prerequisites not ready | Checklist signed off before day 1; start access requests now |
| 62.5 of 72 person-days planned, no float | Daily stand-up, day-5 cut decision, feature freeze on day 7 |
| AI answers wrong or unconvincing after 3 days of build | Seeded faults only, evidence-only answers, labels, rehearsal |
| Azure permissions or metrics missing for a resource | Only 4 resource types; readiness check; no promise of unavailable metrics |
| LLM quota or data-residency approval | Quota request on day 0; sanitised demo data; cached demo responses |
| Single DevOps and single QA | Backend developers pair on tests and pipeline fixes |

**Assumptions:** all 8 people start together with no public holiday in the window; Owner-level role assignment is available to DevOps; Dev and QA AKS exist and are reachable; one Azure tenant and subscription; Azure prices can change.

**Not yet validated**

- The Entra, Azure Monitor, Resource Graph and workload-identity guidance follows documented behaviour but was not re-read page by page. The Tech Lead and DevOps verify metric names, role names and preview status on day 1.
- No competitor comparison has been done (Rancher, Azure Arc, Datadog, Dynatrace, Komodor, Portainer, Grafana Cloud), so no differentiation claim should be used in sales material yet.
- The Azure DevOps CSV has not been imported into a live organisation; trial it in a test project first.

---

## 16. Repository layout

| Path | Status | Contents |
|---|---|---|
| `README.md` | done | This document |
| `docs/DIAGRAMS.md`, `docs/mermaid/` | done | Mermaid sources with full-HD PNG and SVG renders |
| `docs/images/` | done | Earlier HD diagram renders |
| `docs/AZURE-DEVOPS-BOARD.md`, `docs/azure-devops/` | done | Board plan and work item CSV |
| `backend/` | not committed | FastAPI service (planned) |
| `agent/` | planned | Kubernetes agent |
| `frontend/` | planned | React app |
| `infra/` | planned | Terraform for the new resources |
| `deploy/` | planned | Helm charts |

Branching: `main` is protected; changes go through a reviewed pull request with CI green.

## 17. Roadmap

| Phase | Content |
|---|---|
| 9-day demo slice | This plan |
| Pilot completion (about 417 person-days, roughly 13 more weeks with this team) | Kargo promotion with approvals, 12 more Azure resource types, cost views, Prometheus and Grafana, alerts and incidents, AI use cases 4-12 with runbook RAG, remaining roles, row-level tenant isolation, performance and security hardening |
| Commercial v1 | Multi-tenant onboarding (consent flow or Lighthouse), usage metering and licensing, high availability, compliance readiness, external penetration test, support tooling |
| Later | Approved auto-remediation with guardrails, customer-hosted models, FinOps policies, compliance reports |

Licensing options to test before launch: per cluster, per managed node, per subscription, platform fee plus AI usage, or a managed-service bundle.

## 18. HD diagram files

Editable Mermaid with full-HD renders: [docs/DIAGRAMS.md](docs/DIAGRAMS.md). Earlier Matplotlib renders (3,500-4,000 px PNG and SVG) are in `docs/images/`:
[architecture](docs/images/01-architecture-high-level.png), [components](docs/images/02-architecture-components.png), [auth flow](docs/images/03-auth-flow.png), [AI flow](docs/images/04-ai-investigation-flow.png), [9-day plan](docs/images/05-nine-day-plan.png), [effort](docs/images/06-effort-estimate.png), [cost](docs/images/07-azure-cost.png).
