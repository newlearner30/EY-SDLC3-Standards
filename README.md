# EY SDLC Level 3 Standards

A reusable, project-aware software delivery framework for the Reliance Digital Store Operations portal. It standardizes how the team plans, designs, implements, verifies, secures, releases, and improves the application while keeping changes consistent with the existing architecture.

> “Level 3” describes a defined and repeatable team process. It is not a claim of CMMI appraisal, ISO certification, or compliance certification.

## Project baseline

- **Backend:** Python 3.11+, FastAPI, Pydantic, pytest; source under `backend/`.
- **Frontend:** React 18, JavaScript ES modules, Vite; source under `frontend/`.
- **Current product behavior:** in-memory `_PRODUCTS`; no database or persistence layer.
- **Responsibilities:** routes and HTTP behavior in `backend/app/main.py`; models in `backend/app/models.py`; product operations in `backend/app/services/product_service.py`; browser API boundary in `frontend/src/api.js`; UI state and rendering in `frontend/src/App.jsx`.
- **Validation:** `python -m pytest` from `backend/`; `npm ci` and `npm run build` from `frontend/`. No frontend test or lint script is currently defined.
- Preserve `/health`, `/api/products`, `/api/products/low-stock`, `/api/products/{product_id}`, the current response shapes, the API base URL, and the `http://localhost:5173` CORS origin unless an approved change explicitly requires otherwise.

These are constraints derived from the current application, not assumptions that every future service must use the same stack.

## Adopt in the application repository

1. Copy `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md`, `.github/copilot-instructions.md`, `.github/instructions/`, `.github/agents/`, `.github/skills/`, `.github/prompts/`, and `.github/workflows/reusable-project-ci.yml` into the application repository.
2. Keep the application-specific baseline in the instructions synchronized with its architecture; update it in the same change that alters architecture or supported commands.
3. Add a caller workflow using the example in [CI/CD practices](docs/cicd.md) to run the reusable checks on pull requests and pushes to the protected branch.
4. Configure repository rules to require pull requests, the CI checks, and at least one independent approval; restrict direct pushes and force pushes to protected branches.
5. Tailor team ownership, incident contacts, environments, and release approvals locally. Do not copy placeholder contacts or invent production access.

## Lifecycle and gates

| Stage | Required evidence before moving forward |
| --- | --- |
| Discover and plan | User story, acceptance criteria, risk/data classification, and linked work item |
| Design | Affected components, API/UI compatibility, failure paths, and security/privacy considerations; document material decisions |
| Implement | Small reviewable changes following architecture and coding standards; no unrelated behavior changes |
| Verify | Focused tests, backend suite and/or frontend production build as applicable; acceptance criteria demonstrated |
| Review and secure | Independent review, least-privilege/data-handling checks, dependency and secret checks, and resolved blocking findings |
| Release | Approved change, green required checks, release notes, rollback/recovery plan, and authorized environment approval |
| Operate and improve | Monitor service health and user-impacting signals, handle incidents, and feed lessons into backlog and standards |

Use the [lifecycle guide](docs/sdlc-lifecycle.md), [testing guide](docs/testing.md), [security guide](docs/security.md), and [CI/CD guide](docs/cicd.md) for detailed controls.

## Repository contents

- `.github/copilot-instructions.md` — project-wide Copilot context.
- `.github/instructions/` — scoped backend, frontend, testing, and security rules.
- `.github/agents/` — specialist implementation, coding-standards, QA, security, and release roles.
- `.github/skills/` — reusable delivery, API contract, test, and release-readiness playbooks.
- `.github/prompts/` — repeatable feature, review, and release workflows.
- `.github/workflows/reusable-project-ci.yml` — callable backend and frontend validation workflow.
- `docs/` — lifecycle, test, security, and CI/CD operating procedures.
- `CONTRIBUTING.md`, `SECURITY.md`, and templates — team collaboration and governance.

## Tailoring and maintenance

Standards are versioned with the application or consumed from a reviewed tagged release. Changes to required gates need team review, documented rationale, and an adoption plan. Review the architecture baseline and these controls at least quarterly and after material architecture changes or incidents.
