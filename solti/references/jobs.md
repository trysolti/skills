# Solti Jobs Reference

Solti jobs run asynchronous containerized workloads on dedicated virtual machines with one-to-one workload isolation. Workloads can run serverless on Solti-managed infrastructure or in user-connected cloud accounts via Bring Your Own Cloud.

## Workload Specification Fields

Workloads are declared in YAML or JSON files, or supplied through CLI flags.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `image` | string | Yes | Container image from public registries or connected private registries. |
| `name` | string | No | Explicit job name. Must be unique within the project. |
| `namePrefix` | string | No | Prefix for generating a unique job name with a random suffix. |
| `command` | array of strings | No | Container command override. |
| `args` | array of strings | No | Container command arguments. |
| `env` | map of strings | No | Environment variables passed to the container. |
| `volumes` | map of objects | No | Storage volume mounts keyed by volume name. |
| `resources` | object | No | Hardware allocation: `cpu`, `memory`, `storage`, and optional `gpu`. |
| `timeout` | string | No | Maximum run duration before cancellation, such as `1h30m`. Omitted means unlimited. |
| `runAfter` | string | No | RFC 3339 timestamp delaying execution until that time passes. |
| `maxRetries` | integer | No | Maximum container retries on non-zero exit code. |
| `tags` | list of strings | No | Tags for filtering and grouping jobs. |
| `labels` | map of strings | No | Metadata key-value pairs attached to the workload. |
| `cloud` | string or list | No | Cloud constraint: `aws`, `gcp`, or `azure`. |
| `region` | string or list | No | Target region constraint. |

### Minimal Job Spec Example

```yaml
namePrefix: batch-job-
image: python:3.13-slim
command: ["python", "-c"]
args: ["print('Processing complete')"]
resources:
  cpu: 1
  memory: "4Gi"
tags:
  - batch
```

If resources are omitted, Solti assigns the default allocation of 1 CPU and 4Gi memory.

## Instance Classes and Sizing

Solti maps requested resources to standard instance classes:

| Class | Weight | Memory Range | Serverless Free-Tier Availability |
| --- | --- | --- | --- |
| XS | 0.25 | Up to 1 GiB | Available |
| S | 0.5 | Up to 2 GiB | Available |
| M | 1.0 | Up to 4 GiB | Available, e2-medium equivalent cap on free serverless tier |
| L | 2.0 | Up to 8 GiB or higher | Requires BYOC or paid plan |

On Solti-managed serverless pools, free-tier accounts are capped at instance class M. Workloads requiring class L or higher must run under BYOC routing with a connected cloud account.

## Serverless versus BYOC Billing Shape

Solti meters workload usage in platform credits at the Rev 3 rates (Change 124, decision P-1). Billing rules differ by project routing mode:

- **Serverless mode**: Billed per run-minute at a fixed per-class rate — XS **0.015**, S **0.02**, M **0.035**, L **0.055** credits/minute. Queued time is never billed.
- **BYOC mode**: Billed once per queued job upon completion — a flat **0.25 credit** per job, class-independent, regardless of execution duration.

### Zero-Credit Gating

When organization credit balance drops to zero:

- New job submissions and cronjob triggers are rejected with `insufficient_credits`.
- Running serverless jobs are terminated because compute is funded by Solti.
- Running BYOC jobs are never terminated and finish normally on the user cloud account.

## CLI Commands for Jobs

```bash
# Submit a job from spec file
solti job run -f job.yaml

# Submit a quick inline command
solti job run --image python:3.13-slim -- python -c "print('Quick run')"

# List jobs with optional filters
solti job list --tag batch

# Stream status until completion
solti job status <job_id_or_name> --watch

# Cancel an active or queued job
solti job cancel <job_id_or_name>
```
