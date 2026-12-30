# CICDSCMTemplates

Reusable CI/CD pipeline templates, GitHub Actions caller references, SCM branching strategies, and DevOps command docs.

## Repository Structure

| Path | Description |
| --- | --- |
| `.github/workflows/` | Active GitHub Actions workflows (`lint`, `security-scan`, `ci-pr-check`, `release-sync`, `central-gh-pages`) |
| `ci/github-actions/` | Reusable GitHub Actions pipeline & caller workflow templates |
| `ci/jenkins/` | Standardized Jenkins pipeline templates (Auto CI/CD & Manual Deploy/Rollback) |
| `scm/branching-strategy.md` | Branch governance (`protect-master`), PR workflow, rollback tagging, and retention policy |
| `docs/` | Quick-reference CLI commands (`CICDSCMTemplates-commands.txt`) |
| `releasenotes.md` | Chronological release notes published via GitHub Pages |

## Quick Usage

- **Branching & Tagging:** Follow `scm/branching-strategy.md` for `release` -> `master` PR merges and `master_stable_YYYY-MM-DD_HH-MM` tags.
- **GitHub Actions CI:** Copy `ci/github-actions/ci-pr-check.yaml.template` into your repository's `.github/workflows/ci-pr-check.yaml` and replace `<APP_IMAGE_NAME>`.
- **Jenkins Pipelines:** Copy templates from `ci/jenkins/` into your project root and replace placeholders (`<APP_NAME>`, `<IMAGE_NAME>`, `<CONTAINER_NAME>`, ports).

## Contact

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
