---
name: release-readiness
description: Evaluate a change for approved release, operational readiness, security, compatibility, and recovery. Use before tagging or deploying.
---

# Release Readiness

1. Confirm traceability to approved work and acceptance evidence.
2. Confirm independent review, passing required checks, and no unresolved blocking findings.
3. Review API/data compatibility, dependency changes, release notes, and operational impact.
4. Confirm named owner, target environment, authorized credentials, monitoring/health checks, and tested rollback or recovery.
5. Require protected-environment approval for production. If deployment readiness is undefined, return no-go and list the missing controls.
6. Record go/no-go evidence and residual risks; do not silently waive gates.
