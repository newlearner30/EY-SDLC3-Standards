---
name: release-readiness
description: Produce an evidence-based go/no-go decision for releasing a change.
agent: agent
---

Assess this release candidate: ${input:release:Provide the PR, tag, or change summary}

Use the release-readiness skill. Verify review/check evidence, acceptance criteria, compatibility, security findings, release notes, environment approval, monitoring, and recovery plan. Clearly mark each item pass/fail/not evidenced. Return no-go when a required control is absent; do not infer passing evidence.
