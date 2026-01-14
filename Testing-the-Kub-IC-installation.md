# Testing the installation

<p align="center">
  <img src="https://github.com/edgeNEXUS.png" alt="EdgeNEXUS" width="180" />
</p>

Once the controller is installed and running, you can validate it with the sample manifests in `deployments/`.

## Stage 1: Deploy test Services

```bash
kubectl apply -f deployments/010-deploy-echo.yaml
kubectl apply -f deployments/011-deploy-httpbin.yaml
```

Verify Services and Pods:

```bash
kubectl get pods,svc -n echo
kubectl get pods,svc -n httpbin
```

## Stage 2: Create Ingress resources

```bash
kubectl apply -f deployments/020-ingress-echo.yaml
kubectl apply -f deployments/021-ingress-httpbin.yaml
```

Watch events for reconciliation output:

```bash
kubectl get events -n echo --sort-by=.lastTimestamp
kubectl get events -n httpbin --sort-by=.lastTimestamp
```

## Stage 3: Scale and remove

```bash
kubectl scale --replicas=2 deployment/echo-deployment -n echo
kubectl scale --replicas=2 deployment/httpbin -n httpbin
```

Cleanup:

```bash
kubectl delete -f deployments/020-ingress-echo.yaml
kubectl delete -f deployments/021-ingress-httpbin.yaml
kubectl delete -f deployments/010-deploy-echo.yaml
kubectl delete -f deployments/011-deploy-httpbin.yaml
```

If you need diagnostics from the controller Pod, see `scripts/ingress-diag.sh` in the source repository.
