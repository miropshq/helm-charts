# Contributing to helm-charts

Thanks for your interest in the Mirops Helm chart — it installs the operator that keeps a live mirror of your Kubernetes cluster. Contributions of all kinds are welcome: bug reports, features, and docs.

By participating you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

## The ecosystem

Mirops keeps a live mirror of your Kubernetes cluster — every workload, Service, volume and add-on, what
depends on what, and what is broken right now — so you know what a failure or a change would break
before it happens. It's a few repositories that work together:

| Repo | What it is |
| --- | --- |
| **mirops** | The operator. Keeps the live **ClusterMirror** — the cluster's dependency graph and what's at risk right now — and publishes it as a report; runs upgrade analysis when it's turned on. |
| **mirops-cli** | `mirops scan` — checks a change, a namespace's state or a Kubernetes upgrade against those reports, in CI. |
| **mirops-action** | The GitHub Action that installs the CLI and runs `mirops scan` in a workflow. |
| **mirops-headlamp-plugin** | The Headlamp plugin that shows the mirror and the upgrade analyses. |
| **helm-charts** (this repo) | The Helm chart that installs the operator. |
| **mirops-compat** | The community add-on ↔ Kubernetes compatibility matrix that upgrade analysis checks add-ons against. |

The operator's behavior lives in **mirops**; this repo only packages and configures it.

## Getting started

Prerequisites: [Helm](https://helm.sh) 3.14 or newer (or Helm 4), `kubectl`, and a cluster (minikube
works) to install into.

```bash
helm lint mirops-operator
helm template mirops mirops-operator --namespace mirops > /dev/null
helm install mirops ./mirops-operator --namespace mirops --create-namespace --wait
```

> **CRDs**: the chart ships none — the operator installs its CRDs at startup, so they always match the
> operator version.

## Making a change

1. **Fork** and branch from **`main`** (`feat/…`, `fix/…`, `docs/…`).
2. Keep the change focused. Bump `version` in `Chart.yaml` for a change that should be published; keep
   `appVersion` and the image tags on the operator release you target.
3. Run `helm lint` and `helm template`, and install it on a test cluster.
4. Open a PR **against `main`** with a Conventional Commits title.

### Commit & PR conventions

PR titles follow **[Conventional Commits](https://www.conventionalcommits.org/)**. Pull requests are
squash-merged, so the title becomes the commit on `main`:

```
feat: …      # a new feature
fix: …       # a bug fix
docs: …      # documentation only
ci: …        # CI and release workflows
refactor: …  # no behavior change
test: …      # tests only
chore: …     # tooling, dependencies
```

Here the title doesn't pick the version — `Chart.yaml` does (see below). A breaking change to values
still adds a `!` (`feat!: …`).

## How releases work

Every change goes **branch → `main`**, squash-merged. On each merge, the release workflow publishes the
chart to `oci://ghcr.io/miropshq/charts/mirops` **only when `Chart.yaml`'s `version` is new** — a
change that doesn't bump it (docs, CI) publishes nothing. Artifact Hub picks up each new version.

## Reporting bugs & requesting features

Open an issue with what you expected, what happened, the chart version, your Helm and Kubernetes versions, and the values you installed with (redacted). For security issues, **do not** open a public issue — see [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contributions are licensed under the project's
[Apache License 2.0](LICENSE).
