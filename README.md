# NashFleet

AI-enabled Kubernetes, GitOps and Azure operations management platform (NashTech client demonstration pilot).

NashFleet gives one place to see Kubernetes clusters, Argo CD and Kargo state and Azure resource health, with Microsoft Entra ID sign-in, role-based access, an audit log and AI-assisted troubleshooting. It integrates with the tools customers already use; it does not replace Rancher, Argo CD, Kargo, Azure Monitor or Grafana.

> **Status: draft plan for approval. No product code is released yet.** Everything below is an estimate. Full detail is in `docs/NashFleet-Pilot-Plan.pdf`.

## Diagrams (HD)

Each diagram is a 3500-4000 px PNG and a vector SVG in `docs/images/` (the SVG stays sharp at any zoom).

### Architecture

![High-level architecture](docs/images/01-architecture-high-level.png)
[SVG](docs/images/01-architecture-high-level.svg)

![Component architecture](docs/images/02-architecture-components.png)
[SVG](docs/images/02-architecture-components.svg)

### Flows

![Authentication and authorisation flow](docs/images/03-auth-flow.png)
[SVG](docs/images/03-auth-flow.svg)

![AI investigation flow](docs/images/04-ai-investigation-flow.png)
[SVG](docs/images/04-ai-investigation-flow.svg)

### Plan, estimate and cost

![9-day delivery plan](docs/images/05-nine-day-plan.png)
[SVG](docs/images/05-nine-day-plan.svg)

![Effort estimate](docs/images/06-effort-estimate.png)
[SVG](docs/images/06-effort-estimate.svg)

![Azure cost](docs/images/07-azure-cost.png)
[SVG](docs/images/07-azure-cost.svg)

## 1. Plan in one page

| Item | Plan |
|---|---|
| Goal | A working, demonstrable slice of NashFleet in **9 working days** (planning range 8-9) |
| Team | **8 people**: 4 developers (1 frontend, 3 backend/integration/AI), 1 DevOps, 1 QA, 1 BA, 1 Tech Lead / Architect |
| Effort | **62.5 person-days** planned of 72 available (8 people x 9 days), about 87 percent loaded |
| Range | Optimistic 8 days (about 56 PD), realistic 9 days, pessimistic about 12 days (about 81 PD) |
| Azure cost | About **$292** (reuse existing) to **$1,011** (dedicated) for the pilot month |
| Labour cost | Not included (rate not supplied). Multiply person-days by the NashTech blended rate |
| Demo | 6 scenarios, about 25 minutes |

### What the 9 days deliver

- Microsoft Entra ID sign-in, token validation, **4 enforced roles** (Platform Admin, DevOps Engineer, Developer read-only, Auditor), audit log
- Kubernetes inventory for **Dev and QA** through an outbound-only agent with a read-only ClusterRole
- Azure monitoring for **AKS, Virtual Machines, Storage accounts, PostgreSQL** plus the Activity Log (Resource Graph, Resource Health, Azure Monitor metrics)
- **Argo CD and Kargo read-only** views (apps, sync, drift, stages, freight, promotion history)
- **AI use cases 1-3**: natural-language infrastructure query, Kubernetes troubleshooting, Azure resource troubleshooting. Read-only, every finding cites evidence and is labelled confirmed / likely / hypothesis
- One dashboard, cluster and Azure screens, AI chat panel

### Deferred (shown as roadmap, never as working)

Kargo promotion with approvals, cost and budget views, Prometheus/Grafana/OpenTelemetry, alert and incident engine, the other 12 Azure resource types, AI use cases 4-12 (incident summary, RCA, runbook RAG, deployment-failure analysis, anomaly, capacity, cost optimisation, remediation, security insights), the other 4 roles, full tenant row-level isolation, performance testing, external pen-test. About **417 person-days**, roughly 13 more weeks with this team. The earlier full-scope estimate was **479 person-days (about 20 weeks, 7 people)**.

## 2. Estimate

Person-days by epic (BE = the three backend developers combined):

| ID | Epic | BA | FE | BE | DO | QA | ARC | Total |
|---|---|---|---|---|---|---|---|---|
| E0 | Requirements slice, 4-role matrix, demo scripts | 3 | 0 | 0 | 0 | 0 | 1 | 4 |
| E1 | Architecture decisions, repo, DB schema, API skeleton | 0 | 0.5 | 2 | 0.5 | 0 | 2 | 5 |
| E2 | Azure/Entra prerequisites, Terraform for new resources, CI/CD with scans, budgets | 0 | 0 | 0 | 3 | 0.5 | 0.5 | 4 |
| E3 | Entra SSO, token validation, 4-role RBAC, audit log | 0.5 | 1.5 | 2.5 | 1 | 1.5 | 0.5 | 7.5 |
| E4 | Kubernetes agent, registration, inventory (Dev, QA) | 0 | 1 | 3 | 1.5 | 1 | 0.5 | 7 |
| E5 | Argo CD and Kargo read-only views | 0 | 1 | 3 | 1 | 0.5 | 0 | 5.5 |
| E6 | Azure monitoring (4 resource types + Activity Log) | 0 | 1.5 | 4.5 | 0 | 1 | 0.5 | 7.5 |
| E7 | Dashboard, aggregation API, AI chat UI | 0.5 | 2.5 | 1.5 | 0 | 0.5 | 0 | 5 |
| E8 | AI platform: LLM gateway, tools, redaction, AI audit | 0 | 0 | 3.5 | 0.5 | 0.5 | 0.5 | 5 |
| E9 | AI use cases 1-3 | 0.5 | 0 | 4 | 0 | 1 | 0.5 | 6 |
| E10 | Seeded faults, demo environment, rehearsals, notes | 1.5 | 0 | 0 | 0.5 | 1 | 0.5 | 3.5 |
| E11 | QA strategy, regression, UAT evidence, reviews | 1 | 0 | 0 | 0 | 0.5 | 1 | 2.5 |
| | **Total** | **7** | **8** | **24** | **8** | **8** | **7.5** | **62.5** |

Optimistic = 0.9 x realistic and pessimistic = 1.3 x realistic. These are multipliers on a bottom-up estimate, not three independent estimates. Confidence is medium-low (about +/-30 percent): 9 days leaves almost no time for rework.

### Day-by-day

| Day | Milestone |
|---|---|
| 1 | Slice and Day-0 prerequisites confirmed, ADRs, repo, schema, MSAL shell, Entra apps and groups |
| 2 | API contract approved, token validation and RBAC, login working in Dev, Terraform for new resources, pipeline |
| 3 | Dev and QA clusters visible, audit service, LLM gateway complete |
| 4-5 | Azure inventory and health, Argo CD and Kargo connectors, AI use cases 1-2. **Day 5 mid-point review and scope-cut decision** |
| 6-7 | Azure metrics and Activity Log, AI use case 3, AI chat UI, guardrails. **Day 7 feature freeze** |
| 8 | UAT, regression, release candidate |
| 9 | Two rehearsals, evidence pack, client demo |

Cut order at the day-5 review: AI use case 3, then Kargo views, then the QA cluster.

### Day-0 prerequisites (must be ready before day 1)

1. Azure subscription access for DevOps (role-assignment rights) and an Entra application administrator on call
2. Existing Dev and QA AKS clusters reachable; Argo CD and Kargo installed or installable on Dev
3. Azure OpenAI (or approved LLM) quota and endpoint approved by security
4. Test users in 4 Entra groups
5. Repo, Azure DevOps project and pipeline agents ready
6. BA has client contact for 2 short validation calls

Each missing item moves the demo by about a day.

## 3. Azure cost

Region **Japan East**, currency **USD**, pay-as-you-go **retail list prices** from the Azure Retail Prices API (prices.azure.com), queried 2 December 2026, 730 hours per month. No reservations, savings plans, EA discounts, taxes or support plans.

| Resource | Purpose | Scenario A: reuse existing (USD/mo) | Scenario B: dedicated (USD/mo) |
|---|---|---|---|
| AKS Dev, 2 x Standard_D2s_v5 (free tier control plane) | Managed target, seeded faults | 0 (reuse) | 181 |
| AKS QA, 2 x Standard_D2s_v5 | Second managed target | 0 (reuse) | 181 |
| NashFleet control plane | Control plane, Argo CD, Kargo | 91 (+1 x D2s_v5 on Dev AKS) | 362 (2 x D4s_v5) |
| Container Registry Standard | Images, Helm charts | 0 (reuse) | 20 |
| PostgreSQL Flexible Server B2s | App DB and audit (compute only) | 76 | 76 |
| Key Vault Standard | Secrets | 0 (reuse) | 1 |
| Log Analytics ingestion (A: 15 GB, B: 30 GB at 3.34/GB) | Logs, KQL, activity log | 50 | 100 |
| Storage account, Hot LRS 100 GB | Backups, exports | 2 | 2 |
| Public IPs, Standard (A: 1, B: 2) | Ingress | 4 | 7 |
| Azure OpenAI (assumption) | 3 AI use cases | 60 | 60 |
| Networking and misc (assumption) | Egress, DNS | 10 | 20 |
| **Total, pilot month** | | **about 292** | **about 1,011** |
| If the pilot runs 2 months | | about 584 | about 2,022 |

Unit prices used: D2s_v5 0.124 USD/h, D4s_v5 0.248 USD/h, PostgreSQL B2s 0.104 USD/h, ACR Standard 0.6666 USD/day, Log Analytics 3.34 USD/GB, Blob Hot LRS 0.02 USD/GB-month, Standard public IPv4 0.005 USD/h.

**Assumptions to validate in the Azure Pricing Calculator before approval**

- Azure OpenAI cost ($60 expected, $150 cap): the API returned only a cached-input price, so token volume and price are assumptions
- Log ingestion volumes, storage and egress allowances
- PostgreSQL storage cost and Azure Managed Grafana (no price returned)
- Prometheus and Grafana are deferred, so they are not in the totals (managed Prometheus would add about $28 per cluster at 20k active series, assumption)

Free calls (no direct charge assumed, to validate): Resource Graph, Resource Health, Activity Log, Azure Monitor platform metrics APIs.

**Cost controls**: Scenario A first; Azure budgets with 50/80/100 percent alerts created on day 2 (suggested $380 for A, $1,200 for B); tag all pilot resources; stop Dev/QA node pools outside working hours; delete dedicated resources after the demo; limit log ingestion to the 4 resource types shown; cap AI tokens.

## 4. Architecture (summary)

- **Frontend**: React + TypeScript, MSAL.js (auth code + PKCE), role-based navigation
- **Backend**: Python FastAPI, PostgreSQL (tenant_id on every table), Entra token validation (signature, issuer, audience, tenant, expiry), NashFleet RBAC, append-only audit
- **Kubernetes agent**: outbound-only TLS, read-only ClusterRole, no cluster-admin stored centrally
- **Azure**: managed identity / Workload Identity with Reader, Monitoring Reader, Log Analytics Reader (and Cost Management Reader later); no secrets in code
- **AI**: internal LLM gateway (Azure OpenAI, swappable), read-only tool calling, redaction before any model call, evidence-linked answers labelled confirmed / likely / hypothesis, nothing executed automatically, every question audited
- **Delivery**: Terraform for new resources only, Helm, CI/CD with SAST, dependency and container scanning

Open source: React, FastAPI, PostgreSQL, Argo CD, Kargo, Terraform, Helm. Azure paid services: AKS, ACR, PostgreSQL Flexible Server, Key Vault, Log Analytics, Entra ID. Paid AI: Azure OpenAI. NashFleet is **not** 100 percent open source.

## 5. Risks

| Risk | Mitigation |
|---|---|
| Day-0 prerequisites not ready | Checklist signed off before day 1; start access requests now |
| 62.5 PD planned in 72 available, no float | Daily stand-up, day-5 cut decision, feature freeze day 7 |
| AI answers wrong in 3 days of build | Seeded-fault scenarios only, evidence-only answers, confidence labels, rehearsal |
| Azure permissions or metrics missing for a resource | Only 4 resource types; readiness check; do not promise unavailable metrics |
| LLM quota or data-residency approval | Quota request on day 0; sanitised demo data; cached demo responses |
| Single DevOps and single QA | Backend developers pair on tests and pipeline fixes |

## 6. Not yet validated

- The Microsoft Entra, Azure Monitor, Resource Graph and workload-identity guidance follows documented behaviour but was **not** re-read page by page; the Tech Lead and DevOps must verify metric names, role names and preview status on day 1 (links in the PDF appendix)
- No competitor comparison has been done (Rancher, Azure Arc, Datadog, Dynatrace, Komodor, Portainer, Grafana Cloud); no differentiation claim should be used in sales material until it is
- Labour rate, public holidays and ceremony overhead are excluded

## Repository layout (planned)

```
backend/   FastAPI service
agent/     Kubernetes agent
frontend/  React + TypeScript UI
infra/     Terraform (new resources only)
deploy/    Helm charts
docs/      Plan PDF, architecture, Entra setup, role matrix, demo script
```
