---
applyTo: "**/*test*.py,**/tests/**/*.py"
---

# Testing instructions

- Test behavior and contracts rather than implementation details. Use `TestClient` when route, status, validation, serialization, or response shape is observable.
- Add focused tests for changed behavior, including relevant error and boundary conditions; don't add tests that merely restate constants or trivial accessors.
- Keep tests deterministic and independent. Do not rely on order or leave shared in-memory catalogue data mutated.
- Preserve existing cases for health, list/search, not-found, and low-stock behavior when those contracts are touched.
- Run `python -m pytest` from `backend/`; select the narrowest test first during iteration, then run the suite for meaningful changes.
- For frontend changes, run `npm run build` from `frontend/`. Do not invent a frontend test command; add a test framework only with approved scope.
- For cross-stack changes, report backend tests and frontend build separately.
