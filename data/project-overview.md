# Agentic CI/CD Orchestrator

The project builds a small framework that watches a Git repository and triggers a CI/CD pipeline. It uses a language model to decide which steps to run and to spot unusual failures. The system talks to Jenkins for builds and to Kubernetes for deployments. The result is a clear, automated flow that a developer can start with a single commit.

Problem: Manual CI/CD pipelines are slow and can miss subtle errors. Teams also spend time writing scripts to connect tools.
Solution: Create an autonomous agent that reads Git events, plans the pipeline, runs Jenkins jobs, and deploys to Kubernetes while checking for anomalies with an LLM.
Users: Software engineers and DevOps teams who need fast, reliable releases.
