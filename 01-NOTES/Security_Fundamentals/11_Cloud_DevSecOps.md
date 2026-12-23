# Cloud Security, Containers and DevSecOps

## 1. Cloud shared responsibility

Cloud providers secure parts of the underlying service; customers remain responsible for many workloads, identities, data, configurations and access policies. The exact boundary depends on IaaS/PaaS/SaaS and the provider service.

## 2. Cloud foundations

Learn one provider first (AWS or Azure recommended), then compare with GCP:
- IAM: users, roles, policies, federation and least privilege.
- Network controls: VPC/VNet, subnets, route tables, security groups/firewalls and private endpoints.
- Storage: bucket/blob permissions, encryption, versioning, lifecycle and public-access controls.
- Compute: VMs, managed services, containers and serverless functions.
- Key management/secrets: KMS, Key Vault or Secret Manager.
- Logging: control-plane audit logs, network flow logs and workload logs.
- Posture management: inventory, misconfiguration detection and policy-as-code.

## 3. Cloud risks

Over-permissive IAM, public storage, exposed management ports, leaked secrets, unpatched images, insecure metadata access, inadequate logging, weak segmentation and accidental data exposure.

## 4. Containers

Docker packages an application and dependencies. Learn images vs containers, Dockerfiles, registries, volumes, networks, namespaces and cgroups. Run as non-root when possible, use minimal trusted base images, pin versions/digests, scan dependencies and avoid embedding secrets in images.

## 5. Kubernetes

Learn clusters, nodes, pods, deployments, services, namespaces, ConfigMaps, Secrets, RBAC, service accounts, network policies, admission controls, image provenance and audit logs. Kubernetes Secrets are not automatically a complete secret-management solution; encryption at rest and access restrictions matter.

## 6. DevSecOps

Integrate security into the software delivery lifecycle:
- SAST: static application security testing.
- DAST: dynamic testing of running apps.
- SCA: software composition/dependency analysis.
- Secret scanning.
- IaC scanning.
- Container image scanning.
- SBOM: software bill of materials.
- CI/CD controls, signed artefacts and protected environments.

Tools: Semgrep, Trivy, Checkov, Gitleaks, GitHub Actions and Terraform. Learn what findings mean and validate false positives.

## 7. Safe practice

Cloud services may incur charges. Check current limits, billing alerts and teardown steps before using a free/student tier. Never expose cloud credentials. Use lab accounts and intentionally vulnerable cloud training environments; do not test other tenants/resources.

## Resources

- [AWS Skill Builder](https://skillbuilder.aws/)
- [Microsoft Learn — Azure](https://learn.microsoft.com/en-us/training/azure/)
- [Google Cloud training](https://cloud.google.com/learn/training)
- [Docker docs](https://docs.docker.com/)
- [Kubernetes docs](https://kubernetes.io/docs/home/)
- [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials)
- [Trivy](https://trivy.dev/)
- [Semgrep](https://semgrep.dev/)
- [Checkov](https://www.checkov.io/)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
