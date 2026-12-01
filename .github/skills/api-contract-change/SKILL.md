---
name: api-contract-change
description: Safely design and implement a FastAPI API contract change, coordinating Pydantic validation, service behavior, frontend use, tests, and documentation.
---

# API contract change

1. Define method/path, request parameters or body, response shape, status codes, validation rules, and compatibility requirements.
2. Inspect existing routes and register static paths before parameterized paths.
3. Put API-visible constraints in Pydantic/FastAPI; keep route functions thin and reusable business logic in the product service.
4. Preserve established not-found behavior and product invariants unless requirements explicitly supersede them.
5. Coordinate frontend URL/query handling and user-visible errors through `frontend/src/api.js`.
6. Use TestClient tests for success, invalid input, boundary, not-found, and response shape as applicable.
7. Update API documentation and report compatibility and verification results.
