# NashFleet diagrams (Mermaid)

Every diagram is plain-text Mermaid, so it renders on GitHub and can be edited and reviewed like code. Sources are in `docs/mermaid/*.mmd`; full-HD PNG (about 2,350 px wide, 3x scale) and SVG renders are in `docs/mermaid/png/` and `docs/mermaid/svg/`.

Regenerate the images with `npx @mermaid-js/mermaid-cli -i docs/mermaid/<name>.mmd -o docs/mermaid/png/<name>.png -s 3` (use a larger `-s` for very wide diagrams).

## High-level architecture

Users sign in with Microsoft Entra ID. The control plane reads customer Azure and Argo CD read-only; clusters push through an outbound-only agent. Kargo and the Activity Log are deferred.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, Helvetica, sans-serif","fontSize":"18px","primaryColor":"#dbe8f5","primaryBorderColor":"#12355b","primaryTextColor":"#102a43","lineColor":"#5b6770","clusterBkg":"#f6f9fc","clusterBorder":"#9fb3c8"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":80,"htmlLabels":true,"wrappingWidth":320}}}%%
flowchart LR
  users["<b>Users</b><br/>Platform Admin<br/>DevOps Engineer<br/>Developer (read)<br/>Auditor"]:::user
  entra{{"<b>Microsoft Entra ID</b><br/>OIDC, auth code + PKCE<br/>app roles, groups, tokens"}}:::entra

  subgraph cp["NashFleet control plane (AKS, Azure)"]
    ui["<b>React + TypeScript</b><br/>MSAL.js, role-based UI"]
    api["<b>FastAPI backend</b><br/>token validation, RBAC, audit"]:::core
    work["<b>Integration workers</b><br/>Azure, Argo CD, agent intake"]
    ai["<b>AI orchestrator</b><br/>read-only tools, redaction, guardrails"]:::ai
    llm["<b>LLM gateway</b><br/>token cap, model switch"]:::ai
    pg[("<b>PostgreSQL</b><br/>inventory, audit, AI history")]:::data
    kv["<b>Azure Key Vault</b><br/>secrets, Workload Identity"]:::data
  end

  subgraph az["Customer Azure subscription (read-only)"]
    arm["<b>Azure management APIs</b><br/>ARM, Resource Graph, Resource Health,<br/>Azure Monitor metrics"]
    aksdev["<b>AKS Dev</b><br/>+ NashFleet agent"]
    aksqa["<b>AKS QA</b><br/>+ NashFleet agent"]
  end

  subgraph ext["Integrated tools and services"]
    argo["<b>Argo CD</b><br/>REST API, read-only token"]:::tool
    aoai["<b>Azure OpenAI</b><br/>paid, swappable"]:::ai
    later["<b>Deferred (after the 7 days)</b><br/>Kargo, Activity Log, Prometheus, Grafana,<br/>Log Analytics, OpenTelemetry"]:::deferred
  end

  users -- "HTTPS" --> ui
  entra -. "sign-in, tokens" .- ui
  ui --> api
  api --> work
  api --> pg
  api --> ai
  ai --> llm
  llm -- "model calls" --> aoai
  work --> kv
  work -- "read-only" --> arm
  aksdev -- "agent push (outbound TLS)" --> work
  aksqa -- "agent push (outbound TLS)" --> work
  work -- "read-only API" --> argo

  classDef user fill:#dbe8f5,stroke:#12355b,stroke-width:2px
  classDef core fill:#cfe0f3,stroke:#12355b,stroke-width:2px
  classDef ai fill:#d9f0e3,stroke:#1b7f8c,stroke-width:2px
  classDef data fill:#e8e2f5,stroke:#5b3fa0
  classDef tool fill:#fff3d6,stroke:#c77d0a
  classDef entra fill:#fde9c9,stroke:#c77d0a,stroke-width:2px
  classDef deferred fill:#eceff2,stroke:#8a949d,stroke-dasharray:6 4,color:#555
```

Full-HD image: [PNG](mermaid/png/01-architecture.png) | [SVG](mermaid/svg/01-architecture.svg) | [source](mermaid/01-architecture.mmd)

## Component architecture

Three tiers: web, integration and processing, data / AI / security.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, Helvetica, sans-serif","fontSize":"18px","primaryColor":"#dbe8f5","primaryBorderColor":"#12355b","primaryTextColor":"#102a43","lineColor":"#5b6770","clusterBkg":"#f6f9fc","clusterBorder":"#9fb3c8"},"flowchart":{"curve":"basis","nodeSpacing":35,"rankSpacing":90,"htmlLabels":true,"wrappingWidth":300}}}%%
flowchart LR
  subgraph web["1 Web tier"]
    spa["<b>React SPA</b><br/>MSAL.js (PKCE)<br/>role-based navigation"]
    ing["<b>Ingress / API gateway</b><br/>TLS 1.2+, CORS allow-list,<br/>rate limiting"]
    fast["<b>FastAPI services</b><br/>auth, inventory, azure,<br/>gitops, ai, audit"]:::core
    intake["<b>Agent intake endpoint</b><br/>per-cluster token, size limits"]
  end

  subgraph integ["2 Integration and processing tier"]
    azint["<b>Azure integration</b><br/>Resource Graph, Health,<br/>Monitor, Activity Log"]
    gitops["<b>GitOps connector</b><br/>Argo CD API (Kargo deferred)"]
    k8s["<b>Kubernetes agent receiver</b><br/>inventory model"]
    sched["<b>Scheduler / jobs</b><br/>inventory 15 min, metrics 5 min"]
    agg["<b>Aggregation API</b><br/>dashboard tiles"]
  end

  subgraph data["3 Data, AI and security tier"]
    pg[("<b>PostgreSQL</b><br/>tenant_id on every table,<br/>append-only audit")]:::data
    orch["<b>AI orchestrator</b><br/>use cases 1-3, tools,<br/>evidence store"]:::ai
    guard["<b>Guardrails</b><br/>redaction, evidence rule,<br/>confidence labels"]:::ai
    gw["<b>LLM gateway</b><br/>Azure OpenAI, token cap,<br/>model switch"]:::ai
    kv["<b>Key Vault + Workload Identity</b><br/>managed identity"]:::sec
  end

  spa --> ing --> fast
  ing --> intake
  fast --> azint
  fast --> gitops
  fast --> sched
  fast --> agg
  intake --> k8s
  azint --> pg
  gitops --> pg
  k8s --> pg
  agg --> pg
  fast --> orch
  pg <--> orch
  orch --> guard --> gw
  kv -. "secrets" .-> gw

  classDef core fill:#cfe0f3,stroke:#12355b,stroke-width:2px
  classDef ai fill:#d9f0e3,stroke:#1b7f8c,stroke-width:2px
  classDef data fill:#e8e2f5,stroke:#5b3fa0
  classDef sec fill:#fde9c9,stroke:#c77d0a
```

Full-HD image: [PNG](mermaid/png/02-components.png) | [SVG](mermaid/svg/02-components.svg) | [source](mermaid/02-components.mmd)

## Authentication and authorisation flow

Entra ID proves who the user is; NashFleet RBAC decides what they may do; every denied action is audited.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, Helvetica, sans-serif","fontSize":"16px","primaryColor":"#dbe8f5","primaryBorderColor":"#12355b","primaryTextColor":"#102a43","lineColor":"#5b6770","actorBkg":"#dbe8f5","actorBorder":"#12355b","noteBkgColor":"#d9f0e3","noteBorderColor":"#1b7f8c","signalColor":"#12355b"},"sequence":{"mirrorActors":false,"messageMargin":38,"boxMargin":10,"actorMargin":70}}}%%
sequenceDiagram
  autonumber
  actor U as User
  participant B as Browser (React SPA)
  participant E as Microsoft Entra ID
  participant A as NashFleet API (FastAPI)
  participant D as PostgreSQL

  U->>B: Open NashFleet
  B->>E: Redirect to sign in (auth code + PKCE)
  E-->>B: ID token + access token (roles claim)
  B->>A: API call, Authorization: Bearer token
  A->>E: Fetch tenant signing keys (JWKS, cached)
  E-->>A: Public keys
  Note over A: Validate signature, issuer, audience,<br/>tenant (tid) and expiry
  Note over A: Map app roles to permissions<br/>(Platform Admin, DevOps, Developer, Auditor)
  alt valid token and permission granted
    A->>D: Write audit row (actor, role, action, ok)
    A-->>B: 200 response
  else invalid or expired token
    A-->>B: 401 (no user identity to audit)
  else no role or missing permission
    A->>D: Write audit row (actor, action, denied)
    A-->>B: 403
  end
  Note over B,A: No client secret in the browser.<br/>Dev tokens exist only when NF_AUTH_MODE=dev,<br/>and the API refuses to start with it in production.
```

Full-HD image: [PNG](mermaid/png/03-auth-sequence.png) | [SVG](mermaid/svg/03-auth-sequence.svg) | [source](mermaid/03-auth-sequence.mmd)

## AI investigation flow

Read-only tools, evidence first, guardrails drop unsupported findings, nothing is executed, everything is audited.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, Helvetica, sans-serif","fontSize":"18px","primaryColor":"#dbe8f5","primaryBorderColor":"#12355b","primaryTextColor":"#102a43","lineColor":"#5b6770","clusterBkg":"#fff8ec","clusterBorder":"#c77d0a"},"flowchart":{"curve":"basis","nodeSpacing":40,"rankSpacing":50,"htmlLabels":true,"wrappingWidth":210}}}%%
flowchart LR
  q["<b>1 Question</b><br/>user with<br/>ai:use permission"]
  route["<b>2 Orchestrator</b><br/>route to use<br/>case 1, 2 or 3"]:::ai
  tools["<b>3 Read-only tools</b><br/>K8s, Azure, Argo CD,<br/>scoped to the tenant"]
  ev[("<b>4 Evidence store</b><br/>E1, E2, ...<br/>redacted before storing")]:::data
  llm{"<b>5 Analysis</b><br/>LLM with<br/>tool calling"}:::ai
  rules["<b>5b Rules engine</b><br/>fallback,<br/>no LLM needed"]:::ai
  guard["<b>6 Guardrails</b><br/>drop confirmed or likely<br/>findings without evidence,<br/>normalise labels"]:::guard
  ans["<b>7 Answer</b><br/>confirmed / likely / hypothesis<br/>suggested commands<br/>(not executed)"]
  aud[("<b>8 Audit</b><br/>question, tools,<br/>mode, answer")]:::data

  q --> route --> tools --> ev --> llm
  llm -- "model unavailable<br/>or token cap" --> rules
  llm --> guard
  rules --> guard
  guard --> ans --> aud

  subgraph safe["Safety rules enforced in code"]
    direction LR
    s1["Nothing is executed"]
    s2["Secrets and e-mails redacted<br/>before any model call"]
    s3["Tool output is data,<br/>not instructions"]
    s4["Tenant and permissions come<br/>from the validated token"]
    s1 ~~~ s2 ~~~ s3 ~~~ s4
  end
  aud ~~~ s4

  classDef ai fill:#d9f0e3,stroke:#1b7f8c,stroke-width:2px
  classDef data fill:#e8e2f5,stroke:#5b3fa0
  classDef guard fill:#f9dcda,stroke:#b3261e,stroke-width:2px
```

Full-HD image: [PNG](mermaid/png/04-ai-flow.png) | [SVG](mermaid/svg/04-ai-flow.svg) | [source](mermaid/04-ai-flow.mmd)

## 7-day delivery plan

8 people, 48 of 56 person-days. Day 3 mid-point review, day 5 feature freeze, day 6 UAT and release candidate, day 7 client demonstration.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, Helvetica, sans-serif","fontSize":"15px","primaryColor":"#dbe8f5","primaryBorderColor":"#12355b","primaryTextColor":"#102a43","lineColor":"#5b6770","sectionBkgColor":"#eef3f8","altSectionBkgColor":"#ffffff","gridColor":"#c5ced6","taskBkgColor":"#6fa3d6","taskBorderColor":"#12355b","taskTextColor":"#102a43","taskTextOutsideColor":"#102a43","critBkgColor":"#e07a7a","critBorderColor":"#b3261e"},"gantt":{"useWidth":2300,"barHeight":30,"barGap":8,"topPadding":70,"leftPadding":210,"rightPadding":40,"fontSize":15,"sectionFontSize":17,"numberSectionStyles":4}}}%%
gantt
  title NashFleet 7-day delivery plan: 8 people, 48 of 56 person-days (the Day 8 line marks the end of day 7)
  dateFormat YYYY-MM-DD
  axisFormat Day %-d
  tickInterval 1day
  todayMarker off

  section Business Analyst
  Slice, stories, role matrix, demo scripts :ba1, 2001-01-01, 2d
  Role and AI acceptance :ba2, 2001-01-03, 1d
  UAT script :ba3, 2001-01-04, 2d
  UAT with stakeholders :ba4, 2001-01-06, 1d
  Rehearsals, handover :ba5, 2001-01-07, 1d

  section Tech Lead
  ADRs, API contract, cut order :tl1, 2001-01-01, 2d
  Reviews of auth, agent, Terraform, guardrails :tl2, 2001-01-02, 2d
  AI output and security review :tl3, 2001-01-04, 2d
  Final review :tl4, 2001-01-06, 1d
  Go / no-go :tl5, 2001-01-07, 1d

  section Frontend
  Shell, MSAL login, role menu :fe1, 2001-01-01, 2d
  Cluster screens, dashboard, GitOps :fe2, 2001-01-03, 2d
  Azure screens, AI chat panel :fe3, 2001-01-04, 2d
  Fixes and polish :fe4, 2001-01-06, 2d

  section Backend 2 Platform
  Skeleton, schema, token check, RBAC :b21, 2001-01-01, 3d
  Audit, Resource Graph, Resource Health :b22, 2001-01-03, 3d
  Aggregation API :b23, 2001-01-05, 1d
  Fixes :b24, 2001-01-06, 2d

  section Backend 3 Integrations
  K8s agent, registration, inventory :b31, 2001-01-01, 3d
  Azure metrics, Argo CD connector :b32, 2001-01-03, 3d
  Fixes :b33, 2001-01-06, 2d

  section Backend 4 AI
  Gateway, tools, redaction, audit :b41, 2001-01-01, 3d
  Use case 1, ask endpoint :b42, 2001-01-04, 1d
  Use case 2 :b43, 2001-01-03, 3d
  Guardrail and injection fixes :b44, 2001-01-06, 1d

  section DevOps
  Repo, Entra apps, Helm chart :do1, 2001-01-01, 2d
  Agent deploy, Azure OpenAI, Terraform :do2, 2001-01-03, 2d
  Pipeline, Argo account, budgets :do3, 2001-01-04, 2d
  Release candidate, freeze, backup :do4, 2001-01-06, 2d

  section QA
  Strategy and auth / RBAC tests :qa1, 2001-01-01, 4d
  Fault injection, redaction, Azure checks :qa2, 2001-01-03, 3d
  AI evaluation :qa3, 2001-01-05, 2d
  Regression, evidence :qa4, 2001-01-06, 1d
  Rehearsals :qa5, 2001-01-07, 1d

  section Milestones
  Day 3 mid-point review :milestone, crit, m1, 2001-01-03, 0d
  Day 5 feature freeze :milestone, crit, m2, 2001-01-05, 0d
  Day 7 client demo :milestone, crit, m3, 2001-01-07, 0d
```

Full-HD image: [PNG](mermaid/png/05-seven-day-plan.png) | [SVG](mermaid/svg/05-seven-day-plan.svg) | [source](mermaid/05-seven-day-plan.mmd)

## Effort by role

Planned person-days (dark) inside available person-days (light).

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, Helvetica, sans-serif","xyChart":{"plotColorPalette":"#c5ced6, #12355b","titleColor":"#12355b","xAxisLabelColor":"#102a43","yAxisLabelColor":"#102a43","xAxisTitleColor":"#102a43","yAxisTitleColor":"#102a43"}},"xyChart":{"width":1500,"height":720,"titleFontSize":26,"xAxis":{"labelFontSize":17,"titleFontSize":18},"yAxis":{"labelFontSize":16,"titleFontSize":18}}}}%%
xychart-beta
  title "Person-days by role: planned (dark) inside available (light). Total 48 of 56"
  x-axis ["BA 6 of 7", "Frontend 6 of 7", "Backend x3 18 of 21", "DevOps 6 of 7", "QA 6 of 7", "Tech Lead 6 of 7"]
  y-axis "person-days" 0 --> 25
  bar [7, 7, 21, 7, 7, 7]
  bar [6, 6, 18, 6, 6, 6]
```

Full-HD image: [PNG](mermaid/png/06-effort.png) | [SVG](mermaid/svg/06-effort.svg) | [source](mermaid/06-effort.mmd)

## Azure cost, pilot month

Scenario A (reuse existing, dark) inside Scenario B (dedicated, light). Japan East list prices, USD. AI and log volumes are assumptions.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial, Helvetica, sans-serif","xyChart":{"plotColorPalette":"#6fa3d6, #12355b","titleColor":"#12355b","xAxisLabelColor":"#102a43","yAxisLabelColor":"#102a43","xAxisTitleColor":"#102a43","yAxisTitleColor":"#102a43"}},"xyChart":{"width":1500,"height":720,"titleFontSize":24,"xAxis":{"labelFontSize":15,"titleFontSize":18},"yAxis":{"labelFontSize":16,"titleFontSize":18}}}}%%
xychart-beta
  title "Azure cost, pilot month, USD: A reuse (dark) inside B dedicated (light). Totals A 292, B 1,011"
  x-axis ["AKS nodes A91 B724", "PostgreSQL A78 B78", "ACR+KV A0 B21", "Log Analytics A50 B100", "OpenAI A60 B60", "Network A14 B27"]
  y-axis "USD per month" 0 --> 800
  bar [724, 78, 21, 100, 60, 27]
  bar [91, 78, 0, 50, 60, 14]
```

Full-HD image: [PNG](mermaid/png/07-cost.png) | [SVG](mermaid/svg/07-cost.svg) | [source](mermaid/07-cost.mmd)
