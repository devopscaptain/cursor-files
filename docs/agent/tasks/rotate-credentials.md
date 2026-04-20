# Task: Rotate Credentials

Audit the entire GitHub organization for hardcoded credentials, replace all
references with SSM Parameter Store or GitHub Secrets, verify zero residual
references, and revoke old credentials only after confirming replacement.

---

## Usage

```
Run the rotate-credentials task for credential type <TYPE> with identifier <IDENTIFIER>.
Example: rotate-credentials task for AWS access key AKIAIOSFODNN7EXAMPLE
Example: rotate-credentials task for API key named DATADOG_API_KEY
```

---

## ⚠ Pre-rotation Checklist

Confirm the following before starting:

- [ ] New credential has been generated and is ready (do not generate credentials — engineer provides them)
- [ ] New credential has been tested and confirmed working in a non-production context
- [ ] An on-call engineer is available during rotation in case of rollback
- [ ] Rotation window has been communicated to affected teams

**This task does not generate new credentials. It replaces old ones with values provided by the engineer.**

---

## Step 1 — Audit: Find All References (MCP — Read Only)

Using the GitHub MCP server, search the entire organization for the credential identifier.

Search across:
- All source code files (`.py`, `.ts`, `.js`, `.go`, `.rb`, `.sh`, `.tf`, `.yaml`, `.yml`)
- CI/CD workflow files (`.github/workflows/`)
- Configuration files (`.env*`, `config.*`, `*.conf`, `*.ini`, `*.toml`)
- Documentation files (`.md`, `.txt`) — flag but do not auto-replace

For each match record:
- Repository name and file path
- Line number and surrounding context (3 lines)
- File type (source / config / workflow / docs)
- Whether the reference appears to be the credential value itself or just a variable name

Also search for:
- Open PRs that add new references to the credential
- Recently merged PRs (last 30 days) that may have introduced the credential

**Present the full audit list and wait for engineer confirmation before Step 2.**

---

## Step 2 — Replace References

Process files in this order: CI/CD workflows → source code → config files → docs (manual).

### For each file type:

**CI/CD workflows (`.github/workflows/`)**
Replace hardcoded value with a GitHub Secret reference:
```yaml
# Before
env:
  API_KEY: "abc123hardcoded"

# After
env:
  API_KEY: ${{ secrets.API_KEY_NAME }}
```
Then add the new credential value to GitHub Secrets via the engineer (do not store
the credential value in any file).

**Terraform files**
Replace with SSM Parameter Store data source:
```hcl
# Before
variable "api_key" {
  default = "abc123hardcoded"
}

# After
data "aws_ssm_parameter" "api_key" {
  name = "/platform/<service>/api_key"
}
```

**Application source code**
Replace with environment variable lookup:
```python
# Before
API_KEY = "abc123hardcoded"

# After
API_KEY = os.environ["API_KEY"]  # set via Kubernetes Secret
```
Ensure the corresponding Kubernetes Secret or ConfigMap is added.

**Documentation files**
Flag for manual redaction — do not auto-edit docs to avoid breaking examples.
List them in the PR description for the engineer to review.

---

## Step 3 — Verify Zero Residual References

After all replacements are committed (but before the PR is merged), re-run
the same GitHub MCP search from Step 1.

Expected result: zero matches for the credential value.

If any matches remain:
- List them explicitly
- Do not proceed to Step 4 until all are resolved

---

## Step 4 — Create PR

Open a single PR covering all repositories affected:
- Title: `[Security] rotate <CREDENTIAL_TYPE> — replace hardcoded references`
- Body including:
  - Audit summary: X files across Y repositories
  - Replacement strategy used per file type
  - List of documentation files flagged for manual review
  - Zero-residual-reference verification result ✅
  - **Merge instructions:** merge this PR *before* revoking the old credential
- Label: `security`, `credential-rotation`
- Mark as draft until engineer confirms new credentials are in place in all target stores

---

## Step 5 — Post-merge Verification

After the PR is merged and pipelines have run successfully:

1. Re-run the audit search one final time to confirm no references survived the merge
2. Confirm with the engineer that all affected services are healthy
3. Only then: engineer revokes the old credential

**Never revoke before verifying services are healthy on the new credential.**

---

## Abort Conditions

Stop immediately and alert the engineer if:
- The credential value appears in a public repository
- A match is found in a file that has already been released as a published package or Docker image
- More than 10 repositories are affected (coordinate with security team before proceeding)
- Any service health check fails after replacing references
