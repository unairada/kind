# cert-manager and the lab CA

> Use a separate cluster for this exercise. The [GitOps lab](../../README.md) already manages these components.

This step creates one certificate authority (CA) for the whole cluster. Any namespace can request a certificate from it through the ClusterIssuer `kind-lab-ca`. Your browser trusts the CA once, and then trusts every certificate that the CA signs.

| File | Resource | Purpose |
| --- | --- | --- |
| [01-ca.yaml](01-ca.yaml) | `ClusterIssuer` `selfsigned` | Signs the CA certificate with its own key |
| | `Certificate` `kind-lab-ca` in `cert-manager` | Creates the CA key pair in Secret `kind-lab-ca` |
| | `ClusterIssuer` `kind-lab-ca` | Signs application certificates with that CA |

```mermaid
flowchart LR
    S["ClusterIssuer selfsigned"] --> C["Certificate kind-lab-ca<br/>isCA: true"]
    C --> K["Secret kind-lab-ca<br/>namespace cert-manager"]
    K --> I["ClusterIssuer kind-lab-ca"]
    I --> A["Application certificates<br/>e.g. kind-wildcard in gateway-system"]
```

A ClusterIssuer reads its Secret from the cert-manager namespace. That is why the CA Certificate lives in `cert-manager`.

## Install

Check that your context points to the separate exercise cluster. Run the commands in this directory. The install verifies the chart signature with the cert-manager [keyring](cert-manager-keyring-2021-09-20-1020CF3C033D4F35BAE1C19E1226061C665DF13E.gpg).

```sh
kubectl config current-context
helm upgrade --install cert-manager cert-manager --repo https://charts.jetstack.io \
  --namespace cert-manager --create-namespace --version v1.22.0 --set crds.enabled=true \
  --verify --keyring cert-manager-keyring-2021-09-20-1020CF3C033D4F35BAE1C19E1226061C665DF13E.gpg \
  --wait
kubectl apply -f 01-ca.yaml
kubectl wait --for=condition=Ready clusterissuer/kind-lab-ca --timeout=90s
```

## Check

```sh
kubectl get clusterissuer
kubectl -n cert-manager get certificate kind-lab-ca
```

Expect both ClusterIssuers and the Certificate to report `READY True`.

Each cluster rebuild creates a new CA. A browser that trusted the old CA rejects the new certificates until you trust the new CA.

## Next

Continue with [gateway-api-setup](../gateway-api-setup/). It requests the wildcard certificate from `kind-lab-ca`.
