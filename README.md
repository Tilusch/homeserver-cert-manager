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

A row that starts with `?` says what the value does, because nothing records why it is set. The check lets such a row pass and lists it as a warning until somebody fills in the reason.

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

## Rules

Read [AGENTS.md](AGENTS.md) before editing. Include one `Rendered diff:` line in the pull request description. Use `none`, `versions` or the exact list of changed objects, for example `Rendered diff: Deployment cert-manager`. Bot and `renovate/` pull requests default to `versions` and can only declare `none` or `versions`.

CI reports changed field paths. A missing comparison or a mismatch fails the check. See the [shared rules](https://github.com/Tilusch/homeserver-argocd#rules) for version checks, schema validation and secret scanning.

Follow the [local verification steps](https://github.com/Tilusch/homeserver-argocd#local-verification) from this repository's root. Renovate tracks the checker and report workflow in `.github/workflows/helm-template.yaml`. Review the proposed commit on the Renovate dashboard after it lands on Argo CD's main branch. Keep both pins and `AGENTS.md` on that same commit. Only the report job can write a PR comment.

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
