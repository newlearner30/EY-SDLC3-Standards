# Security and Privacy Practices

Apply controls proportionate to data sensitivity and impact. Keep the current application architecture intact unless a separately reviewed requirement changes it.

## Threat review

For new routes, data flows, integrations, or privileged operations, identify assets, trust boundaries, actors, abuse cases, and mitigations before implementation. At minimum consider unauthorized access, injection, excessive data exposure, denial of service, dependency compromise, and accidental secret disclosure.

## Application controls

- Validate input at the API boundary with typed constraints; enforce business rules in the service layer.
- Use parameterized access patterns if persistence is approved; never build executable queries from user strings.
- Keep CORS limited to explicitly approved origins. The existing frontend origin is `http://localhost:5173`.
- Return only necessary fields. Avoid leaking stack traces, internal paths, credentials, tokens, or customer data in errors and logs.
- Apply authentication and authorization on server-side endpoints before introducing sensitive or privileged capabilities.
- Encode untrusted text for its rendering context; avoid unsafe HTML injection.
- Set explicit limits/timeouts and safe error handling for future external calls.

## Data and secrets

- Classify data; use synthetic fixtures in code, tests, screenshots, and examples.
- Do not put credentials in code, issues, prompts, logs, build artifacts, or workflow output. Use an approved secret store and rotate any exposed credential.
- Restrict production data access, retention, exports, and logs to approved purposes and roles.
- Never send source code, credentials, or personal data to unapproved third-party tools or services.

## Dependencies and automation

- Review dependency provenance, support status, scope, and advisories before adding/upgrading packages.
- Use lockfiles (`frontend/package-lock.json`) and reproducible installs (`npm ci`); pin/record backend dependencies according to the existing requirements policy.
- Configure automated dependency alerts/updates and review each proposed change with relevant tests.
- Grant Actions only required permissions, default to read-only, scope write permissions per job, and do not expose secrets to forked/untrusted PR code.
- Pin third-party Actions to reviewed immutable commit SHAs in production; automate safe updates and review them.

## Findings and incidents

Prioritize by exploitability and impact. Block release on unresolved critical/high issues. Document any accepted residual risk with approver and expiry. Follow the private process in `SECURITY.md`; rotate credentials and use incident procedures when exposure is suspected.
