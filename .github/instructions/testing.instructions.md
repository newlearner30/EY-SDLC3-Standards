---
applyTo: "backend/tests/**/*.py"
---

# Test Standards

- Derive tests from acceptance criteria. Include success, boundary, invalid-input, and failure cases relevant to the change.
- Prefer deterministic tests of observable behavior and API contracts; avoid production data, live external services, timing assumptions, and shared mutable state.
- Isolate and restore mutations of the in-memory `_PRODUCTS` collection.
- For API/UI changes, verify response status and shape as well as accessible user-visible states.
- Run backend checks with `python -m pytest` from `backend/`; run `npm run build` from `frontend/` for frontend compilation.
- Report skipped or failed checks explicitly. A skipped check is not a pass.
