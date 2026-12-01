---
name: test-and-verify
description: Select and run project-supported tests and builds with evidence tied to acceptance criteria. Use for bug fixes, features, and pre-merge verification.
---

# Test and Verify

1. Map each acceptance criterion and high-risk regression to a verification case.
2. Reuse existing pytest integration patterns and isolate mutable product fixtures.
3. Run backend checks from `backend/` with `python -m pytest`; run frontend compilation from `frontend/` with `npm run build`.
4. For cross-layer behavior, verify API and user-visible results; record manual evidence if no browser test framework exists.
5. Report exact commands, outcomes, and skipped checks. Do not claim build success proves runtime behavior or that a check ran when it was skipped.
