# Branching & Release Strategy

This document defines the standardized Git workflow, branch governance, and rollback tagging strategy used across repositories.

## Branch Structure

| Branch | Purpose | Governance |
| --- | --- | --- |
| `master` | Production-ready stable code | Protected via `protect-master` GitHub Ruleset (no direct push, no force push, no deletion, PR required) |
| `release` | Staging / integration branch for upcoming releases | Changes are merged to `master` via Pull Request (`release` -> `master`) |
| `gh-pages` | Published release notes page | Automatically updated by `central-gh-pages.yaml` |

## Release Workflow

1. Commit and push changes to the `release` branch.
2. Open a Pull Request from `release` into `master`.
3. Automated GitHub Actions checks run on the PR:
   - `lint.yaml` (YAML / Dockerfile / Terraform / Shell linting)
   - `security-scan.yaml` (Gitleaks, Trivy, Checkov, Semgrep, Hadolint)
   - `ci-pr-check.yaml` (Central Java Maven & Docker CI validation, where applicable)
4. Merge the PR into `master`.
5. `release-sync.yaml` keeps the `release` branch synchronized with `master`.

## Rollback Tagging Standard

- **Format (IST):** `<branch>_stable_<YYYY-MM-DD>_<HH-MM>`
- **Example:** `master_stable_2026-12-30_10-30`
- Created via `CentralGitHubWorkflow` administrative workflow (`create-rollback-tag.yaml`) with duplicate tag validation.

## Tag Retention Policy

Managed manually via `delete-old-tags.yaml` (`workflow_dispatch`) (workflow_dispatch):
- Protects the **oldest 3** initial baseline tags.
- Protects the **latest 7** recent stable tags.
- Deletes only intermediate `*_stable_*` tags.
