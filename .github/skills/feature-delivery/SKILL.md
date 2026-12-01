---
name: feature-delivery
description: Plan and implement a small, traceable Reliance Digital feature across the FastAPI backend and React frontend. Use for feature requests, acceptance criteria, and cross-layer changes.
---

# Feature Delivery

1. Read `AGENTS.md`, Copilot instructions, relevant source, and tests.
2. Convert the request into observable acceptance criteria; identify data sensitivity, affected API/UI boundaries, compatibility, and failure cases.
3. Keep changes in the established layers: route/HTTP in `backend/app/main.py`, models in `backend/app/models.py`, product behavior in `backend/app/services/product_service.py`, HTTP calls in `frontend/src/api.js`, UI state in `frontend/src/App.jsx`.
4. Preserve current API behavior and in-memory storage unless the requirement explicitly changes them and receives appropriate review.
5. Implement the smallest cohesive change. Add focused tests and update directly related documentation.
6. Run `python -m pytest` from `backend/` for backend changes and `npm run build` from `frontend/` for frontend changes.
7. Review the diff for regressions, sensitive data, accessibility, and unapproved dependencies. Report test outcomes and limitations accurately.

## Completion report

Summarize behavior changed, files/components affected, validation commands and outcomes, compatibility/security considerations, and any remaining risk.
