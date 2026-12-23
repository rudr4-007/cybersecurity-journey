# DevSecOps, Docker, Kubernetes, Terraform and Software Supply-Chain Security

## DevSecOps principles

DevSecOps integrates security controls into software delivery and operations. Controls should be repeatable, versioned, automated where reliable and paired with human review. Security gates should be risk-based and actionable rather than a collection of noisy scanners.

## GitHub and CI/CD security

Protect branch rules, review requirements, workflow permissions, deployment environments and release credentials. Pin third-party Actions to immutable commit SHAs where possible; review maintainers and updates. Use OIDC/workload federation rather than long-lived cloud secrets when supported. Separate build/test/deploy identities, restrict token scopes, avoid exposing secrets to untrusted pull requests and protect runners from cross-job contamination.

## Docker concepts

An image is a layered template; a container is a running instance. Registries store images. Volumes and bind mounts persist/share data. Networks connect containers. Docker daemon/socket access is highly privileged because control of the daemon often permits host-level effects.

Security principles:
- Use trusted, minimal, maintained base images.
- Pin image digests for reproducibility where appropriate.
- Run as non-root; drop Linux capabilities.
- Avoid privileged mode and host namespace sharing.
- Set read-only root filesystems where feasible.
- Restrict mounts and secrets; never bake secrets into image layers.
- Scan images and dependencies; rebuild after fixes.
- Sign/verify images and track provenance.
- Set CPU, memory and PID limits.

## Kubernetes architecture

A cluster includes control plane and worker nodes. Core objects include Pod, Deployment, ReplicaSet, StatefulSet, DaemonSet, Service, Ingress/Gateway, ConfigMap, Secret, Namespace, ServiceAccount, Role/ClusterRole and bindings. The API server is a critical control plane; etcd stores cluster state and must be protected.

## Kubernetes security

- RBAC least privilege; avoid cluster-admin for workloads.
- Pod Security Standards and admission controls.
- NetworkPolicies with a default-deny model where feasible.
- Restrict hostPath, privileged containers, hostPID/hostNetwork and dangerous capabilities.
- Use dedicated service accounts and disable token automount when unnecessary.
- Encrypt secrets at rest and use external secret managers where suitable.
- Protect API server, kubelet, etcd and ingress.
- Scan images, manifests and cluster configuration.
- Enable audit logs and runtime monitoring.
- Patch control plane, nodes and addons.

## Terraform and Infrastructure as Code

Terraform defines resources declaratively. State maps configuration to actual resources and can contain sensitive attributes; protect it with access controls, encryption, locking and versioning. Use modules, variables, outputs, validation and plan review. Never commit credentials/state files containing secrets. Plan/apply privileges must be restricted.

## Security scanning tools

- Trivy: scans container images, filesystems, repositories, IaC and SBOM-related data.
- Checkov: policy checks for Terraform/Kubernetes and other IaC.
- Semgrep: static code analysis and custom rules.
- Gitleaks: secret scanning.
- Dependency tools: identify vulnerable packages and licences.
- SAST/DAST tools: source and running-app analysis.

Each scanner has coverage gaps and false positives. Configure policy, review output, pin versions and verify that CI actually fails or reports as intended.

## SBOM and provenance

A Software Bill of Materials inventories components and dependency relationships. CycloneDX and SPDX are common SBOM formats. SLSA describes supply-chain build integrity levels/practices. Provenance records how an artifact was built. Signatures and attestations help verify origin/integrity. SBOM alone does not prove software is safe; it enables vulnerability and licence analysis.

## Supply-chain threats

Risks include compromised dependencies, typosquatting, maintainer account takeover, malicious CI steps, poisoned build caches, exposed signing keys, artifact substitution, dependency confusion and untrusted plugins. Use dependency pinning, lockfiles, allowlists, code review, provenance, signing, isolated builders and incident response for compromised packages.
