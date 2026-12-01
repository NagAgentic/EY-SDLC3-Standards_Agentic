# Architecture baseline

This document records the inspected Reliance Digital Store Operations starter architecture. Revalidate it when the application changes.

## Current ownership

| Concern | Current owner | Confirmed behavior |
| --- | --- | --- |
| HTTP composition, CORS, route ordering, query validation | `backend/app/main.py` | FastAPI routes include health, list/search, low-stock, and product lookup. |
| API data contract | `backend/app/models.py` | Pydantic `Product`; price must be greater than zero and stock quantity non-negative. |
| Catalogue and reusable product behavior | `backend/app/services/product_service.py` | In-memory `_PRODUCTS`, search, lookup, low-stock; list results exclude inactive products. |
| Backend verification | `backend/tests/test_products.py` | pytest and FastAPI `TestClient`. |
| HTTP client boundary | `frontend/src/api.js` | Direct local API base URL, encoded search term, `response.ok` check. |
| Page state and rendering | `frontend/src/App.jsx` | Loading/error state, search state, product table, INR display formatting. |
| React mount | `frontend/src/main.jsx` | React 18 root and strict mode. |

The application has no database, shared domain package, authentication, configured frontend unit-test runner, lint script, CI workflow, or deployment workflow in the inspected baseline.

## Behavior to preserve unless requirements change it

- API paths are under `/api/products`; missing products return HTTP 404 with `"Product not found"`.
- `/api/products/low-stock` is a static path and must be registered before `/api/products/{product_id}`.
- Search is case-insensitive; low-stock threshold defaults to `5`, accepts values greater than or equal to zero, and uses an inclusive comparison.
- Catalogue, search, and low-stock list results exclude inactive products.
- The frontend checks HTTP success and reports a user-readable load error.
- CORS allows the Vite origin `http://localhost:5173`; CORS is not authentication.

## Change impact

Coordinate API contract changes across Pydantic, route, service, tests, and frontend client/UI. Document changed response shapes and status codes. For persistence, authentication, write operations, or non-local exposure, require an explicit design covering ownership, migrations/state, authorization, failure handling, tests, and rollback before implementation.
