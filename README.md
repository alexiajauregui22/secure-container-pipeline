[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/alexiajauregui22/secure-container-pipeline/badge)](https://scorecard.dev/viewer/?uri=github.com/alexiajauregui22/secure-container-pipeline)
# Secure Container Pipeline

Flask app containerized with security best practices and deployed through a gated CI/CD pipeline in GitHub Actions.

## Pipeline
PR → build → smoke test → Trivy (Dockerfile + image) → SBOM
merge to main → push to GHCR by digest → signed build provenance
→ manual approval → provenance verification → production deploy

## Results
| | Initial | Final |
|---|---|---|
| HIGH/CRITICAL vulnerabilities | 3,164 | 47 (none fixable) |
| CRITICAL | 239 | 0 |
| Dockerfile misconfigurations | 2 | 0 |
| OS packages | 469 | 87 |

## Container hardening
- Slim base image with a supported Python version
- Multi-stage build
- Runs as non-root user
- HEALTHCHECK on /health
- Gunicorn as production server
- pip removed from the runtime image
- .dockerignore to keep secrets and unnecessary files out

## Production practices
- **Blocking scans:** fixable CRITICAL/HIGH vulnerabilities stop the pipeline
- **Smoke test:** the container must start and respond before publishing
- **SBOM (CycloneDX)** generated for every build
- **Deploy by digest**, never by mutable tags like `latest`
- **Signed build provenance**, verified before deploy
- **Manual approval** for the production environment
- **Least-privilege permissions** per job
- **Weekly scheduled scan** to catch new CVEs
- **Dependabot** for the base image, Python packages and GitHub Actions

## Accepted risks
47 HIGH vulnerabilities in OS packages have no fix available yet (status `affected`).
They are low risk in this context: the app runs as non-root, exposes only HTTP and
doesn't use the affected components (mount, systemd-homed). They are reviewed weekly.

## Pipeline security (securing the CI/CD itself)
| Control | Purpose |
|---|---|
| All actions pinned by commit SHA | Immune to tag rewriting (lesson from the March 2026 Trivy supply-chain attack) |
| zizmor workflow audits (blocking via ruleset) | Detects unpinned actions, template injection and credential leaks |
| No `${{ }}` inside `run:` | Expressions passed as environment variables to prevent code injection |
| `persist-credentials: false` | Git token not left on the runner disk |
| `permissions: {}` by default | Each job declares only the permissions it needs |
| Dependabot 7-day cooldown | New releases wait 7 days before adoption |
| Base image pinned by digest | Reproducible builds, updated through Dependabot PRs |
| Required checks from GitHub Actions only | Status checks cannot be spoofed by other integrations |
| OpenSSF Scorecard | Continuous measurement of supply-chain practices |

**Results:** zizmor 14 → 0 findings. Scorecard 5.3 → 6.0+ (remaining gaps: code review and contributor diversity, which require a team).
