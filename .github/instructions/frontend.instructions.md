---
applyTo: "frontend/src/**/*.{js,jsx}"
---

# Frontend Standards

- Keep HTTP access and URL construction in `frontend/src/api.js`; preserve the API base `http://127.0.0.1:8000` unless configuration is explicitly approved.
- Keep product, search, loading, and error state in `frontend/src/App.jsx`; do not add state libraries or UI frameworks for a local feature without approval.
- Encode search values with `encodeURIComponent`; surface request failures and avoid stale updates after unmount.
- Preserve stable `product.id` keys, accessible labels, error alerts, semantic table markup, loading/error/empty states, and existing behavior.
- Do not put secrets or sensitive data in client-side code; browser bundles are public.
- Validate frontend changes with `npm run build` from `frontend/`. No frontend test or lint script currently exists.
