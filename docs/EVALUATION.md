# Evaluation - Agentic CI/CD Orchestrator

`eval/questions.jsonl` holds questions with the expected behaviour (`answer` or `refuse`). `make eval` runs them against the API and reports the pass rate and latency.

## Success targets from the proposal

- [ ] Pipeline runs from commit to deployment without manual steps.,- [ ] Anomaly detector flags at least one simulated failure during testing.,- [ ] Prometheus dashboards show steady success rates and low latency.

## Adding cases

Add one JSON object per line: `{"question": "...", "expect": "answer"}` or `{"question": "...", "expect": "refuse"}`. Keep at least 20 cases, including ones the assistant must refuse.

---
Copyright (c) 2026 Kayode Okosi.
