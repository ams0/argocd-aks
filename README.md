# ArgoCD on AKS with Istio Ingress

This repository contains the configuration to expose ArgoCD securely using Istio Gateway with TLS termination.

## Architecture

- **Host**: `argo.ingress.cloudnative.computer`
- **TLS Certificate**: Wildcard certificate for `*.ingress.cloudnative.computer`
- **Ingress**: Istio Gateway with TLS termination
- **Service**: ArgoCD server running in the `argocd` namespace

## Prerequisites

- AKS cluster running with Istio installed, with `--enable-oidc-issuer` and `--enable-workload-identity`
- ArgoCD installed in the `argocd` namespace
- `kubectl` configured to access your cluster
- Certificate files in `server-cert/ingress.cloudnative.computer/` directory

## Setup Instructions

### Step 0: Deploy ArgoCD AKS Extension

```bash
az k8s-extension create \
--resource-group aks --cluster-name istio \
--cluster-type managedClusters --name argocd \
--extension-type Microsoft.ArgoCD --release-train preview \
--config deployWithHighAvailability=false \
--config namespaceInstall=false \
--config "config-maps.argocd-cmd-params-cm.data.application\.namespaces=argocd,default,apim" \
--config "config-maps.argocd-cmd-params-cm.data.server\.insecure=true"
```

### Step 1: Create the TLS Secret

Create a Kubernetes TLS secret in the `istio-system` namespace using the provided certificate files:

```bash
kubectl create secret tls argocd-tls-secret \
  --cert=server-cert/ingress.cloudnative.computer/fullchain.pem \
  --key=server-cert/ingress.cloudnative.computer/privkey.pem \
  -n aks-istio-ingress
```

**Note**: The secret must be created in the `istio-system` namespace (where the Istio ingress gateway is running) for Istio to access it.

### Step 2: Verify the Secret

Confirm the secret was created successfully:

```bash
kubectl get secret argocd-tls-secret -n istio-system
```

You should see output similar to:

```
NAME                TYPE                DATA   AGE
argocd-tls-secret   kubernetes.io/tls   2      5s
```

### Step 3: Apply the Istio Gateway

Deploy the Istio Gateway configuration:

```bash
kubectl apply -f istio/gateway.yaml
```

This creates a Gateway that:
- Listens on port 443 (HTTPS)
- Uses the TLS certificate from the secret
- Accepts traffic for `argo.ingress.cloudnative.computer`

### Step 4: Apply the VirtualService

Deploy the VirtualService to route traffic to ArgoCD:

```bash
kubectl apply -f istio/virtualservice.yaml
```

This VirtualService:
- Routes traffic from the Gateway to the `argocd-server` service
- Forwards all requests with prefix `/` to the ArgoCD server on port 443

### Step 5: Verify the Configuration

Check that the Gateway and VirtualService were created:

```bash
kubectl get gateway -n argocd
kubectl get virtualservice -n argocd
```

### Step 6: Access ArgoCD

Open your browser and navigate to:

```
https://argo.ingress.cloudnative.computer
```

You should see the ArgoCD login page with a valid SSL certificate.

## Configuration Files

### istio/gateway.yaml

Defines the Istio Gateway with:
- HTTPS listener on port 443
- TLS termination using `argocd-tls-secret`
- Host configuration for `argo.ingress.cloudnative.computer`

### istio/virtualservice.yaml

Defines the VirtualService with:
- Route configuration to `argocd-server` service
- Gateway binding to `argocd-gateway`
- Host matching for `argo.ingress.cloudnative.computer`

## Troubleshooting

### Check Gateway Status

```bash
kubectl describe gateway argocd-gateway -n argocd
```

### Check VirtualService Status

```bash
kubectl describe virtualservice argocd-virtualservice -n argocd
```

### Check Istio Ingress Gateway Logs

```bash
kubectl logs -n istio-system -l app=istio-ingressgateway --tail=100
```

### Verify TLS Secret

```bash
kubectl get secret argocd-tls-secret -n istio-system -o yaml
```

### Test DNS Resolution

```bash
nslookup argo.ingress.cloudnative.computer
```

### Common Issues

1. **Certificate not found**: Ensure the secret is created in `istio-system` namespace
2. **503 Service Unavailable**: Verify ArgoCD server is running in the `argocd` namespace
3. **Connection refused**: Check that Istio ingress gateway is running and healthy
4. **DNS issues**: Ensure `argo.ingress.cloudnative.computer` resolves to your cluster's external IP

## Cleanup

To remove the configuration:

```bash
# Delete VirtualService and Gateway
kubectl delete -f istio/virtualservice.yaml
kubectl delete -f istio/gateway.yaml

# Delete the TLS secret
kubectl delete secret argocd-tls-secret -n istio-system
```

## Certificate Information

- **Certificate Path**: `server-cert/ingress.cloudnative.computer/`
- **Valid For**: `*.ingress.cloudnative.computer`
- **Files Used**:
  - `fullchain.pem` - Full certificate chain (certificate + intermediate certificates)
  - `privkey.pem` - Private key

## Additional Notes

- The certificate is a wildcard certificate, allowing any subdomain under `ingress.cloudnative.computer`
- TLS termination happens at the Istio Gateway level
- Traffic between the Gateway and ArgoCD server is encrypted (HTTPS on port 443)
- ArgoCD server runs in insecure mode behind the Gateway for SSL termination

## References

- [Istio Gateway Documentation](https://istio.io/latest/docs/reference/config/networking/gateway/)
- [Istio VirtualService Documentation](https://istio.io/latest/docs/reference/config/networking/virtual-service/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
