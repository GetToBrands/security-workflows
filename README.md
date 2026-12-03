# Security Workflows

Shared security scan used by every GetToBrands, GetToInbox.com and CircleVenue repository. This repo holds only the workflow and scanner settings. It holds no application code and no secrets.

## What it runs

1. Gitleaks: secrets in the full Git history.
2. Trivy: known vulnerabilities in dependencies, and risky infrastructure configuration (high and critical only).
3. Semgrep: insecure code patterns (default community rules).

Every scanner is free and open source. Each download is checked against the publisher's checksum before it runs.

## How a repository uses it

Add this job to the repository's CI workflow:

```yaml
jobs:
  security:
    uses: GetToBrands/security-workflows/.github/workflows/security-scan.yml@v1
```

## Versions

Scanner versions are pinned in `security-scan.yml` and are the single source of truth. The ops box (gti-ops-sea-01) runs the same versions.

## Changes

1. Every change goes through a pull request and must pass the Self Test workflow, which scans this repository with the workflow being changed.
2. Releases are tagged (v1, v1.1, and so on). Callers use the major tag.
