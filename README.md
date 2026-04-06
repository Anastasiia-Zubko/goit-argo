# goit-argo

This repository contains ArgoCD applications and namespace configurations for GitOps deployment.

## How to Run Terraform

Navigate to the `mlops_7/terraform/argocd` directory and run:

```bash
terraform init
terraform apply -var="cluster_name=ml-eks-cluster"
```

## How to Check that ArgoCD is Working

```bash
kubectl get pods -n infra-tools
```

Should show several pods with argocd- prefix.

## How to Open ArgoCD UI

```bash
kubectl port-forward svc/argocd-server -n infra-tools 8080:443
```

Then open https://localhost:8080

Login with admin and the password from:

```bash
kubectl get secret argocd-initial-admin-secret -n infra-tools -o jsonpath="{.data.password}" | base64 -d
```

## How to Check that the Deploy Happened

```bash
kubectl get applications -n infra-tools
kubectl get pods -n application
```

## Link to Repository with application.yaml

This repository: https://github.com/Anastasiia-Zubko/goit-argo