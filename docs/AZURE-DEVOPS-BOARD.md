# NashFleet - Azure DevOps board plan (7 working days)

This is the work plan for the 7-day pilot, written so it can be loaded into Azure DevOps Boards and tracked day by day. It has **4 epics, 12 features, 15 user stories and 74 tasks**, **48 person-days** in total (8 people x 7 days = 56 available). This file is generated from the same data as the README effort table, so the two cannot drift apart.

Related: [README](../README.md) | [Diagrams](DIAGRAMS.md) | work item import file: [azure-devops/work-items.csv](azure-devops/work-items.csv)

## 1. Board setup

Use the **Agile** process template (Epic, Feature, User Story, Task).

| Setting | Value |
|---|---|
| Project | `NashFleet` |
| Area paths | `NashFleet\Platform`, `NashFleet\Integrations`, `NashFleet\AI`, `NashFleet\Frontend`, `NashFleet\DevOps`, `NashFleet\Quality` |
| Iteration path | `NashFleet\Pilot Sprint (7 days)`: one sprint, days 1-7 (week 1 = days 1-5, week 2 = days 6-7) |
| Board columns | New, Ready, Active (WIP 2 per person), In Review, Testing, Done |
| Swimlanes | Expedite (blockers: access, quota, environment), Standard |
| Tags | `owner:<code>`, `epic:<A-D>`, `day:<range>`, `risk`, `cut-candidate` |
| Estimates | Task Original Estimate in hours (1 person-day = 8 h); story points are not used |

**Definition of Ready** (a story can start): acceptance criteria written, dependencies named, owner assigned, test data known.

**Definition of Done** (a story is Done): code reviewed by a second person (Tech Lead for auth, RBAC, agent and AI tools), tests pass in CI, no critical scan findings, deployed to Dev, QA has run the acceptance criteria, audit and error cases covered, docs updated.

## 2. Capacity and load

Each person plans 5 days of build work (days 1-5) and 1 day of fixes, UAT or rehearsal (days 6-7), leaving 1 day of slack.

| Person | Role | Available (days) | Planned (days) | Load |
|---|---|---|---|---|
| BA | Business Analyst | 7 | 6 | 86% |
| TL | Tech Lead / Architect | 7 | 6 | 86% |
| FE | Frontend Developer | 7 | 6 | 86% |
| BE2 | Backend 2 (Platform) | 7 | 6 | 86% |
| BE3 | Backend 3 (Integrations) | 7 | 6 | 86% |
| BE4 | Backend 4 (AI) | 7 | 6 | 86% |
| DO | DevOps Engineer | 7 | 6 | 86% |
| QA | QA Engineer | 7 | 6 | 86% |
| **Total** | | **56** | **48** | **86%** |

There is no float on the critical path, so any slip moves the demo.

## 3. Epics and features

| Epic | Feature | Person-days |
|---|---|---|
| **EPIC-A Foundation and Identity** | Requirements, architecture, Azure landing, Entra sign-in, roles and audit. Everything else depends on this. | 15.75 |
| | E0 Requirements slice, role matrix, demo scripts | 3.5 |
| | E1 Architecture decisions, repo, schema, API skeleton | 3.5 |
| | E2 Azure and Entra prerequisites, Terraform, CI/CD, budgets | 2.5 |
| | E3 Entra sign-in, token validation, 4-role RBAC, audit log | 6.25 |
| **EPIC-B Fleet and Azure Visibility** | Kubernetes inventory through the agent, Argo CD read-only view, Azure monitoring for 4 resource types, dashboard. | 14.5 |
| | E4 Kubernetes agent, registration, inventory (Dev, QA) | 5.25 |
| | E5 Argo CD read-only view | 2.25 |
| | E6 Azure monitoring: Resource Graph, health, metrics (4 resource types) | 4 |
| | E7 Dashboard, aggregation API and AI chat UI | 3 |
| **EPIC-C AI Operations** | LLM gateway, read-only tools, redaction and guardrails, and two troubleshooting use cases. | 7.75 |
| | E8 AI platform: gateway, tools, redaction, AI audit | 3.75 |
| | E9 AI use cases 1-2 | 4 |
| **EPIC-D Quality and Demo** | Seeded faults, hardening, UAT, rehearsals and the client demonstration. | 10 |
| | E10 Seeded faults, demo environment, rehearsals, handover | 3 |
| | E11 Hardening, UAT, evidence and reviews | 7 |

## 4. Plan: week by week, day by day (7 working days)

### Week 1 (days 1-5): build

**Goal:** a user signs in with Entra ID, Dev and QA clusters appear, Azure resources and Argo CD are visible, and the AI answers two kinds of question on seeded faults. The mid-point review is at the end of day 3 and the **feature freeze at the end of day 5**.

### Week 2 (days 6-7): prove and demo

**Goal:** UAT and release candidate on day 6; two clean rehearsals, go / no-go and the client demonstration on day 7.

### Daily goals

| Day | Goal | Milestone |
|---|---|---|
| 1 | Slice confirmed. ADRs and OpenAPI contract started. Repo and PR rules live. Entra apps being created. Agent, gateway and schema skeletons running. UI shell up. |  |
| 2 | API contract approved. Login works in Dev. Token validation and RBAC in progress. Agent registered. Terraform applied. Azure OpenAI endpoint and tool registry done. |  |
| 3 | Dev and QA clusters visible. Audit service done. Inventory API done. Resource Graph and metrics started. Redaction and audit done. **Mid-point review at end of day: confirm or cut.** | Mid-point review |
| 4 | Argo CD connector. Resource Health. Dashboard tiles. AI use case 1 working. Pipeline scans and budgets done. Faults seeded. |  |
| 5 | AI use case 2 working. Aggregation API. AI chat panel. Azure and GitOps screens. Security review. **Feature freeze at end of day.** | Feature freeze |
| 6 | UAT with stakeholders. Regression and end-to-end. Defect fixes. Release candidate deployed. Final review. | UAT, release candidate |
| 7 | Two rehearsals. Evidence pack. Handover notes. Go / no-go. **Client demonstration.** | Client demo |

### Who starts what, per day

Task IDs are defined in section 6. A task that spans several days is listed on the day it starts.

| Day | BA | TL | FE | BE2 | BE3 | BE4 | DO | QA |
|---|---|---|---|---|---|---|---|---|
| 1 | T-01, T-03 | T-02, T-06, T-07 | T-11, T-18 | T-08, T-10 | T-25 | T-48 | T-09, T-17 | T-15 |
| 2 | T-04, T-05 | T-24, T-32 | T-30 | T-20, T-21 | T-27, T-28 | T-49, T-50 | T-26 | T-23 |
| 3 | T-19, T-58 | T-16, T-42, T-54 | T-35, T-44 | T-22 | T-39 | T-51, T-56 | T-12, T-29, T-52 | T-31, T-53 |
| 4 | T-66 | T-59 | T-40 | T-37, T-38 | T-34 | T-46, T-55 | T-13, T-33 | T-36, T-41, T-60 |
| 5 | - | T-69 | T-47 | T-43 | - | - | T-14, T-61 | T-45, T-57 |
| 6 | T-67 | T-70 | T-74 | T-71 | T-72 | T-73 | T-62 | T-68 |
| 7 | T-63 | T-65 | - | - | - | - | - | T-64 |

## 5. Ceremonies and rules

| When | What | Who | Output |
|---|---|---|---|
| Every day 09:30 | Stand-up, 15 minutes | All 8 | Blockers moved to Expedite; owners named |
| Day 1 | Sprint planning | All | Board loaded, owners agree estimates |
| End of day 3 | Mid-point review and scope decision | TL, BA, sponsor | Cut list applied if behind (trim AI use case 1, then drop the QA cluster) |
| End of day 5 | Feature freeze | TL | Only fixes after this point |
| Day 6 | UAT and release candidate | BA, QA, DevOps | Sign-off or defect list |
| Day 7 | Rehearsals, go / no-go, demo, retrospective | All | Demo done; lessons recorded |

Rules: no task stays Active for more than one day without a comment; a blocker older than a half-day goes to the Tech Lead; new asks go to the deferred list, not into the sprint.

## 6. Backlog: stories and tasks

### E0 Requirements slice, role matrix, demo scripts  (EPIC-A Foundation and Identity)

**US-01** As the sponsor, I want the 7-day slice and the Day-0 prerequisites confirmed so that the team starts unblocked

Acceptance criteria:

- Slice and deferred list signed off by the sponsor
- Each Day-0 prerequisite has an owner and a status
- About 25 detailed requirement stories with Given/When/Then criteria are linked to the delivery stories on this board

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-01 | Confirm slice and Day-0 prerequisites with the sponsor | BA | 1 | 1 / 8 | Walk the sponsor through scope and the deferred list; log each prerequisite (Azure access, clusters, LLM approval, test users) with owner and date. |
| T-02 | Confirm slice, risks and cut order with the Tech Lead | TL | 1 | 0.5 / 4 | Agree what is cut first at the day-3 review (AI use cases 1-2 trimmed, then the QA cluster) and record it. |
| T-03 | Write about 25 detailed requirement stories with Given/When/Then criteria | BA | 1-2 | 1 / 8 | Cover login, roles, clusters, Azure resources, Argo CD, 2 AI use cases, audit. Link each one to a delivery story on this board. |
| T-04 | Draft and confirm the 4-role permission matrix | BA | 2 | 0.5 / 4 | Platform Admin, DevOps, Developer (read), Auditor. Get client confirmation of who can see and do what. |
| T-05 | Write the 6 demo scenarios with data preconditions | BA | 2 | 0.5 / 4 | Login and roles, clusters, Azure health, Argo CD, AI troubleshooting, audit. List the seeded data each one needs. |

### E1 Architecture decisions, repo, schema, API skeleton  (EPIC-A Foundation and Identity)

**US-02** As a developer, I want the architecture decisions and the API contract agreed so that frontend and backend can work in parallel

Acceptance criteria:

- ADRs recorded for agent vs direct API, tenancy and AI gateway
- OpenAPI contract approved by the Tech Lead by end of day 2
- Hello-world API deployed to Dev from the pipeline

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-06 | Write ADRs: agent vs direct API, tenancy, AI gateway | TL | 1 | 0.75 / 6 | One page each: decision, options, consequences. Store in docs/adr. |
| T-07 | Approve the OpenAPI contract | TL | 1-2 | 0.75 / 6 | Review paths, schemas and error codes for clusters, azure, gitops, ai, audit. Freeze by end of day 2. |
| T-08 | Draft the OpenAPI contract and API skeleton | BE2 | 1 | 0.5 / 4 | FastAPI app with typed stub routes; publish the OpenAPI JSON for the frontend. |
| T-09 | Create repo structure, branching and PR rules | DO | 1 | 0.5 / 4 | Protect main, require PR and CI, add CODEOWNERS and a PR template. |
| T-10 | Create the PostgreSQL schema v1 | BE2 | 1-2 | 0.5 / 4 | Tables: clusters, audit_events, ai_interactions. tenant_id on every table. Versioned migrations. |
| T-11 | Build the UI shell, routing and generated API client | FE | 1 | 0.5 / 4 | React + TypeScript shell, a route per screen, API client generated from the OpenAPI file. |

### E2 Azure and Entra prerequisites, Terraform, CI/CD, budgets  (EPIC-A Foundation and Identity)

**US-03** As DevOps, I want repeatable infrastructure and a secure pipeline so that every change deploys the same way

Acceptance criteria:

- terraform apply recreates the new resources from scratch
- Pipeline builds, tests, scans and deploys to Dev
- Budget alerts fire at 50, 80 and 100 percent

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-12 | Terraform for PostgreSQL, Key Vault access and Azure OpenAI | DO | 3-4 | 0.75 / 6 | Only new resources; reuse existing AKS, ACR and Log Analytics. Tag everything owner/env/project. |
| T-13 | CI/CD pipeline with build, test, SAST, dependency and container scan | DO | 4-5 | 0.75 / 6 | Fail on critical findings. Push images to ACR. Deploy to Dev; approval gate before QA. |
| T-14 | Create Azure budgets and cost alerts | DO | 5 | 0.25 / 2 | Budget about 380 USD (Scenario A) or 1,200 USD (B) with 50/80/100 percent alerts. |
| T-15 | Environment checklist and test strategy | QA | 1 | 0.5 / 4 | List environments, accounts and data needed; write the test strategy and traceability to stories. |
| T-16 | Review Terraform and pipeline for security | TL | 3 | 0.25 / 2 | Least privilege, no secrets in code, state storage protected. |

### E3 Entra sign-in, token validation, 4-role RBAC, audit log  (EPIC-A Foundation and Identity)

**US-04** As a user, I want to sign in with my Microsoft account so that I do not need another password

Acceptance criteria:

- Sign-in works with auth code + PKCE and no client secret in the browser
- Menu items differ by role
- A user with no role gets 403

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-17 | Create Entra app registrations, groups, app roles and managed identity | DO | 1-2 | 1 / 8 | API app (scope access_as_user, 4 app roles) and SPA app; assign test groups; Workload Identity federation for pods. |
| T-18 | MSAL login with PKCE and role-aware menu | FE | 1-2 | 0.75 / 6 | Sign in, silent token refresh, menu by roles claim, permission-denied page. |
| T-19 | Business acceptance of roles and sign-in | BA | 3 | 0.5 / 4 | Walk through each role with the client contact and capture sign-off. |

**US-05** As a security reviewer, I want every request validated and every denied action audited so that access is controlled and traceable

Acceptance criteria:

- Tokens with wrong signature, audience, tenant or expiry are rejected
- Each role passes positive and negative tests
- Audit row for every denied action and every AI question

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-20 | JWT validation middleware | BE2 | 2 | 0.75 / 6 | Verify signature (JWKS), issuer, audience, tid, expiry; map app roles; fail closed. |
| T-21 | RBAC dependency and 4-role permission map | BE2 | 2-3 | 0.75 / 6 | Permission strings per route; 403 plus audit row when denied. |
| T-22 | Audit service and audit log API | BE2 | 3 | 0.5 / 4 | Append-only table; list endpoint scoped by role (all vs own). |
| T-23 | Auth and RBAC tests: tokens and every role against every route | QA | 2-4 | 1.5 / 12 | Valid, expired, wrong tenant, wrong audience, tampered, no role; positive and negative for each role. |
| T-24 | Design review of authentication and RBAC | TL | 2 | 0.5 / 4 | Check token validation, role mapping and the dev-mode guard. |

### E4 Kubernetes agent, registration, inventory (Dev, QA)  (EPIC-B Fleet and Azure Visibility)

**US-06** As a platform engineer, I want Dev and QA clusters to appear in NashFleet without opening inbound firewall rules

Acceptance criteria:

- Agent uses an outbound TLS connection and a read-only ClusterRole
- Nodes, namespaces, workloads, pods and restarts visible within 60 seconds
- No cluster-admin credential stored in NashFleet

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-25 | Kubernetes agent: watch and push nodes, namespaces, workloads, pods, events | BE3 | 1-2 | 1.25 / 10 | Read-only client, delta push every 30 s, heartbeat, size limits. |
| T-26 | Agent Helm chart and read-only ClusterRole | DO | 2 | 0.5 / 4 | ServiceAccount, ClusterRole get/list/watch only, token from a secret. |
| T-27 | Cluster registration and one-time agent token | BE3 | 2 | 0.5 / 4 | Create the cluster record, return the token once, store only its hash. |
| T-28 | Inventory model and API | BE3 | 2-3 | 0.75 / 6 | Store snapshot; list and detail endpoints; problem-pod counts. |
| T-29 | Deploy the agent to Dev and QA | DO | 3 | 0.5 / 4 | Install with Helm, verify connectivity. |
| T-30 | Cluster list and detail screens | FE | 2-3 | 0.75 / 6 | Versions, nodes, namespaces, workloads, pod health, restarts, CPU/memory. |
| T-31 | Create fault-injection workloads and test the agent | QA | 3-4 | 0.5 / 4 | Crash loop, OOMKilled, image pull failure; agent disconnect and reconnect. |
| T-32 | Security review of the agent | TL | 2 | 0.5 / 4 | Check RBAC scope, token handling and what the agent sends (logs redacted). |

### E5 Argo CD read-only view  (EPIC-B Fleet and Azure Visibility)

**US-07** As a DevOps engineer, I want to see GitOps state next to the clusters so that I do not switch tools

Acceptance criteria:

- Argo CD apps show health, sync, drift and recent history
- A read-only credential is used
- An out-of-sync app is visible

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-33 | Create a read-only Argo CD account and token | DO | 4 | 0.25 / 2 | Account with a get-only role; store the token in Key Vault. |
| T-34 | Argo CD connector with caching | BE3 | 4-5 | 1.25 / 10 | List applications, health, sync, repo, revision and history. |
| T-35 | GitOps screen | FE | 3-4 | 0.5 / 4 | Application list with health, sync and drift. |
| T-36 | Test the GitOps view against seeded failures | QA | 4-5 | 0.25 / 2 | Out-of-sync app and failed sync both visible. |

### E6 Azure monitoring: Resource Graph, health, metrics (4 resource types)  (EPIC-B Fleet and Azure Visibility)

**US-08** As an operations lead, I want Azure resource health in one place so that I see problems without opening the portal

Acceptance criteria:

- AKS, VM, Storage and PostgreSQL discovered across the subscription
- Health and key metrics shown per resource
- Values match the Azure portal for sample resources

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-37 | Subscription discovery and Resource Graph inventory | BE2 | 4 | 0.75 / 6 | Query the 4 resource types with tags and resource group; read-only identity. |
| T-38 | Resource Health integration | BE2 | 4-5 | 0.5 / 4 | availabilityStatuses per resource with a clear Unknown state. |
| T-39 | Azure Monitor metrics for the 4 resource types | BE3 | 3-4 | 1.25 / 10 | Confirm metric names against Microsoft docs first; 1-hour window, 5-minute points. |
| T-40 | Azure resource list and detail screens with charts | FE | 4 | 0.75 / 6 | Filter by health and type; metric charts. |
| T-41 | Compare NashFleet values with the Azure portal | QA | 4-5 | 0.5 / 4 | Check at least 4 resources and record any difference. |
| T-42 | Review Azure role assignments and data handling | TL | 3 | 0.25 / 2 | Reader and Monitoring Reader only; confirm no write permissions. |

### E7 Dashboard, aggregation API and AI chat UI  (EPIC-B Fleet and Azure Visibility)

**US-09** As a manager, I want a single dashboard so that I see what needs attention at a glance

Acceptance criteria:

- Dashboard shows clusters, problem pods, unhealthy Azure resources and GitOps sync
- Loads in under 3 seconds with demo data

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-43 | Dashboard and resource-detail aggregation API | BE2 | 5 | 0.75 / 6 | One call returning counts and top items; respects permissions. |
| T-44 | Dashboard tiles | FE | 3 | 0.75 / 6 | Health tiles, problem lists, deep links. |
| T-45 | UI checks on dashboard and navigation | QA | 5-6 | 0.25 / 2 | Loading, empty, error and permission-denied states. |

**US-10** As an engineer, I want to ask a question in a chat panel and see the evidence behind the answer

Acceptance criteria:

- Answer shows findings with confirmed / likely / hypothesis labels
- Each finding links to its evidence
- Suggested commands show 'not executed'

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-46 | AI ask endpoint and history | BE4 | 4 | 0.25 / 2 | POST /api/ai/ask and GET /api/ai/history with permission checks. |
| T-47 | AI chat panel with evidence cards | FE | 5 | 1 / 8 | Evidence side panel, copy-command, confidence labels. |

### E8 AI platform: gateway, tools, redaction, AI audit  (EPIC-C AI Operations)

**US-11** As a security reviewer, I want the AI to use only read-only tools and never see secrets

Acceptance criteria:

- Only registered read-only tools can be called, scoped to the caller's tenant and permissions
- Secrets, tokens, connection strings and e-mails are redacted before any model call
- Daily token cap stops further calls

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-48 | LLM gateway with token cap and model switch | BE4 | 1 | 1 / 8 | One internal interface for Azure OpenAI; counts tokens; swap the model by configuration. |
| T-49 | Tool registry with JSON schemas and permission checks | BE4 | 2 | 0.75 / 6 | list_clusters, find_pods, get_pod_detail, list_azure_resources, get_azure_resource, list_argocd_apps. |
| T-50 | Redaction filter | BE4 | 2-3 | 0.5 / 4 | JWT, bearer, keys, connection strings, passwords, e-mails; applied to tool output and answers. |
| T-51 | AI audit trail | BE4 | 3 | 0.5 / 4 | Store question, tools, mode and answer per request; link to the audit event. |
| T-52 | Provision the Azure OpenAI endpoint and store its key in Key Vault | DO | 3 | 0.25 / 2 | Region and quota confirmed on Day 0; secret read through managed identity. |
| T-53 | Test redaction and the token cap | QA | 3 | 0.25 / 2 | Seed logs containing a password and a token; confirm neither reaches the model. |
| T-54 | Review guardrails and tool scoping | TL | 3 | 0.5 / 4 | Check the evidence rule, tenant scoping and the prompt-injection stance. |

### E9 AI use cases 1-2  (EPIC-C AI Operations)

**US-12** As an engineer, I want to ask about my infrastructure in plain language

Acceptance criteria:

- Correct filtered list for at least 90 percent of a 20-question set
- Never returns data outside the caller's permission

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-55 | Use case 1: natural-language infrastructure query | BE4 | 4 | 0.75 / 6 | Route to inventory tools; return findings with evidence; no free-form SQL. |

**US-13** As an engineer, I want to know why a pod is restarting

Acceptance criteria:

- Top cause correct for at least 8 of 10 seeded faults
- Every confirmed or likely finding cites evidence

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-56 | Use case 2: Kubernetes troubleshooting | BE4 | 3-5 | 1.25 / 10 | Pod status, last termination, events, redacted log tail; link to the last Argo CD deployment. |
| T-57 | Evaluate AI answers on the seeded-fault set | QA | 5-6 | 1 / 8 | Run 10 Kubernetes cases and 10 query cases; record correct cause, citations and labels. |
| T-58 | Acceptance criteria for AI answers | BA | 3 | 0.5 / 4 | Agree what a good answer looks like for the demo. |
| T-59 | Review AI outputs | TL | 4-5 | 0.5 / 4 | Spot-check evidence and labels; stop the line if answers mislead. |

### E10 Seeded faults, demo environment, rehearsals, handover  (EPIC-D Quality and Demo)

**US-14** As the presenter, I want a stable demo environment with known faults so that the demo is repeatable

Acceptance criteria:

- Environment frozen after the day-6 release candidate with a backup
- Two consecutive clean rehearsals on day 7
- Handover notes explain how to rerun the demo

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-60 | Seed demo faults in Dev and QA | QA | 4 | 0.25 / 2 | Crash loop, OOMKilled, image pull, out-of-sync app, storage and VM issues. |
| T-61 | Harden the demo environment | DO | 5 | 0.25 / 2 | Pin versions, set resource limits, check budgets and alerts. |
| T-62 | Deploy the release candidate, freeze and back up the environment | DO | 6-7 | 1 / 8 | Tag the release, snapshot the database, record exact versions. |
| T-63 | Rehearse the demo twice and write handover notes | BA | 7 | 0.5 / 4 | Time each scenario; fix script gaps; write how to start, reset data and rerun. |
| T-64 | Run both rehearsals end to end | QA | 7 | 0.5 / 4 | Execute the 6 scenarios; log any defect. |
| T-65 | Join the rehearsal and make the go / no-go call | TL | 7 | 0.5 / 4 | Confirm no open severity 1 or 2 defects. |

### E11 Hardening, UAT, evidence and reviews  (EPIC-D Quality and Demo)

**US-15** As the sponsor, I want evidence that the slice works so that I can approve the demo

Acceptance criteria:

- UAT script executed and signed off on day 6
- Regression pack passes
- Security review completed on day 5 and final review on day 6

| ID | Task | Owner | Days | Est. (days / hours) | What to do |
|---|---|---|---|---|---|
| T-66 | Write the UAT script | BA | 4-5 | 1 / 8 | Step by step per scenario with expected results and data. |
| T-67 | Run UAT with stakeholders | BA | 6 | 0.5 / 4 | 2-3 client-like users; capture sign-off or a defect list. |
| T-68 | Regression pack and evidence pack | QA | 6 | 0.5 / 4 | Automate the smoke path; collect screenshots, logs and results. |
| T-69 | Security review | TL | 5 | 0.5 / 4 | Auth, RBAC, agent, AI tools, Terraform; record findings. |
| T-70 | Final review | TL | 6 | 0.5 / 4 | Confirm findings are fixed or accepted; sign the release candidate. |
| T-71 | Fix defects (platform) | BE2 | 6-7 | 1 / 8 | Defects from UAT, QA and review in the API, schema and Azure inventory. |
| T-72 | Fix defects (integrations) | BE3 | 6-7 | 1 / 8 | Defects in the agent, Argo CD connector and Azure metrics. |
| T-73 | Fix defects and harden AI guardrails | BE4 | 6 | 1 / 8 | Prompt-injection cases, redaction gaps, answer quality. |
| T-74 | Fix defects and polish the UI | FE | 6-7 | 1 / 8 | Loading, empty, error and permission states; accessibility basics. |

## 7. Useful queries and dashboard

- **Today's work**: Tasks where Iteration is the pilot sprint and State is not Done, grouped by Assigned To.
- **Blocked**: Tasks with tag `risk` or in the Expedite swimlane.
- **Cut candidates**: items tagged `cut-candidate` for the day-3 review.
- **Burndown**: Sprint burndown on Remaining Work (hours). With 48 person-days planned the sprint starts at 384 hours.
- **Cumulative flow** widget on the dashboard, plus a chart of open tasks by owner.

## 8. Import into Azure DevOps

1. Create the project, area paths and the iteration path above (Project settings, Boards).
2. Create the four epics by hand (titles in section 3) and drag the features under them in the Epics backlog. CSV import links only Feature, User Story and Task, because a CSV carries three levels.
3. Boards, Work items, Import work items, choose `azure-devops/work-items.csv`, then Import.
4. Assign owners: the CSV leaves `Assigned To` empty (names are not known) and carries `owner:<code>` tags. Filter by tag and assign in bulk.
5. Move day-1 tasks to Ready on the first morning.

> **Not verified:** the CSV follows the documented Title 1 / Title 2 / Title 3 format but has not been imported into a live Azure DevOps organisation. Do a trial import in a test project first; field names such as `Original Estimate` depend on the process template.

## 9. Deferred (not on this board)

Kargo views and promotion, Azure Activity Log, AI use case 3 (Azure troubleshooting) and use cases 4-12, cost and budget views, Prometheus/Grafana/OpenTelemetry, alert and incident engine, 12 more Azure resource types, the other 4 roles, full row-level tenant isolation, performance testing and an external pen-test. About 431 person-days; see the README roadmap.
