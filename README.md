# homeserver-cert-manager

cert-manager for the k3s homeserver, as a wrapper Helm chart. Deployed by the `cert-manager` Application in [homeserver-argocd](https://github.com/Tilusch/homeserver-argocd).

```
Chart.yaml                     # depends on jetstack/cert-manager (pins the version)
values.yaml                    # `letsencrypt:` issuer settings + upstream values under `cert-manager:`
templates/cluster-issuers.yaml # letsencrypt-staging + letsencrypt-prod, HTTP-01 through Traefik
```

## Local preview

```bash
helm dependency update
```
```bash
helm template cert-manager . -n cert-manager
```

Commit `Chart.lock`. `charts/*.tgz` is git-ignored.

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
