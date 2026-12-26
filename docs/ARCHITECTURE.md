# Architecture - Agentic CI/CD Orchestrator

## Components

```mermaid
flowchart LR
  U(["User / client"]) --> A["app: FastAPI API + web UI"]
  A --> G["Guardrails"]
  A --> DB[("PostgreSQL + pgvector")]
  A --> L["LLM endpoint (OpenAI-compatible)"]
  P["Prometheus"] -- scrapes /metrics --> A
  GR["Grafana"] --> P
```

- **app** (FastAPI): `/ask`, `/documents`, `/health`, `/metrics` and the web UI. Stateless, so Swarm can run several replicas.
- **Guardrails** (`app/guardrails.py`): input length and prompt-injection checks before the model; grounding and empty-answer checks after it.
- **Retriever** (`app/retrieval.py`): stores passages with a 256-dimension embedding in PostgreSQL + pgvector (or in memory for tests). The built-in hashing embedder needs no external service; swap in a real embedding model for production quality.
- **LLM client** (`app/llm.py`): any OpenAI-compatible chat endpoint.
- **Monitoring**: Prometheus scrapes `/metrics`; Grafana ships with a dashboard for request rate, latency and refusals.

## Request flow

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

## Request sequence

```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant G as Guardrails
  participant R as Retriever (pgvector)
  participant L as LLM
  U->>A: POST /ask {question}
  A->>G: check_input()
  alt unsafe or out of scope
    G-->>A: refuse
    A-->>U: refusal (logged)
  else allowed
    A->>R: search(question, k)
    R-->>A: top-k passages
    A->>L: system prompt + passages + question
    L-->>A: draft answer
    A->>G: check_output()
    A-->>U: answer + sources
  end
```

## Kubernetes

The proposal mentions Kubernetes. The Swarm stack maps directly: each service becomes a Deployment (app with 2 replicas and a readiness probe on /health), the database a StatefulSet with a PersistentVolumeClaim, Swarm secrets become Kubernetes Secrets, and Prometheus scrapes the app Service. Start with Swarm, then convert with Helm when the cluster is ready.

---
Copyright (c) 2026 Kayode Okosi.
