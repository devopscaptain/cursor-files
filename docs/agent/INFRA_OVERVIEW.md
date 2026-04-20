# Infrastructure Overview — Agent Reference

This document teaches the agent the layout, topology, and conventions of this
platform so it can reason accurately about infrastructure without being told the
same context repeatedly.

---

## Repository Layout

```
.
├── .cursor/
│   ├── mcp.json          # MCP server connections (GitHub, k8s, Terraform, AWS)
│   └── rules             # Standing agent instructions and platform standards
├── docs/
│   └── agent/
│       └── INFRA_OVERVIEW.md   # This file
├── terraform/
│   ├── modules/          # Reusable modules (aws-*, gcp-*, k8s-*)
│   ├── environments/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── prod/
│   └── global/           # IAM, DNS, shared networking
├── kubernetes/
│   ├── base/             # Kustomize base manifests
│   ├── overlays/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── prod/
│   └── namespaces/       # Namespace and RBAC definitions
├── .github/
│   └── workflows/        # CI/CD pipeline definitions
└── scripts/              # Operational runbooks and automation helpers
```

---

## Environment Topology

| Environment | Purpose | Kubernetes Cluster | AWS Account |
|---|---|---|---|
| `dev` | Active development, feature branches | `dev-eks-cluster` | `123456789000` |
| `staging` | Pre-production validation, load tests | `staging-eks-cluster` | `123456789001` |
| `prod` | Live traffic | `prod-eks-cluster` | `123456789002` |

### Promotion Flow
`dev` → `staging` (automated on merge to `main`) → `prod` (manual approval gate)

---

## Kubernetes Namespace Map

| Namespace | Team | Description |
|---|---|---|
| `platform-system` | Platform | Core platform services (ingress, cert-manager, ArgoCD) |
| `payments-prod` / `payments-staging` | Payments | Payment processing services |
| `data-prod` / `data-staging` | Data | ETL pipelines, Spark jobs, Kafka consumers |
| `auth-prod` / `auth-staging` | Identity | Authentication and authorization services |
| `monitoring` | Platform | Prometheus, Grafana, Alertmanager |

**Known quirk:** Legacy namespaces in `dev` use the old pattern `<service>-<env>` (e.g.,
`gateway-dev`) rather than `<team>-<env>`. Do not apply the new naming convention to
these until the migration tracked in PLAT-201 is complete.

---

## Terraform Module Conventions

### Module Structure
```
modules/<provider>-<resource>/
├── main.tf
├── variables.tf
├── outputs.tf
└── README.md
```

### Key Shared Modules

| Module | Purpose | Notes |
|---|---|---|
| `aws-eks-cluster` | EKS cluster + node groups | Pinned to EKS 1.29 until PLAT-187 |
| `aws-rds-postgres` | RDS PostgreSQL instances | Enforces Multi-AZ in prod |
| `aws-s3-bucket` | S3 with encryption + versioning | All buckets route through this |
| `k8s-namespace` | Namespace + RBAC + LimitRange | Use for all new namespaces |
| `k8s-deployment` | Opinionated Deployment template | Includes security context defaults |

### Remote State
- S3 bucket: `platform-terraform-state-<account-id>`
- DynamoDB table: `platform-terraform-lock`
- State key pattern: `<environment>/<module>.tfstate`

---

## CI/CD Pipeline Overview

### GitHub Actions Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `terraform-plan.yml` | PR opened/updated | Runs `terraform plan`, posts diff as PR comment |
| `terraform-apply.yml` | Merge to `main` | Applies plan after 1 required approval |
| `k8s-validate.yml` | PR with `kubernetes/` changes | `kubeval` + `conftest` policy checks |
| `image-build.yml` | Tag push `v*.*.*` | Build, scan (Trivy), push to ECR |
| `deploy-staging.yml` | Merge to `main` | ArgoCD sync to staging cluster |
| `deploy-prod.yml` | Manual trigger | ArgoCD sync to prod (requires sign-off) |

---

## Platform-Specific Gotchas

1. **Legacy namespace labels** — Namespaces created before Q3 2024 are missing the `team`
   label. Queries filtering by `team=` will miss these. Cross-check with the namespace list
   in `kubernetes/namespaces/` when doing dependency audits.

2. **Terraform state split** — `global/` state is managed separately from environment state.
   IAM role ARNs must be looked up from `global` outputs before referencing in environment
   configs.

3. **ECR image lifecycle** — Images tagged `latest` are purged after 7 days by a lifecycle
   policy. Production manifests must always pin to a versioned tag or digest.

4. **ArgoCD sync waves** — Namespace and RBAC resources use `argocd.argoproj.io/sync-wave: "-1"`.
   Application manifests must not use wave `-1` or they will deploy before namespaces exist.

5. **AWS Cost tags** — The `CostCenter` tag is required for cost allocation. Resources missing
   this tag appear in the "unallocated" bucket, which triggers a weekly alert to FinOps.

---

## Key Contacts & Ownership

| Area | Team Slack Channel | On-call Rotation |
|---|---|---|
| Platform infrastructure | `#platform-eng` | PagerDuty: `platform-oncall` |
| Kubernetes operations | `#k8s-ops` | PagerDuty: `platform-oncall` |
| AWS / cost management | `#cloud-infra` | PagerDuty: `cloud-oncall` |
| Security & compliance | `#security-eng` | PagerDuty: `security-oncall` |
