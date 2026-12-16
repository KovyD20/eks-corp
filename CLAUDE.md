# EKS Corp — Claude Code instructions

Self-contained instructions for Claude Code, including cloud sessions that only see this repository.

## Project

Production-style AWS infrastructure written as Terraform with its own modules (no third-party modules): VPC, EKS 1.35,
ECR, RDS PostgreSQL, S3 and a Lambda service check, plus a small Node.js (Express) backend and Kubernetes manifests.
Region `eu-west-3`. Status: finished. It was deployed and verified once, then torn down to avoid costs; later
fixes were checked only with `terraform validate`, local tests and CI. Visibility: **public** (linked from a CV).

## Run locally

Nothing runs locally by default; the stack is deployed to AWS (see `README.md`, "Deployment"). Do not do that from
an agent session.

- Prerequisites for checks: Terraform >= 1.6.0 (`versions.tf`), Docker, `kubectl` (for `kubectl kustomize`).
- Terraform state backend is S3 + DynamoDB (`environments/prod/backend.tf`); checks use `-backend=false`.
- Variables: `environments/prod/variables.tf` and `environments/prod/terraform.tfvars` (no secrets in it).
- Backend (`backend/`) is an Express API; its runtime values come from a Kubernetes ConfigMap and Secret created
  by hand at deploy time, so there is no `.env` file.

## Verify

Run from the repository root; none of these need AWS credentials:

```sh
terraform fmt -check -recursive
terraform -chdir=environments/prod init -backend=false
terraform -chdir=environments/prod validate
docker build backend
kubectl kustomize k8s/apps/backend
```

- CI (`.github/workflows/ci.yml`) runs exactly these on push and pull request;
  `.github/workflows/secret-scan.yml` is a gitleaks scan of the full history.
- There is no automated test suite for the backend or the Lambda.
- If a tool (Terraform, Docker, kubectl) is not installed in the current environment, say so in the reply instead of
  claiming the check passed.

## Layout

- `environments/prod/` — root module: `main.tf`, `backend-iam.tf`, `backend.tf`, `providers.tf`, `versions.tf`,
  `variables.tf`, `outputs.tf`, `terraform.tfvars`.
- `modules/` — `vpc`, `ecr`, `eks` (with `policies/` for the Load Balancer Controller IAM policy), `rds`, `s3`, `lambda`.
- `k8s/apps/backend/` — namespace, deployment, service, ingress, serviceaccount, `kustomization.yaml`.
- `backend/` — Express API (`index.js`, `Dockerfile`, `package.json`).
- `lambda/service_check/` — hourly health-check Lambda (`index.js`).
- `.github/workflows/` — `ci.yml`, `secret-scan.yml`.

## Rules

- Language: chat with the user in Hungarian; code, comments, commit messages and committed docs in English.
- Commit only when the user explicitly asks; Conventional Commits. Never force-push, `--no-verify` or
  `git reset --hard` without an explicit request. In a cloud session, work on a branch and open a pull request;
  do not push to `main`.
- Secrets: never read, print or commit `.env` files, keys or service-account files (`.claude/settings.json`
  denies reading them). Cloud sessions get development-only credentials; never ask for production keys.
- After a change: run the Verify commands, report anything that could not run, show `git status` and suggest one
  short Conventional Commit message.
- **AWS safety:** never run `terraform apply`, `terraform destroy`, `terraform import`, `aws ...` write commands,
  `helm install` or `kubectl apply` against a real cluster, or anything else that creates AWS resources or costs
  money, unless the user explicitly asks for that exact action. Cloud sessions have no AWS credentials; do not
  request them. `terraform plan` needs credentials and the remote state, so do not attempt it.

## Project-specific notes

- Public repository: keep it free of local file-system paths, private workspace or repository names and personal
  data (names, e-mail addresses, phone numbers). Account IDs stay a placeholder (`<ACCOUNT_ID>`).
- Never commit `.terraform/`, `.terraform.lock.hcl`, `*.tfstate*`, `*.tfplan` or `node_modules/` (all git-ignored).
- The ALB is created by the AWS Load Balancer Controller (Helm), not by Terraform, and `health_endpoint` in
  `terraform.tfvars` is updated by hand after it exists. The Helm chart version must match the IAM policy file in
  `modules/eks/policies/`; upgrade them together.
- The README documents the teardown order and cost (about 450 USD/month if deployed); keep both in sync with changes.
- Known limitations (HTTP only, shared API key, no autoscaler) are listed in the README; do not present them as fixed.
