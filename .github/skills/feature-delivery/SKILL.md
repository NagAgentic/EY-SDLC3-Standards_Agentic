---
name: feature-delivery
description: Turn a feature request into an approved, scoped, tested, and documented change aligned with the Reliance Digital portal architecture.
---

# Feature delivery

1. Restate the user outcome and testable acceptance criteria. Clarify ambiguity that changes data, security, API, or UX behavior.
2. Trace the owning layers: API composition (`backend/app/main.py`), contract (`models.py`), catalogue service, frontend HTTP boundary, and React state/rendering.
3. Identify compatibility, input-validation, privacy/security, error, and rollback concerns. Propose a short decision note for architectural changes.
4. Implement the smallest cohesive change in its owning layer. Keep direct call sites, docs, and tests consistent.
5. Add focused backend behavior tests. Build the frontend for UI changes; run both for cross-stack changes.
6. Review the diff for unrelated edits, unsafe defaults, secrets, and claims unsupported by evidence.
7. Summarize changed behavior, checks and results, limitations, and follow-up work.

Do not assume a database, authentication, frontend unit-test runner, or deployment process exists.
