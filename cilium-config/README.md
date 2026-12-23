# Cilium load balancer configuration

Install step 2 of the [install order](../README.md#install-order). [up.sh](../bootstrap/up.sh) applies this folder after the Cilium CRDs are ready. You do not apply it by hand.

| File | Resource | Purpose |
| --- | --- | --- |
| [lb-ippools.yaml](lb-ippools.yaml) | `CiliumLoadBalancerIPPool` `blue-pool` | Gives LoadBalancer Services an address from `192.168.97.100` to `192.168.97.200` |
| [l2-announcement-policy.yaml](l2-announcement-policy.yaml) | `CiliumL2AnnouncementPolicy` `default-policy` | Answers ARP for those addresses from worker nodes on `eth*` interfaces |

Both resources select only Services with the label `gateway.envoyproxy.io/owning-gateway-name: eg`. Envoy Gateway adds this label to the Service it creates for the Gateway `eg` in [gateway-api-setup](../gateway-api-setup/). If you rename that Gateway, update both selectors.

The policy excludes the control-plane node, so the worker announces the address.

## Check

After [step 4](../gateway-api-setup/) creates the Gateway, the Envoy Service gets an external IP from the pool.

```sh
kubectl get ciliumloadbalancerippool blue-pool
kubectl -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=eg
```

Expect `EXTERNAL-IP` in the pool range. Localhost access does not use this address. It uses the worker port mapping in [kind.yaml](../bootstrap/kind.yaml).
