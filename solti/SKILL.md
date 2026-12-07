---
name: solti
description: Operate anything on the Solti platform from the CLI: submit and monitor jobs, schedule cron jobs and workflows, retrieve logs and metrics, provision first-party storages and registries, connect cloud accounts for BYOC via WIF. Also onboards from zero to first workload. Use for any Solti task outside onboarding-specific asks.
---

# Solti Platform Skill

Operate asynchronous workloads, cron schedules, workflows, and platform resources from the Solti CLI.

## Prerequisites

- Signed up on the Solti Platform at https://dash.solti.run
- Headless fallback: set `SOLTI_API_KEY` and `SOLTI_PROJECT_ID` to skip interactive login.

## CLI Bootstrap

Check `solti --version`. If missing, install via any distribution channel:

```bash
brew install trysolti/tap/solti     # Homebrew (macOS/Linux)
npm install -g @solti/cli           # npm (Node.js >= 20)
pip install solti-cli               # PyPI (Python wrapper for the same CLI)
```

## Authentication

- Interactive OAuth login: run `solti account login` and verify with `solti account show`.
- Headless execution: export `SOLTI_API_KEY` and `SOLTI_PROJECT_ID` in the environment.

## Core Flows

### Submit a Job
Serverless by default: workloads run on Solti-managed VMs with no cloud connections needed.

```yaml
namePrefix: quick-job-
image: python:3.13-slim
command: ["python", "-c"]
args: ["print('Hello from Solti')"]
resources:
  cpu: 1
  memory: "4Gi"
```

Submit spec or command: `solti job run -f job.yaml` or `solti job run --image alpine:latest -- echo hi`.

### Monitor and Logs
- Stream lifecycle status: `solti job status <name> --watch`
- Stream container logs: `solti job logs <name> --follow`
- Inspect hardware metrics: `solti job metrics <name>`

### Cron Jobs and Workflows
- Schedule a recurring job: `solti cronjob create --name hourly --schedule "0 * * * *" --image alpine:latest -- date`
- Submit a multi-step DAG pipeline: `solti workflow submit workflow.yaml`
- Inspect workflow runs: `solti workflow get <name>` or `solti cronjob workflows <name>`

### First-Party Storage and Registry
Provision zero-egress Cloudflare R2 resources directly on the platform:
- Create storage: `solti resources storage create --name datasets`
- Mount storage into a job: `solti job run --volume datasets:/mnt/data -f job.yaml`
- Create container registry: `solti resources registry create --name app-images`

### Connect Cloud Accounts for BYOC
Connect AWS, GCP, or Azure via Workload Identity Federation without sharing cloud secrets:
- Create OIDC trust in your cloud provider pointing to issuer `https://api.solti.run`.
- Register the federated connection via `POST /1/connections`.
- Activate BYOC compute routing: `solti project update <project_id> --routing-mode byoc`.

## Deeper References

- [Onboarding](references/onboarding.md) — complete zero to first workload bootstrap path.
- [Jobs Reference](references/jobs.md) — workload specification fields, instance classes, and billing rules.
- [Cron and Workflows](references/cron.md) — cron schedules and native DAG pipelines.
- [Storage and Registry](references/storage-registry.md) — first-party R2 storage and OCI registry operations.
- [BYOC and WIF](references/byoc-wif.md) — provider trust setup and BYOC routing activation.
- [Observability](references/observability.md) — status watching, log streaming, and metric inspection.
- [SDKs](references/sdks.md) — TypeScript, Python, and Go client libraries.

## Documentation

- Documentation portal: https://docs.solti.run
- API reference: https://api.docs.solti.run
