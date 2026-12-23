# Project: Secure Cloud Application and DevSecOps Pipeline

## Purpose

Build a small application in a cloud account you control, then secure its identity, network, storage, build pipeline, dependencies, logs and deployment. Free training is available, but deployed cloud resources can incur charges. Set budgets/alerts and remove resources after tests.

## Reference architecture

```text
Developer -> Git repository -> CI pipeline
                         |-> tests / SAST / SCA / secret scan
                         |-> container and IaC scan
                         |-> signed build + SBOM
                         v
                 registry / artefact store
                         v
             private workload + managed identity
                         v
        private database/object storage + KMS
                         v
               audit logs / security alerts
```

## Cloud controls

Use separate environments/accounts/projects; MFA/federated identity; workload identity; least-privilege roles; private networking; narrow ingress/egress; encrypted storage; managed key/secret services; audit logs; vulnerability management; and tested backups. Avoid long-lived access keys and broad administrator roles.

## CI/CD controls

Protect branches, require reviews, pin actions/dependencies, restrict token permissions, isolate runners, separate build and deploy identities, avoid exposing secrets to untrusted pull requests, scan source/dependencies/IaC/images and protect release signing keys. Use short-lived OIDC federation where supported.

## Tools

GitHub Actions, Semgrep/CodeQL, Trivy, Checkov, Gitleaks, Docker, Terraform, CycloneDX/SPDX SBOM tools and cloud-native logging/security services. Tool availability and free-tier limits vary; review official terms.

## Validation

Test that public access is absent unless required, identities cannot access unrelated resources, logs are enabled/protected, vulnerable dependencies are reported, leaked dummy secret is caught before release and an unapproved deployment is blocked. Use non-sensitive dummy values only.

## Deliverables

Architecture diagram, threat model, IAM matrix, network diagram, Terraform source, pipeline YAML, SBOM, scan outputs, deployment evidence, cloud cost teardown proof and recovery instructions. Never publish account secrets, private endpoints or sensitive identifiers.
