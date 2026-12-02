# NashFleet

**AI-enabled Kubernetes, GitOps and Azure operations management platform.** A NashTech client-demonstration pilot.

NashFleet gives operations teams one place to see Kubernetes clusters, Argo CD and Kargo state and Azure resource health. Access goes through Microsoft Entra ID with role-based permissions and an audit trail, and an evidence-first AI assistant helps explain what is wrong. It integrates with the tools customers already run. It does not replace Rancher, Argo CD, Kargo, Azure Monitor or Grafana.

| | |
|---|---|
| **Status** | Planning and architecture complete, awaiting approval. This repository holds the plan, architecture and diagrams. **Application code is not committed yet.** |
| **Pilot** | 7 working days, 8 people, 48 of 56 person-days planned |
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

## 2. Scope of the 7 days

| In scope | Deferred (shown as roadmap, never as working) |
|---|---|
| Entra ID sign-in, token validation, **4 enforced roles**, audit log | The other 4 roles, full row-level tenant isolation |
| Kubernetes inventory for **Dev and QA** through an outbound-only agent | EKS, GKE, on-premises clusters |
| Azure monitoring for **AKS, Virtual Machines, Storage accounts, PostgreSQL** (health and key metrics) | Activity Log, the other 12 Azure resource types, cost and budget views |
| **Argo CD read-only** view | Kargo views and promotion with approvals, Argo Rollouts |
| **AI use cases 1-2**: natural-language query, Kubernetes troubleshooting | AI use case 3 (Azure troubleshooting) and 4-12, runbook RAG, anomaly and capacity forecasting |
| One dashboard, cluster and Azure screens, AI chat panel | Prometheus, Grafana, OpenTelemetry, alert and incident engine |

The deferred work is about **431 person-days**. The first full-scope estimate was 479 person-days (about 20 weeks with 7 people).

**What 7 days costs compared with a 9-day plan:** Kargo views, the Azure Activity Log and AI use case 3 move to the deferred list, because 7 days gives 56 person-days and the 9-day slice needed 62.5. If the client cares more about Azure troubleshooting than natural-language query, swap use cases 1 and 3; the effort is similar.

### 2.1 Epics, features and user stories

The pilot backlog has **4 epics, 12 features, 15 user stories and 74 tasks** (48 person-days). Each story has acceptance criteria; tasks, owners and estimates are in the [board plan](docs/AZURE-DEVOPS-BOARD.md).

| Epic | Features | Person-days |
|---|---|---|
| **EPIC-A Foundation and Identity**<br/>Requirements, architecture, Azure landing, Entra sign-in, roles and audit. Everything else depends on this. | E0, E1, E2, E3 | 15.75 |
| **EPIC-B Fleet and Azure Visibility**<br/>Kubernetes inventory through the agent, Argo CD read-only view, Azure monitoring for 4 resource types, dashboard. | E4, E5, E6, E7 | 14.5 |
| **EPIC-C AI Operations**<br/>LLM gateway, read-only tools, redaction and guardrails, and two troubleshooting use cases. | E8, E9 | 7.75 |
| **EPIC-D Quality and Demo**<br/>Seeded faults, hardening, UAT, rehearsals and the client demonstration. | E10, E11 | 10 |

#### EPIC-A Foundation and Identity

**Feature E0: Requirements slice, role matrix, demo scripts** (3.5 person-days)

- **US-01** As the sponsor, I want the 7-day slice and the Day-0 prerequisites confirmed so that the team starts unblocked
  - Acceptance: Slice and deferred list signed off by the sponsor
  - Acceptance: Each Day-0 prerequisite has an owner and a status
  - Acceptance: About 25 detailed requirement stories with Given/When/Then criteria are linked to the delivery stories on this board

**Feature E1: Architecture decisions, repo, schema, API skeleton** (3.5 person-days)

- **US-02** As a developer, I want the architecture decisions and the API contract agreed so that frontend and backend can work in parallel
  - Acceptance: ADRs recorded for agent vs direct API, tenancy and AI gateway
  - Acceptance: OpenAPI contract approved by the Tech Lead by end of day 2
  - Acceptance: Hello-world API deployed to Dev from the pipeline

**Feature E2: Azure and Entra prerequisites, Terraform, CI/CD, budgets** (2.5 person-days)

- **US-03** As DevOps, I want repeatable infrastructure and a secure pipeline so that every change deploys the same way
  - Acceptance: terraform apply recreates the new resources from scratch
  - Acceptance: Pipeline builds, tests, scans and deploys to Dev
  - Acceptance: Budget alerts fire at 50, 80 and 100 percent

**Feature E3: Entra sign-in, token validation, 4-role RBAC, audit log** (6.25 person-days)

- **US-04** As a user, I want to sign in with my Microsoft account so that I do not need another password
  - Acceptance: Sign-in works with auth code + PKCE and no client secret in the browser
  - Acceptance: Menu items differ by role
  - Acceptance: A user with no role gets 403
- **US-05** As a security reviewer, I want every request validated and every denied action audited so that access is controlled and traceable
  - Acceptance: Tokens with wrong signature, audience, tenant or expiry are rejected
  - Acceptance: Each role passes positive and negative tests
  - Acceptance: Audit row for every denied action and every AI question

#### EPIC-B Fleet and Azure Visibility

**Feature E4: Kubernetes agent, registration, inventory (Dev, QA)** (5.25 person-days)

- **US-06** As a platform engineer, I want Dev and QA clusters to appear in NashFleet without opening inbound firewall rules
  - Acceptance: Agent uses an outbound TLS connection and a read-only ClusterRole
  - Acceptance: Nodes, namespaces, workloads, pods and restarts visible within 60 seconds
  - Acceptance: No cluster-admin credential stored in NashFleet

**Feature E5: Argo CD read-only view** (2.25 person-days)

- **US-07** As a DevOps engineer, I want to see GitOps state next to the clusters so that I do not switch tools
  - Acceptance: Argo CD apps show health, sync, drift and recent history
  - Acceptance: A read-only credential is used
  - Acceptance: An out-of-sync app is visible

**Feature E6: Azure monitoring: Resource Graph, health, metrics (4 resource types)** (4 person-days)

- **US-08** As an operations lead, I want Azure resource health in one place so that I see problems without opening the portal
  - Acceptance: AKS, VM, Storage and PostgreSQL discovered across the subscription
  - Acceptance: Health and key metrics shown per resource
  - Acceptance: Values match the Azure portal for sample resources

**Feature E7: Dashboard, aggregation API and AI chat UI** (3 person-days)

- **US-09** As a manager, I want a single dashboard so that I see what needs attention at a glance
  - Acceptance: Dashboard shows clusters, problem pods, unhealthy Azure resources and GitOps sync
  - Acceptance: Loads in under 3 seconds with demo data
- **US-10** As an engineer, I want to ask a question in a chat panel and see the evidence behind the answer
  - Acceptance: Answer shows findings with confirmed / likely / hypothesis labels
  - Acceptance: Each finding links to its evidence
  - Acceptance: Suggested commands show 'not executed'

#### EPIC-C AI Operations

**Feature E8: AI platform: gateway, tools, redaction, AI audit** (3.75 person-days)

- **US-11** As a security reviewer, I want the AI to use only read-only tools and never see secrets
  - Acceptance: Only registered read-only tools can be called, scoped to the caller's tenant and permissions
  - Acceptance: Secrets, tokens, connection strings and e-mails are redacted before any model call
  - Acceptance: Daily token cap stops further calls

**Feature E9: AI use cases 1-2** (4 person-days)

- **US-12** As an engineer, I want to ask about my infrastructure in plain language
  - Acceptance: Correct filtered list for at least 90 percent of a 20-question set
  - Acceptance: Never returns data outside the caller's permission
- **US-13** As an engineer, I want to know why a pod is restarting
  - Acceptance: Top cause correct for at least 8 of 10 seeded faults
  - Acceptance: Every confirmed or likely finding cites evidence

#### EPIC-D Quality and Demo

**Feature E10: Seeded faults, demo environment, rehearsals, handover** (3 person-days)

- **US-14** As the presenter, I want a stable demo environment with known faults so that the demo is repeatable
  - Acceptance: Environment frozen after the day-6 release candidate with a backup
  - Acceptance: Two consecutive clean rehearsals on day 7
  - Acceptance: Handover notes explain how to rerun the demo

**Feature E11: Hardening, UAT, evidence and reviews** (7 person-days)

- **US-15** As the sponsor, I want evidence that the slice works so that I can approve the demo
  - Acceptance: UAT script executed and signed off on day 6
  - Acceptance: Regression pack passes
  - Acceptance: Security review completed on day 5 and final review on day 6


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
  gitops["<b>Argo CD</b><br/>GitOps state (Kargo deferred)"]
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
    work["<b>Integration workers</b><br/>Azure, Argo CD, agent intake"]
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

  classDef core fill:#cfe0f3,stroke:#12355b,stroke-width:2px
  classDef ai fill:#d9f0e3,stroke:#1b7f8c,stroke-width:2px
  classDef data fill:#e8e2f5,stroke:#5b3fa0
  class api core
  class ai,llm,aoai ai
  class pg,kv data
```

### 3.3 Design principles

1. **Read-only by default.** Azure roles are Reader and Monitoring Reader. The Kubernetes agent holds a get/list/watch ClusterRole. Argo CD uses a read-only credential. No cluster-admin credential is stored centrally.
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
| Integration workers | Azure and Argo CD connectors; agent intake | Results cached; UI reads from the database, not live from Azure |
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
| Over-privileged Azure identity | Reader and Monitoring Reader only; reviewed by the Tech Lead on day 3 |
| AI gives a wrong answer with confidence | Evidence rule, confirmed / likely / hypothesis labels, seeded-fault evaluation, human review |

---

## 7. Azure monitoring coverage

Pilot coverage is **4 resource types** (health and key metrics). The Activity Log is deferred. Metric names must be confirmed against Microsoft's supported-metrics list before each collector is built.

| Resource | Inventory (Resource Graph) | Health | Metrics (Azure Monitor) | Needs extra setup |
|---|---|---|---|---|
| AKS | cluster, node pools, version | Resource Health | node CPU and memory | none for platform metrics; workload detail comes from the agent |
| Virtual Machines | size, state, tags | Resource Health | CPU | guest memory needs the Azure Monitor agent (deferred) |
| Storage accounts | SKU, tier, network rules | Resource Health | availability, transactions | error detail needs diagnostic settings |
| PostgreSQL Flexible Server | SKU, HA state | Resource Health | CPU, storage, connections | log detail needs diagnostic settings |

A new or existing subscription is onboarded by assigning the read roles to the NashFleet identity (Terraform module), running a readiness check for missing providers and diagnostic settings, then registering the subscription. See the Entra and role details in the [board plan](docs/AZURE-DEVOPS-BOARD.md).

---

## 8. AI architecture

| Use case | Input | Output | Acceptance |
|---|---|---|---|
| 1 Natural-language query | inventory and health tables | filtered list with evidence | correct for at least 90% of a 20-question set |
| 2 Kubernetes troubleshooting | pod status, last termination, events, redacted log tail, last deployment | ranked causes with evidence and commands | top cause correct for at least 8 of 10 seeded faults |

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
  qa --> freeze["Release candidate and demo freeze (day 6)"]
```

Critical scan findings fail the build. Merging to `main` needs a reviewed PR; the Tech Lead reviews auth, RBAC, agent and AI changes.

---

## 11. Non-functional requirements (pilot targets)

| Area | Target |
|---|---|
| Data freshness | Cluster data within 60 seconds of the agent push; Azure inventory every 15 minutes; metrics every 5 minutes |
| Responsiveness | Dashboard under 3 seconds and list calls under 1 second with demo data (smoke check on day 6; formal performance testing deferred) |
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

**7 working days** (week 1 = days 1-5 build, week 2 = days 6-7 prove and demo). The mid-point review is at the end of day 3, the **feature freeze at the end of day 5**, UAT and the release candidate on day 6, and the demo on day 7.

```mermaid
gantt
  title NashFleet 7-day delivery plan (8 people, 48 of 56 person-days; the Day 8 line marks the end of day 7)
  dateFormat YYYY-MM-DD
  axisFormat Day %-d
  tickInterval 1day
  todayMarker off

  section Foundation
  Slice, ADRs, API contract, schema :a1, 2001-01-01, 2d
  Entra apps, login, token check, RBAC, audit :a2, 2001-01-01, 3d
  Terraform, pipeline, budgets :a3, 2001-01-03, 3d

  section Data
  K8s agent, registration, inventory :b1, 2001-01-01, 3d
  Argo CD connector and screen :b2, 2001-01-03, 3d
  Azure inventory, health, metrics :b3, 2001-01-03, 3d
  Dashboard and Azure screens :b4, 2001-01-03, 3d

  section AI
  Gateway, tools, redaction, audit :c1, 2001-01-01, 3d
  Use cases 1 and 2 :c2, 2001-01-03, 3d
  AI chat panel :c3, 2001-01-05, 1d

  section Quality and demo
  Test design, auth and RBAC tests :d1, 2001-01-01, 4d
  AI evaluation :d2, 2001-01-05, 2d
  UAT, regression, release candidate :d3, 2001-01-06, 1d
  Rehearsals and demo :d4, 2001-01-07, 1d

  section Milestones
  Day 3 mid-point review :milestone, crit, m1, 2001-01-03, 0d
  Day 5 feature freeze :milestone, crit, m2, 2001-01-05, 0d
  Day 7 client demo :milestone, crit, m3, 2001-01-07, 0d
```

Per-person plan: [docs/DIAGRAMS.md](docs/DIAGRAMS.md). Tasks, owners, days and acceptance criteria: [docs/AZURE-DEVOPS-BOARD.md](docs/AZURE-DEVOPS-BOARD.md), which has 12 features, 15 user stories and 74 tasks and a CSV for Azure Boards.

### Day by day

| Day | Goal | Milestone |
|---|---|---|
| 1 | Slice confirmed. ADRs and OpenAPI contract started. Repo and PR rules live. Entra apps being created. Agent, gateway and schema skeletons running. UI shell up. |  |
| 2 | API contract approved. Login works in Dev. Token validation and RBAC in progress. Agent registered. Terraform applied. Azure OpenAI endpoint and tool registry done. |  |
| 3 | Dev and QA clusters visible. Audit service done. Inventory API done. Resource Graph and metrics started. Redaction and audit done. **Mid-point review at end of day: confirm or cut.** | Mid-point review |
| 4 | Argo CD connector. Resource Health. Dashboard tiles. AI use case 1 working. Pipeline scans and budgets done. Faults seeded. |  |
| 5 | AI use case 2 working. Aggregation API. AI chat panel. Azure and GitOps screens. Security review. **Feature freeze at end of day.** | Feature freeze |
| 6 | UAT with stakeholders. Regression and end-to-end. Defect fixes. Release candidate deployed. Final review. | UAT, release candidate |
| 7 | Two rehearsals. Evidence pack. Handover notes. Go / no-go. **Client demonstration.** | Client demo |

**Team:** Business Analyst, Tech Lead / Architect, Frontend developer, three backend developers (platform, integrations, AI), DevOps, QA.

**Cut order if behind at the day-3 review:** trim AI use case 1, then drop the QA cluster.

### Effort (person-days)

Every person plans 5 days of build work (days 1-5) and 1 day of fixes, UAT or rehearsal (days 6-7), which leaves 1 day of slack.

| Role | Planned | Available |
|---|---|---|
| Business Analyst | 6 | 7 |
| Tech Lead / Architect | 6 | 7 |
| Frontend | 6 | 7 |
| Backend (3 developers) | 18 | 21 |
| DevOps | 6 | 7 |
| QA | 6 | 7 |
| **Total** | **48** | **56** |

Optimistic 0.9x (about 43), pessimistic 1.3x (about 62, roughly 9 working days). These are multipliers on a bottom-up estimate, not three independent estimates. Confidence is medium-low (about 30 percent either way): 7 days leaves one spare day per person and no float on the critical path. Labour cost is not included (rate not supplied).

### Day-0 prerequisites

1. Azure subscription access for DevOps (role-assignment rights) and an Entra application administrator on call
2. Existing Dev and QA AKS clusters reachable; Argo CD installed or installable on Dev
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
| 48 of 56 person-days planned, every person at 6 of 7 days, no float | Daily stand-up, day-3 cut decision, feature freeze at the end of day 5 |
| AI answers wrong or unconvincing after 5 days of build | Seeded faults only, evidence-only answers, labels, rehearsal |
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
| 7-day demo slice | This plan |
| Pilot completion (about 431 person-days, roughly 13 more weeks with this team) | Kargo views and promotion with approvals, Azure Activity Log, 12 more Azure resource types, cost views, Prometheus and Grafana, alerts and incidents, AI use cases 3-12 with runbook RAG, remaining roles, row-level tenant isolation, performance and security hardening |
| Commercial v1 | Multi-tenant onboarding (consent flow or Lighthouse), usage metering and licensing, high availability, compliance readiness, external penetration test, support tooling |
| Later | Approved auto-remediation with guardrails, customer-hosted models, FinOps policies, compliance reports |

Licensing options to test before launch: per cluster, per managed node, per subscription, platform fee plus AI usage, or a managed-service bundle.

## 18. HD diagram files

Editable Mermaid sources with full-HD PNG and SVG renders: [docs/DIAGRAMS.md](docs/DIAGRAMS.md).
