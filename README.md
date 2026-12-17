# gitops

ArgoCD "app of apps" for the cluster.

```
bootstrap/root.yaml        root Application: watches apps/ (apply once by hand)
apps/                      one ArgoCD Application per component
  traefik.yaml             ingress controller, DaemonSet (Helm chart)
  cert-manager.yaml        cert-manager + CRDs (Helm chart)
  cluster-issuers.yaml     -> platform/cluster-issuers
  sealed-secrets.yaml      encrypted secrets in git (Helm chart)
  cloudnative-pg.yaml      PostgreSQL operator (Helm chart)
  plugin-barman-cloud.yaml PostgreSQL backups to object storage (Helm chart)
  kube-prometheus-stack.yaml  Prometheus, Grafana, Alertmanager -> platform/monitoring
  loki.yaml                log storage -> platform/monitoring
  alloy.yaml               log collector -> platform/monitoring
  redis.yaml               -> platform/redis
  wikijs.yaml              client app -> clients/wikijs
  nextcloud.yaml           client app -> clients/nextcloud
platform/                  values and manifests for platform apps
clients/                   client apps: Helm values + extra manifests per app
```

## Secrets

Never commit a plain `Secret`. Seal it with the controller's public key:

```
kubectl create secret generic NAME -n NAMESPACE --from-literal=key=value \
  --dry-run=client -o yaml | kubeseal -o yaml > path/in/repo/NAME.sealedsecret.yaml
```

Only the controller in this cluster can decrypt it. **Back up its private key**
(store it in a password manager, not in git); without it the sealed files can't
be decrypted on a rebuilt cluster:

```
kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml
```

## Monitoring

- Grafana (not exposed publicly):
  `kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80`,
  then http://localhost:3000. User `admin`, password:
  `kubectl -n monitoring get secret grafana-admin -o jsonpath='{.data.admin-password}' | base64 -d`
- Dashboards: Kubernetes (built in), Traefik, CloudNativePG. Logs: Explore > Loki,
  e.g. `{namespace="traefik"} | json` for access logs with visitor IPs.
- Prometheus picks up every ServiceMonitor/PodMonitor/PrometheusRule in the cluster.
  Extra alerts: `platform/monitoring/manifests/alerts.yaml`.

## Visitor IPs

The UpCloud load balancer runs in TCP mode and sends PROXY protocol v2 to Traefik,
which trusts it only from the private network `10.0.0.0/24` (the LB connects from
10.0.0.5). Traefik passes the client address on in `X-Forwarded-For` and logs it as
`ClientHost`. The Service uses `externalTrafficPolicy: Local`, so NodePort traffic
on the nodes' public IPs keeps its real (untrusted) source and can't fake an IP.
All of this lives in `apps/traefik.yaml`.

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
CloudNativePG `Cluster` for its database). Ingress settings for an HTTPS app:

```yaml
className: traefik
annotations:
  cert-manager.io/cluster-issuer: letsencrypt-prod
  traefik.ingress.kubernetes.io/router.entrypoints: websecure   # HTTP -> HTTPS redirect
```

Point the hostname's DNS (CNAME, not A: the IP can change) at the Traefik load
balancer hostname: `kubectl -n traefik get svc traefik`.
