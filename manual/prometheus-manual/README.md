# Install Prometheus and Grafana by hand on Kind

> Use a separate cluster for this exercise. The [GitOps lab](../../README.md) already manages these components.

Use the [two-node topology](../../bootstrap/kind.yaml) with a working network. Check for nine healthy scrape targets, a test alert in Alertmanager and a Grafana dashboard. The commands assume a disposable cluster named `gitops-lab` without Argo CD or Prometheus. This lab uses temporary storage. Replacing a Pod can lose its local history or UI changes.

Run the commands in order from the same shell at the repository root. Use Docker, kubectl, curl, jq, OpenSSL and a Unix shell. Check the context before changing anything. The TLS exercise also runs commands directly inside the two Kind containers.

```sh
cd manual/prometheus-manual
kubectl config current-context
kubectl get nodes -o wide
```

Expect `kind-gitops-lab` and two Ready nodes. Run each port-forward in a separate terminal. Restart it if the API server or target Pod restarts.

**Apply the numbered files below only.** Use server-side apply for the CRDs and merge patches for the two updates to Prometheus. Avoid recursive apply. [bundle.yaml](bundle.yaml) also installs the upstream Operator in `default`. [chart-check](chart-check/) and [helm](helm/) contain comparison material. Step 7 uses only [shared-ca](07-kubernetes/shared-ca/).

```mermaid
flowchart LR
    G[Grafana] -->|PromQL| P[Prometheus]
    P -->|scrape| O[Operator metrics]
    P -->|scrape| N[Node Exporter on each node]
    P -->|scrape| K[kube-state-metrics]
    K -->|list and watch| A[Kubernetes API]
    P -->|scrape| A
    P -->|scrape both paths| L[Kubelet and cAdvisor on each node]
    P -->|send alerts| M[Alertmanager]
```

## 1. Apply the namespace and CRDs

```sh
kubectl apply -f 00-namespace.yaml
kubectl apply --server-side -f 01-crds/
kubectl wait --for=condition=Established --timeout=60s -f 01-crds/
kubectl api-resources --api-group=monitoring.coreos.com
kubectl explain prometheus.spec
```

Expect ten custom resource definitions (CRDs). The API now accepts a Prometheus custom resource (CR). The Operator will act on it in step 3.

Client-side apply saves the previous configuration in an annotation to calculate changes. The serialized Prometheus CRD alone exceeded the 256 KiB limit for all annotations on one object. Server-side apply tracks field ownership in `metadata.managedFields` and avoids that large copy. The limit stays the same.

## 2. Apply the Operator and its permissions

```sh
kubectl apply -f 02-operator/01-serviceaccount.yaml
kubectl apply -f 02-operator/02-clusterrole.yaml
kubectl apply -f 02-operator/03-clusterrolebinding.yaml
operator=system:serviceaccount:monitoring:prometheus-operator
kubectl auth can-i create statefulsets.apps -n monitoring --as="$operator"
kubectl apply -f 02-operator/04-deployment.yaml
kubectl apply -f 02-operator/05-service.yaml
kubectl rollout status -n monitoring deployment/prometheus-operator
kubectl get svc kubelet -n kube-system
kubectl get endpointslice -n kube-system -l kubernetes.io/service-name=kubelet -o wide
```

The permission check should return `yes`. The ServiceAccount identifies the Pod. The ClusterRole lists permissions and the binding grants them to that identity.

The [Operator arguments](02-operator/04-deployment.yaml) tell it to watch Nodes and maintain a selectorless kubelet Service and Endpoints in `kube-system`. Kubelets run as node processes. A Pod selector cannot find them. Kubernetes mirrors these Endpoints into an EndpointSlice containing both node IPs. The Operator can have direct EndpointSlice management disabled while Prometheus still reads the mirrored slice. A declared port alone does not prove a process is listening.

## 3. Apply Prometheus and inspect ownership

```sh
kubectl apply -f 03-prometheus/01-rbac.yaml
kubectl apply -f 03-prometheus/02-prometheus.yaml
kubectl wait -n monitoring --for=create sts/prometheus-main --timeout=90s
kubectl rollout status -n monitoring sts/prometheus-main
kubectl -n monitoring get sts/prometheus-main pod/prometheus-main-0 \
  -o custom-columns='NAME:.metadata.name,OWNER-KIND:.metadata.ownerReferences[0].kind,OWNER:.metadata.ownerReferences[0].name'
```

```mermaid
flowchart TD
    CR[Prometheus/main] -->|watched by| O[Prometheus Operator]
    O -->|creates| S[StatefulSet/prometheus-main]
    O -->|writes| C[Secret/prometheus-main]
    O -->|creates| H[Service/prometheus-operated]
    S -->|watched by| SC[StatefulSet controller]
    SC -->|creates| P[Pod/prometheus-main-0]
    C -->|kubelet updates mounted files| R[Config reloader in the Pod]
    R -->|POST /-/reload| PS[Prometheus in the Pod]
```

The Operator delegates Pod creation to the StatefulSet controller. The Prometheus CR owns the StatefulSet, which owns the Pod. Prometheus uses its own read permissions to discover targets.

Define this helper to compare the generated configuration before and after steps 4 and 8. Look for `scrape_configs: []` now.

```sh
show_prometheus_config() {
  kubectl -n monitoring get secret prometheus-main \
    -o jsonpath='{.data.prometheus\.yaml\.gz}' | base64 -d | gzip -dc
}
show_prometheus_config
```

In another terminal, open [Prometheus targets](http://localhost:9090/targets) through this port-forward.

```sh
kubectl -n monitoring port-forward pod/prometheus-main-0 9090:9090
```

## 4. Apply the first ServiceMonitor

```sh
kubectl apply -f 04-servicemonitor/
show_prometheus_config
kubectl -n monitoring get endpointslice -l kubernetes.io/service-name=prometheus-operator -o wide
```

Repeat the configuration check until the new scrape job appears. Allow time for a 30-second scrape. Run `up` in [Prometheus](http://localhost:9090/query). Expect one result with value 1.

```mermaid
flowchart TD
    P[Prometheus CR] -->|serviceMonitorSelector| M[ServiceMonitor]
    M -->|selector matches Service labels| S[Service]
    S -->|selector matches Pod labels| B[Backend Pods]
    S --- E[EndpointSlice with Pod IPs]
    M -->|Operator generates discovery rules| C[Prometheus configuration]
    C --> R[Prometheus server]
    R -->|watches| E
    R -->|GET /metrics per address| B
```

- `serviceMonitorSelector: {}` stays empty. It continuously selects all monitors in the eligible namespaces. With `serviceMonitorNamespaceSelector` omitted, that means `monitoring`. The Operator writes discovery rules to the Secret. The sidecar reloads Prometheus without restarting it.
- A ServiceMonitor's `namespaceSelector` chooses where to look for Services. Its `selector` matches Service labels. Its `port` references a named Service port. One monitor can cover many Services and replicas.
- Prometheus generates `up` and `scrape_samples_scraped`. The Operator exports `prometheus_operator_build_info`. Exporters add time series. A valid PromQL selector for a missing metric returns an empty result.

## 5. Apply Node Exporter

```sh
kubectl apply -f 05-node-exporter/01-daemonset.yaml
kubectl rollout status -n monitoring ds/node-exporter
kubectl -n monitoring get pods -l app.kubernetes.io/name=node-exporter -o wide
kubectl apply -f 05-node-exporter/02-service.yaml
kubectl apply -f 05-node-exporter/03-servicemonitor.yaml
```

Expect one Pod per node and three targets total. The control-plane toleration lets the DaemonSet run on both nodes. Read-only host mounts expose Linux statistics. The ServiceMonitor copies the node name into the `node` label. Try `node_memory_MemTotal_bytes / 1024^3`. Kind nodes share a Linux kernel, so both can report the same memory.

## 6. Apply kube-state-metrics

```sh
kubectl apply -f 06-kube-state-metrics/01-rbac.yaml
kubectl apply -f 06-kube-state-metrics/02-deployment.yaml
kubectl rollout status -n monitoring deployment/kube-state-metrics
kubectl apply -f 06-kube-state-metrics/03-service.yaml
kubectl apply -f 06-kube-state-metrics/04-servicemonitor.yaml
kubectl get deployments -A
```

Expect four targets. Compare `kube_deployment_spec_replicas` with the desired replica counts. The exporter watches Kubernetes objects. `honorLabels: true` preserves the namespace of the object it describes.

Optional exercise on a fresh lab with no existing `nginx-demo` Deployment. Run `kube_deployment_spec_replicas{deployment="nginx-demo"}` after each change. Wait for a scrape before changing the count again.

```sh
kubectl -n default create deployment nginx-demo --image=nginx --replicas=2
kubectl -n default scale deployment nginx-demo --replicas=4
# After the graph shows four replicas, restore the original count.
kubectl -n default scale deployment nginx-demo --replicas=2
```

## Before step 7. Enable kubelet certificate verification

**The manual exercise verifies kubelet certificates.** Both HTTPS paths in the [kubelet ServiceMonitor](07-kubernetes/shared-ca/01-kubelet.yaml) use `insecureSkipVerify: false`. Steps 7a through 7c prepare both nodes for that check. Step 7d separately configures the API server.

For future disposable Kind clusters, the [kube-prometheus-stack values](../kube-prometheus-stack/values.yaml) use `insecureSkipVerify: true` for kubelet scrapes. Skip this certificate exercise when following that Helm path. HTTPS still encrypts traffic, but an impersonated endpoint could receive the Prometheus token or return false metrics. This exception applies only to local kubelet scraping. It does not change browser HTTPS or the API server's trust settings.

The default lab's kubelets use locally issued serving certificates with DNS names only. Prometheus discovers node IPs. Each certificate needs a trusted issuer **and** a matching IP in its subject alternative names (SANs). A shared certificate authority (CA) lets one ServiceMonitor verify both nodes.

```mermaid
sequenceDiagram
    participant K as Kubelet
    participant A as Kubernetes API
    participant U as Lab administrator
    participant C as Controller manager
    participant P as Prometheus
    K->>A: Request serving certificate with node DNS and IP
    U->>A: Inspect and approve the node request
    C->>A: Publish the signed certificate
    K->>A: Retrieve certificate and rotate locally
    A->>K: Verify server and present API server client certificate
    P->>K: Verify server and present ServiceAccount token
```

### 7a. Check each kubelet before changing it

Start with the worker. For the second pass through **7a through 7c**, replace the first assignment with `node=gitops-lab-control-plane`. Keep the same shell for the variables.

```sh
node=gitops-lab-worker
ip=$(docker inspect --format '{{(index .NetworkSettings.Networks "kind").IPAddress}}' "$node")
echo "$node $ip"
kubectl get node "$node" -o wide
docker exec "$node" grep -E 'rotateCertificates|serverTLSBootstrap' /var/lib/kubelet/config.yaml
verify_kubelet_tls() {
  docker exec gitops-lab-control-plane curl --noproxy '*' --max-time 5 -sS \
    --cacert /etc/kubernetes/pki/ca.crt -o /dev/null \
    -w 'TLS verification=%{ssl_verify_result} HTTP=%{http_code}\n' "https://$ip:10250/metrics"
}
verify_kubelet_tls
```

Compare the Docker IP with the Node's InternalIP. Stop on a mismatch. If verification returns `0` and HTTP `401`, skip to the next node. TLS passed and the request lacked a token. A certificate error is expected on a fresh lab. Investigate network errors separately.

On the original nodes, compare the two issuers and check the serving certificate's SANs before you proceed.

```sh
docker exec "$node" openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -issuer -subject
docker exec "$node" openssl x509 -in /var/lib/kubelet/pki/kubelet.crt -noout -issuer -subject -ext subjectAltName
```

### 7b. Enable serving certificate requests

`rotateCertificates` handles the kubelet client identity. `serverTLSBootstrap` requests a certificate for incoming HTTPS. Back up the config and restart only the kubelet whose setting changes. The restart loads the new setting and triggers a serving CSR.

```sh
docker exec "$node" sh -ec '
  file=/var/lib/kubelet/config.yaml
  if grep -q "^serverTLSBootstrap: true" "$file"; then
    exit 0
  fi
  cp -n "$file" "$file.before-serving-tls"
  if grep -q "^serverTLSBootstrap:" "$file"; then
    sed -i "s/^serverTLSBootstrap:.*/serverTLSBootstrap: true/" "$file"
  else
    printf "\nserverTLSBootstrap: true\n" >> "$file"
  fi
  systemctl restart kubelet
'
kubectl get csr
```

Wait for a pending certificate signing request (CSR) for this node. If the setting is already true, the command leaves it unchanged. Check kubelet logs if no request appears.

### 7c. Inspect and approve one CSR

```sh
csr=$(kubectl get csr -o json | jq -er --arg user "system:node:$node" '
  [.items[] | select(.spec.username == $user and
    .spec.signerName == "kubernetes.io/kubelet-serving" and
    ((.status.conditions // []) | length == 0))] |
  if length == 1 then .[0].metadata.name else error("Expected one pending serving CSR") end')
kubectl describe csr "$csr"
kubectl get csr "$csr" -o jsonpath='{.spec.usages}{"\n"}'
kubectl get csr "$csr" -o jsonpath='{.spec.request}' | base64 -d | openssl req -verify -noout -text
```

Approve only if the signature verifies, the requester and subject match `system:node:$node`, the organization is `system:nodes`, the usage is for server authentication and the only SANs are the expected hostname and IP. Never approve the entire queue.

```sh
kubectl certificate approve "$csr"
kubectl wait --for=jsonpath='{.status.certificate}' --timeout=60s csr/"$csr"
kubectl get csr "$csr" -o jsonpath='{.status.certificate}' | base64 -d |
  openssl x509 -noout -issuer -subject -ext subjectAltName
docker exec "$node" ls -l /var/lib/kubelet/pki/
verify_kubelet_tls
```

The controller manager signs the approved request with the cluster CA. The running kubelet updates `kubelet-server-current.pem` and loads the certificate automatically. It needs no second restart. Check the local certificate and the endpoint separately. The original `kubelet.crt` can still exist.

```sh
docker exec "$node" openssl verify -CAfile /etc/kubernetes/pki/ca.crt -verify_ip "$ip" \
  /var/lib/kubelet/pki/kubelet-server-current.pem
verify_kubelet_tls
```

Expect `OK`, TLS result `0` and HTTP `401`. Repeat 7a through 7c for the control-plane node. Future renewal requests also need approval.

### 7d. Enable API server verification

This separate hardening step completes mutual TLS between the API server and kubelets. Prometheus verifies kubelets independently. **Verify both nodes first.** An incorrect CA can break logs, exec and port forwarding. The single API server will briefly restart.

Edit the original static Pod manifest inside the control-plane node. Keep the backup outside the directory the kubelet watches. A Pod exported with kubectl is a mirror of the running Pod and includes API-generated fields.

```sh
docker exec gitops-lab-control-plane sh -ec '
  manifest=/etc/kubernetes/manifests/kube-apiserver.yaml
  if ! grep -q -- "--kubelet-certificate-authority=" "$manifest"; then
    cp -n "$manifest" /etc/kubernetes/kube-apiserver.yaml.before-kubelet-tls
    sed -i "/^    - --kubelet-client-certificate=/i\\    - --kubelet-certificate-authority=/etc/kubernetes/pki/ca.crt" "$manifest"
  fi
  grep kubelet "$manifest"
'
```

After the kubelet replaces the static Pod, check readiness, the live flag and requests to both nodes.

```sh
kubectl get --raw /readyz
kubectl -n kube-system get pod kube-apiserver-gitops-lab-control-plane -o json |
  jq -r '.spec.containers[].command[]' | grep kubelet-certificate-authority
for node in gitops-lab-worker gitops-lab-control-plane; do
  kubectl get --raw "/api/v1/nodes/$node/proxy/metrics" | head
done
kubectl -n monitoring logs deployment/prometheus-operator --tail=2
kubectl -n monitoring exec prometheus-main-0 -c prometheus -- /bin/promtool --version
```

<details>
<summary>Recovery only if the API fails to return after the edit</summary>

```sh
docker exec gitops-lab-control-plane crictl ps -a --name kube-apiserver
docker exec gitops-lab-control-plane journalctl -u kubelet --no-pager -n 50
docker exec gitops-lab-control-plane cp /etc/kubernetes/kube-apiserver.yaml.before-kubelet-tls \
  /etc/kubernetes/manifests/kube-apiserver.yaml
```

</details>

## 7. Apply the two shared-CA ServiceMonitors

```sh
kubectl apply -f 07-kubernetes/shared-ca/01-kubelet.yaml
kubectl apply -f 07-kubernetes/shared-ca/03-apiserver.yaml
```

Skip [the per-node example](07-kubernetes/self-signing-certificate-kubelet/). Its public certificates belong to the original lab. Both active monitors trust `kube-root-ca.crt` and use the Prometheus ServiceAccount token. The [RBAC rules](03-prometheus/01-rbac.yaml) grant access to `nodes/metrics` and the API server's `/metrics`.

Restart the Prometheus port-forward if needed. Expect `count(up)` to return **9** and `up == 0` to return no results. The two kubelets each expose two paths on port 10250. The API server adds one target.

| Question | Source | Try in Prometheus |
|---|---|---|
| How much memory did the Operator request? | kube-state-metrics reads the Pod spec | `kube_pod_container_resource_requests{container="prometheus-operator",resource="memory"} / 1024^2` |
| What is its working set in MiB? | cAdvisor at `/metrics/cadvisor` | `container_memory_working_set_bytes{container="prometheus-operator"} / 1024^2` |
| Which kubelets report metrics? | Kubelet at `/metrics` | `kubelet_node_name` |
| How many requests per second reach the API? | API server | `sum by (verb) (rate(apiserver_request_total[5m]))` |

`kubectl top` uses the Metrics API, usually backed by Metrics Server scraping `/metrics/resource`. This lab can query container usage without installing Metrics Server.

## 8. Apply Alertmanager, then patch Prometheus

```sh
kubectl apply -f 08-alertmanager/01-config.yaml
kubectl apply -f 08-alertmanager/02-alertmanager.yaml
kubectl wait -n monitoring --for=create sts/alertmanager-main --timeout=90s
kubectl rollout status -n monitoring sts/alertmanager-main
kubectl apply -f 08-alertmanager/03-service.yaml
kubectl -n monitoring get endpointslice -l kubernetes.io/service-name=alertmanager-main
kubectl patch prometheus main -n monitoring --type merge --patch-file 08-alertmanager/04-prometheus-patch.json
show_prometheus_config
curl -sS localhost:9090/api/v1/alertmanagers | jq '.data.activeAlertmanagers'
```

Repeat the last two checks until Prometheus reloads. Expect one URL ending in `:9093/api/v2/alerts`. The patch references the Service by namespace, name and port `web`. Prometheus pushes alerts there. The scrape count stays at nine. The local receiver sends no external notifications.

In a separate terminal, start the [Alertmanager UI](http://localhost:9093) port-forward.

```sh
kubectl -n monitoring port-forward svc/alertmanager-main 9093:9093
```

## 9. Patch rule selection and apply a test alert

```mermaid
flowchart LR
    R[PrometheusRule] -->|Operator writes| C[Rule ConfigMap]
    C -->|reload| P[Prometheus evaluates PromQL]
    P -->|firing and resolved alerts| A[Alertmanager]
    A -->|group and route| L[Local receiver]
```

```sh
kubectl patch prometheus main -n monitoring --type merge --patch-file 09-rules/01-prometheus-patch.json
kubectl apply -f 09-rules/02-rule.yaml
kubectl -n monitoring get configmap prometheus-main-rulefiles-0 -o yaml
```

`ruleSelector: {}` selects all rules in `monitoring`. The test expression `vector(1)` always returns a sample. Repeat the ConfigMap check until it includes `LabTest`. Look for `LabTest` in [Rules](http://localhost:9090/rules), then [Alerts](http://localhost:9090/alerts) and [Alertmanager](http://localhost:9093). Remove only the test rule after verifying delivery.

```sh
kubectl delete -f 09-rules/02-rule.yaml
```

## 10. Create the admin Secret and apply Grafana

Create the password once on a fresh lab. Skip this command if the Secret exists.

```sh
openssl rand -hex 20 | tr -d '\n' |
  kubectl -n monitoring create secret generic grafana-admin --from-file=password=/dev/stdin
```

```sh
kubectl apply -f 10-grafana/
kubectl -n monitoring rollout status deployment/grafana
kubectl -n monitoring port-forward svc/grafana 3000:80
```

In a second terminal on macOS, copy the password to the clipboard.

```sh
kubectl -n monitoring get secret grafana-admin -o jsonpath='{.data.password}' | base64 -d | pbcopy
```

Sign in as `admin` at [Grafana](http://localhost:3000). Open [Kind overview](http://localhost:3000/d/kind-overview). Check the healthy target count, running Pods, CPU and memory. In Explore, run `up` and compare with Prometheus.

The [provisioning ConfigMap](10-grafana/01-provisioning.yaml) points Grafana at `prometheus-operated.monitoring.svc.cluster.local:9090` and loads the [dashboard](10-grafana/02-dashboard.yaml). Only the browser needs the port-forward. Grafana queries stored samples through the in-cluster Service.

## Further reading

- [Prometheus Operator installation](https://prometheus-operator.dev/docs/getting-started/installation/) and [Prometheus with Alertmanager](https://prometheus-operator.dev/docs/platform/platform-guide/)
- [ServiceMonitor discovery](https://prometheus-operator.dev/docs/developer/getting-started/) and [Kubernetes resource metrics](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
- [Signed kubelet serving certificates](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/#enabling-signed-kubelet-serving-certificates) and [API server verification](https://kubernetes.io/docs/concepts/architecture/control-plane-node-communication/#api-server-to-kubelet)
- [Grafana provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)
