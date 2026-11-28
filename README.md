# FSSAI Label Compliance Agent

**A multi-agent RAG service that checks a packaged-food label against India's FSSAI regulations before it goes to print.**
For every requirement it returns a finding backed by a verbatim quote from the regulation, with the regulation and
clause, and routes the label to `clear-for-print`, `revise-and-recheck` or `regulatory-review`.
**It never approves a label; a regulatory affairs professional decides.**

![The web client: a label is entered on the left; the six-stage pipeline and the three possible outcomes on the right](docs/screenshots/01-new-check.png)

| | |
|---|---|
| **What it checks** | Food Safety and Standards (Labelling & Display) Regulations 2020 and (Advertising & Claims) Regulations 2018, the official consolidated texts |
| **Agents** | Classifier → Researcher (tool-using loop) → Verifier, wrapped in deterministic guardrails and a rule-based router (LangGraph) |
| **Platform** | FastAPI · Redis + RQ workers · PostgreSQL run store · FAISS + BM25 hybrid retrieval · OpenAI-compatible LLM gateway with retries, fallback and a circuit breaker |
| **Observability** | OpenTelemetry → Jaeger traces · Prometheus + Grafana (service, agents, cost, quality) · per-step cost and token accounting |
| **Web client** | React + TypeScript + Vite, served by nginx |
| **Course** | Mini Project 10, UE24AM342AA5 ML System Design & AgentOps, Dept of CSE (AI & ML), PES University |

## Why this is hard

The two regulations never refer to each other. A pack that says *"Source of protein"* is governed by a condition in
the Claims regulation, while the question an analyst naturally asks points at the Labelling regulation. A single
similarity search over the label's wording rarely finds the clause that decides the answer. So the Researcher
follows the claim across both regulations with its own tools, and the Verifier refuses any finding whose quote does
not resolve, word for word, to a passage retrieved in that run.

## Results

All numbers come from runs recorded in this repository; the sources are linked.

| What | Result | Source |
|---|---|---|
| Retrieval, 28 hand-labelled queries | **recall@5 = 1.000, MRR = 0.823** with hybrid + claim hints, vs 0.857 / 0.736 for dense-only | [report §3](docs/report/REPORT.md#3-retrieval-and-performance) |
| Grounding, real LLM (8 eval scenarios) | Groundedness **1.000**, hallucination rate **0.000**, unsafe-clear rate **0.000**: every cited quote is a verbatim span of a retrieved passage | [report §4](docs/report/REPORT.md#4-verification-and-evaluation) |
| Latency SLO (declared before measuring: p95 ≤ 60 s at 5 concurrent runs) | **Met: p95 30 s** on one worker, 0 % failed; `--scale worker=3` gives ≈3× throughput (0.21 → 0.63 runs/s) | [load-test results](infra/loadtest/results/README.md) |
| Cost | **$0.26 per 100 runs** at Groq list prices for `gpt-oss-120b`; the Researcher's drafting step is the largest driver (56 %) | [report §1](docs/report/REPORT.md#1-problem-architecture-and-platform) |

The evaluation is small (8 real-LLM scenarios per variant, limited by a free-tier token budget), and the report
states its limits rather than hiding them.

## Screenshots

These come from the full stack running locally with a real LLM (Groq) and the FAISS + BM25 retriever.

**A label that passes: 9 requirements checked, each with the exact regulation text it rests on**

![clear-for-print with nine met findings and their FSS-LD-2020 clause citations](docs/screenshots/02-clear-for-print-findings.png)

**The trace of that run: every step, tool call, prompt version, latency, token count and cost**

![Run trace: per-agent table of steps, tool calls, LLM calls, latency, tokens and cost, then the 18 steps in order](docs/screenshots/03-run-trace.png)

| A missing FSSAI licence number → `revise-and-recheck` | Review queue for escalated labels |
|---|---|
| ![revise-and-recheck: 1 unmet, 8 met](docs/screenshots/04-revise-and-recheck.png) | ![Review queue listing labels routed to regulatory review](docs/screenshots/05-review-queue.png) |
| **Grafana: cost per run and cost by LLM step** | **Grafana: service level, API and availability** |
| ![Grafana cost dashboard](docs/screenshots/06-grafana-cost.png) | ![Grafana service overview dashboard](docs/screenshots/07-grafana-service-overview.png) |

## How it works

```mermaid
flowchart LR
    W[Web client] -->|POST /v1/runs| API[FastAPI<br/>ingestion gate]
    API -->|422 + quarantine id| W
    API -->|202 run id| Q[(Redis queue)]
    Q --> WK
    subgraph WK [Worker × N: LangGraph pipeline]
      direction LR
      G1[Guardrails<br/>screen input] --> C[Classifier] --> R[Researcher<br/>tool loop] --> V[Verifier] --> RT[Router] --> G2[Guardrails<br/>filter output]
      V -->|retry + hint| R
    end
    R <-->|corpus_search<br/>clause_lookup| IX[(FAISS + BM25<br/>FSSAI corpus)]
    WK --> PG[(PostgreSQL<br/>runs + steps)]
    WK --> LLM[LLM gateway<br/>retries · fallback · breaker · cost]
    W -->|poll| API
```

1. **Gate.** The API validates the request against the [data contract](docs/data-contract.md). A malformed
   request gets `422` with field-level errors and a quarantine id, and no run is created. Rate limits apply per client.
2. **Queue.** An accepted request is saved as `queued` and the API answers `202` at once. Workers pick it up, so a slow
   check never holds the page, and workers scale with `--scale worker=N`.
3. **Agents.** Guardrails screen the input. The **Classifier** finds the product category and the claims. The
   **Researcher** chooses its own tool calls (`corpus_search`, `clause_lookup`, `request_field_lookup`) to draft one
   finding per requirement. The **Verifier** checks that every quote resolves verbatim to a retrieved passage and
   sends the Researcher back with a hint if not ([agent topology](docs/agent-topology.md)).
4. **Route.** A deterministic router picks the recommendation from the verified findings
   ([routing rules](docs/decisions/201-vihaan-routing-rules.md)). The output filter blocks approval wording and can
   never upgrade a route.
5. **Trace.** Every step is stored with its passages, prompt version, latency, tokens and cost, and exported as
   OpenTelemetry spans across the API and the worker.

Design decisions, each with the options rejected: [docs/decisions/](docs/decisions/README.md). Architecture and deployment
boundaries: [docs/architecture.md](docs/architecture.md). Security (OWASP API Top 10 mapping): [docs/security.md](docs/security.md).

## Run it locally

**You need:** Git, and Docker Desktop with Compose v2.20+ and at least 8 GB of memory for Docker
(Windows with WSL 2, macOS or Linux). Python 3.11+ is needed only for the helper scripts, which use the standard library alone.

```bash
git clone https://github.com/VismayHS/FSSAI_Label_Compliance_Agent.git
cd FSSAI_Label_Compliance_Agent
cp .env.example .env              # Windows PowerShell: Copy-Item .env.example .env
docker compose up -d --build      # first build ~5-10 min; later starts take seconds
python tools/scripts/smoke.py     # readiness, one run to completion, one rejected request
```

Open **http://localhost:8080**, press **Check the example label**, and open the run's **Trace** tab.

With `.env` copied unchanged, every agent runs on built-in **fakes**, so the regulation text is marked
`[PLACEHOLDER, NOT REAL REGULATION TEXT]`. To run the real system, set these in `.env` and run `docker compose up -d`:

| To use | Set in `.env` |
|---|---|
| A real LLM (any OpenAI-compatible endpoint, e.g. Groq's free tier) | `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`, and `IMPL_LLM=fssai_llm_gateway.client:GatewayLLMClient`. Set `LLM_PRICE_*_PER_1K` for real costs. |
| Real retrieval over the FSSAI regulations | `EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2` and `IMPL_RETRIEVER=fssai_retrieval.faiss_retriever:FaissRetriever`. The `indexer` service builds the index on the next `up`. |
| Tracing in Jaeger | `OTEL_EXPORTER_OTLP_ENDPOINT=http://jaeger:4318` |
| API keys | `python tools/scripts/make_api_key.py <client-id>` prints a key and the `API_KEYS` entry (only its SHA-256 goes in `.env`) |

Credentials, endpoints and model ids live only in `.env`, which git ignores; `python tools/scripts/audit_secrets.py` checks the repo.

### What runs where

| Service | URL |
|---|---|
| Web client | http://localhost:8080 |
| API + interactive OpenAPI docs | http://localhost:8000/docs |
| Grafana dashboards (service, agents, cost, quality) | http://localhost:3000 |
| Prometheus (targets, SLO alerts) | http://localhost:9090 |
| Jaeger traces | http://localhost:16686 |
| Stub LLM (load tests, breaker demo) | http://localhost:8081 |

Port taken? Change `API_HOST_PORT`, `WEB_HOST_PORT`, `GRAFANA_HOST_PORT`, `PROMETHEUS_HOST_PORT`,
`JAEGER_UI_HOST_PORT` or `STUB_LLM_HOST_PORT` in `.env`.

## Using it

### In the web client

- **New check:** fill in the label as printed (product, category, claims, front-of-pack text, ingredients,
  allergens, nutrition panel, pack size), or switch to **JSON**. **Load the example** fills in the course's §4.1
  "Source of protein" test case.
- **Result:** the recommendation and the reason, then one finding per requirement (met, unmet or cannot determine)
  with the regulation, clause and quoted text. **Save findings as PDF** prints a clean report.
- **Trace:** latency, queue wait, tokens and cost per agent, the prompt versions used, every step in order, and a link
  to the run's spans in Jaeger.
- **Recent runs**, **Review queue** (labels the system escalated, for a reviewer to check citation by citation),
  **How it works**, and **API docs**.

### Over HTTP

```bash
curl -s -X POST http://localhost:8000/v1/runs -H "Content-Type: application/json" -H "X-Client-Id: me" \
     -d @infra/loadtest/payloads/protein-claim-low.json      # 202 {run_id, status_url, trace_url}
curl -s http://localhost:8000/v1/runs/<run_id>              # poll until completed or failed
curl -s http://localhost:8000/v1/runs/<run_id>/trace        # every step, passage, prompt, latency, cost
```

With API keys on, add `-H "X-API-Key: <key>"`. The full contract is at `/docs` and in
[docs/contexts/LLM_Context.md §7](docs/contexts/LLM_Context.md).

### Demos and checks

| What | Command (or `make <target>` on macOS/Linux) |
|---|---|
| Smoke test | `python tools/scripts/smoke.py` · `make smoke` |
| Fresh clone → up → smoke, isolated from your running stack | `python tools/scripts/clean_clone_test.py` · `make clean-clone` |
| Circuit breaker opens, fails fast, recovers | `docker compose exec worker python -m fssai_llm_gateway.demo` · `make demo-breaker` |
| Scale the workers | `docker compose up -d --scale worker=3` |
| Load test against the declared SLO | [infra/loadtest/results/README.md](infra/loadtest/results/README.md) |
| Cost per 100 runs and the largest driver | `python tools/scripts/cost_report.py` · `make cost` |
| Evaluation set (groundedness, faithfulness, hallucination, routing) | [packages/eval/README.md](packages/eval/README.md) |
| Every package's tests | `python tools/scripts/test_all.py` (in the dev `.venv`) · `make test` |
| No secrets in the repo | `python tools/scripts/audit_secrets.py` · `make audit` |
| Logs · status · stop | `docker compose logs -f` · `docker compose ps` · `docker compose down` |

### Troubleshooting

- **`indexer` exited 1:** `EMBEDDING_MODEL` is empty or the model could not download. The rest of the stack still runs
  on the fake retriever; set it and run `docker compose up -d` again.
- **`/readyz` says not ready:** `docker compose ps` shows the unhealthy dependency; then `docker compose logs <service>`.
- **A table changed:** Postgres creates tables only on a new volume. `docker compose down -v` recreates it (and deletes stored runs).
- **`env file .env not found`:** run the `cp .env.example .env` step first.
- More in the [runbook](docs/runbook.md).

## Repository map

```text
apps/        api (FastAPI) · worker (queue consumer, --scale worker=N) · web (React client) · stub_llm
packages/    one Python package per component, each with its own tests:
             contracts (schemas, interfaces, fakes) · agents · prompts · guardrails · ingest · retrieval
             gate · verification · llm_gateway · run_store · observability · eval
infra/       compose fragments · postgres init · Prometheus rules + Grafana dashboards · Locust load test + SLO
data/corpus/ the two FSSAI regulations (PDFs), provenance, claim-trigger map, retrieval eval queries
docs/        architecture · agent topology · data contract · decisions · incidents · runbook · security · report
tools/       setup, smoke, clean-clone test, tests, secrets audit, cost report, report builder
```

Each folder has a README saying what is in it and who owns it.

## Team

| Member | Workstream |
|---|---|
| Nishkal | Knowledge & Performance: corpus, retrieval, caching, observability, SLO and load testing |
| Namith | Agent Reasoning: LangGraph agents, prompts, guardrails, agent metrics |
| Vihaan | Trust & Evaluation: data contract and validation, verifier agent, routing, evaluation, feedback |
| Vismay | Platform & Integration: API, queue, workers, LLM gateway, Docker Compose, tracing, web client |

### Contributing

Everyone works on their own branch (`nishkal`, `namith`, `vihaan`, `vismay`); `main` changes only through pull
requests that pass CI. To set up: `python tools/scripts/setup_dev.py <your-name>` (switches to your branch, turns on
the git hooks, creates `.venv`, runs the tests, creates `.env`). Read [CONTRIBUTING.md](CONTRIBUTING.md) before your
first commit, then [docs/contexts/LLM_Context.md](docs/contexts/LLM_Context.md) and your own `docs/contexts/<Name>.md`.

Without Docker, the API also runs alone on the fakes (no Redis or Postgres):

```bash
.venv/Scripts/python -m uvicorn app.main:create_app --factory --env-file .env --port 8000   # macOS/Linux: .venv/bin/python
npm --prefix apps/web ci && npm --prefix apps/web run dev                                    # http://localhost:5173
```

## Documentation

[Project report](docs/report/REPORT.md) · [architecture](docs/architecture.md) · [agent topology](docs/agent-topology.md) ·
[data contract](docs/data-contract.md) · [decision records](docs/decisions/README.md) · [incident log](docs/incidents/) ·
[runbook](docs/runbook.md) · [security](docs/security.md) · [demo script](docs/demo-script.md) · [`.env.example`](.env.example)
