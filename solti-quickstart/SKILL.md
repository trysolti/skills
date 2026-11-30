---
name: solti-quickstart
description: Automates Solti Platform onboarding from a single prompt. Installs the Solti CLI (Homebrew), logs the user in via OAuth, creates the organization and project if missing, sets up compute routing (serverless by default; optional bring-your-own-cloud via WIF connections), and submits a first hello-world workload. Use when the user asks to get started with Solti, set up Solti, connect cloud resources, or submit their first Solti job.
---

# Solti Quickstart

Take the user from "no local setup" to "first workload submitted" in one
session. The user only needs to have signed up on the Solti Platform
(https://dash.solti.run) — everything else (CLI, auth, workspace, compute
routing, first job) is bootstrapped here.

**Serverless by default**: a project with no cloud connections runs jobs on
Solti-managed VMs automatically. Connecting the user's own cloud (BYOC) is
optional and only needed if they explicitly want jobs in their own cloud
account.

## Prerequisites

- The user has signed up on the Solti Platform (web).
- No pre-existing Solti credentials required — this skill bootstraps auth via
  OAuth. (Headless fallback: if `SOLTI_API_KEY` + `SOLTI_PROJECT_ID` are set,
  skip Steps 1–2.)
- Cloud CLIs (`aws`, `gcloud`, `az`) only if the user opts into BYOC in Step 3.

## Execution Flow

### Step 0: CLI Bootstrap
Check `solti --version`. If missing, install via any of the three distribution
channels and re-check:

```bash
brew install trysolti/tap/solti     # Homebrew (macOS/Linux)
npm install -g @solti/cli           # npm (Node.js >= 20)
pip install solti-cli               # PyPI (Python wrapper for the same CLI)
```

`brew` and `npm` always ship the latest release; the PyPI wrapper may lag —
prefer `brew`/`npm` for the newest CLI.

### Step 1: Authentication
- Run `solti account show`.
  - If it succeeds, the user is logged in — proceed.
  - If not, run `solti account login` (opens the browser for sign-in; wait for
    completion).
- If multiple accounts are logged in (`solti account list`), ask which to use.

### Step 2: Workspace Bootstrap
Determine the local machine username (e.g. `whoami`) as `<username>`.

- `solti organization list`:
  - No organization → propose the default name "`<username>`'s Organization"
    (user can override) and run `solti organization create <name>`.
  - One or more → ask which to use (default to the sole organization).
- `solti project list --org <org>`:
  - No projects → propose the default name "`<username>`'s Project" and run
    `solti project create <name> --org <org>` (add `--routing-mode byoc` only
    if the user already said they want their own cloud).
- `solti project use <project_id>` to set the active project.

**Behavioral rules**: Ask before creating anything — but never require the
user to open the dashboard. If an API call returns `429`, wait per
`Retry-After` and retry idempotent reads.

### Step 3: Compute Routing — Serverless (Default) or BYOC

**3a. Ask how to run.** Ask whether the user wants (1) Solti-managed
infrastructure — the default, nothing to connect — or (2) their own cloud
(BYOC: jobs run in their AWS/GCP/Azure account), plus any storage buckets,
container registries, or GitHub repos to connect. If the user wants no cloud
resources, note that jobs will run serverless and skip to Step 4.

**3b. BYOC wiring (only if chosen).** For each cloud (AWS / GCP / Azure),
offer the two auth methods — **WIF (recommended)** and **static (legacy)**.
WIF shares no cloud secrets with Solti: the user registers Solti as an OIDC
trust in their own cloud account, and Solti mints short-lived (10-minute),
job-scoped tokens per run. Default to WIF when their cloud CLI is available.

The CLI's `connection create` predates WIF — register WIF connections with the
API using the OAuth bearer token from the Step 1 login:

```bash
# Resolve the token (re-run after any 401; solti account show refreshes it)
EMAIL=$(jq -r .active_account ~/.solti/active.json)
TOKEN=$(jq -r .access_token ~/.solti/accounts/$EMAIL/auth.json)
```

- **AWS**:
  ```bash
  aws iam create-open-id-connect-provider --url https://api.solti.run \
    --client-id-list solti-job --thumbprint-list <thumbprint-of-api.solti.run-cert>
  aws iam create-role --role-name solti-wif --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{"Effect": "Allow", "Principal": {"Federated": "<oidc-provider-arn>"},
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {"StringEquals": {"api.solti.run:aud": "solti-job"}}}]}'
  # Attach the policies the workloads need (S3, ECR pull, ...)
  curl -X POST https://api.solti.run/1/connections -H "Authorization: Bearer $TOKEN" \
    -H "X-Solti-Project-Id: <project>" -H "Content-Type: application/json" \
    -d '{"name": "<name>", "type": "aws", "auth_method": "wif", "aws_role_arn": "<role-arn>"}'
  ```
- **GCP** (same Bearer + project headers on the curl):
  ```bash
  gcloud iam workload-identity-pools create solti-pool --location=global
  gcloud iam workload-identity-pools providers create-oidc solti-provider \
    --location=global --workload-identity-pool=solti-pool \
    --issuer-uri="https://api.solti.run" \
    --attribute-mapping="google.subject=assertion.sub"
  # Bind the workload identity to a service account, then:
  curl -X POST https://api.solti.run/1/connections ... \
    -d '{"name": "<name>", "type": "gcp", "auth_method": "wif", "gcp_audience": "<pool-provider-audience>", "gcp_service_account_email": "<sa>"}'
  ```
- **Azure** (same Bearer + project headers on the curl):
  ```bash
  az ad app create --display-name solti-wif
  az ad app federated-credential create --id <app-object-id> --parameters \
    '{"name": "solti", "issuer": "https://api.solti.run", "subject": "<org-project-subject>", "audiences": ["api://<client-id>"]}'
  curl -X POST https://api.solti.run/1/connections ... \
    -d '{"name": "<name>", "type": "azure", "auth_method": "wif", "azure_tenant_id": "<tenant>", "azure_client_id": "<app-id>", "azure_subscription_id": "<sub-for-vm-provisioning>", "azure_storage_account": "<for-storage-mounts>"}'
  ```

**Static (legacy) fallback** — when the user prefers pasted credentials or a
type has no federation (R2 and docker registries are static-only by design):

- **AWS**: `solti connection create --name <name> --type aws --access-key <key> --secret-key <secret>`
- **GCP**: `solti connection create --name <name> --type gcp --project-id <project> --keyfile <key.json>`
- **R2** (storage-only — never creates VM pools): `solti connection create --name <name> --type r2 --access-key <access-key-id> --secret-key <secret-access-key> --account <cloudflare-account-id>`

**GitHub (optional)** — for private GitHub repos / GHCR images:

- **GitHub App (recommended; no stored token)**:
  ```bash
  curl -X POST https://api.solti.run/1/connections/githubapp/install-url \
    -H "Authorization: Bearer $TOKEN" -H "X-Solti-Project-Id: <project>" \
    -H "Content-Type: application/json" -d '{"name": "<name>"}'
  ```
  Open the returned `install_url` in the browser; installing the read-only
  "Solti WIF" GitHub App completes the connection automatically (the callback
  creates it — Solti then mints short-lived installation tokens per job).
- **Legacy PAT**: `solti connection create --name <name> --type github --token <pat>`

Verify connections with `solti connection list`.

**3c. Activate BYOC routing.** A project routes serverless until told
otherwise. After wiring a compute connection, run
`solti project update <project_id> --routing-mode byoc` (a BYOC project
without a usable compute connection falls back to serverless).

**3d. Default VM pools (BYOC only).** If the user did not provide specific
resources in 3a, ask whether to create default VM pools (default: **yes**) for
each cloud provider whose CLI is available and authenticated (AWS EC2 / GCP
Compute Engine / Azure Virtual Machines). A VM pool is created through its
provider connection — one implicit pool per connection scope (AWS account /
GCP project / Azure subscription). Verify afterwards with
`solti resource list --type vm-pools`.

### Step 4: Generate Starter Job Configuration (`job.yaml`)

```yaml
name: hello-solti-quickstart
image: python:3.13-slim
command: ["python", "-c"]
args: ["print('Hello from Solti Quickstart!')"]
resources:
  cpu: 0.25
  memory: "1Gi"
tags:
  - quickstart
  - hello-world
```

### Step 5: Submit Workload

```bash
solti job run -f job.yaml
solti job status <name> --watch   # streams until a terminal state
```

If the job fails, inspect `solti job logs <name>` and
`solti job metrics <name>` before retrying.

### Finishing
End with a short summary: account, organization, project, routing mode,
connections and VM pools (if any), job id/name, and the dashboard URL
(`https://dash.solti.run/project/<project-id>`).

## Reference

- Documentation: https://docs.solti.run
- Getting Started: https://docs.solti.run/docs/getting-started/quickstart
- API reference: https://api.docs.solti.run
