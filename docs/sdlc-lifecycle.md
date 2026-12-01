# SDLC Lifecycle and Quality Gates

The team uses a defined, repeatable lifecycle with traceability from a user need to a verified release and operational feedback. Scale documentation to risk; do not create ceremony that does not improve assurance.

## 1. Discover and plan

- Record the user problem, stakeholders, acceptance criteria, priority, and linked issue.
- Identify data sensitivity, affected users, failure impact, dependencies, and accessibility requirements.
- Split work into independently reviewable changes. Identify which backend routes/services/models and frontend API/UI boundaries are affected.
- Define how success will be demonstrated and whether rollout, migration, or rollback work is needed.

**Gate:** acceptance criteria and scope are testable; high-impact risks have an owner and mitigation.

## 2. Design

- Describe the data flow, API contract, validation, errors, and compatibility implications.
- Preserve the current separation of route, model, service, API-client, and UI responsibilities.
- Consider misuse cases, authorization, privacy, resilience, observability, and operational support.
- Record material decisions in a lightweight decision record with context, options, decision, and consequences.

**Gate:** a reviewer can understand the proposed behavior and risk before implementation begins.

## 3. Implement

- Use a short-lived branch and small cohesive commits/pull requests.
- Follow repository standards and use supported language/framework patterns.
- Keep changes backward-compatible by default. Deliberate contract changes require an impact and transition plan.
- Avoid unrelated refactoring and unapproved architecture, persistence, dependency, or infrastructure changes.

**Gate:** code and documentation are ready for independent review; no secrets or real customer data are present.

## 4. Verify

- Derive tests from acceptance criteria and risk, including success, invalid input, boundary, and failure cases.
- Run backend pytest for backend changes and the frontend production build for frontend changes.
- Verify end-to-end behavior across the API/UI boundary when an integration changes; record manual evidence if no automated browser suite exists.
- Check accessibility and error/loading/empty states for UI changes.

**Gate:** required checks are green and acceptance criteria have evidence. A failed or skipped required check blocks merge unless an authorized, documented exception is approved.

## 5. Review and secure

- Require an independent review; the author must not self-approve.
- Verify correctness, compatibility, test quality, data handling, accessibility, maintainability, and operational impact.
- Review dependency and workflow changes, least privilege, secret exposure, and applicable security findings.
- Resolve blocking comments. Document accepted residual risk with an accountable approver and expiry/revisit date.

**Gate:** approved review, green required checks, and no unresolved critical/high security or reliability findings.

## 6. Release

- Merge only through protected-branch controls and approved checks.
- Identify release contents, owner, environment, dependencies, monitoring, and rollback/recovery procedure.
- Use a protected environment and human approval for production deployment; do not expose production credentials to untrusted pull-request code.
- Communicate user-visible changes and API compatibility impacts.

**Gate:** release authorization and recovery plan are in place. Deployments remain disabled until environments, ownership, and operational readiness are explicitly configured.

## 7. Operate and improve

- Monitor health, error rates, latency, and user-impacting inventory/API failures using approved observability.
- Handle incidents through the organization's response process; preserve evidence securely and limit access.
- Review incidents, defects, escaped changes, and delivery bottlenecks; create tracked improvement actions.
- Revisit standards after incidents, significant architecture changes, and at least quarterly.

## Traceability and process measures

Link requirement/issue → pull request → checks/review → release. Track measures only when definitions and data quality are agreed. Useful candidates include change lead time, deployment frequency, change failure rate, time to restore service, escaped defect rate, and required-check pass rate. Define numerator, denominator, time window, owner, and target before comparing teams; do not use metrics as individual performance scores.

## Exception handling

Exceptions to required gates must be documented on the change with the reason, risk, compensating control, approver, and expiration/review date. A skipped check is never silently treated as a pass.
