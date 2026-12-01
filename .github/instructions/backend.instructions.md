---
applyTo: "backend/**/*.py"
---

# Backend instructions

- Keep `main.py` as the HTTP composition layer and route handlers thin.
- Put request/response constraints in Pydantic models in `app/models.py`; put product lookup and reusable filtering in `app/services/product_service.py`.
- Preserve Python 3.11+ and existing FastAPI/Pydantic patterns. Use type annotations for non-trivial public interfaces.
- Keep static routes before parameterized routes. Preserve response models, query validation, and stable HTTP status/error behavior.
- Treat all client input as untrusted. Validate at the API boundary, enforce business invariants server-side, and return no stack traces or secrets.
- Preserve the in-memory data model unless persistence is explicitly requested and designed.
- Test observable behavior with pytest and `TestClient`; cover status, response content, invalid input, and boundaries as applicable.
- Run `python -m pytest` from `backend/`. Do not claim checks that were not run.
