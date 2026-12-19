# Local Kubernetes lab

Run a two-node Kind cluster with Cilium for networking and load balancing, and Envoy Gateway for HTTP routing.

## Start the cluster

Start your Docker engine and put `docker`, `kind`, `helm`, and `kubectl` on your `PATH`. Use `kubectl` 1.36 or later for the combined CRD readiness check.

From the repository root, use the command below. You can also invoke the script by its path from another directory.

```sh
./bootstrap/up.sh
```

The script creates or reuses `gitops-lab` with the topology in [bootstrap/kind.yaml](bootstrap/kind.yaml). New clusters use the default node image for your installed Kind release. Cilium replaces Kind's default CNI and kube-proxy. The script waits for Cilium, the nodes, and CoreDNS, then applies the Cilium load balancer configuration. It installs the Gateway API and Envoy Gateway CRDs before installing the Envoy Gateway controller.

The script writes the `kind-gitops-lab` context to `~/.kube/config`. If your shell points `KUBECONFIG` elsewhere, unset it before running the checks below.

```sh
kubectl --context kind-gitops-lab get nodes
kubectl --context kind-gitops-lab -n kube-system get daemonset cilium
kubectl --context kind-gitops-lab -n envoy-gateway-system get deployment envoy-gateway
```

Expect two Ready nodes, two Ready Cilium agents, and one available Envoy Gateway controller replica.

## Check the load balancer range

The [Cilium IP pool](cilium-config/lb-ippools.yaml) uses `192.168.97.100` through `192.168.97.200` for the local OrbStack `kind` bridge. Check the subnet before deploying a Gateway.

```sh
docker network inspect kind --format '{{json .IPAM.Config}}'
```

If your subnet differs, update the pool range and rerun the bootstrap. The pool does not reserve those addresses in Docker. To avoid collisions, configure the bridge so Docker allocates container IPs from a separate range.

## Shared HTTPS access

Follow the [Gateway API setup](gateway-api-setup/README.md) after bootstrap. The worker maps `127.0.0.1:443` to Envoy NodePort `31443` on newly created clusters. Reusing an existing cluster leaves its Docker port mappings unchanged.

The shared Gateway must keep the name `eg` to match the [IP pool](cilium-config/lb-ippools.yaml) and [L2 announcement policy](cilium-config/l2-announcement-policy.yaml). The Envoy Service uses `externalTrafficPolicy: Cluster` so the worker can forward traffic to an Envoy Pod on either node.

To test the generated Service directly, use the [Envoy Gateway quickstart](https://gateway.envoyproxy.io/v1.10/tasks/quickstart/) and check its external IP from the Docker bridge. On an existing cluster without the port mapping, forward the Envoy Service port and use the hostname from the HTTPRoute.

```sh
kubectl --context kind-gitops-lab -n envoy-gateway-system get svc \
  -l gateway.envoyproxy.io/owning-gateway-name=eg
```

## Manual monitoring lab

Follow the [manual Prometheus and Grafana installation](prometheus-manual/README.md) on a running cluster. The lab ends with a provisioned Grafana dashboard. It works without a Gateway.

The manual exercise verifies kubelet serving certificates against the Kubernetes cluster CA. For routine local Helm installs, we skip that verification to avoid managing per-node certificate requests on a disposable cluster. HTTPS stays enabled. This choice affects only Prometheus scrapes of kubelets.

## TODO

### Shared HTTPS access

- [ ] Verify the shared GatewayClass, wildcard Gateway and Cilium address on a fresh cluster. Test localhost port 443 without port forwarding.
- [ ] Document browser trust for the new lab CA and removal of the old Grafana trust entry.
- [ ] Create a Service for `nginx-demo`. Add an HTTPRoute in each application namespace for Grafana and nginx. Reuse the listener for Argo CD and, if needed, Prometheus with appropriate access controls.

### Helm installation

- [ ] Add an optional verified kubelet mode to [up.sh](bootstrap/up.sh). Keep it off by default for local Helm installs. Coordinate the mode with the Helm setting `kubelet.serviceMonitor.tlsConfig.insecureSkipVerify` (true locally, false in verified mode). Validate node identities and IPs before approving requests, cover renewal and enable API server verification only after both kubelets pass verification.
- [ ] Recreate the cluster with the default local settings. Install `kube-prometheus-stack` using the [draft values](prometheus-manual/helm/values.yaml). Keep kube-proxy monitoring disabled because Cilium replaces it.
- [ ] Compare chart-generated resources with the manual lab. Check ServiceMonitor and rule selectors, control-plane targets, alert delivery, dashboard queries and Grafana HTTPS. Decide which data needs persistent storage.

### Argo CD installation

- [ ] Install Argo CD on a clean lab cluster and expose its UI through the shared Gateway.
- [ ] Add a monitoring Application to the repository's Argo CD directory. Pin the chart version, keep values in Git and configure automatic sync. Define how to install and upgrade the CRDs.
- [ ] Verify a fresh deployment and a Git-driven configuration change, including target health and HTTPS access.
