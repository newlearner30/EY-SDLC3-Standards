# Copilot Instructions — Reliance Digital Store Operations

## Architecture baseline

- Backend: Python 3.11+, FastAPI, Pydantic, pytest under `backend/`.
- Frontend: React 18, JavaScript ES modules, Vite under `frontend/`.
- Product state is in-memory in `backend/app/services/product_service.py`. Do not add a database, persistence, or infrastructure without an explicit approved requirement.
- Keep route handlers and HTTP errors in `backend/app/main.py`, models in `backend/app/models.py`, and product operations in `backend/app/services/product_service.py`.
- Keep browser network access and URL construction in `frontend/src/api.js`; keep product/search/loading/error state in `frontend/src/App.jsx`.

## Compatibility requirements

- Preserve `/health`, `/api/products`, `/api/products/low-stock`, and `/api/products/{product_id}` behavior and response shapes unless the task explicitly changes the contract.
- Use integer product IDs and return HTTP 404 with `{"detail":"Product not found"}` for missing products.
- Preserve case-insensitive, whitespace-trimmed product-name search; low-stock comparison `stock_quantity <= threshold`; default threshold `5`.
- Preserve positive prices, nonnegative stock, API base `http://127.0.0.1:8000`, and CORS origin `http://localhost:5173` unless explicitly required otherwise.
- Preserve stable `product.id` keys, accessible labels, `role="alert"`, and semantic table markup in UI changes.

## Delivery rules

- Inspect existing code and tests before editing; make a small complete change and avoid unrelated refactors/dependencies.
- Add focused pytest coverage for backend behavior changes. Run `python -m pytest` from `backend/`.
- Run `npm ci` and `npm run build` from `frontend/` for frontend changes. No frontend test/lint script exists; do not claim otherwise.
- For cross-layer changes, verify contract and user-visible behavior end-to-end, recording manual evidence if automation is unavailable.
- Surface failures and limitations; do not claim a check passed if it did not run.
- Follow `.github/instructions/` and the security and lifecycle guides. Never include secrets or real customer data.
