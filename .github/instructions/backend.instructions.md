---
applyTo: "backend/**/*.py"
---

# Backend Standards

- Keep FastAPI routes and HTTP status/error handling in `backend/app/main.py`; keep Pydantic models in `backend/app/models.py`; keep product rules and data operations in `backend/app/services/product_service.py`.
- Preserve the in-memory `_PRODUCTS` architecture unless an approved requirement explicitly introduces persistence.
- Use typed FastAPI/Pydantic patterns and validate inputs at the boundary. Keep route handlers thin.
- Preserve integer IDs, response models, existing status codes, `/health` and `/api/products` contracts. Unknown IDs return HTTP 404 and `{"detail":"Product not found"}`.
- Preserve positive price, nonnegative stock, active-product filtering, trimmed case-insensitive search, and inclusive low-stock comparison/default.
- Avoid leaking internals in error responses. Do not silently convert failures to success-shaped defaults.
- Add focused tests in `backend/tests/` for changed behavior. Run `python -m pytest` from `backend/`.
