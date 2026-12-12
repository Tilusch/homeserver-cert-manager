# homeserver-cert-manager

cert-manager for the k3s homeserver, as a wrapper Helm chart. Deployed by the `cert-manager` Application in [homeserver-argocd](https://github.com/Tilusch/homeserver-argocd).

```
Chart.yaml                     # depends on jetstack/cert-manager (pins the version)
values.yaml                    # `letsencrypt:` issuer settings + upstream values under `cert-manager:`
templates/cluster-issuers.yaml # letsencrypt-staging + letsencrypt-prod, HTTP-01 through Traefik
```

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
