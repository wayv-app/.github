## Summary

<!-- What changed and why. Use a Conventional Commit title: feat:, fix:, chore:, perf:, or feat!: -->

## Checklist

- [ ] Tests and CI for this repository are green.
- [ ] New environment variables are documented in `.env.example`. No secrets, `.env`, `local.properties`, `Secrets.xcconfig`, or `dart_defines.json` are committed.
- [ ] Backend Alembic revisions include a working `downgrade()`.
- [ ] The change was validated on `staging` before promotion. On `mobile`, a store tester build comes from `beta` after that validation.
- [ ] A backend feature that store testers must see is behind a `testers_only` flag on the production API.
- [ ] Production Compose files still read the API image from `${WAYV_API_IMAGE}`.
