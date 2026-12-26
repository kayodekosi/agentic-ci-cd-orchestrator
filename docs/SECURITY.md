# Security - Agentic CI/CD Orchestrator

- Secrets never live in the repository: `.env` is git-ignored locally and Swarm secrets are used in production.
- `POST /documents` is off unless `DOCS_TOKEN` is set, and then needs that token.
- Prompt-injection patterns and over-long inputs are refused before the model is called; refusals are counted and logged without the raw text.
- With `STRICT_GROUNDING=true` the assistant refuses when nothing relevant was retrieved, instead of guessing.
- The container runs as a non-root user; the database is reachable only on the internal overlay network.

## Risks named in the proposal

- LLM may mis‑classify a normal log as an anomaly; add a confidence threshold and human review fallback.,- Webhook security could be compromised; use secret tokens and validate signatures.,- Resource usage may spike during many concurrent builds; monitor CPU/GPU usage and set limits.

---
Copyright (c) 2026 Kayode Okosi.
