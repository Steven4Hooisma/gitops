# gitops

ArgoCD "app of apps" for the cluster.

```
bootstrap/root.yaml        root Application: watches apps/ (apply once by hand)
apps/                      one ArgoCD Application per component
  traefik.yaml             ingress controller (Helm chart)
  cert-manager.yaml        cert-manager + CRDs (Helm chart)
  cloudnative-pg.yaml      PostgreSQL operator (Helm chart)
  cluster-issuers.yaml     -> platform/cluster-issuers
  redis.yaml               -> platform/redis
  wikijs.yaml              client app -> clients/wikijs
platform/                  plain manifests for platform apps
clients/                   client apps: Helm values + extra manifests per app
```

## Bootstrap

ArgoCD must already be installed in the `argocd` namespace.

```
kubectl apply -f bootstrap/root.yaml
```

## Adding an app

Add an Application manifest to `apps/` and push to `main`. The root app picks it up.
Plain manifests go under `platform/<name>/`; Helm charts can be referenced directly.

## Client apps

Each client app gets `apps/<name>.yaml` plus `clients/<name>/`:
`values.yaml` for its Helm chart and `manifests/` for anything else (e.g. a
CloudNativePG `Cluster` for its database). Ingress uses `className: traefik` and
`cert-manager.io/cluster-issuer: letsencrypt-prod`; point the hostname's DNS at
the Traefik load balancer (`kubectl -n traefik get svc traefik`).
