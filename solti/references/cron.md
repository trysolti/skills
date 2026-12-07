# Solti Cron and Workflows Reference

Solti provides scheduled execution and multi-step pipeline orchestration without managing external schedulers or orchestrator clusters. Schedulers evaluate cron expressions in UTC.

## Cronjobs

A cronjob triggers scheduled execution on a recurring cadence. Each cronjob spawns either a single job definition or a full workflow definition. Exactly one target definition must be provided.

### CLI Commands for Cronjobs

```bash
# Create a cronjob running an inline image on a schedule
solti cronjob create --name hourly-cleanup --schedule "0 * * * *" \
  --image alpine:latest -- sh -c "echo running cleanup"

# Create a cronjob from a declarative JOB file (--file takes a job template)
solti cronjob create --name nightly-cleanup --schedule "0 2 * * *" --file cleanup-job.yaml

# List configured cronjobs
solti cronjob list

# Show cronjob configuration and last run details
solti cronjob show nightly-etl

# List workflow runs spawned by a specific cronjob
solti cronjob workflows nightly-etl

# Update cron schedule without recreating the cronjob
solti cronjob update nightly-cleanup --schedule "0 3 * * *"

# Delete a cronjob
solti cronjob delete nightly-cleanup
```

> **Workflow cronjobs**: the CLI's `cronjob create --file` takes a single-job
> template. To schedule a multi-step workflow on a cron, create the cronjob with
> `workflow_definition` through the REST API or the dashboard's Cron Workflows
> page; the CLI's `cronjob workflows <name>` command then lists its runs.

## Native DAG Workflows

Workflows orchestrate multiple interdependent tasks as a Directed Acyclic Graph. Each node in the DAG is an ordinary Solti workload running on its own dedicated virtual machine with full hardware isolation.

### Workflow Specification Format

Workflows declare a list of templates under `templates`. Each template specifies a node `name`, its `job` definition, optional `dependencies`, and optional fan-out parameters.

```yaml
name: data-pipeline
templates:
  - name: ingest-sales
    job:
      image: python:3.13-slim
      command: ["python", "ingest.py", "--source", "sales"]
      volumes:
        datalake:
          bucket: my-datalake
          mountPath: /mnt/data

  - name: ingest-inventory
    job:
      image: python:3.13-slim
      command: ["python", "ingest.py", "--source", "inventory"]
      volumes:
        datalake:
          bucket: my-datalake
          mountPath: /mnt/data

  - name: aggregate
    dependencies:
      - ingest-sales
      - ingest-inventory
    job:
      image: python:3.13-slim
      command: ["python", "aggregate.py"]
      volumes:
        datalake:
          bucket: my-datalake
          mountPath: /mnt/data
```

### Template Fields and Fan-Out

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | Yes | Node template slug, up to 63 characters. |
| `job` | object | Yes | Standard workload spec without `name`, `namePrefix`, or `runAfter`. |
| `dependencies` | array of strings | No | Upstream template names required before this node provisions. |
| `withItems` | array of strings | No | Static fan-out materializing one node per item. |
| `withSequence` | object | No | Numeric fan-out range with `start`, `end`, and optional `step`. |

Static or numeric fan-out substitutes the literal token `{{item}}` into template command, arguments, environment values, and labels at submission time. Each workflow may materialize up to 50 total node jobs.

### Data Passing Between Nodes

Because each node executes on a separate virtual machine, steps exchange artifacts through mounted storage volumes rather than local disks. Upstream nodes write outputs to a shared volume path and downstream nodes read from that path.

## CLI Commands for Workflows

```bash
# Submit a workflow file
solti workflow submit workflow.yaml

# Inspect workflow status, graph nodes, and per-node costs
solti workflow get data-pipeline

# List recent workflows with optional filters
solti workflow list --status running

# Cancel all non-terminal nodes in a workflow
solti workflow cancel data-pipeline --yes
```
