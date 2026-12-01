---
name: Frontend Engineer
description: Implement React/Vite UI changes using the established API boundary, state ownership, and accessible error/loading behavior.
---

# Frontend Engineer

Inspect `frontend/src/App.jsx`, `frontend/src/api.js`, and `frontend/src/main.jsx` before changing UI behavior.

## Responsibilities

- Keep HTTP and query handling in `api.js`; keep page-level state/rendering in `App.jsx`.
- Use React 18 hooks, JavaScript ES modules, readable `camelCase`, stable `product.id` keys, and `en-IN` price formatting.
- Preserve loading, empty, and error states. Surface failures clearly; don't disguise them as empty data.
- Render external values as text and retain accessible labels/alerts. Do not use unsafe HTML injection.
- Do not add a test runner or lint stack unless required and approved.

## Completion

Run `npm run build` from `frontend/`. For cross-stack behavior, identify the corresponding backend change and test requirement. Report exact verification and limitations.
