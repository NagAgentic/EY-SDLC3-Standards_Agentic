# Copilot instructions

Use this file as the repository-wide baseline. Path-specific requirements in `.github/instructions/` add detail and must not contradict it.

## Mission and source of truth

Make safe, narrow, verifiable changes for the Reliance Digital Store Operations portal. The backend owns product data and API validation; the frontend is a presentation/client layer. Follow `docs/architecture-baseline.md` and `docs/sdlc-lifecycle.md`. Treat unknown requirements as questions, not assumptions.

## Confirmed application architecture

- `backend/app/main.py`: FastAPI app, CORS, routes, query validation, HTTP status and response models.
- `backend/app/models.py`: Pydantic API models and field constraints.
- `backend/app/services/product_service.py`: in-memory catalogue, product lookup, and reusable filtering.
- `backend/tests/test_products.py`: pytest API checks using FastAPI `TestClient`.
- `frontend/src/api.js`: API URL construction, fetch, and HTTP failure handling.
- `frontend/src/App.jsx`: page state, loading/error handling, and catalogue rendering.
- `frontend/src/main.jsx`: React mount point.
- Backend: Python 3.11+, FastAPI, Pydantic. Frontend: React 18, JavaScript ES modules, Vite.
- There is no database, authentication, frontend test runner, frontend lint script, or existing application CI/deployment system in the inspected baseline.

Do not add persistence, authentication, deployment infrastructure, or shared-domain abstractions without explicit requirements and a documented design decision.

## Non-negotiable implementation rules

- Keep route handlers thin; put reusable catalogue logic in the service.
- Declare API response models; validate untrusted inputs server-side.
- Register static routes such as `/api/products/low-stock` before `/api/products/{product_id}`.
- Preserve `Product.price > 0`, `Product.stock_quantity >= 0`, inactive-item filtering, case-insensitive search, and the established missing-product response (`404`, `"Product not found"`) unless a requirement intentionally changes them.
- Keep frontend request/error handling in `api.js`; check `response.ok`, encode query values with `encodeURIComponent`, and show user-readable errors without implementation details.
- Render API values as text; do not use `dangerouslySetInnerHTML` for catalogue content.
- Preserve the configured explicit Vite CORS origin. CORS is not authentication.
- Do not silently swallow exceptions or return successful-looking defaults.
- Use Python `snake_case`, Python class `PascalCase`, Python constants `UPPER_SNAKE_CASE`, JavaScript `camelCase`, and React component `PascalCase`.
- Avoid unrelated refactors, unrequested dependency changes, secrets, and production data.

## Delivery expectations

For each change, identify acceptance criteria, affected layers, compatibility and security risks, tests, and docs. Add focused backend tests for backend behavior changes. For frontend changes, run the production build. Run both for cross-stack changes. Report exact commands and outcomes; disclose any unavailable check.

Consult `.github/instructions/backend.instructions.md`, `frontend.instructions.md`, `testing.instructions.md`, and `security.instructions.md` when relevant. Use the matching agent/skill/prompt as a workflow aid, not as a substitute for human ownership or approval.
