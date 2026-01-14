# Installing the Ingress Controller

<p align="center">
  <img src="https://github.com/edgeNEXUS.png" alt="EdgeNEXUS" width="180" />
</p>

The EdgeNEXUS Kubernetes Ingress Controller runs inside your cluster and configures an EdgeNEXUS ADC that is reachable from the controller Pod(s).

## Before you start

- Confirm Kubernetes 1.19+.
- Confirm your EdgeNEXUS ADC management endpoint is reachable from the controller namespace.
- Decide whether you are installing via Helm (recommended) or applying the example manifests.

Repository references:

- `deployments/` (example YAML): `https://github.com/edgeNEXUS/kubernetes-ingress/tree/main/deployments`
- `charts/edgenexus-ingress` (Helm): `https://github.com/edgeNEXUS/kubernetes-ingress/tree/main/charts/edgenexus-ingress`

If your repository default branch is still `master`, substitute `main` in the URLs above.

## Install with Helm (recommended)

```bash
helm install edgenexus-ingress ./charts/edgenexus-ingress
```

## Install with kubectl (example manifests)

1) Apply CRDs (if you plan to use EdgeNEXUS CRDs):

```bash
kubectl apply -f deployments/common/crds/
```

2) Deploy the controller:

```bash
kubectl apply -f deployments/deploy-edgenexus-ic-cloud.yaml
```

3) Update the deployment arguments for your environment:

- `-edge-balancer-ip` (ADC management IP)
- `-edge-external-ip` (VIP used for Services)
- `-edge-balancer-user` / `-edge-balancer-pass` (credentials)

## Verify the install

```bash
kubectl get pods -n edgenexus-ingress
kubectl get ingressclass
kubectl logs -n edgenexus-ingress deploy/edgenexus-ingress
```

