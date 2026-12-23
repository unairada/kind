# kube-prometheus-stack

Install step 5 of the [install order](../../README.md#install-order). It needs the Gateway `eg` from [gateway-api-setup](../../gateway-api-setup/) (step 4).

The Helm chart installs what the [manual lab](../prometheus-manual/) built by hand: the Prometheus Operator, Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics, their ServiceMonitors and rules. It also creates an HTTPRoute for each UI. Argo CD will later use the same [values.yaml](values.yaml).

| File | Purpose |
| --- | --- |
| [values.yaml](values.yaml) | Chart settings for this cluster |

The values file sets:

| Key | Value | Reason |
| --- | --- | --- |
| `kubeProxy.enabled` | `false` | Cilium replaces kube-proxy |
| `kubelet.serviceMonitor.tlsConfig.insecureSkipVerify` | `true` | The kubelet serving certificate is self-signed in Kind. The chart default is already `true`; the key documents the choice |
| `prometheus.prometheusSpec.*SelectorNilUsesHelmValues` | `false` | Prometheus selects every ServiceMonitor, PodMonitor and rule, including those without the `release` label |
| `prometheus.route.main`, `alertmanager.route.main`, `grafana.route.main` | `enabled: true`, hostname, parent Gateway `eg` section `https` | The chart creates the HTTPRoutes |
| `prometheus.prometheusSpec.externalUrl`, `alertmanager.alertmanagerSpec.externalUrl`, `grafana.grafana.ini.server.root_url` | `https://<app>.kind.localhost` | Links in the UIs use the HTTPS hostname |

Etcd, the scheduler and the controller manager stay enabled. [kind.yaml](../../bootstrap/kind.yaml) binds their metrics endpoints to `0.0.0.0`.

## Install

From the repository root, create the namespace with the label that lets its routes attach to the Gateway. Render the chart first and read the HTTPRoutes, ServiceMonitors and the Prometheus resource.

```sh
kubectl config current-context
kubectl create namespace monitoring
kubectl label namespace monitoring kind.localhost/https=true
chart=oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack
values=platform/kube-prometheus-stack/values.yaml
helm template kube-prometheus-stack "$chart" --version 96.9.1 -n monitoring -f "$values" > /tmp/kps.yaml
helm upgrade --install kube-prometheus-stack "$chart" --version 96.9.1 -n monitoring -f "$values" --wait
```

## Check

```sh
kubectl -n monitoring get httproute
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090
```

In Prometheus, `up == 0` returns no results. `count by (job) (up)` lists the kubelet, etcd, the scheduler, the controller manager, the API server, CoreDNS, node-exporter and kube-state-metrics.

Test HTTPS with the CA certificate, as in [Attach an application](../../gateway-api-setup/README.md#attach-an-application).
