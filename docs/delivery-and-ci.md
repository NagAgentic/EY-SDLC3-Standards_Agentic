# Delivery and CI/CD practices

## Included CI

`.github/workflows/ci.yml` runs on pull requests, pushes to `main`, and manual dispatch. It conditionally runs:

- Backend: Python 3.11, install `backend/requirements.txt`, run `python -m pytest`.
- Frontend: Node 20, `npm ci`, run `npm run build`.

The jobs are conditional so these checks can be copied into the application repository or run in a framework-only repository. The frontend job expects `frontend/package-lock.json`; generate and commit the lockfile in the application repository before enabling that job there.

## Before adoption

- Verify action versions and pin full action commit SHAs if required by security policy.
- Configure `main` branch protection with the actual required status checks and review rules.
- Ensure CI workflows have least-privilege permissions. Treat pull request code as untrusted; do not expose deployment secrets to untrusted events.
- Decide dependency update cadence, ownership, and response SLAs. Dependabot configuration proposes monthly updates but does not enable security alerts.
- Add formatting, lint, static analysis, code scanning, or frontend tests only after selecting and documenting supported tools; none are claimed in the application baseline.

## Deployment

No deployment workflow is included because the inspected application has no configured hosting target, release process, or operational requirements. Before adding one, define approved environment, artifact, credentials, approvals, migration, monitoring, rollback, and support ownership. Use protected environments and narrowly scoped secrets where supported. Never deploy automatically from an untrusted pull request.

## Release checklist

- Required tests/builds and reviews passed.
- Release notes and user-visible contract/configuration changes are documented.
- Required secrets/configuration are present in approved stores and were not printed.
- Authorized release owner and rollback plan are identified.
- Monitoring and support path are known and ready.
