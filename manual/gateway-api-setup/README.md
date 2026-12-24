# Shared HTTPS Gateway

> Use a separate cluster for this exercise. The [GitOps lab](../../README.md) already manages these components.

Install Envoy Gateway in `envoy-gateway-system` for this exercise. You also need its custom resource definitions and the [lab issuer](../cert-manager/).

This step creates one Gateway for every application. It terminates HTTPS for `*.kind.localhost` with one wildcard certificate. Each application adds only an HTTPRoute for its hostname, such as `grafana.kind.localhost`.

| File | Resource | Purpose |
| --- | --- | --- |
| [00-namespace.yaml](00-namespace.yaml) | `Namespace` `gateway-system` | Holds the Gateway and its TLS Secret |
| [01-certificate.yaml](01-certificate.yaml) | `Certificate` `kind-wildcard` | Asks `kind-lab-ca` for a `*.kind.localhost` certificate in Secret `kind-wildcard-tls` |
| [02-gatewayclass.yaml](02-gatewayclass.yaml) | `GatewayClass` `eg` | Assigns Gateways of this class to the Envoy Gateway controller |
| [03-envoyproxy.yaml](03-envoyproxy.yaml) | `EnvoyProxy` `eg` | Shapes the Envoy Service that the controller creates: type LoadBalancer, HTTPS NodePort `31443` |
| [04-gateway.yaml](04-gateway.yaml) | `Gateway` `eg` | Listens on 443 for `*.kind.localhost`, uses `kind-wildcard-tls`, and accepts routes from labelled namespaces |

```mermaid
flowchart LR
    B["127.0.0.1:443"] --> W["Kind worker port 31443"]
    W --> S["Envoy Service NodePort 31443"]
    S --> E["Envoy HTTPS listener"]
    C["ClusterIssuer kind-lab-ca"] --> T["kind-wildcard-tls Secret"]
    T --> E
    E --> R["HTTPRoute in application namespace"]
    R --> A["Application Service"]
```

The Gateway reads its TLS Secret from its own namespace. That is why the Certificate lives in `gateway-system`.

EnvoyProxy does not route traffic. The controller reads the Gateway and the HTTPRoutes and configures Envoy. EnvoyProxy only changes how the generated Envoy Deployment and Service look. The pinned NodePort matches the [worker port mapping](../../bootstrap/kind.yaml). The Gateway must keep the name `eg`, because the [Cilium configuration](../../bootstrap/cilium/) selects its Service by that name.

## Install

Check that your context points to the separate exercise cluster. Run the commands in this directory.

```sh
kubectl config current-context
kubectl apply -f 00-namespace.yaml
kubectl apply -f 01-certificate.yaml
kubectl wait -n gateway-system --for=condition=Ready certificate/kind-wildcard --timeout=90s
kubectl apply -f 02-gatewayclass.yaml
kubectl apply -f 03-envoyproxy.yaml
kubectl apply -f 04-gateway.yaml
kubectl wait -n gateway-system --for=condition=Programmed gateway/eg --timeout=120s
kubectl -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=eg
```

Expect `443:31443/TCP` and an external IP from the Cilium pool.

## Attach an application

Allow only namespaces whose applications you trust to claim a hostname under `*.kind.localhost`. Label the namespace after it exists.

```sh
kubectl label namespace monitoring kind.localhost/https=true --overwrite
```

Keep the HTTPRoute in the application's namespace. Set its parent to Gateway `eg` in `gateway-system` with `sectionName: https`. The namespace label permits the attachment. The HTTPRoute supplies the hostname and the backend Service.

After Kubernetes accepts the route, test it with the CA certificate. This check does not change the system trust store.

```sh
ca=$(mktemp)
kubectl -n cert-manager get secret kind-lab-ca -o jsonpath='{.data.tls\.crt}' | base64 -d > "$ca"
curl --cacert "$ca" --resolve grafana.kind.localhost:443:127.0.0.1 https://grafana.kind.localhost/api/health
rm "$ca"
```

Expect Grafana to report `database: ok`. A browser also needs to trust the lab CA.

## Next

Continue with [kube-prometheus-stack](../kube-prometheus-stack/).
