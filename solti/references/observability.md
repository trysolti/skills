# Solti Observability Reference

Solti provides monitoring, real-time status streaming, container log streaming, and hardware metrics for executed workloads.

## Serverless Observability

Workloads running on Solti-managed infrastructure stream output directly to the platform:

- **Retention window**: Serverless logs and metrics are retained for 28 days before automatic deletion.
- **Log normalization**: Container logs wrapped in fluent-bit or docker-json envelopes are normalized to plain timestamped lines.
- **Resource metrics**: High-frequency CPU utilization percentages and memory consumption in megabytes are captured throughout job execution.
- **Queue transparency**: Jobs waiting for resources report structured wait reasons, such as waiting for platform capacity, rather than failing silently.

## Observability CLI Verbs

```bash
# Watch status transitions until the job reaches terminal state
solti job status <job_id_or_name> --watch

# Print all available logs
solti job logs <job_id_or_name>

# Follow live log output until job termination
solti job logs <job_id_or_name> --follow

# Paginate stored logs with sequence start and limit
solti job logs <job_id_or_name> --from-seq 1 --limit 50

# Output raw JSON log entries
solti job logs <job_id_or_name> --json

# Display CPU and memory metric series table
solti job metrics <job_id_or_name>

# Output raw JSON metric data points
solti job metrics <job_id_or_name> --json
```

## REST API Observability Endpoints

All endpoints require project authentication via Bearer token or `X-Solti-API-Key` and `X-Solti-Project-Id` headers.

### Get Job Logs

```http
GET /1/jobs/{job_id_or_name}/logs?from_seq=1&limit=50
```

Response payload contains sequence numbers, RFC 3339 timestamps, and raw text lines.

### Get Job Metrics

```http
GET /1/jobs/{job_id_or_name}/metrics
```

Response payload contains time-series arrays with data points specifying timestamp, `cpuPercent`, and `memBytes`.

## BYOC Observability

When workloads run in BYOC mode on user cloud infrastructure, container output lands directly in the native cloud provider logging service:

- AWS EC2 jobs stream to AWS CloudWatch Logs.
- GCP jobs stream to Google Cloud Logging.
- Azure jobs stream to Azure Monitor and Log Analytics.

The Solti dashboard and CLI display direct console links to jump into the corresponding cloud provider log viewers.
