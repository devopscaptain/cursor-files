# Task: Environment Drift Check

Read-only audit that compares staging against production across Terraform state,
Kubernetes manifests, and recent GitHub activity. Produces a labelled drift report.

---

## Usage

Paste this prompt into Cursor Agent:

```
Run the environment-drift-check task. Compare staging against prod and
generate a full drift report.
```

Optionally scope to a specific team or service:

```
Run the environment-drift-check task scoped to team <TEAM_NAME>.
```

---

## This task is read-only. No files will be created or modified.

---

## Step 1 — Terraform Drift

Using the Terraform MCP server, for each module that has both a `staging` and `prod`
workspace:

1. Retrieve the current state for both workspaces
2. Compare resource counts, instance types, sizing parameters, and tag values
3. Identify variables that differ between environments

**Label each finding:**
| Label | Meaning |
|---|---|
| `expected` | Known intentional difference (e.g., prod uses larger instance) |
| `needs-review` | Difference is plausible but not documented |
| `needs-fix` | Staging is missing a resource or config that prod has (or vice versa) |

Common expected differences to filter out:
- `instance_type`: prod is typically larger
- `min_capacity` / `max_capacity`: prod runs higher
- `multi_az`: prod is `true`, staging may be `false`

Flag any unexpected differences in security groups, IAM policies, encryption settings,
or lifecycle rules.

---

## Step 2 — Kubernetes Manifest Drift

For each namespace following the `<TEAM>-staging` / `<TEAM>-prod` pattern:

1. Query pod specs and resource quotas in both namespaces via the Kubernetes MCP server
2. Compare:
   - Image tags (flag if staging and prod are running different major versions)
   - Resource requests and limits
   - Replica counts (flag if prod has fewer replicas than staging)
   - Security context fields (flag any field present in prod but absent in staging)
   - Environment variables and ConfigMap references (flag structural differences)

**Do not compare:**
- Pod IDs, node assignments, or restart counts
- Exact image digests (tags are sufficient)

---

## Step 3 — GitHub Activity Cross-Check

Using the GitHub MCP server:

1. List PRs merged to `main` in the last 14 days that touch `terraform/environments/staging`
   but have no corresponding change to `terraform/environments/prod`
2. List open PRs that modify prod configurations without a matching staging change
3. Flag any open PRs with merge conflicts against `main`

---

## Step 4 — Generate Drift Report

Produce a Markdown report with the following structure:

```markdown
# Environment Drift Report
Generated: <TIMESTAMP>
Scope: staging vs prod

## Summary
- Terraform findings: X expected / Y needs-review / Z needs-fix
- Kubernetes findings: X expected / Y needs-review / Z needs-fix
- GitHub findings: X PRs missing prod follow-up / Y risky open PRs

## Terraform Drift
### <module-name>
| Resource | Staging | Prod | Label | Notes |
...

## Kubernetes Drift
### <namespace>
| Resource | Field | Staging | Prod | Label | Notes |
...

## GitHub Activity
### PRs merged to staging without prod follow-up
...
### Open PRs with prod-only changes
...

## Recommended Actions
1. ...
2. ...
```

Output the report to the terminal. Do not write it to disk unless the engineer asks.

---

## Abort Conditions

Stop and notify the engineer if:
- MCP tools return errors or empty results for any environment
- More than 20 `needs-fix` findings are detected (likely a configuration issue, not drift)
