# Task: Harden Deployments

Audit all Kubernetes Deployments for missing security context fields, apply
platform-standard defaults, flag exceptions, and open a PR with validated changes.

---

## Usage

Audit and harden all Deployments across all namespaces:
```
Run the harden-deployments task across all namespaces.
```

Scope to a specific namespace or team:
```
Run the harden-deployments task for namespace <NAMESPACE>.
```

Audit only (no changes):
```
Run the harden-deployments task in audit-only mode for namespace <NAMESPACE>.
```

---

## Required Security Context Fields

Every container spec must include all of the following. These are the platform
defaults defined in `.cursor/rules`.

### Pod-level `securityContext`
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000
```

### Container-level `securityContext`
```yaml
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

---

## Step 1 — Audit (MCP — Read Only)

Using the Kubernetes MCP server, retrieve all Deployments across target namespaces.

For each Deployment, check every container against the required fields above.
Record:
- Deployment name and namespace
- Which fields are missing or set to a non-compliant value
- Whether the container mounts a writable volume (signals it may need `readOnlyRootFilesystem: false`)

Produce an audit summary before making any changes:

```
Audit complete:
  - X Deployments checked
  - Y fully compliant (no changes needed)
  - Z need changes:
      - <namespace>/<deployment>: missing [runAsNonRoot, readOnlyRootFilesystem]
      - <namespace>/<deployment>: allowPrivilegeEscalation=true (needs exception)
      ...
Proceed with hardening? (yes / audit-only)
```

**Wait for confirmation before Step 2.**

---

## Step 2 — Apply Defaults

For each non-compliant Deployment in the corresponding manifest file under
`kubernetes/overlays/<environment>/<service>/`:

1. Add all missing required fields with platform-default values
2. For containers where `readOnlyRootFilesystem: true` would break the workload
   (detected by existing writable volume mounts):
   - Set `readOnlyRootFilesystem: false`
   - Add an inline comment: `# writable filesystem required — emptyDir mounted at <path>`
   - Add a `needs-exception` label to the Deployment metadata
3. Do not change existing values that are already compliant

### Validation
```bash
kubectl apply --dry-run=client -f <manifest-path>
```
Must pass for every modified file before proceeding.

---

## Step 3 — Flag Exceptions

Deployments that cannot be made fully compliant (e.g., legacy images running as root,
third-party containers requiring privilege) must be explicitly documented.

For each exception, add to the PR description:
- Deployment name and namespace
- Which field cannot be applied
- Reason (e.g., "image requires root — upstream issue #123")
- Ticket reference or owner for follow-up

---

## Step 4 — Open PR

Create a PR with:
- Title: `[Platform] security: apply security context defaults`
- Body including:
  - Audit summary (counts from Step 1)
  - List of exceptions with justifications
  - kubectl dry-run results ✅
  - Checklist for reviewer: spot-check 3 changed manifests, verify no workload regressions
- Label: `security`, `hardening`

---

## Abort Conditions

Stop and ask the engineer before continuing if:
- A Deployment has `privileged: true` — this requires an explicit platform exception approval
- A container is running as `runAsUser: 0` (root) — flag for immediate remediation
- `kubectl dry-run` fails for any modified manifest
- More than 50 Deployments need changes (likely a bulk issue — confirm scope before proceeding)
