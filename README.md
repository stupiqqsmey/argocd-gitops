# ArgoCD - GitOps

ArgoCD is a Continuous Delivery (CD) tool that automatically deploys applications from Git to Kubernetes.

## Workflow

Developer → GitHub → ArgoCD → Kubernetes → Application

## Technologies

- Kubernetes
- Helm
- ArgoCD
- Docker Hub
- Traefik Ingress
- Cert-Manager

## 1. Install ArgoCD

```bash
kubectl create namespace argocd

kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl get pods -n argocd
```

## 2. Access ArgoCD Dashboard

```bash
kubectl port-forward svc/argocd-server -n argocd 8282:443
```

- URL: https://localhost:8282
- Username: admin

Get initial password:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 --decode
```

## 3. Create Helm Chart

```bash
mkdir -p ~/argocd
cd ~/argocd

helm create nginx-chart
cd nginx-chart

helm lint .
helm template react-argo .
```

## 4. Push to GitHub

```bash
cd ~/argocd

git init
git branch -M main
git add nginx-chart/
git commit -m "Initial Helm Chart"
git remote add origin https://github.com/stupiqqsmey/argocd-gitops.git
git push -u origin main
```

## 5. Create ArgoCD Application

| Configuration | Value |
|---|---|
| Application Name | react-argo |
| Project | default |
| Repository | https://github.com/stupiqqsmey/argocd-gitops.git |
| Revision | main |
| Path | nginx-chart |
| Cluster URL | https://kubernetes.default.svc |
| Namespace | default |
| Sync Policy | Automatic |

## 6. Main Features

| Feature | Description |
|---|---|
| Auto Sync | Automatically deploy changes from Git |
| Self Heal | Restore Kubernetes resources to match Git |
| Auto Prune | Automatically delete managed resources removed from Git |
| Rollback | Restore a previous version |

## 7. Practice Auto Sync

Update values.yaml:

```yaml
replicaCount: 6
```

```bash
cd ~/argocd/nginx-chart

git add values.yaml
git commit -m "Scale application to 6 replicas"
git push

kubectl get deployment react-argo -w
```

## 8. Practice Self Healing

Enable Self Heal:

```bash
kubectl patch application react-argo -n argocd \
  --type merge \
  -p '{"spec":{"syncPolicy":{"automated":{"enabled":true,"selfHeal":true}}}}'
```

Test:

```bash
kubectl scale deployment react-argo --replicas=2

kubectl get deployment react-argo -w
```

ArgoCD automatically restores 6 replicas based on Git.

## 9. Practice Auto Prune

Enable Auto Prune after reviewing resources pending deletion:

```bash
kubectl patch application react-argo -n argocd \
  --type merge \
  -p '{"spec":{"syncPolicy":{"automated":{"prune":true}}}}'
```

Remove a previously deployed test ConfigMap from Git:

```bash
git rm templates/configmap.yaml
git commit -m "Remove test ConfigMap"
git push
```

Verify:

```bash
kubectl get configmap react-prune-test
```

## 10. Git Rollback

```bash
git log --oneline

git revert HEAD
git push
```

## 11. Useful Commands

```bash
# Check ArgoCD applications
kubectl get applications -n argocd

# Check sync policy
kubectl get application react-argo -n argocd \
  -o jsonpath='{.spec.syncPolicy.automated}'

# Check deployments
kubectl get deployments

# Check pods
kubectl get pods

# Check services
kubectl get svc

# Check ingress
kubectl get ingress

# Check certificates
kubectl get certificate

# Check cluster issuers
kubectl get clusterissuer

# Check application logs
kubectl logs deployment/react-argo

# Test website
curl -I https://react-argo.lonhraksme.dev
```

## 12. Application Status

| Status | Meaning |
|---|---|
| Synced | Kubernetes matches Git |
| OutOfSync | Kubernetes differs from Git |
| Healthy | Application is running properly |
| Progressing | Deployment is in progress |
| Degraded | Application has a problem |
| Missing | Resource does not exist in Kubernetes |

## Deployment Information

- Application: react-argo
- Namespace: default
- Replicas: 6
- Image: stupiqqsmey/reactjs-devop8:latest
- Ingress Controller: Traefik
- Certificate Issuer: letsencrypt-prod
- Domain: https://react-argo.lonhraksme.dev

## Conclusion

Git is the single source of truth. ArgoCD automatically synchronizes Kubernetes with the configuration stored in Git.
