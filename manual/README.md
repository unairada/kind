# Manual installation exercises

I keep these exercises to compare the resources I wrote by hand with the ones Argo CD installs. Use a separate cluster. Running the commands against the GitOps lab can overwrite resources that Argo CD manages.

- [cert-manager](cert-manager/) creates the lab certificate authority.
- [Gateway API](gateway-api-setup/) uses that authority to issue a wildcard certificate. Install the Envoy Gateway controller and its custom resource definitions first.
- [kube-prometheus-stack](kube-prometheus-stack/) installs monitoring with Helm and uses the shared Gateway.
- [Prometheus by hand](prometheus-manual/) builds the monitoring stack one component at a time. Use this exercise on a cluster without the Helm installation.

The [bootstrap script](../bootstrap/up.sh) does not read this directory.
