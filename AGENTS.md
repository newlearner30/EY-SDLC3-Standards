# Engineering Agent Instructions

These rules apply to work performed in this standards repository and are intended to be copied into the Reliance Digital application repository.

## Application architecture

- The application has a Python 3.11+ FastAPI/Pydantic backend in `backend/` and a React 18/Vite JavaScript frontend in `frontend/`.
- Keep API route handlers thin in `backend/app/main.py`, Pydantic models in `backend/app/models.py`, and product logic in `backend/app/services/product_service.py`.
- Product data remains in-memory in `_PRODUCTS` unless a separately approved requirement changes the persistence architecture.
- Keep browser HTTP calls and URL construction in `frontend/src/api.js`; keep product, loading, search, and error state in `frontend/src/App.jsx`.
- Preserve `/health`, all current `/api/products` routes, integer IDs, response shapes/statuses, search behavior, inclusive low-stock threshold, default threshold `5`, CORS origin, and API base URL unless explicitly changed and tested.

## Change procedure

1. Read the relevant source, tests, and current repository instructions before editing.
2. Confirm acceptance criteria, affected component boundaries, data sensitivity, and compatibility risks.
3. Make the smallest complete change; do not add persistence, frameworks, dependencies, auth, or deployment infrastructure without an explicit requirement and design review.
4. Add focused regression tests for changed behavior and update directly related documentation.
5. Run the supported validation commands for each affected layer. Report commands and outcomes accurately.
6. Review the final diff for unrelated edits, secret exposure, unsafe data handling, and accidental contract changes.

## Completion

A change is ready for review only when its acceptance criteria are met, relevant checks pass, known limitations are disclosed, and the pull request explains risk and rollback considerations when applicable. Never state that a check passed if it was not run.
