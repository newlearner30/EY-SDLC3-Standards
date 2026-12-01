# Security Policy

## Reporting a vulnerability

Do not disclose suspected vulnerabilities, credentials, customer information, or exploit details in public issues or pull requests. Report them through GitHub's private vulnerability reporting for the application repository, or follow the organization's approved confidential security incident channel. If no private channel is configured, contact the repository owner privately to establish one before sharing sensitive details.

Do not include real customer or production data in a report. Provide a minimal, sanitized description, affected component/version, impact, and safe reproduction context.

## Handling and response

Repository maintainers should acknowledge private reports, restrict access to need-to-know responders, assess severity and affected versions, coordinate remediation and disclosure with the security owner, and record a sanitized resolution. Do not promise a response SLA until one is formally approved by the organization.

## Secure development baseline

- Use least privilege for application identities, GitHub Actions permissions, secrets, and environment access.
- Never commit tokens, passwords, private keys, personal data, or production records. Rotate exposed credentials immediately and follow incident procedures.
- Validate and constrain input at trust boundaries; use framework parameterization and output encoding rather than string-built queries or markup.
- Protect authorization and sensitive operations server-side; UI visibility is not an access control.
- Minimize sensitive data collection, retention, logging, and exposure in API responses.
- Review dependency updates and workflow changes; prefer supported versions and immutable action references in production workflows.
- Treat security checks as merge gates, not substitutes for code review or threat analysis.

See [Security practices](docs/security.md).
