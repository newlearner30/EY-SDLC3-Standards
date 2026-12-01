# Contributing

## Before implementation

- Link work to an issue or approved change request.
- State observable acceptance criteria and identify affected backend/frontend boundaries.
- Consider API compatibility, product data lifecycle, privacy, security, accessibility, and operational impact.
- For a material architecture or data-model change, obtain design review and document the decision before implementation.

## Development

- Follow `AGENTS.md`, `.github/copilot-instructions.md`, and the scoped instructions under `.github/instructions/`.
- Keep changes cohesive and reviewable. Do not bundle unrelated refactoring or introduce dependencies without a clear, reviewed need.
- Update focused tests and relevant documentation with behavior changes.
- Keep secrets, customer data, and internal production data out of source, tests, logs, prompts, and pull requests.

## Validate

From `backend/`:

```powershell
python -m pytest
```

From `frontend/`:

```powershell
npm ci
npm run build
```

Run the relevant checks for all changed layers. The current frontend does not define a test or lint script; do not report either as run. If frontend behavior changes, include documented manual or acceptance-test evidence until an approved automated UI test harness exists.

## Pull request

Use the pull request template. Link the issue, describe user-visible and API effects, list validation results, and note data/security risks, deployment dependencies, and rollback steps. Request review from an independent maintainer and resolve all blocking feedback before merge.

## Review expectations

Review for correctness, maintainability, compatibility, test quality, accessibility, security, privacy, and operations. Raise findings with actionable evidence and severity; do not approve unresolved critical/high risks. The author remains responsible for tests and acceptance evidence.
