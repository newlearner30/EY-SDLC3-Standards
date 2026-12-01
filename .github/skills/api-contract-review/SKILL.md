---
name: api-contract-review
description: Review FastAPI route or client changes for compatibility, validation, errors, and consumer impact. Use when an API contract or backend/frontend integration changes.
---

# API Contract Review

1. Enumerate affected routes, request inputs, response models/shapes, status codes, and frontend consumers.
2. Verify integer product identifiers, the existing not-found response, input constraints, search normalization, and low-stock threshold semantics where applicable.
3. Check success, empty, invalid-input, not-found, and server-failure behavior.
4. Check whether clients remain compatible. For a breaking change, require explicit approval, transition/versioning plan, and coordinated frontend updates.
5. Add focused API integration tests and cross-layer evidence.
6. Report contract differences explicitly; never rely on undocumented behavior.
