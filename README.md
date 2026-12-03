# AudienceOptimizer AI

**Autonomous multi-objective audience optimization with graph-grounded decision intelligence**

A runnable, production-oriented reference implementation for marketing audience planning, inspired by enterprise CDP use cases. Independent project; not an Adobe product or integration. Uses synthetic aggregate segments and supports a Neo4j graph backend, native LangGraph workflow, optional LLM explanation, a deterministic constrained optimizer, approval ledger, REST API and browser dashboard. It never activates real campaigns.

## Architecture

```mermaid
flowchart TD
    A["Audience Optimization Studio"] --> B["FastAPI Gateway: authentication, RBAC, idempotency"]
    B --> C["LangGraph: tenant graph snapshot"]
    C --> D["GraphRAG specialist: multi-hop retrieval"]
    C --> E["Policy specialist: consent, risk, fatigue"]
    D --> F["Join: multi-objective constrained optimizer"]
    E --> F
    F --> G["Evaluator and scenario simulator"]
    G --> H["Grounded explanation: optional LLM"]
    H --> I["Durable plan and audit ledger"]
    I --> J{"Independent human approval"}
    J -->|Approve| K["Approved audience plan: simulation export"]
    J -->|Reject| L["Rejected plan"]
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef teal fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef purple fill:#ede9fe,stroke:#8b5cf6,color:#3b0764
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,B,F blue
    class D,E teal
    class C,H purple
    class G,J amber
    class K green
```

### GraphRAG audience knowledge graph

```mermaid
flowchart TD
    DS["Tenant dataset"] -->|HAS_SEGMENT| L["Loyal customers"]
    DS -->|HAS_SEGMENT| H["High-intent audience"]
    DS -->|HAS_SEGMENT| P["Premium product explorers"]
    DS -->|HAS_SEGMENT| N["New prospects"]
    DS -->|HAS_SEGMENT| W["Win-back audience"]
    L ---|OVERLAPS 24%| H
    H ---|OVERLAPS 38%| P
    N ---|OVERLAPS 15%| H
    L ---|OVERLAPS 12%| W
    L -->|SUPPORTED_BY| F["Evidence: synthetic CRM fact"]
    L -->|HAS_TAG| T["Retention topic"]
    F -->|ABOUT| T
    classDef segment fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef evidence fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef topic fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    class L,H,P,N,W segment
    class F evidence
    class T topic
```

Illustrative subgraph based on the synthetic dataset. Overlap relationships connect the actual segment pairs in the fixture.

```mermaid
erDiagram
    DATASET ||--o{ SEGMENT : HAS_SEGMENT
    SEGMENT }o--o{ SEGMENT : OVERLAPS
    SEGMENT ||--o{ FACT : SUPPORTED_BY
    FACT }o--|| TOPIC : ABOUT
```

### Multi-objective optimization weights

```mermaid
pie showData
    title Configurable default objective weights (%)
    "Conversion optimization" : 45
    "Audience reach" : 30
    "Cost efficiency" : 15
    "Safety and fatigue reduction" : 10
```

| Objective | Weight | Relative weight |
|---|---:|---|
| Conversion | 45% | █████████ |
| Reach | 30% | ██████ |
| Efficiency | 15% | ███ |
| Safety | 10% | ██ |

### Sample optimization results

```mermaid
flowchart TD
    A["Synthetic optimization results"] --> B["Allocated budget: $1,000"]
    A --> C["Estimated reach: 100,510"]
    A --> D["Forecast conversions: 927"]
    A --> E["Optimization utility: 89.0 / 100"]
    classDef metric fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef score fill:#dcfce7,stroke:#16a34a,color:#14532d
    class B,C,D metric
    class E score
```

### Recommended audience allocation

```mermaid
pie showData
    title Recommended budget allocation (USD)
    "New prospects" : 500
    "Premium product explorers" : 300
    "Loyal customers" : 200
```

| Audience | Budget | Share | Allocation |
|---|---:|---:|---|
| New prospects | $500 | 50% | ██████████ |
| Premium product explorers | $300 | 30% | ██████ |
| Loyal customers | $200 | 20% | ████ |
| **Total** | **$1,000** | **100%** | |

These values are rounded from the [executed synthetic example](docs/example-result.json), not measured campaign outcomes. All charts are native GitHub Mermaid diagrams; numeric tables provide a text fallback.

## Quickstart

Requires Python 3.11+ (container uses 3.12), or Docker Compose.

```bash
cp .env.example .env
docker compose up --build
```

Open http://localhost:8000. The local demo operator token is `local-operator-please-change`, and the separate approver token is `local-approver-please-change`. Replace demo tokens for any nonlocal deployment. The browser stores tokens only in form fields. The app binds to loopback via Compose.

Without Docker:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env
set -a; source .env; set +a
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Default graph storage is a JSON fixture; default orchestration is native LangGraph. `WORKFLOW_BACKEND=direct` explicitly selects a sequential dependency-light workflow with the same specialist functions. For that mode only, install FastAPI, Uvicorn and Pydantic (plus pytest/httpx for tests) if optional packages are unavailable. There is no silent fallback if LangGraph fails. `LLM_MODEL` and `LLM_API_KEY` enable optional OpenAI-compatible narrative generation; no API key is needed for deterministic explanations. Only send data to an approved model provider; aggregate facts and brief text are transmitted when enabled.

### Neo4j mode

```bash
docker compose --profile graph up -d neo4j
# Wait until Neo4j accepts connections, then seed once.
docker compose run --rm app python -m app.seed
# In .env, change GRAPH_BACKEND=json to GRAPH_BACKEND=neo4j.
docker compose up --build -d app
```

The seeder creates constraints and a single demo tenant; it refuses to overwrite an existing demo dataset. The application reads a bounded snapshot in a transaction with parameterized tenant filters. It performs graph expansion in memory over that snapshot. This is not a database-native vector search or unrestricted Cypher agent.

## Core implementation

| Component | Implementation |
|---|---|
| Knowledge graph | Dataset, aggregate Segment, Fact, Topic, overlap edges |
| GraphRAG | Token-matched seeds, breadth-first traversal up to two hops, source IDs and evidence paths; optional grounded LLM generation |
| Orchestration | Native LangGraph StateGraph with parallel research/policy and explicit join |
| Optimization | Bounded exact enumeration of discrete allocations, normalized weighted utility and objective-specific alternatives |
| Governance | Consent exclusion, configurable risk/fatigue/frequency caps, budget cap, tenant-scoped token roles |
| Evaluation | Recompute selected allocation metrics; stress scenarios for response and media cost |
| Human review | Separate creator/approver, durable SQLite transitions and append-only application audit |
| Dashboard | Responsive HTML/CSS/JS with brief controls, allocation, evidence, alternatives, review/export |
| API | FastAPI with idempotency, concurrent work bound, input validation, health and OpenAPI |
| Delivery | Docker Compose, seed fixture, CI, tests and example JSON |

### How the optimizer works

1. Reject segments without verified consent or exceeding request risk/fatigue ceilings.
2. Enumerate integer budget allocations within per-segment caps; unused budget is permitted.
3. Estimate impressions as `1000 * spend / CPM`; estimate reach as `size * (1 - exp(-impressions/size))`.
4. Reject allocations above the per-segment modeled frequency cap. Adjust combined reach using overlap edges and clamp to at least the maximum individual reach. Conversions are modeled from reach, CVR, fatigue and overlap discount.
5. Reject plans below minimum modeled reach. Normalize conversions, reach and efficiency by their feasible maxima, combine with a safety utility, and choose the weighted maximum with deterministic tie-breaks.
6. Return distinct alternatives optimized for conversion, reach, efficiency and risk. This is not a complete Pareto frontier. The selected allocation is exact for the stated discrete model when the bounded search completes. If enumeration exceeds 100,000 candidates, fail rather than claiming a partial result is optimal.
7. Recompute the selected plan metrics and report stress scenarios. Stress failures are informational; baseline validity is mandatory. Store the snapshot hash and plan. Do not execute live actions.

Natural-language intent affects evidence retrieval and optional narrative, not the numeric objective weights or constraints; enter those explicitly. The policy and retrieval specialists operate in parallel; optimizer uses graph overlap edges from the shared snapshot, not LLM-generated numerical values. No automatic relaxation of consent or hard constraints.

## REST API

OpenAPI: `/openapi.json` (Swagger UI disabled by strict local CSP).

```bash
curl -s http://localhost:8000/v1/plans \
  -H 'Authorization: Bearer local-operator-please-change' \
  -H 'Idempotency-Key: example-001' -H 'Content-Type: application/json' \
  -d '{"query":"Optimize conversion and reach with consent","budget":1000,"unit":100,"weights":{"conversion":0.45,"reach":0.30,"efficiency":0.15,"safety":0.10}}'
```

Copy the returned plan ID into `PLAN_ID`:

```bash
curl -s "http://localhost:8000/v1/plans/$PLAN_ID" \
  -H 'Authorization: Bearer local-operator-please-change'
curl -s -X POST "http://localhost:8000/v1/plans/$PLAN_ID/decision" \
  -H 'Authorization: Bearer local-approver-please-change' \
  -H 'Content-Type: application/json' \
  -d '{"approve":true,"reason":"Reviewed simulated allocation and constraints"}'
curl -s "http://localhost:8000/v1/plans/$PLAN_ID/export" \
  -H 'Authorization: Bearer local-operator-please-change'
```

Same idempotency key and request returns the same plan within the tenant; different request returns conflict. Concurrent duplicate requests may repeat computation but only one plan is committed. Plan decisions are atomic and final. Export returns a simulation payload and never activates media.


## Deployment boundaries

See [production readiness and threat model](docs/production-readiness.md). The project is a bounded reference service, not certified production infrastructure. No actual Adobe Experience Platform connector, real attribution model, real-time profile stream, live activation, automatic ongoing learning, full Pareto frontier, vector similarity search or independent model-evaluation service is included. The LLM is narrative-only and labeled unverified. Integrate those capabilities as appropriate using authorized aggregate data and deployment-specific controls.

## References

- [LangGraph StateGraph API](https://reference.langchain.com/python/langgraph/graph/state/StateGraph)
- [Neo4j Python driver query manual](https://neo4j.com/docs/python-manual/current/query-simple/)

## Google Ads engineering — repository-specific visual design gallery

Constrained audience allocation. Existing Neo4j-capable graph retrieval, deterministic optimizer and independent approval ledger; proposed Ads planning on aggregate features. The ten diagrams below are independent conceptual proposals; they do not claim Google integration, deployment, measured results or affiliation.

### Adaptation strategy for the current repository

The current graph-backed deterministic optimizer, policy specialist, scenario evaluator and approval ledger can remain unchanged in principle. Add a source-normalization adapter and explicit Ads campaign/segment feature schema rather than directly writing budgets.

Google integration references: [Google Ads reporting](https://developers.google.com/google-ads/api/docs/reporting/uireports) · [GA4 Data API](https://developers.google.com/analytics/devguides/reporting/data/v1). These are proposed adapter contracts; live data access and field compatibility must be validated separately.

### 01. Allocation architecture

![AudienceOptimizerAI: Allocation architecture](docs/graphics/google-ads/01-system-architecture.svg)

**Concept and architecture.** Graph and policy branches meet before numerical allocation; LLM only explains.

**How to read it.** Branches represent separate inputs or analyses that must be reconciled at the downstream stage. Components: Objective weights; Graph overlap retrieval; Consent and risk policy; Constrained optimizer; Stress test and review.

**Step-by-step workflow:** Normalize objectives and candidate segments. Run graph retrieval and policy analysis in separate branches, join eligible candidates, optimize, stress-test and request independent review.

**How to adapt the current repository:** Extend the existing workflow's state with account-scoped reporting features and campaign IDs; keep the numeric objective inside deterministic optimizer code.

**Outputs, failure handling and validation:** Test join completeness, duplicate segment IDs, infeasible candidate sets and denied-purpose requests.

### 02. Segment overlap graph

![AudienceOptimizerAI: Segment overlap graph](docs/graphics/google-ads/02-knowledge-graph.svg)

**Concept and architecture.** Overlap edges constrain double-counted reach; no implied cross-account identities.

**How to read it.** Nodes represent domain entities; links are proposed dependencies or associations. Components: Loyal segment; High-intent segment; New prospects; Win-back segment; Premium segment; Evidence record.

**Step-by-step workflow:** Represent segment nodes, overlap edges, source facts and topics. Use explicit shared-reach estimates to constrain aggregate reach rather than add overlapping segment counts.

**How to adapt the current repository:** Reuse Neo4j-capable graph backend and retrieval; add temporal overlap evidence and provenance for approved first-party segment aggregates.

**Outputs, failure handling and validation:** Validate symmetric overlap bounds, missing overlap assumptions and cross-tenant edges; Ads report totals are not membership intersection.

### 03. Optimization objective

![AudienceOptimizerAI: Optimization objective](docs/graphics/google-ads/03-agent-workflow.svg)

**Concept and architecture.** Explicit weights govern a deterministic objective; inspect tradeoffs rather than claim a full Pareto frontier.

**How to read it.** Compare the distinct criteria or scenarios; cells are not numerical measurements. Components: Revenue proxy; Reach proxy; Cost penalty; Fatigue penalty; Risk ceiling; Budget constraint.

**Step-by-step workflow:** Compute weighted reach/revenue proxy less costs and fatigue/risk penalties. Apply budget and consent as hard constraints before ranking plans.

**How to adapt the current repository:** Keep existing deterministic objective and parameter weights; extend feature schema with normalized currency and source-defined conversion value proxies.

**Outputs, failure handling and validation:** Test objective recomputation on a tiny exhaustive fixture and show weight tradeoffs, not a guaranteed global optimum or complete Pareto frontier.

### 04. Feasible plan selection

![AudienceOptimizerAI: Feasible plan selection](docs/graphics/google-ads/04-data-pipeline.svg)

**Concept and architecture.** Infeasible candidates are excluded before scoring.

**How to read it.** Read the sequence from left to right; each stage preserves the relevant evidence or state. Components: Candidate allocations; Budget feasibility; Consent eligibility; Overlap correction; Score and select.

**Step-by-step workflow:** Generate candidate allocations; reject consent failures, cap breaches and excessive fatigue, adjust overlap, score feasible candidates and select under tie-break rules.

**How to adapt the current repository:** Reuse constrained optimizer and policy specialist. Add explicit Google campaign eligibility inputs without enabling budget mutation.

**Outputs, failure handling and validation:** Verify every selected plan satisfies all hard constraints; return no feasible plan rather than weaken restrictions.

### 05. Scenario stress testing

![AudienceOptimizerAI: Scenario stress testing](docs/graphics/google-ads/05-governance.svg)

**Concept and architecture.** Recompute outcomes with perturbed parameters and review constraint robustness.

**How to read it.** Branches represent separate inputs or analyses that must be reconciled at the downstream stage. Components: Chosen plan; Low response; High fatigue; Overlap uncertainty; Worst-case review.

**Step-by-step workflow:** Replay chosen plan under lower response, higher fatigue and uncertain overlap. Compare feasibility and objective degradation across perturbations.

**How to adapt the current repository:** Reuse deterministic scenario evaluator and add configurable scenario ranges tied to source revision.

**Outputs, failure handling and validation:** Check worst-case constraint violations, zero-perturbation equality and reproducible stress-test results; flag fragile plans.

### 06. Approval ledger

![AudienceOptimizerAI: Approval ledger](docs/graphics/google-ads/06-evaluation.svg)

**Concept and architecture.** Approval authorizes a simulation export only; no real ads mutation.

**How to read it.** Read the sequence from left to right; each stage preserves the relevant evidence or state. Components: Draft; Evaluated; Pending independent review; Approved export or rejected; Audit digest.

**Step-by-step workflow:** Persist draft and evaluation digest, move to pending review, validate independent reviewer and current revision, record approved simulation export or rejection.

**How to adapt the current repository:** Reuse approval ledger and idempotency keys; bind proposed Ads campaign identifiers and feature revision to plan digest.

**Outputs, failure handling and validation:** Test self-approval, duplicate decision and stale revision; no approved plan calls Google mutate.

### 07. Google aggregate feature contract

![AudienceOptimizerAI: Google aggregate feature contract](docs/graphics/google-ads/07-use-case.svg)

**Concept and architecture.** Normalize currency, cost micros, date and segment definitions; use only authorized aggregates.

**How to read it.** The rows separate source inputs from proposed normalization and analysis outputs. Components: Ads cost reports; GA4 conversions; BigQuery segment features; Stable segment mapping; Normalized feature snapshot; Optimizer.

**Step-by-step workflow:** Read compatible campaign-level spend/conversion metrics, GA4 aggregates and approved segment features; normalize cost micros, currency, window and attribution definitions.

**How to adapt the current repository:** Add a separate read-only adapter and feature contract; explicitly map segment IDs, do not use campaign audience reports as individual membership data.

**Outputs, failure handling and validation:** Validate data grain, missing features, currency and snapshot completeness; reconcile totals before graph import.

### 08. Objective sensitivity

![AudienceOptimizerAI: Objective sensitivity](docs/graphics/google-ads/08-cloud-deployment.svg)

**Concept and architecture.** Compare separately configured objective profiles on identical input; no claimed actual uplift.

**How to read it.** Compare the distinct criteria or scenarios; cells are not numerical measurements. Components: Reach-first weights; ROAS-first weights; Retention-first weights; Budget-constrained plan; Fatigue-constrained plan; Review tradeoffs.

**Step-by-step workflow:** Hold data fixed and rerun with alternative objective weights; compare allocation, modeled reach, cost and constraint slack.

**How to adapt the current repository:** Reuse optimizer configuration and stress test interface; expose a structured sensitivity report with separate assumptions per plan.

**Outputs, failure handling and validation:** Check budget conservation and deterministic tie-break; avoid claiming observed ROAS improvement.

### 09. Overlap-aware decision example

![AudienceOptimizerAI: Overlap-aware decision example](docs/graphics/google-ads/09-domain-controls.svg)

**Concept and architecture.** Shared reach informs plan feasibility; the proposal is reviewed independently.

**How to read it.** Nodes represent domain entities; links are proposed dependencies or associations. Components: Proposed allocation; Segment A; Segment B; Shared reach; Budget cap; Approved plan.

**Step-by-step workflow:** Use two synthetic segments with known overlap, budget cap and fatigue constraint. Calculate adjusted reach and select a feasible plan, then submit review.

**How to adapt the current repository:** Map proposed Google campaign references into segment metadata; retain existing simulation-only export and independent review.

**Outputs, failure handling and validation:** Confirm shared reach is not counted twice; show evidence IDs and constraint slack instead of an activation recommendation.

### 10. Optimizer regression suite

![AudienceOptimizerAI: Optimizer regression suite](docs/graphics/google-ads/10-domain-validation.svg)

**Concept and architecture.** Check objective recomputation and independent approval integrity.

**How to read it.** Read the sequence from left to right; each stage preserves the relevant evidence or state. Components: Exact small fixture; Budget conservation; Overlap monotonicity; Invalid policy test; Replay approved plan.

**Step-by-step workflow:** Test small exact examples, monotonic overlap constraints, invalid policies, deterministic scoring and review conflicts.

**How to adapt the current repository:** Extend existing optimizer fixtures with mocked Ads reports, schema drift cases and normalization checks.

**Outputs, failure handling and validation:** Record constraint pass rate, score replay and approval integrity; define numeric tolerances and abstain on unsupported features.

