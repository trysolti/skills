# Solti BYOC and Workload Identity Federation Reference

Bring Your Own Cloud allows workloads to run directly inside user-owned cloud accounts across AWS, GCP, and Azure. Compute resources, storage buckets, and container registries are governed within your cloud boundary.

## Workload Identity Federation Architecture

Workload Identity Federation avoids storing permanent cloud credentials inside Solti. Instead, your cloud IAM trusts Solti as an OpenID Connect identity provider:

- **Issuer URL**: `https://api.solti.run`
- **Subject token claim**: `org:<org_id>:project:<project_id>`
- **Audience token claim**: provider role ARN or `solti-job`
- **Token lifespan**: short-lived 10-minute tokens scoped strictly to a single job execution
- **Automatic credential rotation**: on-node agents re-exchange tokens automatically for long-running workloads

## Provider Configuration and Trust Fields

### AWS IAM Setup

Create an OpenID Connect identity provider in IAM pointing to Solti, then create an IAM role with a trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<account_id>:oidc-provider/api.solti.run"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "api.solti.run:aud": "solti-job"
        }
      }
    }
  ]
}
```

Attach necessary permissions such as AmazonEC2FullAccess, AmazonS3FullAccess, or AmazonEC2ContainerRegistryReadOnly, then register the connection:

```bash
curl -X POST https://api.solti.run/1/connections \
  -H "Authorization: Bearer $SOLTI_ACCESS_TOKEN" \
  -H "X-Solti-Project-Id: $PROJECT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "aws-wif-prod",
    "type": "aws",
    "auth_method": "wif",
    "aws_role_arn": "arn:aws:iam::<account_id>:role/solti-wif"
  }'
```

### GCP Workload Identity Setup

Create a Workload Identity Pool and OIDC Provider, bind to a Google Cloud service account, then register the connection:

```bash
gcloud iam workload-identity-pools create solti-pool --location=global

gcloud iam workload-identity-pools providers create-oidc solti-provider \
  --location=global \
  --workload-identity-pool=solti-pool \
  --issuer-uri="https://api.solti.run" \
  --attribute-mapping="google.subject=assertion.sub"

# Register connection in Solti
curl -X POST https://api.solti.run/1/connections \
  -H "Authorization: Bearer $SOLTI_ACCESS_TOKEN" \
  -H "X-Solti-Project-Id: $PROJECT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "gcp-wif-prod",
    "type": "gcp",
    "auth_method": "wif",
    "gcp_audience": "//iam.googleapis.com/projects/<project_num>/locations/global/workloadIdentityPools/solti-pool/providers/solti-provider",
    "gcp_service_account_email": "solti-worker@<project_id>.iam.gserviceaccount.com"
  }'
```

### Azure AD Setup

Register an Azure AD application, create a federated credential with issuer `https://api.solti.run`, then register the connection:

```bash
az ad app create --display-name solti-wif

az ad app federated-credential create --id <app-object-id> --parameters '{
  "name": "solti",
  "issuer": "https://api.solti.run",
  "subject": "org:<org_id>:project:<project_id>",
  "audiences": ["api://<client-id>"]
}'

curl -X POST https://api.solti.run/1/connections \
  -H "Authorization: Bearer $SOLTI_ACCESS_TOKEN" \
  -H "X-Solti-Project-Id: $PROJECT_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "azure-wif-prod",
    "type": "azure",
    "auth_method": "wif",
    "azure_tenant_id": "<tenant_id>",
    "azure_client_id": "<client_id>",
    "azure_subscription_id": "<subscription_id>",
    "azure_storage_account": "<storage_account>"
  }'
```

### GitHub App Connection

Connect GitHub repositories and GHCR container registries without storing personal access tokens:

```bash
curl -X POST https://api.solti.run/1/connections/githubapp/install-url \
  -H "Authorization: Bearer $SOLTI_ACCESS_TOKEN" \
  -H "X-Solti-Project-Id: $PROJECT_ID" \
  -H "Content-Type: application/json" \
  -d '{"name": "github-org"}'
```

Open the returned `install_url` in your browser. Completing installation configures the connection automatically, allowing Solti to mint short-lived installation tokens on demand.

### Static Credentials Fallback

When federated identity is not supported or static access keys are preferred:

```bash
# AWS static keys
solti connection create --name aws-static --type aws \
  --access-key <access_key> --secret-key <secret_key>

# GCP service account keyfile
solti connection create --name gcp-static --type gcp \
  --project-id <project_id> --keyfile /path/to/key.json

# Cloudflare R2 credentials
solti connection create --name r2-static --type r2 \
  --access-key <key_id> --secret-key <secret_key> --account <account_id>

# GitHub Personal Access Token
solti connection create --name gh-pat --type github --token <token>
```

## Activating BYOC Routing

New projects run in serverless mode by default. Once cloud connections are established, activate BYOC compute routing:

```bash
# Switch project routing mode to byoc
solti project update <project_id> --routing-mode byoc

# Verify discovered VM pools
solti resource list --type vm-pools
```

If a BYOC project lacks active compute connections, workloads automatically fall back to Solti-managed serverless pools until compute connections are configured.
