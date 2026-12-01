# Testing and Verification

Tests demonstrate observable behavior and protect contracts. Choose the smallest test layer that gives reliable evidence, and add higher-level tests when component interactions or user flows are at risk.

## Test levels

- **Unit/service:** deterministic business rules and boundaries, such as trimmed case-insensitive search, active-product filtering, and inclusive low-stock thresholds.
- **API integration:** FastAPI `TestClient` verifies status codes, response shapes, validation, and route-to-service behavior.
- **Frontend build:** Vite production build verifies the current JavaScript bundle compiles. It is not a substitute for UI behavior tests.
- **Acceptance/integration:** verify user-visible flows and backend/frontend interaction for cross-layer changes; automate when a supported harness is introduced, otherwise record reproducible manual evidence.

## Project commands

Backend, from `backend/`:

```powershell
python -m pytest
python -m pytest tests/test_products.py
```

Frontend, from `frontend/`:

```powershell
npm ci
npm run build
```

The current frontend `package.json` has no test or lint script. Do not invent a command, claim coverage from a build, or add a new test framework without an approved need and maintenance plan.

## Test design

- Map tests to acceptance criteria and regression risk.
- Cover valid behavior, invalid inputs, boundary values, not-found/error paths, and relevant empty/loading/error UI states.
- Keep tests deterministic and isolated. Do not depend on production data, live external services, wall-clock timing, or shared mutable state.
- Use synthetic fixtures; assert response contracts and observable outcomes rather than internal implementation details.
- For in-memory `_PRODUCTS`, isolate mutations and restore state so tests do not leak across cases.
- Use accessible UI queries and stable product identifiers if a frontend test harness is added.

## Merge evidence

Record which commands ran, their outcomes, and any skipped checks with a reason. Backend changes require pytest; frontend changes require a production build; cross-layer changes require evidence for the end-to-end behavior. A failure is a blocker until fixed or explicitly waived through the documented exception process.
