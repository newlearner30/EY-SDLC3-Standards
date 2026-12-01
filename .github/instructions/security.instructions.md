---
applyTo: "**"
---

# Security Guardrails

- Treat user input and external data as untrusted. Validate at boundaries and encode for the output context.
- Do not add secrets, tokens, private keys, personal/customer data, or production records to source, tests, prompts, logs, or artifacts.
- Keep CORS, data exposure, permissions, and dependencies to the minimum required; do not add auth/persistence/deployment infrastructure without explicit approval.
- Never treat frontend visibility as authorization. Enforce access controls server-side when protected behavior is introduced.
- Avoid unsafe HTML rendering, executable string construction, and detailed internal error responses.
- For changes affecting trust boundaries or sensitive operations, document threats, mitigations, and residual risk in the PR.
- Follow the repository's private vulnerability-reporting process; do not publish exploit details.
