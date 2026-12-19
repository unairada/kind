# Shared HTTPS Gateway for Kind

Use this setup on a fresh [lab cluster](../README.md#start-the-cluster) with Envoy Gateway and cert-manager. The previous Grafana-only Gateway lives in `monitoring`. This shared Gateway lives in `gateway-system`. Install it on the next cluster to avoid running both Gateways named `eg`.

```mermaid
flowchart LR
    B["127.0.0.1:443"] --> W["Kind worker port 31443"]
    W --> S["Envoy Service NodePort 31443"]
    S --> E["Envoy HTTPS listener"]
    C["cert-manager"] --> T["kind-wildcard-tls Secret"]
    T --> E
    E --> R["HTTPRoute in application namespace"]
    R --> A["Application Service"]
```

The [worker port mapping](../bootstrap/kind.yaml) takes effect at cluster creation. The [EnvoyProxy](04-envoyproxy.yaml) pins the generated Service's HTTPS NodePort to the same number. Cilium can also assign a load balancer address to the Service. Localhost access uses the worker port mapping.

## Install the shared resources

From the repository root, check that the current context is `kind-gitops-lab`. If cert-manager is absent, install it first.

```sh
kubectl config current-context
helm upgrade --install cert-manager cert-manager --repo https://charts.jetstack.io \
  --namespace cert-manager --create-namespace --version v1.22.0 --set crds.enabled=true --wait
cd gateway-api-setup
kubectl apply -f 00-namespace.yaml
kubectl apply -f 01-ca.yaml
kubectl wait -n gateway-system --for=condition=Ready issuer/kind-lab-ca --timeout=90s
kubectl apply -f 02-certificate.yaml
kubectl wait -n gateway-system --for=condition=Ready certificate/kind-wildcard --timeout=90s
kubectl apply -f 03-gatewayclass.yaml
kubectl apply -f 04-envoyproxy.yaml
kubectl apply -f 05-gateway.yaml
kubectl wait -n gateway-system --for=condition=Programmed gateway/eg --timeout=120s
kubectl -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=eg
```

Expect `443:31443/TCP`. The Gateway terminates HTTPS using the wildcard certificate for `*.kind.localhost`. Its CA is separate from the Kubernetes cluster CA used for kubelet verification.

## Attach an application

Allow only namespaces whose applications you trust to claim a hostname under `*.kind.localhost`. For Grafana, label the namespace after it exists.

```sh
kubectl label namespace monitoring kind.localhost/https=true --overwrite
```

Keep the HTTPRoute in the application's namespace. Set its parent to Gateway `eg` in `gateway-system` with `sectionName: https`. For Grafana, use hostname `grafana.kind.localhost` and backend Service `grafana` on port 80. The namespace label permits attachment. The HTTPRoute supplies the routing rule.

Once the route is accepted, test with the public CA certificate. This check leaves the system trust store unchanged.

```sh
ca=$(mktemp)
kubectl -n gateway-system get secret kind-lab-ca -o jsonpath='{.data.tls\.crt}' | base64 -d > "$ca"
curl --cacert "$ca" --resolve grafana.kind.localhost:443:127.0.0.1 https://grafana.kind.localhost/api/health
rm "$ca"
```

Expect Grafana to report `database: ok`. A browser also needs to trust the lab CA.
