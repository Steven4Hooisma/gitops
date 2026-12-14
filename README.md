# gitops

ArgoCD "app of apps" for the cluster.

```
bootstrap/root.yaml        root Application: watches apps/ (apply once by hand)
apps/                      one ArgoCD Application per component
  traefik.yaml             ingress controller (Helm chart)
  cert-manager.yaml        cert-manager + CRDs (Helm chart)
  cluster-issuers.yaml     -> platform/cluster-issuers
  redis.yaml               -> platform/redis
platform/                  plain manifests used by the apps above
```

## Bootstrap

ArgoCD must already be installed in the `argocd` namespace.

```
kubectl apply -f bootstrap/root.yaml
```

## Adding an app

Add an Application manifest to `apps/` and push to `main`. The root app picks it up.
Plain manifests go under `platform/<name>/`; Helm charts can be referenced directly.
