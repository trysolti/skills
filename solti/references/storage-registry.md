# Solti First-Party Storage and Registry Reference

Solti provides first-party object storage and container registry infrastructure provisioned directly on the platform and backed by Cloudflare R2. First-party resources incur zero internet data egress charges, eliminating cloud egress fees when transferring dataset artifacts or pulling container images.

## First-Party Storage

First-party storages are S3-compatible buckets managed by Solti. Workloads mount them directly into the container filesystem via FUSE drivers.

### Storage Management CLI

```bash
# Create a new first-party storage
solti resources storage create --name dataset-storage

# Optional quota note at creation
solti resources storage create --name training-artifacts --quota-note "500GB model outputs"

# List first-party storages
solti resources storage list

# Reveal the S3 credentials for external access
solti resources storage token reveal dataset-storage

# Rotate credentials, immediately invalidating the previous token
solti resources storage token rotate dataset-storage

# Delete the storage resource
solti resources storage delete dataset-storage
```

### Browsing Storage Contents

List what is inside a first-party storage without revealing credentials. Folder prefixes come back first, then object keys with sizes and last-modified timestamps. Truncated pages print a cursor you can pass back with `--cursor` to continue.

```bash
# List the storage root
solti resources storage ls dataset-storage

# List one subfolder
solti resources storage ls dataset-storage --prefix raw/

# Continue a truncated listing with the returned cursor
solti resources storage ls dataset-storage --cursor <token>

# Machine-readable output
solti resources storage ls dataset-storage --json
```

### Volume Mounting in Workloads

Mount first-party storages into workloads using the storage name as the bucket identifier.

#### Declarative YAML Specification

```yaml
namePrefix: storage-demo-
image: python:3.13-slim
command: ["python", "-c"]
args: ["import os; print(os.listdir('/mnt/data'))"]
volumes:
  dataset:
    bucket: dataset-storage
    mountPath: /mnt/data
    prefix: raw
```

#### CLI Shorthand

The CLI supports both positional shorthand and structured flag syntax:

```bash
# Positional syntax: <bucket>[/<prefix>]:<mountPath>
solti job run --image alpine:latest \
  --volume dataset-storage/raw:/mnt/data \
  -- sh -c "ls -la /mnt/data"

# Structured key-value syntax with explicit volume name
solti job run --image alpine:latest \
  --volume bucket=dataset-storage,prefix=raw,mountPath=/mnt/data \
  --volume-name dataset \
  -- sh -c "ls -la /mnt/data"
```

## First-Party Container Registry

First-party registries provide private OCI container registries hosted at `registry.solti.run`. Container image repositories are scoped to your project namespace automatically with zero egress cost during image pulls.

### Registry Management CLI

```bash
# Provision a first-party registry
solti resources registry create --name app-registry

# List registered first-party registries
solti resources registry list

# Reveal the push token for Docker authentication
solti resources registry token reveal app-registry

# Rotate the push token, invalidating the previous token
solti resources registry token rotate app-registry

# Delete a registry
solti resources registry delete app-registry
```

### Browsing Registry Contents

List the repositories pushed to your project namespace and the tags of one repository. Repository names are namespace-relative, and multi-segment names like `team/app` work as-is.

```bash
# List repositories in the project namespace
solti resources registry repositories app-registry

# List the tags of one repository
solti resources registry tags app-registry --repository local-image

# Machine-readable output
solti resources registry repositories app-registry --json
```

### Authenticating Docker and Pushing Images

Push images using standard Docker or OCI client tooling:

```bash
# Retrieve token and authenticate Docker CLI
TOKEN=$(solti resources registry token reveal app-registry)
echo "$TOKEN" | docker login registry.solti.run -u app-registry --password-stdin

# Tag and push your container image
docker tag local-image:latest registry.solti.run/<namespace>/local-image:latest
docker push registry.solti.run/<namespace>/local-image:latest
```

### Pulling in Workload Specs

Jobs run on Solti automatically authenticate pulls from project first-party registries. Reference the image path directly in the workload definition:

```yaml
image: registry.solti.run/<namespace>/local-image:latest
command: ["./run-worker"]
```
