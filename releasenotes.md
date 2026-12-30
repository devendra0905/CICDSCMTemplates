# CICDSCMTemplates

## Release Notes

**Date** - **30 December 2026**

- Added PR validation caller workflow (`.github/workflows/ci-pr-check.yaml`) referencing `CentralGitHubWorkflow/.github/workflows/central-java-docker-ci.yaml@master` for `release` → `master` pull requests.
- Configured graceful skip behavior via the central workflow check so non-Java/Docker repositories stay green on PR validation.
- Added standardized Jenkins pipeline templates (`ci/jenkins/Jenkinsfile.auto-cicd.template` and `ci/jenkins/Jenkinsfile.manual-deploy.template`) with rollback tag validation and Docker image cleanup.
- Added reusable GitHub Actions caller template (`ci/github-actions/ci-pr-check.yaml.template`) referencing `CentralGitHubWorkflow`.
- Documented Git branching, `protect-master` ruleset governance, rollback tagging (`master_stable_YYYY-MM-DD_HH-MM`), and manual tag retention policy in `scm/branching-strategy.md`.
- Upgraded root `README.md` with a clean directory map and quick-usage guide.

---
**Date** - **21 December 2026**

- Initialized repository with standardized template files and documentation.
- Configured standard branches (`master`, `release`) and automated GitHub Pages deployment.
- Pre-configured centralized, reusable GitHub Actions workflows connected to `CentralGitHubWorkflow`.

---
For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
