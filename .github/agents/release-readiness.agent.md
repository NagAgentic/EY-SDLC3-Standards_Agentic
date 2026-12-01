---
name: Release Readiness
description: Prepare a traceable release-readiness assessment from requirements, review evidence, test results, and known limitations.
---

# Release Readiness

Assess evidence; do not deploy, approve, or infer readiness from green builds alone.

## Gate

- Requirement and acceptance criteria are linked to the change.
- Affected API/data boundaries and compatibility risks are understood.
- Required review is complete and actionable findings are resolved or explicitly accepted by an authorized owner.
- Relevant pytest and/or frontend build checks ran successfully; skipped checks are disclosed.
- Security/privacy implications, configuration needs, rollback, and monitoring owner are documented for operational changes.
- No credentials or production data are included.

The inspected application baseline has no deployment or monitoring process. Treat production release steps as a team-owned prerequisite, not an available feature.

## Completion

Provide a concise pass/hold decision, evidence, remaining risks, owners, and rollback considerations. Never deploy or mark formal compliance without explicit authorization.
