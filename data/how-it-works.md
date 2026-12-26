# How it works

Step 1: Developer pushes code. A commit is sent to the Git repository.
Step 2: Git webhook triggers. The orchestrator receives a webhook event.
Step 3: Agent decides pipeline. A language model evaluates the change and selects build, test, and deploy steps.
Step 4: Jenkins runs jobs. The selected build and test jobs are started in Jenkins.
Step 5: Kubernetes deploys. If tests pass, the agent asks Kubernetes to roll out the new version.
Step 6: Monitoring reports. Prometheus records success, failures and any LLM‑detected anomalies.

Tools: Python, Git, Jenkins, Kubernetes, LangGraph, Docker, Prometheus.
