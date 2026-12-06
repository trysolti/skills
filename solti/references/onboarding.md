# Solti Onboarding Flow

Take the user from no local setup to first workload submitted in one session. The user only needs to have signed up on the Solti Platform at https://dash.solti.run — everything else including CLI bootstrap, authentication, workspace bootstrap, compute routing, and the first job is handled here.

**Serverless by default**: a project with no cloud connections runs jobs on Solti-managed VMs automatically. Connecting the user's own cloud for BYOC is optional and only needed if they explicitly want jobs in their own cloud account.

## Prerequisites

- The user has signed up on the Solti Platform web dashboard.
- No pre-existing Solti credentials required — this skill bootstraps authentication via OAuth. Headless fallback: if `SOLTI_API_KEY` and `SOLTI_PROJECT_ID` are set in the environment, skip Steps 1 and 2.
- Cloud CLIs such as `aws`, `gcloud`, or `az` are needed only if the user opts into BYOC in Step 3.

## Execution Flow

### Step 0: CLI Bootstrap
Check `solti --version`. If missing, install via any of the three distribution channels and re-check:

```bash
brew install trysolti/tap/solti     # Homebrew (macOS/Linux)
npm install -g @solti/cli           # npm (Node.js >= 20)
pip install solti-cli               # PyPI (Python wrapper for the same CLI)
```

### Step 1: Authentication
- Run `solti account show`.
  - If it succeeds, the user is logged in — proceed.
  - If not, run `solti account login`, which opens the browser for sign-in; wait for completion.
- If multiple accounts are logged in via `solti account list`, ask which to use.

### Step 2: Workspace Bootstrap
Determine the local machine username, for example via `whoami`, as `<username>`.

- `solti organization list`:
  - No organization → propose the default name "`<username>`'s Organization", though the user can override, and run `solti organization create <name>`.
  - One or more → ask which to use, defaulting to the sole organization.
- `solti project list --org <org>`:
  - No projects → propose the default name "`<username>`'s Project" and run `solti project create <name> --org <org>`, adding `--routing-mode byoc` only if the user already said they want their own cloud.
- `solti project use <project_id>` to set the active project.

**Behavioral rules**: Ask before creating anything — but never require the user to open the dashboard. If an API call returns `429`, wait per `Retry-After` and retry idempotent reads.

### Step 3: Compute Routing — Serverless Default or BYOC

**3a. Ask how to run.** Ask whether the user wants Solti-managed infrastructure, which is the default with nothing to connect, or their own cloud for BYOC where jobs run in their AWS, GCP, or Azure account, plus any storage buckets, container registries, or GitHub repositories to connect. If the user wants no cloud resources, note that jobs will run serverless and skip to Step 4.

**3b. BYOC wiring only if chosen.** For each cloud among AWS, GCP, and Azure, offer two auth methods: WIF as the recommended path and static credentials as legacy fallback. WIF shares no cloud secrets with Solti: the user registers Solti as an OIDC trust in their own cloud account, and Solti mints short-lived 10-minute job-scoped tokens per run. Default to WIF when their cloud CLI is available.

The CLI command `connection create` predates WIF — register WIF connections with the API using the OAuth bearer token from the Step 1 login:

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
- **GCP** — use the same Bearer and project headers on the curl call:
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
- **Azure** — use the same Bearer and project headers on the curl call:
  ```bash
  az ad app create --display-name solti-wif
  az ad app federated-credential create --id <app-object-id> --parameters \
    '{"name": "solti", "issuer": "https://api.solti.run", "subject": "<org-project-subject>", "audiences": ["api://<client-id>"]}'
  curl -X POST https://api.solti.run/1/connections ... \
    -d '{"name": "<name>", "type": "azure", "auth_method": "wif", "azure_tenant_id": "<tenant>", "azure_client_id": "<app-id>", "azure_subscription_id": "<sub-for-vm-provisioning>", "azure_storage_account": "<for-storage-mounts>"}'
  ```

**Static legacy fallback** — when the user prefers pasted credentials or a provider type has no federation because R2 and docker registries are static-only by design:

- **AWS**: `solti connection create --name <name> --type aws --access-key <key> --secret-key <secret>`
- **GCP**: `solti connection create --name <name> --type gcp --project-id <project> --keyfile <key.json>`
- **R2** storage-only connection that never creates VM pools: `solti connection create --name <name> --type r2 --access-key <access-key-id> --secret-key <secret-access-key> --account <cloudflare-account-id>`

**GitHub connections** — for private GitHub repositories or GHCR images:

- **GitHub App recommended with no stored token**:
  ```bash
  curl -X POST https://api.solti.run/1/connections/githubapp/install-url \
    -H "Authorization: Bearer $TOKEN" -H "X-Solti-Project-Id: <project>" \
    -H "Content-Type: application/json" -d '{"name": "<name>"}'
  ```
  Open the returned `install_url` in the browser; installing the read-only "Solti WIF" GitHub App completes the connection automatically because the callback creates it, and Solti then mints short-lived installation tokens per job.
- **Legacy PAT**: `solti connection create --name <name> --type github --token <pat>`

Verify connections with `solti connection list`.

**3c. Activate BYOC routing.** A project routes serverless until told otherwise. After wiring a compute connection, run `solti project update <project_id> --routing-mode byoc`. A BYOC project without a usable compute connection falls back to serverless automatically.

**3d. Default VM pools for BYOC.** If the user did not provide specific resources in 3a, ask whether to create default VM pools, defaulting to yes, for each cloud provider whose CLI is available and authenticated across AWS EC2, GCP Compute Engine, and Azure Virtual Machines. A VM pool is created through its provider connection with one implicit pool per connection scope across AWS accounts, GCP projects, and Azure subscriptions. Verify afterwards with `solti resource list --type vm-pools`.

### Step 4: Generate Starter Job Configuration with job.yaml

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

If the job fails, inspect `solti job logs <name>` and `solti job metrics <name>` before retrying.

### Finishing
End with a short summary: account, organization, project, routing mode, connections and VM pools if configured, the job id or name, and the dashboard URL: `https://dash.solti.run/project/<project-id>`.

## Reference

- Documentation: https://docs.solti.run
- Getting Started: https://docs.solti.run/docs/getting-started/quickstart
- API reference: https://api.docs.solti.run
