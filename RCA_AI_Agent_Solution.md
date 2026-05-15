# AI Agent for IT Production Incident Root Cause Analysis (RCA)

> Complete solution document: problem explanation, architecture, data strategy, implementation plan, and the optimized master prompt to build a working agentic system.

---

## 1. Title

**AI Agent for IT Production Incident Root Cause Analysis Assistance**

---

## 2. Problem Statement — Explained

When a production system breaks (API down, latency spike, DB errors, pod crash-loop), the on-call engineer is hit with:

- **Log floods** from dozens of microservices (JSON, plaintext, multi-line stack traces).
- **Alert storms** from monitoring tools (Prometheus, Datadog, Splunk, Nagios) — often the same root cause firing 20+ alerts.
- **Metric anomalies** (CPU, memory, latency, error rate, throughput) across many hosts.
- **Pressure from SLAs** — every minute of MTTR (Mean Time To Resolution) costs money and trust.

The engineer must manually correlate these signals across time, services, and tools to answer:
> *"What actually broke first, why, and what should I do right now?"*

This is slow, error-prone, and dependent on tribal knowledge. **The AI Agent's job is to do this correlation + reasoning in seconds and hand the engineer a ranked RCA with confidence and actions.**

### Data Requirements
System logs, alert data, metrics. Sample data: server logs, monitoring alerts. (Synthetic data generated where real data is unavailable.)

### Expected Output
Root cause analysis summary with confidence levels and recommended actions in text format — and, going beyond the ask: structured JSON, evidence timeline, alternative hypotheses, similar past incidents, and a transparent agent trace.

---

## 3. Solution Overview — Agentic RCA Assistant

An **agentic** (not just a chatbot) system that:

1. **Ingests** logs, alerts, metrics continuously.
2. **Detects** an incident (alert trigger or anomaly).
3. **Plans** an investigation (which logs/metrics/services to inspect).
4. **Uses tools** (log search, metric query, topology lookup, runbook retrieval) autonomously.
5. **Reasons** over collected evidence using an LLM.
6. **Outputs** a structured RCA report: probable cause(s), confidence %, evidence trail, recommended actions, and runbook links.

---

## 4. System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    DATA SOURCES (synthetic)                  │
│  Logs (JSON)   │   Alerts (JSON)   │   Metrics (CSV/TSDB)    │
└──────────┬──────────────┬──────────────────┬────────────────┘
           ▼              ▼                  ▼
   ┌──────────────────────────────────────────────┐
   │ Ingestion + Normalization (Pandas / Kafka)   │
   └─────────────────────┬────────────────────────┘
                         ▼
   ┌──────────────────────────────────────────────┐
   │ Vector Store (ChromaDB / FAISS)              │
   │  - log embeddings                            │
   │  - past incidents + runbooks (RAG memory)    │
   └─────────────────────┬────────────────────────┘
                         ▼
   ┌──────────────────────────────────────────────┐
   │     ORCHESTRATOR AGENT  (LangGraph)          │
   │  ┌────────────────────────────────────────┐  │
   │  │ Tools:                                 │  │
   │  │  • search_logs(service, time, regex)   │  │
   │  │  • query_metric(name, host, window)    │  │
   │  │  • get_alerts(time_window)             │  │
   │  │  • get_service_topology(service)       │  │
   │  │  • retrieve_runbook(symptom)           │  │
   │  │  • find_similar_incidents(embedding)   │  │
   │  └────────────────────────────────────────┘  │
   │  Sub-agents: Triage → Hypothesis → Verify →  │
   │              Summarize                       │
   └─────────────────────┬────────────────────────┘
                         ▼
   ┌──────────────────────────────────────────────┐
   │  RCA REPORT (text + JSON)                    │
   │   • Probable root cause + confidence         │
   │   • Evidence timeline                        │
   │   • Recommended actions                      │
   │   • Similar past incidents                   │
   └──────────────────────────────────────────────┘
```

**Tech stack:** Python, LangGraph/LangChain, OpenAI/Azure OpenAI/local Llama, ChromaDB, Pandas, Streamlit (UI), FastAPI (backend).

---

## 5. Data Sources & Synthetic Data Strategy

Since real production data is sensitive, we generate realistic synthetic data covering common incident scenarios.

### 5.1 Data schemas

**Logs (JSON lines)**
```json
{"timestamp":"2026-05-15T10:42:13Z","service":"payment-api","host":"pay-prod-03","level":"ERROR","trace_id":"a1b2","message":"Connection refused: db-primary:5432","latency_ms":null}
```

**Alerts (JSON)**
```json
{"alert_id":"AL-9912","timestamp":"2026-05-15T10:42:30Z","severity":"P1","source":"prometheus","service":"payment-api","rule":"HighErrorRate","value":"82%","threshold":"5%"}
```

**Metrics (CSV)**
```
timestamp,host,service,metric,value
2026-05-15T10:42:00Z,pay-prod-03,payment-api,cpu_pct,94.2
2026-05-15T10:42:00Z,pay-prod-03,payment-api,error_rate,0.82
2026-05-15T10:42:00Z,db-primary,postgres,connections,500
```

**Service topology (JSON)** — who calls whom
```json
{"payment-api":["postgres-db","auth-service","kafka"],"checkout":["payment-api"]}
```

### 5.2 Synthetic incident scenarios

| # | Root cause | Visible symptoms |
|---|---|---|
| 1 | DB connection pool exhausted | `Connection refused`, latency spike, payment errors |
| 2 | Memory leak in service v2.3.1 | OOM kills, pod restarts, 5xx errors |
| 3 | Bad config deploy | 100% errors immediately after deploy timestamp |
| 4 | Disk full on host | Write errors, log rotation failure |
| 5 | Upstream API throttling | 429 responses, retry storm, queue backlog |
| 6 | Network partition between AZ | Timeouts, partial failures |
| 7 | Certificate expiry | TLS handshake errors |
| 8 | Kafka consumer lag | Stale data, downstream timeouts |

### 5.3 Data generation approach (Python)

Use `Faker` + `numpy` + `pandas`:

- Generate **30 days of baseline** logs/metrics (normal noise).
- Inject **incident windows** (e.g., minute 0–15 of an event) where:
  - Root cause logs appear first on one service/host.
  - 30–120 seconds later, downstream services show cascading errors.
  - Metrics shift (CPU↑, error_rate↑, latency↑).
  - Alerts fire in waves.
- Label each incident with ground-truth `incident_id` + `true_root_cause` (used only for evaluation, not exposed to the agent).

---

## 6. Implementation Plan (Phased)

### Phase 1 — Data Foundation
- Define schemas for logs, alerts, metrics, topology.
- Build `generate_synthetic_data.py` producing the 8 scenarios above.
- Store as files: `data/logs.jsonl`, `data/alerts.json`, `data/metrics.csv`, `data/topology.json`.
- Load into Pandas + ChromaDB (embed log messages for semantic search).

### Phase 2 — Tool Layer
Implement deterministic Python functions the agent will call:
- `search_logs(service, start, end, query)`
- `query_metric(metric, host, start, end)` → returns series + simple anomaly flag (z-score).
- `get_alerts(start, end, severity)`
- `get_topology(service)` → upstream/downstream deps.
- `find_similar_incidents(text)` → vector search over historical RCAs.
- `retrieve_runbook(symptom)` → RAG over runbook docs.

### Phase 3 — Agent Orchestration (LangGraph)
Define a state graph with nodes:
1. **Triage** — read triggering alert, identify affected service + time window.
2. **Collect Evidence** — call tools in parallel (logs + metrics + topology).
3. **Hypothesize** — LLM generates 2–4 candidate root causes.
4. **Verify** — for each hypothesis, call targeted tools to confirm/refute.
5. **Score** — assign confidence based on evidence count + similar past incidents.
6. **Recommend** — match runbooks, suggest mitigation steps.
7. **Summarize** — produce final structured report.

### Phase 4 — Output & UX
Streamlit dashboard:
- Live alert feed.
- Click an incident → agent runs → RCA report renders with collapsible evidence.
- "Explain step-by-step" view showing the agent's tool calls (transparency).

### Phase 5 — Evaluation
- Run agent on the 8 labeled scenarios.
- Metrics: **Root-cause accuracy**, **MTTR simulated**, **confidence calibration**, **tool-call efficiency**.

### Phase 6 — Creative Extensions (beyond the ask)
- **Auto-remediation suggestions** with one-click safe actions (restart pod, scale up, rollback).
- **Slack/Teams bot**: agent posts RCA in the incident channel.
- **Continuous learning**: every closed incident's post-mortem feeds back into the vector store.
- **Blast-radius prediction**: from topology, predict which downstream services will break next.
- **Natural language Q&A**: engineer can ask "show me all DB errors in last 10 min on payment-api".
- **Confidence-aware escalation**: low confidence → auto-page senior SRE.

---

## 7. Example RCA Output (what the agent produces)

```
INCIDENT RCA REPORT — INC-2026-05-15-001
Triggered: 2026-05-15 10:42:30 UTC   Severity: P1
Affected: payment-api, checkout

PROBABLE ROOT CAUSE (Confidence: 87%)
  PostgreSQL primary (db-primary) connection pool exhausted.
  First observed: 10:41:55 — "FATAL: too many connections"
  Cascaded to payment-api 38s later → checkout 71s later.

EVIDENCE
  • Logs: 412 "Connection refused: db-primary:5432" on payment-api (10:42:00–10:45:00)
  • Metric: postgres.connections = 500/500 (max) for 6 min
  • Topology: checkout → payment-api → postgres-db
  • Similar past incident: INC-2026-03-02 (same signature, 94% match)

ALTERNATIVE HYPOTHESES
  • Network issue between app tier and DB — Confidence 8% (ruled out: ping OK)
  • Memory leak on payment-api — Confidence 5% (ruled out: heap stable)

RECOMMENDED ACTIONS  (from runbook RB-DB-007)
  1. [IMMEDIATE] Kill idle connections:  SELECT pg_terminate_backend(pid)…
  2. [SHORT-TERM] Increase max_connections from 500 → 800 and reload.
  3. [ROOT-FIX]   Investigate payment-api v4.2.0 deploy (10:30 UTC) — likely
                  connection leak in new retry logic. Consider rollback.
  4. [PREVENT]   Add alert: postgres.connections > 80% for 2m.

NEXT STEPS FOR ON-CALL
  → Page DBA if step 1 doesn't reduce connections in 5 min.
  → Rollback candidate commit: a8f3c91 (payment-api).
```

---

## 8. Suggested Repository Layout

```
rca-agent/
├── data/
│   ├── generate_synthetic_data.py
│   ├── scenarios.yaml
│   ├── logs.jsonl
│   ├── alerts.json
│   ├── metrics.csv
│   ├── topology.json
│   └── runbooks/*.md
├── agent/
│   ├── tools.py
│   ├── graph.py            # LangGraph state machine
│   ├── prompts.py
│   └── rca_schema.py       # Pydantic models for output
├── app/
│   └── streamlit_app.py
├── eval/
│   └── evaluate.py
└── README.md
```

---

## 9. Optimized Master Prompt (to build the working solution)

Copy-paste-ready prompt engineered for an AI coding agent (Copilot / Cursor / Claude Code / GPT-5) to scaffold and deliver an end-to-end RCA Agent.

```
ROLE
You are a Senior Staff SRE + AI Engineer. Build a production-quality, runnable
prototype of an "AI Agent for IT Production Incident Root Cause Analysis (RCA)".
Write clean, typed, well-structured Python. Prefer simplicity over cleverness.
No placeholders, no TODOs — every file must run.

OBJECTIVE
Deliver a working agentic system that:
1. Ingests synthetic logs, alerts, metrics, and service topology.
2. Detects/accepts an incident trigger.
3. Autonomously investigates using tools (log search, metric query, topology
   lookup, similar-incident retrieval, runbook RAG).
4. Produces a structured RCA report with: probable root cause, confidence %,
   ranked alternative hypotheses, evidence timeline, and recommended actions.
5. Exposes a Streamlit UI and a FastAPI endpoint.

TECH STACK (use exactly these)
- Python 3.11+
- LangGraph + LangChain for agent orchestration
- OpenAI-compatible LLM via `langchain_openai` (read OPENAI_API_KEY / OPENAI_BASE_URL from env; default model gpt-4o-mini, overridable via LLM_MODEL env)
- ChromaDB (persistent, local ./chroma) for vector memory
- sentence-transformers (`all-MiniLM-L6-v2`) for embeddings (no API needed)
- Pandas + NumPy for metric/log handling
- Pydantic v2 for schemas
- FastAPI + Uvicorn for API
- Streamlit for UI
- pytest for tests
- Faker for synthetic data

DELIVERABLES (exact repo layout — create every file)
rca-agent/
├── README.md
├── requirements.txt
├── .env.example
├── Makefile
├── data/
│   ├── scenarios.yaml          # 8 labeled incident scenarios
│   ├── runbooks/               # 5+ markdown runbooks
│   └── generated/              # output dir for synthetic data
├── src/rca/
│   ├── __init__.py
│   ├── config.py               # env + paths
│   ├── schemas.py              # Pydantic: LogEvent, Alert, MetricPoint, RCAReport, Hypothesis
│   ├── data_gen.py             # synthetic data generator (CLI)
│   ├── store.py                # load data into pandas + index logs/runbooks into Chroma
│   ├── tools.py                # @tool functions used by the agent
│   ├── prompts.py              # all system/user prompts as constants
│   ├── graph.py                # LangGraph state machine (Triage→Collect→Hypothesize→Verify→Score→Recommend→Summarize)
│   ├── agent.py                # public run_rca(incident_trigger) -> RCAReport
│   ├── api.py                  # FastAPI app: POST /rca, GET /alerts, GET /health
│   └── ui.py                   # Streamlit app
├── tests/
│   ├── test_data_gen.py
│   ├── test_tools.py
│   └── test_agent_e2e.py
└── eval/
    └── evaluate.py             # runs agent on all scenarios, reports accuracy

DATA CONTRACTS (Pydantic v2)
class LogEvent: timestamp(datetime), service(str), host(str), level(Literal["DEBUG","INFO","WARN","ERROR","FATAL"]), trace_id(Optional[str]), message(str)
class Alert: alert_id(str), timestamp(datetime), severity(Literal["P1","P2","P3","P4"]), source(str), service(str), rule(str), value(str), threshold(str)
class MetricPoint: timestamp(datetime), host(str), service(str), metric(str), value(float)
class Hypothesis: cause(str), confidence(float, 0–1), supporting_evidence(list[str]), refuting_evidence(list[str])
class RCAReport: incident_id, triggered_at, affected_services(list[str]), severity, probable_root_cause(Hypothesis), alternatives(list[Hypothesis]), evidence_timeline(list[dict]), recommended_actions(list[str]), similar_past_incidents(list[str]), agent_trace(list[str])

SYNTHETIC DATA REQUIREMENTS
Generate 30 days of baseline (low noise) plus 8 labeled incident windows
covering: (1) DB connection pool exhaustion, (2) memory leak / OOM,
(3) bad config deploy, (4) disk full, (5) upstream API throttling/429 storm,
(6) network partition, (7) TLS cert expiry, (8) Kafka consumer lag.
For each incident: root cause appears first on one host/service, then cascades
30–120s later to downstream services per topology. Metrics shift realistically
(CPU, mem, error_rate, latency, connections, queue_lag). Alerts fire in waves.
Persist as: data/generated/logs.jsonl, alerts.json, metrics.csv, topology.json,
labels.json (ground truth — NEVER read by the agent at runtime, only by eval).

AGENT TOOLS (all deterministic Python, registered as LangChain @tool)
- search_logs(service: str|None, start: iso, end: iso, query: str|None, level: str|None, limit:int=200) -> list[LogEvent]
- query_metric(metric: str, host: str|None, service: str|None, start: iso, end: iso) -> {series:[...], anomaly: bool, zscore: float}
- get_alerts(start: iso, end: iso, severity: str|None) -> list[Alert]
- get_topology(service: str) -> {upstream:[...], downstream:[...]}
- find_similar_incidents(text: str, k:int=3) -> list[{incident_id, summary, score}]
- retrieve_runbook(symptom: str, k:int=2) -> list[{title, content, score}]
Each tool returns JSON-serializable dicts. Add docstrings (the agent reads them).

LANGGRAPH STATE MACHINE
State = {trigger, time_window, affected, evidence, hypotheses, final_report, trace}
Nodes:
1. triage: parse trigger → set affected service + ±10min window.
2. collect_evidence: parallel calls to search_logs, get_alerts, query_metric (key metrics), get_topology.
3. hypothesize: LLM produces 2–4 ranked Hypothesis objects (JSON-mode).
4. verify: for each hypothesis, LLM decides which extra tool calls to run; execute; attach supporting/refuting evidence.
5. score: recompute confidence using evidence counts + similarity to past incidents.
6. recommend: retrieve_runbook on top hypothesis; extract action steps.
7. summarize: emit RCAReport (validated by Pydantic).
Use conditional edges; cap total tool calls at 15 (safety).

PROMPTS
Keep all prompts in prompts.py. Use strict JSON output instructions and few-shot
examples for hypothesize and verify nodes. Always include the agent trace.

UI / API
- FastAPI: POST /rca {alert_id?, service?, timestamp?} → RCAReport JSON.
- Streamlit: left pane lists synthetic alerts; clicking one runs the agent and
  renders the RCA report with collapsible "Evidence", "Agent Trace", and
  "Recommended Actions" sections. Show confidence as a progress bar.

EVALUATION (eval/evaluate.py)
Run agent on all 8 scenarios. Compare predicted root cause vs labels.json using
LLM-as-judge + keyword match. Print a table: scenario, predicted, expected,
confidence, correct(Y/N), tool_calls, latency_s. Report overall accuracy.

QUALITY BARS / ACCEPTANCE CRITERIA
[ ] `pip install -r requirements.txt` succeeds.
[ ] `python -m rca.data_gen` creates data/generated/* in <30s.
[ ] `pytest -q` passes (≥80% coverage on tools.py and schemas.py).
[ ] `uvicorn rca.api:app` serves /health=200 and /rca returns valid RCAReport.
[ ] `streamlit run src/rca/ui.py` loads, lists alerts, runs an RCA end-to-end.
[ ] `python eval/evaluate.py` reports ≥6/8 scenarios correct.
[ ] No hard-coded secrets. All config via .env.
[ ] Every public function typed + docstringed.
[ ] Graceful fallback if OPENAI_API_KEY missing: agent runs in a "rule-based"
    mode using heuristics over evidence (so the demo never breaks).

BUILD SEQUENCE (follow strictly, commit after each step)
Step 1: requirements.txt, config.py, schemas.py, scenarios.yaml, runbooks/.
Step 2: data_gen.py + tests; generate data.
Step 3: store.py (load + index into Chroma).
Step 4: tools.py + tests.
Step 5: prompts.py + graph.py + agent.py.
Step 6: api.py.
Step 7: ui.py.
Step 8: evaluate.py.
Step 9: README.md with quickstart, architecture diagram (ASCII), example output.

OUTPUT FORMAT
For each step: print the step header, then output every new/changed file as a
fenced code block prefixed with the path comment, e.g.:
    ```python
    # src/rca/schemas.py
    ...
    ```
After Step 9, print a "RUN INSTRUCTIONS" block and a sample RCAReport JSON
produced by running the agent on scenario #1 (DB pool exhaustion).

CONSTRAINTS
- Do not invent libraries. Only those in requirements.txt.
- Keep each file < 400 lines; split if needed.
- No network calls except to the configured LLM endpoint.
- Deterministic seeds (seed=42) for data generation.
- Time-zone: UTC everywhere.

BEGIN NOW with Step 1.
```

---

## 10. Why this prompt works (prompt-engineering rationale)

| Technique | Where it's used | Effect |
|---|---|---|
| **Role priming** | "Senior Staff SRE + AI Engineer" | Raises code quality and domain accuracy |
| **Hard deliverable contract** | Explicit repo tree + file list | Prevents skipped files / vague output |
| **Schema-first design** | Pydantic contracts upfront | Forces consistent data shapes across modules |
| **Tool spec before code** | Signatures + return types listed | Agent generates aligned tool + graph code |
| **Phased build sequence** | "Step 1 → Step 9, commit after each" | Reduces hallucination and missing pieces |
| **Acceptance criteria** | Checkbox list with concrete commands | Self-verifiable "done" definition |
| **Graceful degradation clause** | Rule-based fallback if no API key | Guarantees a runnable demo |
| **Output format spec** | Path-commented code blocks | Easy to paste into a repo |
| **Determinism (seed=42, UTC)** | Stated explicitly | Reproducible eval scores |
| **Safety caps** | Max 15 tool calls, no extra libs | Prevents runaway agent loops |

---

## 11. Shorter Variant (one-shot, for small-context models)

```
Build a runnable Python repo `rca-agent` implementing an agentic Root Cause
Analysis assistant for IT incidents. Stack: LangGraph, LangChain, ChromaDB,
sentence-transformers, Pandas, Pydantic v2, FastAPI, Streamlit, pytest, Faker.

Generate synthetic logs/alerts/metrics/topology covering 8 incident scenarios
(DB pool exhaustion, OOM, bad deploy, disk full, 429 storm, network partition,
cert expiry, Kafka lag) with ground-truth labels in labels.json.

Agent tools: search_logs, query_metric, get_alerts, get_topology,
find_similar_incidents, retrieve_runbook. LangGraph nodes:
triage→collect→hypothesize→verify→score→recommend→summarize. Output a
Pydantic `RCAReport` with probable cause, confidence, alternatives, evidence
timeline, recommended actions, and agent trace.

Provide FastAPI (POST /rca) and Streamlit UI. Include pytest tests and an
eval script that scores ≥6/8 scenarios correct. Fallback to rule-based mode
when OPENAI_API_KEY is missing. Deliver every file in full, no TODOs. Begin.
```

---

*End of document.*
