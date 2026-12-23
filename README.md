# homeserver-cert-manager

cert-manager for the k3s homeserver, as a wrapper Helm chart. Deployed by the `cert-manager` Application in [homeserver-argocd](https://github.com/Tilusch/homeserver-argocd).

```
Chart.yaml                     # depends on jetstack/cert-manager (pins the version)
values.yaml                    # `letsencrypt:` issuer settings + upstream values under `cert-manager:`
templates/cluster-issuers.yaml # letsencrypt-staging + letsencrypt-prod, HTTP-01 through Traefik
```

## ClusterIssuers

`templates/cluster-issuers.yaml` is a custom template, because the upstream cert-manager chart installs no issuers. It renders one Let's Encrypt ClusterIssuer per entry in `letsencrypt.issuers`, using the HTTP-01 challenge. The issuers are in sync wave 1: Argo CD applies them after the cert-manager chart (wave 0) is healthy, so its webhook is up.

## Values

`values.yaml` holds the settings of the ClusterIssuers under `letsencrypt:`, and under `cert-manager:` only what differs from the defaults of the cert-manager chart. Each value has a row here that says why it is set:

| `values.yaml` | Why it is set |
|---|---|
| `letsencrypt.email` | The address of the Let's Encrypt account that both ClusterIssuers use. |
| `letsencrypt.ingressClassName` | The ingress class of the HTTP-01 solver: Traefik, which comes with k3s. |
| `letsencrypt.issuers` | One ClusterIssuer per entry, with its ACME server: staging to test, prod for real certificates. |
| `cert-manager.crds.enabled` | Installs the CRDs with the chart. The chart's default (`crds.keep`) leaves them in place on uninstall, and with them all certificates. |
| `cert-manager.resources` | Reserves CPU and memory for this component when Kubernetes schedules the pod. |
| `cert-manager.webhook.resources` | Reserves CPU and memory for this component when Kubernetes schedules the pod. |
| `cert-manager.cainjector.resources` | Reserves CPU and memory for this component when Kubernetes schedules the pod. |
| `cert-manager.prometheus.enabled` | ? Turns off the chart's Prometheus integration. |

A `?` marks an unknown reason. Missing explanations are reminders. A memory limit always needs a reason on its own row.

## First install

cert-manager needs no Secret from you: it keeps its Let's Encrypt account key in a Secret it creates itself (`<issuer>-account-key`), and the ClusterIssuers need no credentials.

1. The `cert-manager` Application in [homeserver-argocd](https://github.com/Tilusch/homeserver-argocd) installs this chart into the `cert-manager` namespace and renders the two ClusterIssuers. Push, and Argo CD does the rest.
2. Wait for the pods and the issuers:
   ```bash
   kubectl -n cert-manager get pods
   kubectl get clusterissuer
   ```
   Both issuers should show `READY=True`.
3. Point an Ingress at an issuer with the `cert-manager.io/cluster-issuer` annotation, see [Getting a certificate](#getting-a-certificate).

## Local preview

```bash
helm dependency update
```
```bash
helm template cert-manager . -n cert-manager
```

Commit `Chart.lock`. `charts/*.tgz` is git-ignored.

## Renovate lookup

The [shared lookup](https://github.com/Tilusch/homeserver-ci#renovate-lookup) checks this repository's dependencies on relevant PRs and daily at 01:47 UTC. It uses read-only access and opens no PRs. To retry, use **Actions → Renovate lookup → Run workflow**. Review the workflow pin in `.github/workflows/renovate-lookup.yaml` when approving shared CI updates.

## Rules

Read [AGENTS.md](AGENTS.md) before editing. Human PRs and `feature/*` PRs opened through a user account may omit the `Rendered diff` line. Other agent PRs must include it. To assert an expectation use `none`, `versions` or the changed objects, for example `Rendered diff: Deployment cert-manager`. Append JSON pointers only to check the exact fields on an object.

CI shows old and new values in the PR comment and job summary. Secret contents are hidden. A failed comparison or an incorrect expectation fails the check. Bots and `renovate/` branches default to `versions` and may only declare `none` or `versions`. See the [shared rules](https://github.com/Tilusch/homeserver-ci#rules) for the allowed changes, schema checks and secret scan.

When Renovate changes more than versions, review the rendered diff for the current commit before merging manually. Keep `template` required and `renovate-automerge` optional. The latter fails on broader changes or missing eligibility. With `platformAutomerge: false`, Renovate waits for all checks to pass. CI always runs the technical checks and validates any supplied declaration.

Helm validates our `letsencrypt` inputs. The integration check requires the rendered production and staging ClusterIssuers to use their respective ACME endpoints. The same pinned checker validates issuer references in the Ingress repos.

Follow the [local verification steps](https://github.com/Tilusch/homeserver-ci#local-verification) to review the pinned checker and set `checker` to its checkout. From this repository's root run `mise -C "$checker/rules" run --locked verify`. To check an expectation locally, prefix the command with `EXPECTED_DIFF=none`, `EXPECTED_DIFF=versions` or the expected object list.

Renovate tracks the checker and report workflow in `.github/workflows/helm-template.yaml` and the lookup workflow in `.github/workflows/renovate-lookup.yaml`. Review the commit on the [homeserver-ci main branch](https://github.com/Tilusch/homeserver-ci/tree/main) before approving the update in the Dependency Dashboard. Use the same commit for all three pins. Keep repository-specific instructions in `AGENTS.md`. In this workflow only the report job has permission to write a PR comment. After sync, confirm the running revision and [check the affected service](https://github.com/Tilusch/homeserver-argocd#check).

## Upgrading

Bump `version` under `dependencies` in `Chart.yaml`, run `helm dependency update`, then commit and push.

## Getting a certificate

Add the annotation to any Ingress with a `tls` section:

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod   # or letsencrypt-staging to test
spec:
  ingressClassName: traefik
  tls:
    - hosts: [app.tilheini.ch]
      secretName: app-tilheini-ch-tls
```

Use `letsencrypt-staging` while experimenting, because production has rate limits. When you switch an existing Ingress to prod, delete its TLS secret so a real certificate is issued.
