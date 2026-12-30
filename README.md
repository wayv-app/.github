# WayV organization defaults

Public defaults for [wayv-app](https://github.com/wayv-app).

- `.github/PULL_REQUEST_TEMPLATE.md` is the pull request template for repositories that do not ship their own.
- `.github/workflows/_reusable-ci-node.yml` is the Node CI workflow that `site` and `admin` call for PRs to `main` and on-demand checks from `staging`.

Dependabot, CODEOWNERS, and product workflows stay in each repository. GitHub does not inherit those files from this repository.

Call the reusable workflow by full commit SHA. The job scans with the Gitleaks CLI, so callers do not pass a license secret.

```yaml
jobs:
  ci:
    uses: wayv-app/.github/.github/workflows/_reusable-ci-node.yml@<sha>
    permissions:
      contents: read
```
