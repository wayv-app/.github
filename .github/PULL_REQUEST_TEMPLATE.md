## Summary

<!-- What changed and why. Use a Conventional Commit title: feat:, fix:, chore:, perf:, or feat!: -->

## Checklist

- [ ] I tested the change before opening this PR. PRs to `staging` do not run automatic CI; PRs to `main` require a green check.
- [ ] New environment variables are documented in `.env.example`. No secrets, `.env`, `local.properties`, `Secrets.xcconfig`, or `dart_defines.json` are committed.
- [ ] Backend Alembic revisions include a working `downgrade()`.
- [ ] For a `staging` → `main` promotion, I verified the deployed staging revision and selected **Create a merge commit**.
- [ ] Mobile tester builds are requested manually from `staging` and use the staging API. Promotion does not publish to stores.
- [ ] Production Compose files still read the API image from `${WAYV_API_IMAGE}`.
