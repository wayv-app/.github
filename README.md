# WayV organization defaults

Public defaults for [wayv-app](https://github.com/wayv-app).

- `.github/PULL_REQUEST_TEMPLATE.md` is the pull request template for repositories that do not ship their own.
- `.github/workflows/_reusable-ci-node.yml` is the Node CI workflow that `site` and `dashboard` call.

Dependabot, CODEOWNERS, and product workflows stay in each repository. GitHub does not inherit those files from this repository.

Call the reusable workflow by full commit SHA. Pass the Gitleaks license explicitly when the repository is private.

```yaml
jobs:
  ci:
    uses: wayv-app/.github/.github/workflows/_reusable-ci-node.yml@<sha>
    permissions:
      contents: read
      pull-requests: read
    secrets:
      GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}
```
