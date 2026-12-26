# Agentic CI/CD Orchestrator

> An AI‑driven system that runs build, test and deployment automatically.

**Status: proposed project - starter code.** This repository is the foundation of a planned project. The service already runs end to end, but it is an early version: it is not a finished product and claims no users or results.

**Start here: [docs/GUIDE.md](docs/GUIDE.md)** - a step-by-step guide with pictures: run it on your PC, change it, put it online, open its links and monitoring.

## What it does

The project builds a small framework that watches a Git repository and triggers a CI/CD pipeline. It uses a language model to decide which steps to run and to spot unusual failures. The system talks to Jenkins for builds and to Kubernetes for deployments. The result is a clear, automated flow that a developer can start with a single commit.

**Problem.** Manual CI/CD pipelines are slow and can miss subtle errors. Teams also spend time writing scripts to connect tools.

**Solution.** Create an autonomous agent that reads Git events, plans the pipeline, runs Jenkins jobs, and deploys to Kubernetes while checking for anomalies with an LLM.

**Who it is for.** Software engineers and DevOps teams who need fast, reliable releases.

## How a request flows

```mermaid
flowchart TD
  S0["1. Developer pushes code"]
  S0 --> S1
  S1["2. Git webhook triggers"]
  S1 --> S2
  S2["3. Agent decides pipeline"]
  S2 --> S3
  S3["4. Jenkins runs jobs"]
  S3 --> S4
  S4["5. Kubernetes deploys"]
  S4 --> S5
  S5["6. Monitoring reports"]
```

1. **Developer pushes code** - A commit is sent to the Git repository.
2. **Git webhook triggers** - The orchestrator receives a webhook event.
3. **Agent decides pipeline** - A language model evaluates the change and selects build, test, and deploy steps.
4. **Jenkins runs jobs** - The selected build and test jobs are started in Jenkins.
5. **Kubernetes deploys** - If tests pass, the agent asks Kubernetes to roll out the new version.
6. **Monitoring reports** - Prometheus records success, failures and any LLM‑detected anomalies.

## Architecture

```mermaid
flowchart LR
  U(["User / client"]) --> A["app: FastAPI API + web UI"]
  A --> G["Guardrails"]
  A --> DB[("PostgreSQL + pgvector")]
  A --> L["LLM endpoint (OpenAI-compatible)"]
  P["Prometheus"] -- scrapes /metrics --> A
  GR["Grafana"] --> P
```

More detail, including the request sequence: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Quick start (local, Docker Compose)

```bash
cp .env.example .env        # set LLM_BASE_URL, LLM_API_KEY and LLM_MODEL
make up                     # or: docker compose up -d --build
make seed                   # load the sample documents
curl -s localhost:8000/health
curl -s -X POST localhost:8000/ask -H 'content-type: application/json' -d '{"question": "Explain Agentic CI/CD Orchestrator in simple words"}'
```

- Web UI: http://localhost:8000  ·  API docs: http://localhost:8000/docs
- Prometheus: http://localhost:9090  ·  Grafana: http://localhost:3000 (admin / the GRAFANA_PASSWORD in .env)

With no LLM configured the API still runs: `/ask` returns the retrieved passages and says the model is not set up.

## Production (Docker Swarm)

```bash
docker swarm init                       # once, on the manager node
export LLM_API_KEY=... POSTGRES_PASSWORD=... GRAFANA_PASSWORD=...
./scripts/deploy-swarm.sh              # creates the secrets and runs: docker stack deploy -c docker-stack.yml agentic-ci-cd-orchestrator
```

The stack runs 2 API replicas with rolling, start-first updates, keeps passwords in Swarm secrets, and pins the database to a node labelled `db=true`. See [docs/OPERATIONS.md](docs/OPERATIONS.md).

## Free deployment (Docker Swarm + Cloudflare Tunnel)

Run the stack on a free server (Azure free services with Azure PostgreSQL, Oracle Cloud Always Free, or your own laptop) and publish it through a free Cloudflare Tunnel: create the Azure resources with `scripts/azure-create.sh` (or set up any Ubuntu server with `scripts/setup-free-vm.sh`), add the secrets, then run **Actions > deploy**. Step by step: [docs/DEPLOY_FREE.md](docs/DEPLOY_FREE.md).

## Repository layout

```
app/                FastAPI service (API, guardrails, retrieval, search, events, LLM client, metrics)
worker/             event consumer (Valkey stream, consumer group)
app/prompt.txt      system prompt of the assistant
web/index.html      small chat UI served at /
db/init.sql         pgvector schema
ingest/             loads documents into the store
data/               sample documents
eval/               evaluation questions and runner
tests/              unit tests (pytest)
monitoring/         Prometheus config, Grafana datasource and dashboard
docker-compose.yml  local stack
docker-stack.yml    Docker Swarm stack
deploy/             Cloudflare Tunnel stack files (named or quick link)
scripts/            deploy-swarm.sh, azure-create.sh, setup-free-vm.sh, tunnel-url.sh, report-link.sh
.github/workflows/  ci (tests, image for Intel + ARM) and deploy (to your swarm over SSH)
docs/               architecture, build plan, operations, security, evaluation
```

## Build plan

- [ ] **1. Create repo and webhook** - Set up a Git repo and configure a webhook to POST events to a Flask server written in Python. Verify the server receives JSON payloads.
- [ ] **2. Build agent core** - Use LangGraph in Python to define a decision graph. Test each node with sample inputs.
- [ ] **3. Integrate Jenkins API** - Write a Python client that triggers jobs via Jenkins REST API. Check that a dummy job starts on demand.
- [ ] **4. Add Kubernetes deployment** - Use the Kubernetes Python client to apply a Deployment manifest. Confirm pods start after a test trigger.
- [ ] **5. Add LLM anomaly check** - Call a Hugging Face Transformers model (e.g., a small GPT‑2) to scan Jenkins logs for unusual patterns. Verify it returns a flag when a simulated error is injected.
- [ ] **6. Set up observability** - Expose Prometheus metrics from the Flask server and from Jenkins. View them in Grafana to ensure they update on each run.
- [ ] **7. Run end‑to‑end test** - Push a change to Git, watch the whole flow, and confirm the final deployment succeeds and metrics show no anomalies.

## Planned tools

Python · Git · Jenkins · Kubernetes · LangGraph · Docker · Prometheus

## Risks and checks

- LLM may mis‑classify a normal log as an anomaly; add a confidence threshold and human review fallback.,- Webhook security could be compromised; use secret tokens and validate signatures.,- Resource usage may spike during many concurrent builds; monitor CPU/GPU usage and set limits.

## Success targets

- Pipeline runs from commit to deployment without manual steps.,- Anomaly detector flags at least one simulated failure during testing.,- Prometheus dashboards show steady success rates and low latency.

## Try asking

- Explain Agentic CI/CD Orchestrator in simple words,- How would Agentic CI/CD Orchestrator work for the organisation, step by step?,- Which tools would you use to build Agentic CI/CD Orchestrator, and why?,- How would you test that Agentic CI/CD Orchestrator works well?

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `LLM_BASE_URL` | OpenAI-compatible endpoint (vLLM, OpenRouter, OpenAI, Azure OpenAI...) | empty = no LLM |
| `LLM_MODEL` | model name | `gpt-4o-mini` |
| `LLM_API_KEY` | API key (in Swarm: the `llm_api_key` secret) | empty |
| `DATABASE_URL` | PostgreSQL with pgvector | in-memory store if empty |
| `STRICT_GROUNDING` | refuse when nothing relevant is retrieved | `true` |
| `DOCS_TOKEN` | token for `POST /documents` | empty = endpoint off |
| `SEARCH_URL` | OpenSearch / Elasticsearch URI (e.g. Aiven for OpenSearch) for `/search` | empty = vector store |
| `STREAM_URL` | Valkey / Redis URI (e.g. Aiven for Valkey) for events, read by `worker/` | empty = events off |

## Copyright

Copyright (c) 2026 Kayode Okosi. Released under the MIT License (see LICENSE).
