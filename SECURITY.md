# Security Policy

helm-charts ships the Helm chart that installs the Mirops operator (`oci://ghcr.io/miropshq/charts/mirops`, also listed on Artifact Hub). We take its security seriously and appreciate responsible disclosure.

## Supported versions

Security fixes land on the latest chart version. We recommend always installing the most recent one.

| Version | Supported |
| --- | --- |
| latest release | ✅ |
| older releases | ❌ (please upgrade) |

## Reporting a vulnerability

**Please do not open a public issue for security vulnerabilities.**

Report privately through either channel:

- **GitHub private vulnerability reporting** — *Security → Report a vulnerability* on the repository.
  This opens a private advisory visible only to the maintainers.
- **Email** — [security@mirops.com](mailto:security@mirops.com).

Please include a description of the issue and its impact, steps to reproduce, and the affected chart version(s), your Helm and Kubernetes versions, and the values you installed with (redacted).

### What to expect

- **Acknowledgement** within a few business days.
- An assessment and, if confirmed, a fix timeline shared with you.
- Credit in the advisory once a fix is released, unless you prefer to remain anonymous.

## Scope & hardening notes

- **RBAC.** The chart creates two ClusterRoles. The **controller manager** reads cluster state and writes
  only Mirops' own resources, its CRDs, leases and events. The **remediation manager** can delete pods,
  scale Deployments and cordon nodes — only to run a RemediationPlan a person approved. Review both
  before widening them.
- **Report destinations.** For S3 or Azure Blob, prefer cloud identity (IRSA or EKS Pod Identity, Azure
  Workload Identity, set through the service account's annotations) over long-lived keys.
- **The report service.** `mirops-reports` (port 8084) serves reports over plain HTTP inside the cluster
  with no authentication. Restrict it with a NetworkPolicy if that matters in your cluster.
- **Reports are sensitive** — they list workloads, namespaces, volumes and versions.

Thank you for helping keep Mirops and its users safe.
