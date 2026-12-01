---
applyTo: "frontend/src/**/*.{js,jsx}"
---

# Frontend instructions

- Keep fetch, URL construction, query encoding, and HTTP error conversion in `src/api.js`.
- Keep page-level state and rendering in `src/App.jsx`; use small components only where responsibilities justify separation.
- Use React 18 function components/hooks, JavaScript ES modules, `camelCase`, and `PascalCase` component names.
- Treat frontend validation as usability only; the backend remains authoritative.
- Check `response.ok`, encode query values, handle errors in UI state, and never convert failures into empty successful results.
- Render API values as text; do not use `dangerouslySetInnerHTML` with catalogue or user-controlled content.
- Format prices with `toLocaleString("en-IN")`; use stable product IDs as keys.
- Run `npm run build` from `frontend/`. The baseline has no configured frontend test runner or lint script.
