# Task: New Service Onboarding

Scaffold all infrastructure for a new backend service — Terraform IAM/resources,
Kubernetes manifests, and CI/CD pipeline — then open a draft PR with validated outputs.

---

## Usage

Paste this prompt into Cursor Agent:

```
Run the new-service-onboarding task for a service named <SERVICE_NAME> owned by
team <TEAM_NAME> in the <ENVIRONMENT> environment. Cost center: <COST_CENTER>.
```

---

## Pre-flight Checks (MCP — Read Only)

Before generating any files the agent must complete all checks below and abort
if any check fails.

### GitHub checks
- [ ] Search org repositories — no existing repo named `<SERVICE_NAME>`
- [ ] Search open PRs — no in-flight PR already scaffolding `<SERVICE_NAME>`
- [ ] Confirm the team (`<TEAM_NAME>`) exists in the GitHub org

### Kubernetes checks
- [ ] Confirm namespace `<TEAM_NAME>-<ENVIRONMENT>` does not already exist
- [ ] Confirm no Deployment named `<SERVICE_NAME>` exists in any namespace

### Terraform checks
- [ ] Confirm no IAM role named `<SERVICE_NAME>-role` exists in the target account
- [ ] Confirm no Terraform workspace named `<SERVICE_NAME>` already exists

**If any check fails:** stop, report the conflict with details, and ask the
engineer how to proceed before continuing.

---

## Step 1 — Terraform Resources

Generate the following files under `terraform/environments/<ENVIRONMENT>/<SERVICE_NAME>/`:

**`main.tf`**
- IAM role with least-privilege policy for the service
- IAM role binding to the Kubernetes service account (IRSA)
- Any additional AWS resources specific to the service (S3, SQS, RDS — ask if unclear)
- All resources tagged: `Environment`, `Team`, `Service`, `ManagedBy=terraform`, `CostCenter`

**`variables.tf`** — parameterize environment, region, and resource sizing

**`outputs.tf`** — export IAM role ARN, any resource ARNs needed by Kubernetes manifests

**`backend.tf`**
```hcl
terraform {
  backend "s3" {
    bucket         = "platform-terraform-state-<ACCOUNT_ID>"
    key            = "<ENVIRONMENT>/<SERVICE_NAME>.tfstate"
    region         = "<AWS_REGION>"
    dynamodb_table = "platform-terraform-lock"
    encrypt        = true
  }
}
```

### Validation
```bash
terraform init
terraform validate
terraform fmt -check
```
All three must pass before proceeding.

---

## Step 2 — Kubernetes Manifests

Generate the following under `kubernetes/overlays/<ENVIRONMENT>/<SERVICE_NAME>/`:

**`namespace.yaml`** (if namespace does not exist)
```yaml
# Use the k8s-namespace Terraform module instead if RBAC setup is needed
```

**`deployment.yaml`**
- Image placeholder: `<ECR_REGISTRY>/<SERVICE_NAME>:latest` (will be replaced by CI)
- Resource requests and limits set (ask engineer for values or use platform defaults)
- Full security context applied (see `.cursor/rules`)
- Liveness and readiness probes defined
- ServiceAccount reference matching the IRSA role from Step 1

**`service.yaml`** — ClusterIP by default; ask if LoadBalancer or NodePort is needed

**`hpa.yaml`** — HorizontalPodAutoscaler with CPU target 70%, min 2 / max 10 replicas

**`kustomization.yaml`** — lists all resources above

### Validation
```bash
kubectl apply --dry-run=client -f kubernetes/overlays/<ENVIRONMENT>/<SERVICE_NAME>/
```
Must return no errors.

---

## Step 3 — CI/CD Pipeline

Generate `.github/workflows/<SERVICE_NAME>-deploy.yml` including:

- **Trigger:** push to `main` with changes under `src/<SERVICE_NAME>/` or `kubernetes/overlays/`
- **Jobs:**
  1. `build` — build Docker image, scan with Trivy (block on CRITICAL CVEs), push to ECR tagged with commit SHA
  2. `deploy-staging` — update image tag in `kubernetes/overlays/staging/<SERVICE_NAME>/`, commit, ArgoCD sync
  3. `deploy-prod` — same as staging but requires manual approval via `environment: production`
- All `uses:` actions pinned to commit SHA

---

## Step 4 — Open Draft PR

Create a single draft PR with:
- Title: `[<TEAM_NAME>] feat: onboard <SERVICE_NAME>`
- Body including:
  - Service description (ask engineer if not provided)
  - Checklist: terraform validate ✅, kubectl dry-run ✅, no naming conflicts ✅
  - Links to any related tickets
  - Note: "Merge after Terraform CI plan is reviewed"
- Label: `onboarding`, `<TEAM_NAME>`

---

## Abort Conditions

Stop and ask the engineer before continuing if:
- Any pre-flight check fails
- Terraform validate or kubectl dry-run returns errors
- Requested resources conflict with platform standards in `.cursor/rules`
- Engineer asks for AWS resources not covered by existing Terraform modules
