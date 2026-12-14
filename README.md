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
| `cert-manager.resources` | Reserves what the component needs at least. No limit is set, as in every homeserver repo. |
| `cert-manager.webhook.resources` | Reserves what the component needs at least. No limit is set, as in every homeserver repo. |
| `cert-manager.cainjector.resources` | Reserves what the component needs at least. No limit is set, as in every homeserver repo. |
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

`AGENTS.md` holds the rules that need judgment. It is the same file in every homeserver repo. The rules a program can decide are checked by `rules/check.py` in [homeserver-argocd](https://github.com/Tilusch/homeserver-argocd): the YAML style, no comments, and a row in the table above for every value. To run it, clone homeserver-argocd next to this repo:

```bash
pip install -r ../homeserver-argocd/rules/requirements.txt
```
```bash
helm dependency build
```
```bash
python3 ../homeserver-argocd/rules/check.py
```

CI (`.github/workflows/helm-template.yaml`) lints and renders the chart and runs the same check on every pull request, at the commit of homeserver-argocd that the workflow pins. Before that it adds every chart repository from `Chart.yaml`, because `helm dependency build` only downloads from repositories that Helm knows. On a pull request it also renders the chart twice, from the pull request and from its base, and writes what differs into a comment on the pull request, for which the workflow has `pull-requests: write`. The description can say in one line what that difference should be (`Rendered diff: none`, `Rendered diff: versions`, or the objects that differ, such as `Rendered diff: Deployment web`), and the run then fails when it is another one. Without the line nothing is checked, except in a pull request from a bot or a `renovate/` branch, which is held to `versions`. It also scans the Git history for secrets and validates the rendered manifests against the schemas of Kubernetes and of the CRDs. The README of homeserver-argocd describes all of it.

The checker changes for this repo only when the commit in the `uses:` line of that workflow changes. Renovate leaves it alone. To move it, put a newer commit of homeserver-argocd's `main` there and copy `AGENTS.md` from homeserver-argocd, in one pull request. The check fails when the two don't belong together.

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
