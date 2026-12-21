## Summary

<!-- What changed and why. Use a Conventional Commit title: feat:, fix:, chore:, perf:, or feat!: -->

## Checklist

- [ ] Tests and CI for this repository are green.
- [ ] New environment variables are documented in `.env.example`. No secrets, `.env`, `local.properties`, `Secrets.xcconfig`, or `dart_defines.json` are committed.
- [ ] Backend Alembic revisions include a working `downgrade()`.
- [ ] The change was validated on `staging` before promotion to `main`.
- [ ] Production Compose files still read the API image from `${WAYV_API_IMAGE}`.
