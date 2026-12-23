# Local Kubernetes lab

Run a two-node Kind cluster with Cilium for networking and load balancing, Envoy Gateway for HTTPS routing, cert-manager for certificates, and the Prometheus stack for monitoring.

## Install order

Run the steps in this order. Each step needs the steps above it. Each folder's README has the commands.

| Step | Folder | Installs | Needs first |
| --- | --- | --- | --- |
| 1 | [bootstrap](bootstrap/) | Kind cluster, Cilium, Gateway API and Envoy Gateway CRDs, Envoy Gateway controller | Docker, `kind`, `helm`, `kubectl` |
| 2 | [cilium-config](cilium-config/) | Load balancer IP pool and L2 announcement policy (applied by `up.sh`) | Cilium CRDs from step 1 |
| 3 | [cert-manager](cert-manager/) | cert-manager, lab CA, ClusterIssuer `kind-lab-ca` | A running cluster |
| 4 | [gateway-api-setup](gateway-api-setup/) | Namespace `gateway-system`, wildcard certificate, GatewayClass, EnvoyProxy, Gateway `eg` | Envoy Gateway (step 1), ClusterIssuer (step 3) |
| 5 | [platform/kube-prometheus-stack](platform/kube-prometheus-stack/) | Prometheus Operator, Prometheus, Alertmanager, Grafana, exporters, HTTPRoutes | Gateway `eg` (step 4) |

Steps 1 and 2 run together in `./bootstrap/up.sh`. Later, Argo CD replaces steps 3 to 5, and each step becomes a sync wave.

```mermaid
flowchart LR
    B["1-2 bootstrap/up.sh<br/>Kind, Cilium, Envoy Gateway"] --> C["3 cert-manager<br/>ClusterIssuer kind-lab-ca"]
    C --> G["4 gateway-api-setup<br/>Gateway eg + wildcard cert"]
    B --> G
    G --> P["5 kube-prometheus-stack<br/>HTTPRoutes on Gateway eg"]
```

[platform/prometheus-manual](platform/prometheus-manual/) is the manual Prometheus exercise. It is reference material and is not part of the install order.

## Start the cluster

Start your Docker engine and put `docker`, `kind`, `helm`, and `kubectl` on your `PATH`. Use `kubectl` 1.36 or later for the combined CRD readiness check.

From the repository root, use the command below. You can also invoke the script by its path from another directory.

```sh
./bootstrap/up.sh
```

The script creates or reuses `gitops-lab` with the topology in [bootstrap/kind.yaml](bootstrap/kind.yaml). New clusters use the default node image for your installed Kind release. The control plane binds the controller manager, the scheduler and the etcd metrics endpoint to `0.0.0.0` so that Prometheus can scrape them. This setting takes effect only at cluster creation.

Cilium replaces Kind's default CNI and kube-proxy, and exposes agent and operator metrics. The script waits for Cilium, the nodes, and CoreDNS, then applies the [Cilium load balancer configuration](cilium-config/). It installs the Gateway API and Envoy Gateway CRDs before the Envoy Gateway controller.

The script writes the `kind-gitops-lab` context to `~/.kube/config`. If your shell points `KUBECONFIG` elsewhere, unset it before you run the checks below.

```sh
kubectl --context kind-gitops-lab get nodes
kubectl --context kind-gitops-lab -n kube-system get daemonset cilium
kubectl --context kind-gitops-lab -n envoy-gateway-system get deployment envoy-gateway
```

Expect two Ready nodes, two Ready Cilium agents, and one available Envoy Gateway controller replica.

## Check the load balancer range

The [Cilium IP pool](cilium-config/lb-ippools.yaml) uses `192.168.97.100` through `192.168.97.200` for the local OrbStack `kind` bridge. Check the subnet before you deploy a Gateway.

```sh
docker network inspect kind --format '{{json .IPAM.Config}}'
```

If your subnet differs, update the pool range and rerun the bootstrap. The pool does not reserve those addresses in Docker. To avoid collisions, configure the bridge so that Docker allocates container IPs from a separate range.

## TODO

### Shared HTTPS access

- [ ] Verify the shared Gateway and the Cilium address on a fresh cluster. Test localhost port 443 without port forwarding.
- [ ] Document browser trust for the lab CA and remove the old Grafana trust entry.
- [ ] Create a Service for `nginx-demo` and an HTTPRoute in its namespace. Reuse the listener for Argo CD and, if needed, Prometheus with access controls.
- [ ] Keep the lab CA across cluster rebuilds so that the browser trusts it only once.

### Helm installation

- [ ] Add an optional verified kubelet mode to [up.sh](bootstrap/up.sh). Keep it off by default for local Helm installs. Coordinate it with `kubelet.serviceMonitor.tlsConfig.insecureSkipVerify` (true locally, false in verified mode).
- [ ] Install `kube-prometheus-stack` with the [values](platform/kube-prometheus-stack/values.yaml). Keep kube-proxy monitoring disabled because Cilium replaces it.
- [ ] Compare chart-generated resources with the manual lab. Check selectors, control-plane targets, alert delivery, dashboard queries and Grafana HTTPS. Decide which data needs persistent storage.

### Argo CD installation

- [ ] Install Argo CD on a clean lab cluster and expose its UI through the shared Gateway.
- [ ] Add one Application per install step. Pin chart versions, keep values in Git, order the steps with sync waves and define how CRDs install and upgrade.
- [ ] Verify a fresh deployment and a Git-driven configuration change, including target health and HTTPS access.

### Kargo

- [ ] Install Kargo as an Argo CD Application.
- [ ] Deploy one application to three namespaces that simulate `dev`, `staging` and `prod`.
- [ ] Promote changes from `dev` to `staging` to `prod` with Kargo. Test its features: warehouses, freight, stages and promotion steps.
