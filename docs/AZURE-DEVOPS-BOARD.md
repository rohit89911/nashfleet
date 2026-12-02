# NashFleet - Azure DevOps board plan (9 working days)

This is the work plan for the 9-day pilot, written so it can be loaded into Azure DevOps Boards and tracked day by day. It has **4 epics, 12 features, 16 user stories and 76 tasks**, **62.5 person-days** in total (8 people x 9 days = 72 available). Estimates add up to the effort table in the README; this file is generated from the same data, so the two cannot drift apart.

Related: [README](../README.md) | [Diagrams](DIAGRAMS.md) | work item import file: [azure-devops/work-items.csv](azure-devops/work-items.csv)

## 1. Board setup

Use the **Agile** process template (Epic, Feature, User Story, Task).

| Setting | Value |
|---|---|
| Project | `NashFleet` |
| Area paths | `NashFleet\Platform`, `NashFleet\Integrations`, `NashFleet\AI`, `NashFleet\Frontend`, `NashFleet\DevOps`, `NashFleet\Quality` |
| Iteration paths | `NashFleet\Sprint 1 (Week 1)` = days 1-5, `NashFleet\Sprint 2 (Week 2)` = days 6-9 |
| Board columns | New, Ready, Active (WIP 2 per person), In Review, Testing, Done |
| Swimlanes | Expedite (blockers: access, quota, environment), Standard |
| Tags | `owner:<code>`, `epic:<A-D>`, `day:<range>`, `risk`, `cut-candidate` |
| Estimates | Task Original Estimate in hours (1 person-day = 8 h); story points are not used |

**Definition of Ready** (a story can start): acceptance criteria written, dependencies named, owner assigned, test data known.

**Definition of Done** (a story is Done): code reviewed by a second person (Tech Lead for auth, RBAC, agent and AI tools), tests pass in CI, no critical scan findings, deployed to Dev, QA has run the acceptance criteria, audit and error cases covered, docs updated.

## 2. Capacity and load

| Person | Role | Available (days) | Planned (days) | Load |
|---|---|---|---|---|
| BA | Business Analyst | 9 | 7 | 78% |
| TL | Tech Lead / Architect | 9 | 7.5 | 83% |
| FE | Frontend Developer | 9 | 8 | 89% |
| BE2 | Backend 2 (Platform) | 9 | 8 | 89% |
| BE3 | Backend 3 (Integrations) | 9 | 8 | 89% |
| BE4 | Backend 4 (AI) | 9 | 8 | 89% |
| DO | DevOps Engineer | 9 | 8 | 89% |
| QA | QA Engineer | 9 | 8 | 89% |
| **Total** | | **72** | **62.5** | **87%** |

The remaining slack (about 13 percent) absorbs meetings, reviews and rework. There is no float on the critical path, so any slip moves the demo.

## 3. Epics and features

| Epic | Feature | Person-days | Sprint |
|---|---|---|---|
| **EPIC-A Foundation and Identity** | Requirements, architecture, Azure landing, Entra sign-in, roles and audit. Everything else depends on this. | 20.5 | |
| | E0 Requirements slice, role matrix, demo scripts | 4 | Sprint 1 (Week 1) |
| | E1 Architecture decisions, repo, schema, API skeleton | 5 | Sprint 1 (Week 1) |
| | E2 Azure and Entra prerequisites, Terraform, CI/CD, budgets | 4 | Sprint 1 (Week 1) |
| | E3 Entra sign-in, token validation, 4-role RBAC, audit log | 7.5 | Sprint 1 (Week 1) |
| **EPIC-B Fleet and Azure Visibility** | Kubernetes inventory through the agent, Argo CD and Kargo read-only views, Azure monitoring for 4 resource types, dashboard. | 25 | |
| | E4 Kubernetes agent, registration, inventory (Dev, QA) | 7 | Sprint 1 (Week 1) |
| | E5 Argo CD and Kargo read-only views | 5.5 | Sprint 1 (Week 1) |
| | E6 Azure monitoring: Resource Graph, health, metrics, Activity Log | 7.5 | Sprint 1 (Week 1) |
| | E7 Dashboard, aggregation API and AI chat UI | 5 | Sprint 1 (Week 1) |
| **EPIC-C AI Operations** | LLM gateway, read-only tools, redaction and guardrails, and the 3 troubleshooting use cases. | 11 | |
| | E8 AI platform: gateway, tools, redaction, AI audit | 5 | Sprint 1 (Week 1) |
| | E9 AI use cases 1-3 | 6 | Sprint 1 (Week 1) |
| **EPIC-D Quality and Demo** | Seeded faults, regression, UAT, rehearsals and the client demonstration. | 6 | |
| | E10 Seeded faults, demo environment, rehearsals, handover | 3.5 | Sprint 1 (Week 1) |
| | E11 QA strategy, regression, UAT evidence, reviews | 2.5 | Sprint 2 (Week 2) |

## 4. Two-week plan: week by week, day by day

### Week 1 (Sprint 1, days 1-5): foundations, identity, data flowing

**Sprint 1 goal:** a user signs in with Entra ID, Dev and QA clusters appear, Azure resources are discovered, and the first AI answers work on seeded faults. Day 5 ends with the mid-point review.

### Week 2 (Sprint 2, days 6-9): finish, harden, rehearse, demo

**Sprint 2 goal:** all 6 demo scenarios pass twice in a row on the frozen environment. Feature freeze is day 7; UAT is day 8; the client demo is day 9.

### Daily goals

| Day | Goal | Milestone |
|---|---|---|
| 1 | Slice confirmed. ADRs and OpenAPI contract started. Repo and PR rules live. Entra apps being created. Agent, gateway and schema skeletons running. |  |
| 2 | API contract approved. Login works in Dev. Token validation and RBAC in progress. Agent registered. Terraform and pipeline running. |  |
| 3 | Dev and QA clusters visible. Audit service done. Gateway and tools done. Resource Graph inventory started. Cluster screens in review. |  |
| 4 | Argo CD connector live. Dashboard tiles. Use case 1 working. Budgets set. Redaction tests passed. |  |
| 5 | Resource Health, Kargo connector, Azure metrics started. Use case 2 working. Faults seeded. **Mid-point review: scope check and cut decision.** | Mid-point review |
| 6 | Azure metrics and Activity Log done. Use case 3 working. Azure screens and aggregation API done. Azure values compared with the portal. |  |
| 7 | AI chat panel done. Guardrails and injection tests. Security review. **Feature freeze.** | Feature freeze |
| 8 | UAT with stakeholders. Regression and end-to-end. Release candidate deployed. Final reviews. | UAT, release candidate |
| 9 | Two rehearsals. Evidence pack. Handover notes. Go / no-go. **Client demonstration.** | Client demo |

### Who starts what, per day

Task IDs below are defined in section 6. A task that spans several days is listed on the day it starts.

| Day | BA | TL | FE | BE2 | BE3 | BE4 | DO | QA |
|---|---|---|---|---|---|---|---|---|
| 1 | T-01, T-03 | T-02, T-07, T-08 | T-12, T-19 | T-09, T-11 | T-26 | T-54 | T-10, T-13, T-18 | T-16 |
| 2 | T-04, T-06 | T-05, T-25 | - | T-21, T-22 | T-28 | T-55, T-56 | T-14, T-27, T-58 | T-24 |
| 3 | T-20 | T-17, T-33 | T-31 | T-23, T-40 | T-29 | T-57 | T-15, T-30, T-34 | T-32 |
| 4 | T-65 | T-60 | T-49 | - | T-35 | T-61 | T-36 | T-59 |
| 5 | - | T-47 | T-38, T-45 | T-41, T-44 | T-37, T-42 | T-62 | - | T-39, T-67 |
| 6 | T-50, T-74 | T-66 | - | T-48 | T-43 | T-52, T-63 | - | T-46, T-51, T-64 |
| 7 | - | T-76 | T-53 | - | - | - | T-68 | - |
| 8 | T-72 | - | - | - | - | - | - | T-75 |
| 9 | T-69, T-73 | T-71 | - | - | - | - | - | T-70 |

## 5. Ceremonies and rules

| When | What | Who | Output |
|---|---|---|---|
| Every day 09:30 | Stand-up, 15 minutes | All 8 | Blockers moved to Expedite; owners named |
| Day 1 | Sprint 1 planning | All | Board loaded, owners agree estimates |
| Day 5 | Mid-point review and scope decision | TL, BA, sponsor | Cut list applied if behind: use case 3, then Kargo views, then QA cluster |
| Day 6 | Sprint 2 planning | All | Remaining work re-sliced |
| Day 7 | Feature freeze | TL | Only fixes after this point |
| Day 8 | UAT and release candidate | BA, QA, DevOps | Sign-off or defect list |
| Day 9 | Rehearsals, go / no-go, demo, retrospective | All | Demo done; lessons recorded |

Rules: no task stays Active for more than one day without a comment; a blocker older than a half-day goes to the Tech Lead; new asks go to the deferred list, not into the sprint.

## 6. Backlog: stories and tasks

### E0 Requirements slice, role matrix, demo scripts  (EPIC-A Foundation and Identity)

**US-01** As the sponsor, I want the 9-day slice and the Day-0 prerequisites confirmed so that the team starts unblocked

Acceptance criteria:

- Slice and deferred list signed off by sponsor
- Each Day-0 prerequisite has an owner and a status
- About 35 detailed requirement stories with Given/When/Then criteria are linked to the delivery stories on this board

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-01 | Confirm slice and Day-0 prerequisites with sponsor | BA | 1 | 1 / 8 | Walk the sponsor through scope and the deferred list; log each prerequisite (Azure access, clusters, LLM approval, test users) with owner and date. |
| T-02 | Confirm slice, risks and cut order with the Tech Lead | TL | 1 | 0.5 / 4 | Agree what is cut first at the day-5 review (use case 3, then Kargo views, then the QA cluster) and record it. |
| T-03 | Write about 35 detailed requirement stories with Given/When/Then criteria | BA | 1-2 | 1 / 8 | Cover login, roles, clusters, Azure resources, Argo CD/Kargo, 3 AI use cases, audit. Link each one to a delivery story on this board. |
| T-04 | Draft and confirm the 4-role permission matrix | BA | 2 | 0.5 / 4 | Platform Admin, DevOps, Developer (read), Auditor. Get client confirmation of who can see and do what. |
| T-05 | Review the role matrix against the design | TL | 2 | 0.5 / 4 | Check every permission maps to an API permission string and to a test case. |
| T-06 | Write the 6 demo scenarios with data preconditions | BA | 2 | 0.5 / 4 | Login and roles, clusters, Azure health, Argo/Kargo, AI troubleshooting, audit. List the seeded data each needs. |

### E1 Architecture decisions, repo, schema, API skeleton  (EPIC-A Foundation and Identity)

**US-02** As a developer, I want the architecture decisions and the API contract agreed so that frontend and backend can work in parallel

Acceptance criteria:

- ADRs recorded for agent vs direct API, tenancy and AI gateway
- OpenAPI contract approved by Tech Lead
- Hello-world API deployed to Dev from the pipeline

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-07 | Write ADRs: agent vs direct API, tenancy, AI gateway | TL | 1 | 1 / 8 | One page each: decision, options, consequences. Store in docs/adr. |
| T-08 | Approve the OpenAPI contract | TL | 1-2 | 1 / 8 | Review the paths, schemas and error codes for clusters, azure, gitops, ai, audit. Freeze by end of day 2. |
| T-09 | Draft the OpenAPI contract and API skeleton | BE2 | 1 | 0.5 / 4 | FastAPI app with routers returning typed stubs; publish the OpenAPI JSON for the frontend. |
| T-10 | Create repo structure, branching and PR rules | DO | 1 | 0.5 / 4 | Protect main, require PR + CI, add CODEOWNERS and PR template. |
| T-11 | Design and create the PostgreSQL schema v1 | BE2 | 1-2 | 1.5 / 12 | Tables: clusters, audit_events, ai_interactions. tenant_id on every table. Migrations. |
| T-12 | Build the UI shell, routing and generated API client | FE | 1 | 0.5 / 4 | React + TypeScript app shell, routes for each screen, API client generated from the OpenAPI file. |

### E2 Azure and Entra prerequisites, Terraform, CI/CD, budgets  (EPIC-A Foundation and Identity)

**US-03** As DevOps, I want repeatable infrastructure and a secure pipeline so that every change deploys the same way

Acceptance criteria:

- terraform apply recreates the new resources from scratch
- Pipeline builds, tests, scans and deploys to Dev
- Budget alerts fire at 50, 80 and 100 percent

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-13 | Terraform for PostgreSQL, Key Vault access and Azure OpenAI | DO | 1-2 | 1.5 / 12 | Only new resources; reuse existing AKS, ACR, Log Analytics. Tag everything owner/env/project. |
| T-14 | CI/CD pipeline with build, test, SAST, dependency and container scan | DO | 2-3 | 1 / 8 | Fail on critical findings. Push images to ACR. Deploy to Dev; approval gate before QA. |
| T-15 | Create Azure budgets and cost alerts | DO | 3-4 | 0.5 / 4 | Budget at 380 USD (Scenario A) or 1,200 USD (B) with 50/80/100 percent alerts. |
| T-16 | Environment checklist and test strategy | QA | 1 | 0.5 / 4 | List environments, accounts and data needed; write the test strategy and traceability to stories. |
| T-17 | Review Terraform and pipeline for security | TL | 3 | 0.5 / 4 | Least privilege, no secrets in code, state storage protected. |

### E3 Entra sign-in, token validation, 4-role RBAC, audit log  (EPIC-A Foundation and Identity)

**US-04** As a user, I want to sign in with my Microsoft account so that I do not need another password

Acceptance criteria:

- Sign-in works with auth code + PKCE and no client secret in the browser
- Menu items differ by role
- A user with no role gets 403

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-18 | Create Entra app registrations, groups, app roles and managed identity | DO | 1-2 | 1 / 8 | API app (scope access_as_user, 4 app roles) and SPA app; assign test groups; Workload Identity federation for pods. |
| T-19 | MSAL login with PKCE and role-aware menu | FE | 1-2 | 1.5 / 12 | Sign in, silent token refresh, show menu by roles claim, permission-denied page. |
| T-20 | Business acceptance of roles and sign-in | BA | 3 | 0.5 / 4 | Walk through each role with the client contact and capture sign-off. |

**US-05** As a security reviewer, I want every request validated and every write audited so that access is controlled and traceable

Acceptance criteria:

- Tokens with wrong signature, audience, tenant or expiry are rejected
- Each role passes positive and negative tests
- Audit row for every denied action and every AI question

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-21 | JWT validation middleware | BE2 | 2 | 1 / 8 | Verify signature (JWKS), issuer, audience, tid, expiry; map app roles; fail closed. |
| T-22 | RBAC dependency and 4-role permission map | BE2 | 2-3 | 1 / 8 | Permission strings per route; 403 plus audit row when denied. |
| T-23 | Audit service and audit log API | BE2 | 3 | 0.5 / 4 | Append-only table; list endpoint scoped by role (all vs own). |
| T-24 | Auth and RBAC tests: tokens and every role against every route | QA | 2-4 | 1.5 / 12 | Valid, expired, wrong tenant, wrong audience, tampered, no role; positive and negative for each role. |
| T-25 | Design review of authentication and RBAC | TL | 2 | 0.5 / 4 | Check token validation, role mapping and the dev-mode guard. |

### E4 Kubernetes agent, registration, inventory (Dev, QA)  (EPIC-B Fleet and Azure Visibility)

**US-06** As a platform engineer, I want Dev and QA clusters to appear in NashFleet without opening inbound firewall rules

Acceptance criteria:

- Agent uses an outbound TLS connection and a read-only ClusterRole
- Nodes, namespaces, workloads, pods and restarts visible within 60 seconds
- No cluster-admin credential stored in NashFleet

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-26 | Kubernetes agent: watch and push nodes, namespaces, workloads, pods, events | BE3 | 1-2 | 1.5 / 12 | Read-only client, delta push every 30 s, heartbeat, size limits. |
| T-27 | Agent Helm chart and read-only ClusterRole | DO | 2 | 0.5 / 4 | ServiceAccount, ClusterRole get/list/watch only, token from secret. |
| T-28 | Cluster registration and one-time agent token | BE3 | 2 | 0.5 / 4 | Create cluster record, return token once, store only its hash. |
| T-29 | Inventory model and API | BE3 | 3 | 1 / 8 | Store snapshot, list and detail endpoints, problem-pod counts. |
| T-30 | Deploy the agent to Dev and QA | DO | 3 | 1 / 8 | Install with Helm, verify connectivity and rotate the token once. |
| T-31 | Cluster list and detail screens | FE | 3-4 | 1 / 8 | Versions, nodes, namespaces, workloads, pod health, restarts, CPU/memory. |
| T-32 | Create fault-injection workloads and test the agent | QA | 3-5 | 1 / 8 | Crash loop, OOMKilled, image pull failure, failing probe; agent disconnect and reconnect. |
| T-33 | Security review of the agent | TL | 3 | 0.5 / 4 | Check RBAC scope, token handling and what the agent sends (logs redacted). |

### E5 Argo CD and Kargo read-only views  (EPIC-B Fleet and Azure Visibility)

**US-07** As a DevOps engineer, I want to see GitOps and release state next to the clusters so that I do not switch tools

Acceptance criteria:

- Argo CD apps show health, sync, drift and recent history
- Kargo shows projects, stages, freight and promotion history
- Both use read-only credentials

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-34 | Create read-only Argo CD account and token | DO | 3 | 0.5 / 4 | Account with get-only role; store token in Key Vault. |
| T-35 | Argo CD connector with caching | BE3 | 4 | 1.5 / 12 | List applications, health, sync, repo, revision and history. |
| T-36 | Kargo read access and a sample Dev to QA pipeline | DO | 4 | 0.5 / 4 | Read-only role on Kargo CRDs; one sample project with two stages. |
| T-37 | Kargo connector | BE3 | 5 | 1.5 / 12 | Projects, stages, freight, promotions (read-only). |
| T-38 | GitOps and Release screens | FE | 5-6 | 1 / 8 | Application list with drift, pipeline view with stages and freight. |
| T-39 | Test GitOps and Release views against seeded failures | QA | 5-6 | 0.5 / 4 | Out-of-sync app, failed sync, failed promotion all visible. |

### E6 Azure monitoring: Resource Graph, health, metrics, Activity Log  (EPIC-B Fleet and Azure Visibility)

**US-08** As an operations lead, I want Azure resource health in one place so that I see problems without opening the portal

Acceptance criteria:

- AKS, VM, Storage and PostgreSQL discovered across the subscription
- Health, key metrics and recent changes shown per resource
- Values match the Azure portal for sample resources

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-40 | Subscription discovery and Resource Graph inventory | BE2 | 3-4 | 1.5 / 12 | Query the 4 resource types with tags and resource group; read-only identity. |
| T-41 | Resource Health integration | BE2 | 5 | 0.5 / 4 | availabilityStatuses per resource with a clear Unknown state. |
| T-42 | Azure Monitor metrics for the 4 resource types | BE3 | 5-6 | 1.5 / 12 | Confirm metric names against Microsoft docs first; 1-hour window, 5-minute points. |
| T-43 | Activity Log ingestion | BE3 | 6 | 0.5 / 4 | Management events for the last 3 days per resource. |
| T-44 | Resource detail endpoint with metrics and activity | BE2 | 5-6 | 0.5 / 4 | Combine health, metrics and activity for the detail view. |
| T-45 | Azure resource list and detail screens with charts | FE | 5-6 | 1.5 / 12 | Filter by health and type; metric charts; recent changes. |
| T-46 | Compare NashFleet values with the Azure portal | QA | 6 | 1 / 8 | Check at least 4 resources, record any difference. |
| T-47 | Review Azure role assignments and data handling | TL | 5 | 0.5 / 4 | Reader, Monitoring Reader only; confirm no write permissions. |

### E7 Dashboard, aggregation API and AI chat UI  (EPIC-B Fleet and Azure Visibility)

**US-09** As a manager, I want a single dashboard so that I see what needs attention at a glance

Acceptance criteria:

- Dashboard shows clusters, problem pods, unhealthy Azure resources, GitOps sync and failed promotions
- Loads in under 3 seconds with demo data

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-48 | Dashboard aggregation API | BE2 | 6 | 1 / 8 | One call returning counts and top items; respects permissions. |
| T-49 | Dashboard tiles | FE | 4-5 | 1 / 8 | Health tiles, problem lists, deep links. |
| T-50 | Business acceptance of dashboard content | BA | 6 | 0.5 / 4 | Confirm the tiles answer the client's top questions. |
| T-51 | UI checks on dashboard and navigation | QA | 6 | 0.5 / 4 | Loading, empty, error and permission-denied states. |

**US-10** As an engineer, I want to ask a question in a chat panel and see the evidence behind the answer

Acceptance criteria:

- Answer shows findings with confirmed / likely / hypothesis labels
- Each finding links to its evidence
- Suggested commands show 'not executed'

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-52 | AI ask endpoint and history | BE4 | 6 | 0.5 / 4 | POST /api/ai/ask and GET /api/ai/history with permission checks. |
| T-53 | AI chat panel with evidence cards | FE | 7 | 1.5 / 12 | Streaming-ready UI, evidence side panel, copy-command, confidence labels. |

### E8 AI platform: gateway, tools, redaction, AI audit  (EPIC-C AI Operations)

**US-11** As a security reviewer, I want the AI to use only read-only tools and never see secrets

Acceptance criteria:

- Only registered read-only tools can be called, scoped to the caller's tenant and permissions
- Secrets, tokens, connection strings and e-mails are redacted before any model call
- Daily token cap stops further calls

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-54 | LLM gateway with token cap and model switch | BE4 | 1-2 | 1 / 8 | One internal interface for Azure OpenAI; counts tokens; swap model by config. |
| T-55 | Tool registry with JSON schemas and permission checks | BE4 | 2-3 | 1 / 8 | list_clusters, find_pods, get_pod_detail, list_azure_resources, get_azure_resource, list_argocd_apps. |
| T-56 | Redaction filter | BE4 | 2-3 | 0.75 / 6 | JWT, bearer, keys, connection strings, passwords, e-mails; applied to tool output and answers. |
| T-57 | AI audit trail | BE4 | 3 | 0.75 / 6 | Store question, tools, mode and answer per request; link to audit event. |
| T-58 | Provision the Azure OpenAI endpoint and store its key in Key Vault | DO | 2 | 0.5 / 4 | Region and quota confirmed on Day 0; secret read via managed identity. |
| T-59 | Test redaction and the token cap | QA | 4 | 0.5 / 4 | Seed logs containing a password and a token; confirm neither reaches the model. |
| T-60 | Review guardrails and tool scoping | TL | 4 | 0.5 / 4 | Check evidence rule, tenant scoping and the prompt-injection stance. |

### E9 AI use cases 1-3  (EPIC-C AI Operations)

**US-12** As an engineer, I want to ask about my infrastructure in plain language

Acceptance criteria:

- Correct filtered list for at least 90 percent of a 30-question set
- Never returns data outside the caller's permission

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-61 | Use case 1: natural-language infrastructure query | BE4 | 4 | 1 / 8 | Route to inventory tools; return findings with evidence; no free-form SQL. |

**US-13** As an engineer, I want to know why a pod is restarting

Acceptance criteria:

- Top cause correct for at least 8 of 10 seeded faults
- Every confirmed or likely finding cites evidence

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-62 | Use case 2: Kubernetes troubleshooting | BE4 | 5 | 1.5 / 12 | Pod status, last termination, events, redacted log tail; correlate with the last Argo CD deployment. |

**US-14** As an operations engineer, I want to know why an Azure resource is unhealthy

Acceptance criteria:

- Seeded storage and VM faults diagnosed with cited evidence
- A change in the activity log is linked to the breach when it precedes it

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-63 | Use case 3: Azure resource troubleshooting | BE4 | 6 | 1.5 / 12 | Health, metric breach, activity-log correlation; suggested az commands marked not executed. |
| T-64 | Evaluate AI answers on the seeded-fault set | QA | 6-7 | 1 / 8 | Run 10 K8s and 5 Azure cases; record correct cause, citations, labels. |
| T-65 | Acceptance criteria for AI answers | BA | 4 | 0.5 / 4 | Agree what a good answer looks like for the demo. |
| T-66 | Review AI outputs | TL | 6 | 0.5 / 4 | Spot-check evidence and labels; stop the line if answers are misleading. |

### E10 Seeded faults, demo environment, rehearsals, handover  (EPIC-D Quality and Demo)

**US-15** As the presenter, I want a stable demo environment with known faults so that the demo is repeatable

Acceptance criteria:

- Environment frozen on day 8 with a backup
- Two consecutive clean rehearsals on day 9
- Handover notes explain how to rerun the demo

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-67 | Seed demo faults in Dev and QA | QA | 5 | 0.5 / 4 | Crash loop, OOMKilled, image pull, out-of-sync app, storage and VM issues. |
| T-68 | Freeze the demo environment, back it up and deploy the release candidate | DO | 7-9 | 0.5 / 4 | Tag the release, snapshot the database, record the exact versions. |
| T-69 | Rehearse the demo twice | BA | 9 | 0.5 / 4 | Time each scenario; fix script gaps. |
| T-70 | Run both rehearsals end to end | QA | 9 | 0.5 / 4 | Execute the 6 scenarios; log any defect. |
| T-71 | Join the rehearsal and make the go / no-go call | TL | 9 | 0.5 / 4 | Confirm no open severity 1 or 2 defects. |
| T-72 | UAT with stakeholders | BA | 8 | 0.5 / 4 | Run the UAT script with 2-3 client-like users; capture sign-off. |
| T-73 | Demo handover notes | BA | 9 | 0.5 / 4 | How to start, reset data and rerun each scenario. |

### E11 QA strategy, regression, UAT evidence, reviews  (EPIC-D Quality and Demo)

**US-16** As the sponsor, I want evidence that the slice works so that I can approve the demo

Acceptance criteria:

- UAT script executed and signed off
- Regression pack passes
- Security review completed on day 7

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-74 | Write the UAT script | BA | 6-7 | 1 / 8 | Step-by-step per scenario with expected results and data. |
| T-75 | Regression pack and evidence pack | QA | 8-9 | 0.5 / 4 | Automate the smoke path; collect screenshots, logs and results. |
| T-76 | Security review on day 7 and final review on day 8 | TL | 7-8 | 1 / 8 | Auth, RBAC, agent, AI tools, Terraform; record findings and fixes. |

## 7. Useful queries and dashboard

- **Today's work**: Tasks where Iteration = current sprint and State is not Done, grouped by Assigned To.
- **Blocked**: Tasks with tag `risk` or in the Expedite swimlane.
- **Cut candidates**: Stories tagged `cut-candidate` (use case 3, Kargo views, QA cluster) for the day-5 review.
- **Burndown**: Sprint burndown on Remaining Work (hours). With 62.5 days planned the sprint starts at 500 hours.
- **Cumulative flow** widget on the dashboard, plus a chart of open tasks by owner.

## 8. Import into Azure DevOps

1. Create the project, area paths and the two iteration paths above (Project settings, Boards).
2. Create the four epics by hand (titles in section 3) and drag the features under them in the Epics backlog. CSV import links only Feature, User Story and Task, because a CSV can carry three levels.
3. Boards, Work items, Import work items, choose `azure-devops/work-items.csv`, then Import.
4. Assign owners: the CSV leaves `Assigned To` empty (names are not known) and carries `owner:<code>` tags. Filter by tag and assign in bulk.
5. Move Sprint 1 tasks to Ready on day 1.

> **Not verified:** the CSV follows the documented Title 1 / Title 2 / Title 3 format but has not been imported into a live Azure DevOps organisation. Do a trial import in a test project first; field names such as `Original Estimate` depend on the process template.

## 9. Deferred (not on this board)

Kargo promotion with approvals, cost and budget views, Prometheus/Grafana/OpenTelemetry, alert and incident engine, 12 more Azure resource types, AI use cases 4-12, the other 4 roles, full row-level tenant isolation, performance testing and an external pen-test. About 417 person-days; see the README roadmap.
