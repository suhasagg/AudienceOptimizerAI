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

## Meta / Facebook engineering — repository-specific visual gallery

**Meta ad-set allocation and aggregate reach planning.** Reuse existing graph-backed deterministic optimizer, policy branch, scenario evaluator and approval ledger. Add scoped ad-set/placement features and explicit objective parameters; export analysis, not budget writes.

All diagrams are independent proposed adaptations, not live Meta integrations, internal Meta architecture, official affiliation or measured outcomes. Verify API version, app review, permissions and platform terms before implementation.

### 01. Ad-set allocation architecture

![AudienceOptimizerAI: Ad-set allocation architecture](docs/graphics/meta-facebook/01-ad-set-allocation-architecture.svg)

**Concept and step-by-step workflow:** Pin candidate ad sets, retrieve permitted segment overlap and apply policy independently, join feasible inputs, optimize and stress-test.

**Diagram reading guide:** Planning brief → Overlap retrieval; Planning brief → Policy and fatigue; Overlap retrieval → Deterministic optimizer; Policy and fatigue → Deterministic optimizer; Deterministic optimizer → Scenario review. Arrows denote proposed dependencies or processing order, not proof of causal effects.

**How to adapt the current repository:** Reuse existing graph retrieval and policy branches; add Meta account/ad-set IDs and normalized spend inputs to state.

**Expected outputs, failure handling and validation:** Reject missing overlap assumptions and infeasible constraints; no automatic delivery changes.

### 02. Shared reach relationship graph

![AudienceOptimizerAI: Shared reach relationship graph](docs/graphics/meta-facebook/02-shared-reach-relationship-graph.svg)

**Concept and step-by-step workflow:** Model shared approved cohort reach and allocation constraints across ad sets; distinguish reported reach from actual membership.

**Diagram reading guide:** Allocation plan → Ad set A; Allocation plan → Ad set B; Ad set A → Shared cohort; Ad set B → Shared cohort; Allocation plan → Placement group; Allocation plan → Budget cap. Arrows denote proposed dependencies or processing order, not proof of causal effects.

**How to adapt the current repository:** Extend Neo4j-capable graph with ad-set references and overlap provenance from authorized aggregates.

**Expected outputs, failure handling and validation:** Validate overlap bounds; do not add unique reach across placements naively.

### 03. Objective tradeoff matrix

![AudienceOptimizerAI: Objective tradeoff matrix](docs/graphics/meta-facebook/03-objective-tradeoff-matrix.svg)

**Concept and step-by-step workflow:** Score feasible candidates using explicit weights; treat purpose and budget as hard constraints before objective ranking.

**Diagram reading guide:** Independent evaluation dimensions: Reach proxy; Conversion value proxy; Spend penalty; Frequency cap; Risk constraint; Budget slack. No measured values are implied.

**How to adapt the current repository:** Reuse deterministic objective and constraint model; map Meta action values and spend with explicit attribution definitions.

**Expected outputs, failure handling and validation:** Verify score recomputation; no claim of full Pareto frontier or proprietary Meta optimization.

### 04. Placement plan feasibility

![AudienceOptimizerAI: Placement plan feasibility](docs/graphics/meta-facebook/04-placement-plan-feasibility.svg)

**Concept and step-by-step workflow:** Filter denied channels/segments, validate spend cap and overlap correction, rank eligible allocations deterministically.

**Diagram reading guide:** Candidate ad sets → Purpose check → Spend cap → Overlap correction → Score feasible plan. Arrows denote proposed dependencies or processing order, not proof of causal effects.

**How to adapt the current repository:** Reuse existing optimizer/policy specialist; add proposed placement-specific bounds and campaign-budget mode metadata.

**Expected outputs, failure handling and validation:** Return no feasible plan instead of relaxing consent or spend restrictions.

### 05. Frequency and response stress test

![AudienceOptimizerAI: Frequency and response stress test](docs/graphics/meta-facebook/05-frequency-and-response-stress-test.svg)

**Concept and step-by-step workflow:** Replay plan under explicit fatigue, response and overlap perturbations, measure constraint slack and downside of modeled objective.

**Diagram reading guide:** Chosen plan → High frequency; Chosen plan → Lower response; Chosen plan → Overlap uncertainty; High frequency → Reviewed downside; Lower response → Reviewed downside; Overlap uncertainty → Reviewed downside. Arrows denote proposed dependencies or processing order, not proof of causal effects.

**How to adapt the current repository:** Reuse stress-test evaluator; add Meta placement scenario ranges tied to source revision.

**Expected outputs, failure handling and validation:** Test fragile plan and zero perturbation; observed frequency is not causal proof of fatigue.

### 06. Meta feature normalization

![AudienceOptimizerAI: Meta feature normalization](docs/graphics/meta-facebook/06-meta-feature-normalization.svg)

**Concept and step-by-step workflow:** Read allowed spend/action metrics and compatible placement breakdowns; reconcile currency, dates, attribution settings and approved cohort mappings.

**Diagram reading guide:** Ad-set Insights → Placement aggregates → Approved cohort features → Normalize metric grain → Pinned optimizer inputs. Arrows denote proposed dependencies or processing order, not proof of causal effects.

**How to adapt the current repository:** Add separate read-only adapter and typed aggregate feature contract before existing graph import.

**Expected outputs, failure handling and validation:** Reject stale, incompatible or incomplete report; no inference of individual membership.

### 07. Independent allocation review

![AudienceOptimizerAI: Independent allocation review](docs/graphics/meta-facebook/07-independent-allocation-review.svg)

**Concept and step-by-step workflow:** Persist exact candidate allocation and evidence digest, check current revision and independent reviewer, record decision without external effect.

**Diagram reading guide:** Plan generated → Metrics replayed → Pending review → Approve or reject → Simulation export. Arrows denote proposed dependencies or processing order, not proof of causal effects.

**How to adapt the current repository:** Reuse approval ledger and export boundary; attach Meta ad-set identifiers to manual plan proposal.

**Expected outputs, failure handling and validation:** Stale or self-approved plan fails; no Ads mutation even after approval.

### 08. Allocation regression cases

![AudienceOptimizerAI: Allocation regression cases](docs/graphics/meta-facebook/08-allocation-regression-cases.svg)

**Concept and step-by-step workflow:** Build small exact fixtures and mocked Meta reports, compare optimizer scores and constraints, replay approved plan.

**Diagram reading guide:** Independent evaluation dimensions: Budget conservation; Overlap bounds; Feasible solution; Weight sensitivity; Policy refusal; Approval conflict. No measured values are implied.

**How to adapt the current repository:** Extend existing tests and deterministic tie-break checks; separate retrieval quality from optimization accuracy.

**Expected outputs, failure handling and validation:** No actual conversion lift or bid performance claim; require controlled validation.

Official references: [Meta Marketing API](https://developers.facebook.com/docs/marketing-api/) · [Insights API](https://developers.facebook.com/docs/marketing-api/insights/) · [Graph API](https://developers.facebook.com/docs/graph-api/overview/).

## Microsoft / Azure engineering — repository-specific visual gallery

**Microsoft Advertising allocation and Customer Insights segment feasibility.** Reuse graph-backed deterministic optimizer, policy specialist, stress tests and independent approval ledger. Add approved aggregate reporting features and segment mappings; no actual campaign activation.

Independent proposed adaptations; no claim of live Microsoft integration, internal architecture, certification or measured results.

### 01. Ad-group allocation planning

![AudienceOptimizerAI: Ad-group allocation planning](docs/graphics/microsoft-azure/01-ad-group-allocation-planning.svg)

**Concept and step-by-step workflow:** Pin candidates and objective weights, retrieve approved overlap evidence and evaluate policy independently, join feasible inputs, optimize and stress-test.

**Diagram reading guide:** Business objective → Segment overlap retrieval; Business objective → Budget and consent policy; Segment overlap retrieval → Deterministic optimizer; Budget and consent policy → Deterministic optimizer; Deterministic optimizer → Stress test. Arrows describe proposed processing/dependencies, with branching semantics explained above.

**How to adapt the current repository:** Reuse existing graph retrieval and optimization workflow; add source-qualified ad-group, campaign and Customer Insights segment references to typed state.

**Expected outputs, failure handling and validation:** Missing overlap or denied scope prevents plan; no proprietary bidding algorithm assumed.

### 02. Shared reach and eligibility graph

![AudienceOptimizerAI: Shared reach and eligibility graph](docs/graphics/microsoft-azure/02-shared-reach-and-eligibility-graph.svg)

**Concept and step-by-step workflow:** Use explicit authorized shared-reach estimates to avoid double-counting and enforce hard constraints before scoring. Segment definition or campaign report totals alone cannot recover overlap.

**Diagram reading guide:** Allocation plan → Segment A; Allocation plan → Segment B; Segment A → Shared reach evidence; Segment B → Shared reach evidence; Shared reach evidence → Budget and purpose constraints. Arrows describe proposed processing/dependencies, with branching semantics explained above.

**How to adapt the current repository:** Extend existing Neo4j-capable graph with temporal overlap evidence and segment provenance; keep actual membership outside advertising metadata.

**Expected outputs, failure handling and validation:** Validate overlap bounds and missing assumptions; deny unsupported cross-tenant mapping.

### 03. Multi-objective score pipeline

![AudienceOptimizerAI: Multi-objective score pipeline](docs/graphics/microsoft-azure/03-multi-objective-score-pipeline.svg)

**Concept and step-by-step workflow:** Compute weighted objective from explicit source-defined proxies and penalties after hard consent and budget checks. Compare feasible plans, not guaranteed global optimum.

**Diagram reading guide:** Eligible candidate → Revenue proxy; Eligible candidate → Reach proxy; Eligible candidate → Cost and fatigue penalties; Revenue proxy → Deterministic score; Reach proxy → Deterministic score; Cost and fatigue penalties → Deterministic score. Arrows describe proposed processing/dependencies, with branching semantics explained above.

**How to adapt the current repository:** Reuse deterministic scoring and configuration; normalize Microsoft spend, conversion and value definitions with explicit attribution settings.

**Expected outputs, failure handling and validation:** Test score recomputation, zero denominator and deterministic tie-break; no measured ROAS uplift.

### 04. Advertising feature import

![AudienceOptimizerAI: Advertising feature import](docs/graphics/microsoft-azure/04-advertising-feature-import.svg)

**Concept and step-by-step workflow:** Retrieve allowed campaign/ad-group performance and goals, normalize currency, dates, metric definitions and mapping to approved segments, pin revision.

**Diagram reading guide:** Reporting API snapshot → Goal and currency validation; Goal and currency validation → Segment map; Segment map → Feature revision; Feature revision → Optimizer inputs. Arrows describe proposed processing/dependencies, with branching semantics explained above.

**How to adapt the current repository:** Implement read-only Microsoft Advertising adapter and staged feature contract before graph import; retain existing Adobe/Google/Meta context.

**Expected outputs, failure handling and validation:** Reject partial report and mismatched grain; no raw member data.

### 05. Stress-test and independent review

![AudienceOptimizerAI: Stress-test and independent review](docs/graphics/microsoft-azure/05-stress-test-and-independent-review.svg)

**Concept and step-by-step workflow:** Perturb explicit assumptions using same pinned plan, compare constraint slack and objective degradation, bind independent approval to exact reviewed payload.

**Diagram reading guide:** Selected allocation → Lower response scenario; Selected allocation → Overlap uncertainty scenario; Lower response scenario → Review feasibility; Overlap uncertainty scenario → Review feasibility; Review feasibility → Manual export. Arrows describe proposed processing/dependencies, with branching semantics explained above.

**How to adapt the current repository:** Reuse stress evaluator and approval ledger; add Microsoft campaign/ad-group IDs to analysis-only export.

**Expected outputs, failure handling and validation:** Fragile plan flagged or rejected; no live budget update even on approval.

### 06. Optimization regression suite

![AudienceOptimizerAI: Optimization regression suite](docs/graphics/microsoft-azure/06-optimization-regression-suite.svg)

**Concept and step-by-step workflow:** Compare deterministic optimizer with known small fixtures, test hard constraints and role/revision checks, replay output with mocked Microsoft features.

**Diagram reading guide:** Small exhaustive fixture → Budget conservation; Small exhaustive fixture → Consent and overlap; Small exhaustive fixture → Objective replay; Budget conservation → Approval integrity; Consent and overlap → Approval integrity; Objective replay → Approval integrity. Arrows describe proposed processing/dependencies, with branching semantics explained above.

**How to adapt the current repository:** Extend existing tests for source freshness, attribution compatibility and infeasible candidate set.

**Expected outputs, failure handling and validation:** No actual optimization gain or integration certification; report only tested results.

References: [Microsoft Advertising report types](https://learn.microsoft.com/en-us/advertising/guides/report-types) · [Customer Insights](https://learn.microsoft.com/en-us/dynamics365/customer-insights/) · [Universal Event Tracking](https://learn.microsoft.com/en-us/advertising/guides/universal-event-tracking).

## Amazon / AWS engineering — repository-specific visual gallery

Deterministic graph-backed allocation, policy, stress evaluation and approval ledger adapted to Amazon Ads.

Independent proposed adaptations; no live access, internal Amazon architecture, production certification or measured outcomes. Confirm permissions, API version, data terms and marketplace before implementation.

### 01. Sponsored allocation feasibility

![AudienceOptimizerAI: Sponsored allocation feasibility](docs/graphics/amazon-aws/01-sponsored-allocation-feasibility.svg)

**Concept and step-by-step workflow:** Retrieve eligible reach and hard constraints separately before ranking feasible allocations.

**Diagram reading guide:** Planning brief → Aggregate reach; Planning brief → Budget and inventory; Aggregate reach → Optimizer; Budget and inventory → Optimizer; Optimizer → Scenario review. Arrows denote proposed dependencies, not causal proof.

**How to adapt the current repository:** Extend typed state with campaign type, profile and independently supplied inventory caps.

**Expected outputs, failure handling and validation:** Missing overlap or denied scope blocks plan.

### 02. Shared reach correction

![AudienceOptimizerAI: Shared reach correction](docs/graphics/amazon-aws/02-shared-reach-correction.svg)

**Concept and step-by-step workflow:** Use explicit overlap estimate, validate bounds, avoid double counting.

**Diagram reading guide:** Campaign A → Permitted AMC overlap; Campaign B → Permitted AMC overlap; Permitted AMC overlap → Corrected reach; Corrected reach → Objective input. Arrows denote proposed dependencies, not causal proof.

**How to adapt the current repository:** Add aggregate overlap edge with query and suppression metadata to graph backend.

**Expected outputs, failure handling and validation:** Separate totals cannot establish intersection.

### 03. Retail contribution score

![AudienceOptimizerAI: Retail contribution score](docs/graphics/amazon-aws/03-retail-contribution-score.svg)

**Concept and step-by-step workflow:** Compute weighted objective only after hard constraints; attributed sales are not incremental profit.

**Diagram reading guide:** Feasible candidate → Sales proxy; Feasible candidate → Margin and returns; Feasible candidate → Spend penalty; Sales proxy → Deterministic score; Margin and returns → Deterministic score; Spend penalty → Deterministic score. Arrows denote proposed dependencies, not causal proof.

**How to adapt the current repository:** Extend existing score input with normalized currency and explicit margin assumptions.

**Expected outputs, failure handling and validation:** Replay score and caps; no guaranteed ROAS.

### 04. Ads feature staging

![AudienceOptimizerAI: Ads feature staging](docs/graphics/amazon-aws/04-ads-feature-staging.svg)

**Concept and step-by-step workflow:** Normalize compatible reports and map ASIN/campaign identifiers before promotion.

**Diagram reading guide:** Authorized report → Attribution validation; Attribution validation → Marketplace mapping; Marketplace mapping → Feature revision; Feature revision → Solver inputs. Arrows denote proposed dependencies, not causal proof.

**How to adapt the current repository:** Add read-only Ads adapter before existing graph import; preserve source digest.

**Expected outputs, failure handling and validation:** Reject partial reports and incompatible grain.

### 05. Robustness fan-out

![AudienceOptimizerAI: Robustness fan-out](docs/graphics/amazon-aws/05-robustness-fan-out.svg)

**Concept and step-by-step workflow:** Stress-test explicit assumptions, report feasibility and modeled downside without relaxing policy.

**Diagram reading guide:** Pinned allocation → Lower response; Pinned allocation → Higher overlap; Pinned allocation → Availability reduction; Lower response → Reviewed downside; Higher overlap → Reviewed downside; Availability reduction → Reviewed downside. Arrows denote proposed dependencies, not causal proof.

**How to adapt the current repository:** Reuse scenario evaluator and plan digest; add retail-specific assumption fixtures.

**Expected outputs, failure handling and validation:** Return no feasible plan on hard failure.

### 06. Independent allocation approval

![AudienceOptimizerAI: Independent allocation approval](docs/graphics/amazon-aws/06-independent-allocation-approval.svg)

**Concept and step-by-step workflow:** Bind independent review to exact plan and input revision; export only manual proposal.

**Diagram reading guide:** Optimized plan → Numerical replay; Numerical replay → Role and revision; Role and revision → Approval record; Approval record → Manual export. Arrows denote proposed dependencies, not causal proof.

**How to adapt the current repository:** Reuse durable approval ledger, add Amazon campaign references without write capability.

**Expected outputs, failure handling and validation:** Reject self-approval, stale revision and replay.

References: [Amazon Ads API](https://advertising.amazon.com/about-api) · [Amazon Marketing Cloud](https://advertising.amazon.com/solutions/products/amazon-marketing-cloud).

## Netflix engineering — repository-specific visual gallery

**Streaming inventory planning and constrained promotional allocation.** Reuse deterministic graph optimizer, policy branch, stress tests and independent review ledger. Proposed inventory and objectives are fictional; no ad-serving integration.

Independent proposed adaptations inspired by public engineering writing; no private Netflix access, deployed integration, certification or measured results. Examples use fictional or appropriately licensed data.

### 01. Streaming ad inventory allocation

![AudienceOptimizerAI: Streaming ad inventory allocation](docs/graphics/netflix/01-streaming-ad-inventory-allocation.svg)

**Concept and step-by-step architecture:** Define candidate allocations for hypothetical streaming slots, retrieve allowed aggregate capacity and enforce hard frequency/budget constraints before scoring.

**Diagram reading guide:** Planning brief → Eligible impression capacity; Planning brief → Frequency and budget policy; Eligible impression capacity → Deterministic optimizer; Frequency and budget policy → Deterministic optimizer; Deterministic optimizer → Reviewed plan. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Extend optimizer inputs with slot inventory, market and device-independent aggregates. Define inventory units and capacity constraints before solving.

**Expected outputs, failure handling and validation:** Missing reach or incompatible units blocks plan; no proprietary ad delivery logic.

### 02. Shared reach correction

![AudienceOptimizerAI: Shared reach correction](docs/graphics/netflix/02-shared-reach-correction.svg)

**Concept and step-by-step architecture:** Use explicit approved aggregate overlap estimate, validate intersection bounds, correct reach rather than add campaign reach blindly.

**Diagram reading guide:** Campaign A → Approved overlap estimate; Campaign B → Approved overlap estimate; Approved overlap estimate → Corrected reach proxy; Corrected reach proxy → Objective input. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Reuse graph overlap feature and typed evidence; add suppression metadata and scenario range for uncertain overlap.

**Expected outputs, failure handling and validation:** Separate totals cannot establish overlap; abstain or use explicit bounded assumption.

### 03. Member-experience objective

![AudienceOptimizerAI: Member-experience objective](docs/graphics/netflix/03-member-experience-objective.svg)

**Concept and step-by-step architecture:** Rank feasible options using explicit weights; reserve hard ad-load and eligibility constraints outside objective tradeoff. Revenue proxy is not realized revenue.

**Diagram reading guide:** Feasible allocation → Revenue proxy; Feasible allocation → Reach proxy; Feasible allocation → Ad-load penalty; Revenue proxy → Weighted score; Reach proxy → Weighted score; Ad-load penalty → Weighted score. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Reuse deterministic score model; introduce synthetic impression price and experience penalty assumptions, with source and units.

**Expected outputs, failure handling and validation:** Test exact score, zero denominator and deterministic tie-break; no claim of actual revenue optimization.

### 04. Pacing feature snapshot

![AudienceOptimizerAI: Pacing feature snapshot](docs/graphics/netflix/04-pacing-feature-snapshot.svg)

**Concept and step-by-step architecture:** Normalize allowed aggregate events to compatible window, campaign and break definitions; validate capacity and pacing metrics before promoting immutable snapshot.

**Diagram reading guide:** Fictional delivery aggregates → Normalize break and time; Normalize break and time → Validate frequency metric; Validate frequency metric → Pin capacity revision; Pin capacity revision → Optimizer inputs. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Add synthetic event report adapter and typed aggregation contract before existing graph importer; do not reconstruct viewer-level frequency from totals.

**Expected outputs, failure handling and validation:** Reject incomplete event windows and incompatible grain; no private Netflix data.

### 05. Live-break robustness test

![AudienceOptimizerAI: Live-break robustness test](docs/graphics/netflix/05-live-break-robustness-test.svg)

**Concept and step-by-step architecture:** Stress-test the same allocation under explicit live-event and fill assumptions, report capacity slack and modeled downside without relaxing hard constraints.

**Diagram reading guide:** Pinned plan → Concurrent demand surge; Pinned plan → Lower fill assumption; Pinned plan → Higher exposure uncertainty; Concurrent demand surge → Feasibility review; Lower fill assumption → Feasibility review; Higher exposure uncertainty → Feasibility review. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Reuse stress evaluator with new streaming inventory fixtures, pin scenario versions and expected unit conversion.

**Expected outputs, failure handling and validation:** No feasible plan if cap fails; no live ad scheduling.

### 06. Manual decision and replay

![AudienceOptimizerAI: Manual decision and replay](docs/graphics/netflix/06-manual-decision-and-replay.svg)

**Concept and step-by-step architecture:** Replay objective and hard constraints, bind reviewer to exact plan digest and source revision, record decision without external effects.

**Diagram reading guide:** Optimized proposal → Recompute constraints; Recompute constraints → Independent reviewer; Independent reviewer → Exact revision approval; Exact revision approval → Manual export. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Reuse approval ledger, simulation-only export and audit model; add fictional campaign/slot identifiers.

**Expected outputs, failure handling and validation:** Reject stale revision, self-approval and replay; no Netflix integration or measured lift.

Public inspiration: [Netflix Technology Blog](https://netflixtechblog.com/behind-the-scenes-building-a-robust-ads-event-processing-pipeline-e4e86caf9249). The diagrams are independent application proposals, not a reproduction of Netflix's architecture.
