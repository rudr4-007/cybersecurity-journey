# Cloud Security: AWS, Azure and Google Cloud

## Shared responsibility

Cloud providers secure facilities, hardware and portions of managed services; customers remain responsible for identity, data, configuration, workload, application and many network controls. The exact boundary changes with IaaS, PaaS, SaaS and managed-service type. Read the provider's responsibility model for each service.

## Cloud architecture concepts

Learn regions, availability zones, global services, accounts/subscriptions/projects, resource hierarchy, IAM, network virtualisation, compute, object/block/file storage, managed databases, serverless functions, containers, key management, secrets, logging and monitoring. Separate production, development, security tooling and shared services using accounts/projects and policy boundaries.

## IAM

Identity and Access Management controls principals, roles, policies, permissions, sessions and trust relationships. Use least privilege, federated identity, MFA, workload identity/managed identities, short-lived credentials and permission boundaries. Avoid long-lived access keys and wildcard administrator policies. Review cross-account/cross-subscription trust and external identities.

## AWS concepts

- Organizations and accounts create administrative boundaries.
- IAM users, groups, roles and policies govern permissions.
- STS issues temporary credentials.
- VPC, subnets, route tables, security groups and network ACLs control connectivity.
- S3 bucket policies, object ownership, public access block, versioning and encryption protect object storage.
- CloudTrail records API activity; Config records resource configuration; GuardDuty detects selected threats; Security Hub aggregates findings depending on services/region.
- KMS manages encryption keys; Secrets Manager/Parameter Store store configuration/secrets with different capabilities.

Protect the root user, avoid root access keys, enable MFA, use account-level guardrails, centralise logs, restrict public storage and test recovery. AWS free tiers and training labs can incur charges; set budgets and delete resources.

## Azure concepts

- Entra ID provides cloud identity, app registrations, service principals and managed identities.
- Azure RBAC grants resource-plane access; Entra roles govern identity directory functions.
- Management groups/subscriptions/resource groups define hierarchy.
- VNets, subnets, NSGs, route tables, private endpoints and firewalls shape connectivity.
- Storage accounts, Key Vault, Defender for Cloud, Azure Monitor and Microsoft Sentinel support protection/monitoring.

Use Conditional Access, phishing-resistant MFA, PIM/JIT privilege where available, managed identities, private endpoints, policy/blueprints as appropriate, diagnostic settings and central log retention. Distinguish control plane from data plane permissions.

## Google Cloud concepts

Projects, folders and organisations form resource hierarchy. IAM roles and service accounts control access. VPC networks, firewall rules, routes, Cloud Storage, Cloud KMS, Secret Manager, Cloud Audit Logs, Security Command Center and organization policies provide security capabilities. Use workload identity federation and avoid downloaded service-account keys where possible.

## Cloud network security

Understand public/private subnets, route tables, NAT gateways, internet gateways, private endpoints, peering, transit hubs, security groups/firewall rules, DNS, load balancers and egress paths. Private IP does not guarantee safety if routing or identity policy is broad. Review ingress and egress and avoid exposing management services.

## Logging and incident response

Centralise identity, API, control-plane, network, workload, object-storage and key-management logs. Protect log accounts from workload admins, set retention, detect disabled logging, and monitor credential creation/use, policy changes, public exposure and unusual data access. Cloud incidents often require provider audit logs and identity event correlation.

## Serverless and containers

Functions still need secure identity, dependency management, input validation, event-source authentication, secrets, egress and logging. Containers require image provenance, minimal base images, non-root users, read-only filesystems where feasible, capability reduction and runtime monitoring. Kubernetes security is in the DevSecOps note.

## Cloud incident response

Preserve snapshots/logs, identify compromised principals, revoke sessions/keys, contain network exposure, inspect control-plane changes, assess data access and rotate dependent secrets. Avoid destroying a compromised instance before evidence and business continuity considerations are addressed.
