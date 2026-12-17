# Security Policy

## Reporting a vulnerability
Please do not open a public issue for security problems.
Report vulnerabilities privately through **Security → Report a vulnerability** in this repository.

You can expect an initial response within 5 business days.

## Supported versions
Only the latest image published from `main` is supported.

## Security controls in this repository
- Trivy image and Dockerfile scanning (blocking on fixable CRITICAL/HIGH)
- SBOM (CycloneDX) for every build
- Signed build provenance, verified before every deploy
- Actions pinned by commit SHA, audited with zizmor
- Dependabot with a 7-day cooldown
