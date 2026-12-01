# Testing and verification strategy

## Current test surface

- Backend: pytest with FastAPI `TestClient`; existing examples cover health, product listing/search, not-found, and low-stock behavior.
- Frontend: Vite production build via `npm run build`.
- No frontend test runner, lint command, or application CI pipeline was present in the inspected baseline.

## Test design

- Derive tests from observable acceptance criteria and API/UI contracts.
- Cover meaningful success, validation/failure, and boundary behavior affected by a change.
- For routes, assert status and response content/shape, not status alone.
- Add regression tests for defects. Keep tests deterministic, independent, and isolated from mutable shared in-memory state.
- Avoid tests that restate constants or framework behavior without exercising application logic.
- Do not overstate build checks as UI behavior tests.

## Commands

From `backend/`:

```powershell
python -m pytest
python -m pytest tests/test_products.py
```

From `frontend/`:

```powershell
npm run build
```

For a cross-stack change, run both. Record exact commands, exit outcomes, and unavailable checks in the pull request. CI in this standards repo is a proposed reusable quality gate; application teams must adapt and enable it.

## Future test layers

Add API integration, browser/UI, performance, or accessibility automation only when acceptance/risk requires it. Select the smallest maintained toolchain, define ownership and runtime, and document how to run it before claiming the coverage exists.
