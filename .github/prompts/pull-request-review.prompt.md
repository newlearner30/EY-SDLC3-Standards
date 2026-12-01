---
name: pull-request-review
description: Review a change for correctness, regression risk, quality evidence, and security.
agent: agent
---

Review the current diff against its linked request and acceptance criteria. Inspect directly related callers/tests. Prioritize actionable defects, compatibility breaks, missing tests, accessibility regressions, data exposure, and security/operational risks. Report findings first with severity and file/line evidence, then questions and validation gaps. Do not modify files or report speculative concerns as confirmed findings.
