# Solti Native SDKs Reference

Solti maintains typed native SDKs for Python, TypeScript, and Go. Each SDK mirrors the platform REST API structure, handling authentication, pagination, request retry logic, and workload status streaming.

## Supported Languages and Use Cases

| Language | Package | Installation | Best For | Documentation |
| --- | --- | --- | --- | --- |
| Python | `solti-sdk` | `pip install solti-sdk` | Data science workflows, ML training, Python batch jobs, and automation scripts. | [Python SDK Guide](https://docs.solti.run/docs/client-tools/python-sdk) |
| TypeScript | `@solti/sdk` | `npm i @solti/sdk` | Node.js web applications, Next.js backends, Edge runtimes, and TypeScript microservices. | [TypeScript SDK Guide](https://docs.solti.run/docs/client-tools/typescript-sdk) |
| Go | `github.com/trysolti/solti-sdk-go` | `go get github.com/trysolti/solti-sdk-go` | High-throughput services, platform CLI extensions, daemon workers, and systems engineering. | [Go SDK Guide](https://docs.solti.run/docs/client-tools/go-sdk) |

## Client Initialization Examples

All SDKs authenticate with `SOLTI_API_KEY` and target a specific `SOLTI_PROJECT_ID`.

### Python

```python
from solti import SoltiClient

client = SoltiClient(
    api_key="solti_key_...",
    project_id="proj-..."
)

job = client.jobs.create(
    image="python:3.13-slim",
    command=["python", "-c", "print('Hello from SDK')"],
)
client.jobs.wait_until_complete(job.id)
```

### TypeScript

```typescript
import { SoltiClient } from "@solti/sdk";

const client = new SoltiClient({
  apiKey: process.env.SOLTI_API_KEY,
  projectId: process.env.SOLTI_PROJECT_ID,
});

const job = await client.jobs.create({
  image: "node:22-alpine",
  command: ["node", "-e", "console.log('Hello from TS')"],
});
```

### Go

```go
package main

import (
	"context"
	"os"

	"github.com/trysolti/solti-sdk-go/solti"
)

func main() {
	ctx := context.Background()
	client, err := solti.NewClient(
		solti.WithAPIKey(os.Getenv("SOLTI_API_KEY")),
		solti.WithProjectID(os.Getenv("SOLTI_PROJECT_ID")),
	)
	if err != nil {
		panic(err)
	}

	job, err := client.Jobs.Create(ctx, solti.JobCreateRequest{
		Image:   "golang:1.24-alpine",
		Command: []string{"go", "version"},
	})
	if err != nil {
		panic(err)
	}
	_ = job
}
```

## API Surface Resource Hierarchy

Every SDK provides structured sub-clients:

- `.jobs`: Workload submission, inspection, cancellation, and execution polling.
- `.workflows`: DAG submission, status tracking, node inspection, and cancellation.
- `.cronjobs`: Recurring schedule creation, status inspection, updates, and deletion.
- `.connections`: Cloud credential connection lifecycle across AWS, GCP, Azure, R2, and GitHub.
- `.resources`: First-party storage and container registry management.

## Reference Documentation Links

- SDK Manual: https://docs.solti.run/docs/client-tools/sdks
- Python SDK Reference: https://docs.solti.run/docs/client-tools/python-sdk
- TypeScript SDK Reference: https://docs.solti.run/docs/client-tools/typescript-sdk
- Go SDK Reference: https://docs.solti.run/docs/client-tools/go-sdk
- REST API Reference: https://api.docs.solti.run
