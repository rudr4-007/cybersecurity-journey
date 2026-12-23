# Project: Automated DevSecOps Pipeline

## Purpose

Create a CI pipeline that tests code, scans dependencies and secrets, checks infrastructure/container configuration, creates an SBOM and produces a reproducible build. Use a non-sensitive sample application.

## Pipeline stages

1. Checkout source with minimal token permissions.
2. Install pinned toolchain/dependencies from trusted registries.
3. Run formatting, linting, unit/integration tests.
4. Run SAST and upload reports.
5. Run dependency/SCA and licence policy checks.
6. Run secret scanning; never print secret values.
7. Build a minimal non-root container image.
8. Scan image and IaC using Trivy/Checkov or equivalents.
9. Generate SBOM (CycloneDX/SPDX).
10. Sign/attest artefacts where supported.
11. Deploy to a test environment using short-lived identity.
12. Run DAST against the controlled test deployment.
13. Require review/approval for production deployment.

## GitHub Actions security

Use read-only `GITHUB_TOKEN` by default; assign permissions per job; pin third-party actions; isolate runners; avoid exposing secrets to untrusted pull requests; protect environments; use OIDC to obtain temporary cloud roles; avoid logging credentials; and separate build from deploy identities.

## Policy and exceptions

Define severity thresholds, owner, suppression rationale, ticket, expiry and compensating control. Avoid permanent blanket ignores. Treat findings as code and track trends. Scanner results need triage.

## Validation

Use dummy vulnerable dependencies, a deliberately introduced test secret and intentionally insecure IaC in a private test branch to verify pipeline detection. Remove all test artefacts and rotate any real secret if exposed. Confirm the pipeline's fail/pass conditions match intended policy.
