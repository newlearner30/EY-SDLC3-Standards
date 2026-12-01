# CI/CD Practices

## Continuous integration

The callable workflow `.github/workflows/reusable-project-ci.yml` runs the supported backend tests and frontend production build for the current application layout. To use it, add a caller workflow in the application repository:

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  validate:
    uses: OWNER/EY-SDLC3-Standards/.github/workflows/reusable-project-ci.yml@v1
```

Replace `OWNER` with the standards repository owner and use a reviewed immutable commit SHA for security-sensitive production reuse. When the workflow is in the same application repository, `uses: ./.github/workflows/reusable-project-ci.yml` may be used. Keep required check names stable when configuring branch protection.

CI is evidence, not approval: require independent review, passing checks, and resolved risk findings before merge. Never put secrets in PR validation. A check that did not run is not green.

## Supply-chain and security checks

- Enable Dependabot version updates/security alerts for Python, npm, and GitHub Actions.
- Review dependency diffs and changelogs; run relevant tests before merging.
- Add GitHub dependency review and secret scanning/code scanning according to organization entitlements and policy.
- Keep workflow permissions minimal, pin actions to immutable SHA references for production, and review updates.
- Do not execute untrusted PR code with write permissions or access to deployment secrets.

## Delivery and deployment

No deploy workflow is enabled by this framework because target hosting, environments, secrets, approvals, and rollback mechanisms are not defined by the current project. Before enabling deployment:

1. Document supported environments, owners, configuration, data boundaries, and service dependencies.
2. Define artifact provenance, versioning, promotion, health checks, and rollback/recovery.
3. Store environment-specific secrets in a managed secret store; never build production artifacts from untrusted PR code.
4. Protect production with a GitHub Environment, least-privilege credentials, and required human approval.
5. Deploy the same immutable artifact through environments where practical; verify health and acceptance signals after promotion.
6. Stop or roll back on failed health checks or unacceptable user impact; document the incident and follow-up.

## Branch and release governance

Protect the default branch. Require PRs, CI checks, independent approval, conversation resolution, and restricted force-push/deletion. Use short-lived feature branches. Tag reviewed releases and publish concise change notes including compatibility, data changes, operational steps, and recovery guidance.
