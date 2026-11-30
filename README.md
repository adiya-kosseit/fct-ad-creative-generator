# fct-ad-creative-generator

FCT 3305 final project, variant 1 (AI content generator): a serverless generator of short video ad scripts (Reels, TikTok, Shorts). A marketer fills in a client brief, the app asks Gemini for 1–4 ready-to-shoot scripts, stores them in history and lets the team edit them.

Infrastructure is fully described in Terraform and deployed to a personal AWS account within the free tier.

## Architecture

```mermaid
flowchart LR
  user([Browser]) --> cf[CloudFront] --> s3site[(S3 frontend, private, OAC)]
  user -- fetch --> api[API Gateway HTTP API] --> lambda

  subgraph vpc[VPC 10.20.0.0/16, 2 AZ]
    nat[NAT instance, public subnet]
    lambda[Lambda Python 3.13, private subnets]
  end

  lambda -- gateway endpoint --> ddb[(DynamoDB history)]
  lambda -- gateway endpoint --> s3art[(S3 generation archive)]
  lambda -- via NAT --> ssm[SSM Parameter Store, Gemini key]
  lambda -- via NAT --> gemini[[Gemini API]]
  lambda -. logs, EMF metrics .-> cw[CloudWatch alarms and dashboard] --> sns[SNS email]
```

| Layer | Services |
|---|---|
| Frontend | S3 (private) + CloudFront with Origin Access Control |
| API | API Gateway HTTP API: CORS, throttling, access logs |
| Compute | Lambda (Python 3.13, arm64) in private subnets |
| Storage | DynamoDB (history, GSI for newest first), S3 (JSON archive of every generation) |
| Network | VPC, 2 public + 2 private subnets, security groups, NAT instance, gateway endpoints for DynamoDB and S3 |
| Secrets | Gemini API key as SecureString in SSM Parameter Store |
| Security | least-privilege IAM role for Lambda, role-based IAM groups for the team |
| Monitoring | CloudWatch alarms, dashboard, custom metrics, SNS email alerts |
| AI | Gemini API (`gemini-3.5-flash-lite`, configurable) with structured JSON output |

## Repository layout

```
terraform/
  bootstrap/        one-time: S3 state bucket, DynamoDB lock table, team IAM
  envs/dev/         the application (remote state in S3)
  modules/          network, iam, storage, lambda, api, frontend, monitoring, team-access
src/
  backend/          Lambda: handler, Gemini client, storage, prompt builder, system prompt
  frontend/         single-page UI (index.html), API URL injected via config.js
scripts/            put-gemini-key.sh, smoke-test.sh
tests/              backend tests (pytest + moto)
docs/               deployment guide, owner checklist, infrastructure notes
```

## API

| Method | Path | Body / query | Response |
|---|---|---|---|
| POST | `/generate` | brief: `client`, `niche`, `product`, `goal`, `lang`, `audience`, `offer`, `price`, `objections`, `formats[]`, `task`, `avoid`, `fullText`, `count` (1–4), `focus[]` | `{requestId, createdAt, model, variants: [{title, script}]}` |
| GET | `/history?limit=20` | | `{items: [{requestId, client, niche, createdAt, count, edited, variants}]}` |
| PUT | `/history/{requestId}` | `{variants: [{title, script}]}` | `{ok, requestId, updatedAt}` |

Errors are always `{"error": {"message": "..."}}` with a 4xx/5xx status.

## Deploy

Requirements: Terraform 1.6+, AWS CLI v2 configured with an admin IAM user (not root). Use Git Bash on Windows.

```bash
# 1. Gemini key into SSM (once)
bash scripts/put-gemini-key.sh

# 2. Remote state and team IAM (once)
cd terraform/bootstrap
terraform init && terraform apply
terraform output -raw backend_hcl > ../envs/dev/backend.hcl

# 3. Application
cd ../envs/dev
cp terraform.tfvars.example terraform.tfvars   # set alert_email
terraform init -backend-config=backend.hcl
terraform apply

# 4. Check (wait ~3 minutes after apply for the NAT instance)
cd ../../..
bash scripts/smoke-test.sh
```

`terraform output app_url` prints the public URL. Full guide: [docs/DEPLOY.md](docs/DEPLOY.md).

Verified: `terraform destroy` followed by `terraform apply` rebuilds the whole environment (63 resources) in about 5 minutes, and the smoke test passes 5/5.

## Tests

```bash
pip install -r tests/requirements.txt
pytest -q
```

CI (GitHub Actions) runs `terraform fmt -check`, `terraform validate` for both roots and the backend tests on every push.

## Cost

Everything fits the AWS free tier. The NAT instance (t3.micro) is the only resource that would cost money outside it (about $0.4/day), which is why a NAT instance is used instead of a NAT Gateway (about $32/month) and the environment is destroyed between demos. A $5 budget with alerts is set on the account. Details: [docs/INFRASTRUCTURE.md](docs/INFRASTRUCTURE.md).

## Documentation

1. [docs/DEPLOY.md](docs/DEPLOY.md): step-by-step deployment, updates, destroy/apply, fallback modes
2. [docs/INFRASTRUCTURE.md](docs/INFRASTRUCTURE.md): architecture decisions, data flows, security, cost, monitoring, troubleshooting
3. [docs/OWNER_CHECKLIST.md](docs/OWNER_CHECKLIST.md): account owner tasks (admin user, Gemini key, team access)

## Team

| Role | Member |
|---|---|
| Infrastructure and AWS account | Adiya |
| Backend | Dayana |
| Frontend | Raushan |
| Documentation and testing | Arailym |
