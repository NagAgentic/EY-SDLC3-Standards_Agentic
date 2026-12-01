---
name: release-readiness
description: Gather delivery evidence and identify holds, owners, rollback, and operational prerequisites without claiming unsupported production readiness.
---

# Release readiness

1. Link the change to its requirement and acceptance criteria.
2. Confirm reviews and required tests; record exact command/results and skipped checks.
3. Summarize security/privacy impact, configuration, migration, compatibility, and known defects.
4. For operational releases, identify an authorized approver, deployment owner, monitoring signal, and tested rollback.
5. Return pass/hold with evidence and owners. Never deploy, certify, or infer approvals.

The application baseline defines no deployment or monitoring process; those must be established by the responsible team.
