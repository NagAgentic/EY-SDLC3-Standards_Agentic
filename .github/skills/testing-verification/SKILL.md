---
name: testing-verification
description: Select and run the smallest reliable verification for backend, frontend, or cross-stack changes and report evidence accurately.
---

# Testing and verification

1. Map changed behavior to the existing test surface.
2. Backend: from `backend/`, run the narrow pytest selector while iterating; run `python -m pytest` for meaningful changes.
3. Frontend: from `frontend/`, run `npm run build`. The application baseline has no frontend test runner or lint script.
4. Cross-stack: run both applicable commands.
5. Investigate failures; do not mask them with broad catches, skipped assertions, or success-shaped fallbacks.
6. Report exact commands, outcomes, and any checks not run. Distinguish an unavailable check from a passed check.

Add tooling only when approved and needed to test behavior that current checks cannot cover.
