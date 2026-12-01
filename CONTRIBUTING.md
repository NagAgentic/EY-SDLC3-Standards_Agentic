# Contributing

## Change process

1. Create or update an issue with the user outcome, scope, acceptance criteria, risk, and relevant owner.
2. For non-trivial work, record a concise design decision covering affected layers, API/data changes, security/privacy impact, compatibility, and rollback.
3. Make the smallest coherent change in the owning layer. Update tests and documentation with behavior changes.
4. Open a pull request using the template. Link requirements, tests, and decisions; disclose skipped checks and known limitations.
5. Obtain review from an owner of each affected boundary. Resolve actionable findings before merge.
6. Merge only after required checks and repository-configured approvals pass. The repository's default branch protection is not implied by this document.

## Local checks

For changes in the application repository:

```powershell
# From backend/
python -m pytest

# From frontend/
npm run build
```

The application currently has no configured frontend test runner or lint script. Do not report either as run. For changes to this standards repository, review rendered Markdown and validate workflow YAML before merging.

## Review checklist

- The change meets the stated acceptance criteria and preserves unrelated behavior.
- Backend ownership, API validation, error contracts, and frontend boundary remain consistent with `docs/architecture-baseline.md`.
- Tests cover meaningful success, failure, and boundary behavior.
- No credentials, personal data, production records, or unnecessary logs were added.
- Docs and examples are accurate and distinguish current behavior from recommendations.
- CI status and any skipped checks are stated accurately.
