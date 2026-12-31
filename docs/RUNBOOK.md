# AKS DevSecOps Pipeline — Operational Runbook

## 1. Overview
End-to-end DevSecOps delivery pipeline combining Terraform IaC, FastAPI (`app/`), Kubernetes manifests (`k8s/`), and GitHub Actions (`.github/workflows/devsecops-pipeline.yml`).

## 2. Pre-Deployment Checklist
- Verify Azure OIDC federated credentials (`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`).
- Run local security & unit gates before pushing:
```bash
pytest app/tests/
gitleaks detect --source . --no-git
checkov -d terraform/
```

## 3. Deployment & Rollback
1. **CI/CD:** Push to `main` triggers `.github/workflows/devsecops-pipeline.yml` (Gitleaks -> Pytest -> Checkov -> Docker build -> Trivy -> ACR push -> AKS deploy).
2. **Kubernetes Rollback:**
```bash
kubectl rollout status deployment -n <namespace>
kubectl rollout undo deployment/<name> -n <namespace>
```

## 4. Incident Triage
- **Checkov / Trivy gate failure:** Review the GitHub Actions job summary, patch the IaC/image vulnerability, and re-run.
- **Pod CrashLoopBackOff:** Inspect `kubectl describe pod <pod> -n <namespace>` and `kubectl logs <pod> -n <namespace>`.
