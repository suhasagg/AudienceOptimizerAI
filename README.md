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

Existing multi-objective segment optimizer, graph retrieval and independent approval. The following ten diagrams are independent design proposals, not claims of implemented Google connectors or measured performance. Conceptual data inputs: Google Ads campaign reports, GA4 aggregate outcomes, BigQuery segment features.

### 01. Optimization pipeline

![AudienceOptimizerAI: Optimization pipeline](docs/graphics/google-ads/01-system-architecture.svg)

**What this graphic shows:** The deterministic optimizer consumes synthetic aggregate segment features and explicit objective weights. The proposed Google adapter supplies authorized inputs, not direct control of auctions.

**Reading the diagram:** Business weights → segment graph snapshot → policy constraints → solve allocation → review plan. The flow represents proposed processing or decision dependencies, not external API execution.

### 02. Segment overlap graph

![AudienceOptimizerAI: Segment overlap graph](docs/graphics/google-ads/02-knowledge-graph.svg)

**What this graphic shows:** Overlap edges constrain deduplicated reach estimates. Evidence and policy nodes explain why a segment is included or excluded.

**Reading the diagram:** Allocation plan · Segment · Overlap edge · Evidence fact · Objective · Consent policy. Links are conceptual associations; use the accompanying text for direction and semantics.

### 03. Solver agent coordination

![AudienceOptimizerAI: Solver agent coordination](docs/graphics/google-ads/03-agent-workflow.svg)

**What this graphic shows:** Join graph and policy outputs before solving. A numeric optimizer rather than LLM text enforces budget and overlap constraints; the evaluator recomputes results.

**Reading the diagram:** Request → graph specialist / parallel alternative: policy specialist → constrained solver → evaluator → independent review. The flow represents proposed processing or decision dependencies, not external API execution.

### 04. Objective tradeoff surface

![AudienceOptimizerAI: Objective tradeoff surface](docs/graphics/google-ads/04-data-pipeline.svg)

**What this graphic shows:** Model the tradeoff among reach, cost, contribution and fatigue; report feasible alternatives, not a guaranteed global business optimum.

**Reading the diagram:** Reach objective · Contribution objective · Fatigue penalty · Spend limit · Risk constraint. Links are conceptual associations; use the accompanying text for direction and semantics.

### 05. Allocation feasibility checks

![AudienceOptimizerAI: Allocation feasibility checks](docs/graphics/google-ads/05-governance.svg)

**What this graphic shows:** Recompute budget and policy limits on candidate allocations. Reject violations before generating optional grounded explanations.

**Reading the diagram:** Proposed spend → budget cap → overlap adjustment → risk/consent → feasible plan. The flow represents proposed processing or decision dependencies, not external API execution.

### 06. Independent approval ledger

![AudienceOptimizerAI: Independent approval ledger](docs/graphics/google-ads/06-evaluation.svg)

**What this graphic shows:** Bind the reviewer decision to the exact plan and graph revision. Approval only exports a simulation plan; no Google Ads write endpoint is introduced.

**Reading the diagram:** Plan hash → evidence revision → reviewer identity → approve or reject → simulation export. The flow represents proposed processing or decision dependencies, not external API execution.

### 07. Audience allocation example

![AudienceOptimizerAI: Audience allocation example](docs/graphics/google-ads/07-use-case.svg)

**What this graphic shows:** Illustrative allocation balances reach and contribution while respecting shared audience membership assumptions. It does not claim a realized increase in conversions.

**Reading the diagram:** High-intent segment → shared loyalty segment → deduplicate reach → allocate limited budget → compare alternatives. The flow represents proposed processing or decision dependencies, not external API execution.

### 08. Google segment data contracts

![AudienceOptimizerAI: Google segment data contracts](docs/graphics/google-ads/08-cloud-deployment.svg)

**What this graphic shows:** The proposed integration maps segment-level aggregate measures where supported; absent overlap data must be explicitly modeled or treated as unknown.

**Reading the diagram:** Campaign aggregate → feature normalization → overlap evidence → optimizer graph → plan export. The flow represents proposed processing or decision dependencies, not external API execution.

### 09. Optimization failure modes

![AudienceOptimizerAI: Optimization failure modes](docs/graphics/google-ads/09-domain-controls.svg)

**What this graphic shows:** Infeasible or unverifiable plans must abstain. Record conflicting constraints, stale revisions and unknown inputs rather than silently relaxing safety limits.

**Reading the diagram:** Infeasible budget · Missing overlap · Stale evidence · Conflicting objective · Denied consent. Links are conceptual associations; use the accompanying text for direction and semantics.

### 10. Solver evaluation plan

![AudienceOptimizerAI: Solver evaluation plan](docs/graphics/google-ads/10-domain-validation.svg)

**What this graphic shows:** Measure objective recomputation and constraint satisfaction under synthetic sensitivity cases. No empirical Google Ads optimization performance is claimed.

**Reading the diagram:** Known feasible fixture → constraint replay → perturb weights → stress-test overlap → release gate. The flow represents proposed processing or decision dependencies, not external API execution.
