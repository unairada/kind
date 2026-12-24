# Local Kubernetes lab

I use this repository to start a two-node Kind cluster and install Argo CD. Argo CD then reads [argocd-apps](https://github.com/unairada/argocd-apps) to manage itself, certificates, HTTPS routing and monitoring.

## Start the cluster

Start Docker and install Bash, `kind`, `kubectl`, Helm and standalone Kustomize. I use `kubectl` 1.36 or later for the combined wait conditions. Keep ports 80 and 443 free on localhost.

If the Kind network already exists, check its subnet before you use the Cilium load balancer address.

```sh
docker network inspect kind --format '{{json .IPAM.Config}}'
```

Docker creates the network on the first Kind run. I use `192.168.97.100` through `192.168.97.200` on my OrbStack bridge. Adjust the [address pool](bootstrap/cilium/lb-ippools.yaml) if your subnet differs.

Run the script at the repository root.

```sh
./bootstrap/up.sh
```

The script creates or reuses `gitops-lab` and uses `$HOME/.kube/config`. It rejects an existing cluster that still runs kindnet or kube-proxy. Kind reads the [node configuration](bootstrap/kind.yaml) only when it creates the cluster.

## What bootstrap installs

1. [up.sh](bootstrap/up.sh) installs Cilium for Pod networking and Service routing. It waits for the nodes and CoreDNS, then applies the [load balancer configuration](bootstrap/cilium/).
2. Kustomize renders the [Argo CD chart](bootstrap/argocd/kustomization.yaml). The script applies the result and waits for the Application controller.
3. The script applies [app-of-apps](bootstrap/root-app.yaml). This root Application reads the [child Applications](https://github.com/unairada/argocd-apps/tree/main/apps) recursively.

The script exits after it submits the root Application. Argo CD syncs the children separately. Local edits to either checkout do not change what Argo CD reads from GitHub.

The [Argo CD Application](https://github.com/unairada/argocd-apps/blob/main/apps/argocd/application.yaml) reuses the same chart and values as bootstrap. Its second source adds the [HTTPRoute](bootstrap/argocd/httproute/). This lets bootstrap install Argo CD before Envoy Gateway installs the HTTPRoute resource definition.

## Check the cluster

```sh
unset KUBECONFIG
kubectl --context kind-gitops-lab get nodes
kubectl --context kind-gitops-lab -n kube-system get daemonset cilium
kubectl --context kind-gitops-lab -n argocd-system get applications
kubectl --context kind-gitops-lab get gateway,httproute,certificate -A
```

Expect two ready nodes, two ready Cilium agents and five Applications including the root. Check for `Synced` and `Healthy`. The Gateway `eg` should report `Programmed=True` and the wildcard certificate should report `Ready=True`.

## Test HTTPS

Kind maps localhost ports 80 and 443 to worker ports 31001 and 31443. Envoy redirects HTTP to HTTPS. The [Cilium address](bootstrap/cilium/) gives you a separate way to reach the same Gateway.

Use the public certificate of the lab certificate authority to verify each endpoint without changing your system trust store.

```sh
ca=$(mktemp)
kubectl --context kind-gitops-lab -n cert-manager get secret kind-lab-ca \
  -o jsonpath='{.data.tls\.crt}' | base64 -d > "$ca"
for app in argocd prometheus alertmanager grafana; do
  curl --cacert "$ca" -sS -o /dev/null -w '%{url_effective} %{http_code}\n' "https://$app.kind.localhost/"
done
rm "$ca"
```

A UI can redirect you to a login page. If a request fails, check the [route and certificate status](https://github.com/unairada/argocd-apps#check-the-shared-gateway). A new cluster generates a new lab CA.

## Manual exercises

I keep the [manual installations](manual/) for comparison. Use a separate cluster for those exercises.

## TODO

- [ ] Rebuild the lab and check the first sync when the Gateway API and cert-manager resource types are still unavailable. Test sync waves and chart upgrades.
- [ ] Test both the Cilium address and localhost on a clean cluster. Document browser trust, remove the old Grafana trust entry and decide how to retain the lab CA.
- [ ] Add an nginx playground with a Service and an HTTPRoute. Compare refresh, sync, self-healing, pruning, deletion and rollback.
- [ ] Compare the [manual monitoring exercise](manual/prometheus-manual/) with the chart. Check scrape targets, alerts, dashboards and storage needs.
- [ ] Test kubelet certificate verification with a trusted issuer and node IPs in the certificates.
- [ ] Install Kargo through Argo CD. Promote one application through dev, staging and prod namespaces.
