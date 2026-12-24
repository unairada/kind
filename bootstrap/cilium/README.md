# Cilium load balancing

[up.sh](../up.sh) applies both resources after Cilium registers their types.

| Resource | What it does |
| --- | --- |
| [blue-pool](lb-ippools.yaml) | Allocates addresses between `192.168.97.100` and `192.168.97.200` to matching Services. |
| [default-policy](l2-announcement-policy.yaml) | Lets the worker answer address resolution requests on its Ethernet interfaces. |

Both selectors match `gateway.envoyproxy.io/owning-gateway-name: eg`. If you rename the [Gateway](https://github.com/unairada/argocd-apps/blob/main/app-manifests/envoy-gateway/k8s-manifests/gateway.yaml), update both selectors.

After Argo CD installs Envoy Gateway, check the pool and the Service.

```sh
kubectl --context kind-gitops-lab get ciliumloadbalancerippool blue-pool
kubectl --context kind-gitops-lab -n gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=eg
```

Expect an external IP in the pool range. A successful request to localhost only tests the [worker port mappings](../kind.yaml). Test the external IP separately.
