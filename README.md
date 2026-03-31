# Weather Data Pipeline

A real-time weather data pipeline that polls [WeatherAPI](https://www.weatherapi.com/) every 60 seconds, streams data through AWS MSK (Kafka), and persists it to PostgreSQL — all running on AWS EKS, managed via GitOps with ArgoCD.

## Architecture

```
WeatherAPI
    │
    ▼
┌─────────┐       ┌───────────────┐       ┌──────────────────┐
│Producer │──────▶│   AWS MSK     │──────▶│ Consumer Short   │──▶ weather_short table
│(Python) │       │ (weather-raw) │       └──────────────────┘
└─────────┘       │               │       ┌──────────────────┐
                  │               │──────▶│ Consumer Long    │──▶ weather_long table
                  └───────────────┘       └──────────────────┘
                                                   │
                                           ┌───────┴───────┐
                                           │  PostgreSQL   │
                                           │ (CloudNativePG)│
                                           └───────────────┘
```

| Component       | Technology                      | Where              |
|-----------------|---------------------------------|--------------------|
| Message broker  | Kafka 3.5.1 (AWS MSK)           | AWS managed        |
| Database        | PostgreSQL (CloudNativePG)      | `postgres` ns      |
| Applications    | Python 3.11                     | `weather-app` ns   |
| Infrastructure  | AWS EKS + VPC + MSK (Terraform) | us-east-1          |
| GitOps          | ArgoCD (app-of-apps)            | `argocd` ns        |
| CI/CD           | GitHub Actions                  | —                  |

### Services

- **Producer** — polls WeatherAPI for current conditions in Yerevan every 60 seconds, publishes raw JSON to the `weather-raw` Kafka topic.
- **Consumer Short** — reads from `weather-raw`, writes `city`, `time`, `temp_c`, `temp_f` to `weather_short`.
- **Consumer Long** — reads from `weather-raw`, writes the full 39-field record to `weather_long`.

## Prerequisites

- AWS account with the `playground` profile configured locally
- Terraform >= 1.14.7
- `kubectl`, `helm`
- A [WeatherAPI](https://www.weatherapi.com/) free-tier API key
- GitHub Actions secrets:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`

## Infrastructure Provisioning

All AWS infrastructure (VPC, EKS, MSK, ECR) is managed by Terraform:

```bash
cd terraform
terraform init
terraform apply
```

This creates:

| Resource | Details |
|----------|---------|
| VPC | `10.77.0.0/16`, 2 AZs, public + private subnets, single NAT gateway |
| EKS | `weather-eks` (Kubernetes 1.34), `t3.medium` nodes (1–3), EBS CSI addon |
| MSK | Kafka 3.5.1, 2 × `kafka.t3.small` brokers, 20 GB each, plaintext on 9092 |
| ECR | `weather/producer`, `weather/consumer-short`, `weather/consumer-long` |

After apply, grab the MSK bootstrap brokers from the output and update the config map:

```bash
terraform output msk_bootstrap_brokers
# paste the value into k8s/app/msk-config.yaml
```

Then update your kubeconfig:

```bash
aws eks update-kubeconfig --region us-east-1 --name weather-eks
```

## Operator Installation

Install CloudNativePG and ArgoCD before applying the app-of-apps:

```bash
# CloudNativePG (PostgreSQL)
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.24/releases/cnpg-1.24.0.yaml

# ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

> MSK is fully managed by AWS — no Strimzi or in-cluster Kafka operator required.

## GitOps Deployment

1. Set your WeatherAPI key in-cluster:

```bash
kubectl create namespace weather-app
kubectl apply -f k8s/app/secret.yaml
# Replace the placeholder with your actual key:
kubectl -n weather-app edit secret weather-api-secret
```

2. Apply the ArgoCD app-of-apps — this deploys everything else:

```bash
kubectl apply -f k8s/argocd/app-of-apps.yaml
```

ArgoCD will reconcile and deploy:
- PostgreSQL cluster + schema (weather_short, weather_long tables)
- Producer, consumer-short, consumer-long

Monitor sync status:

```bash
kubectl -n argocd get applications
```

## CI/CD

### On pull request → `main`

`.github/workflows/ci.yml` runs:
- `terraform fmt` check
- Python syntax validation for all three services

### On merge to `main` (service changes only)

`.github/workflows/build-push.yml`:
1. Builds Docker images for all three services
2. Pushes to ECR tagged with `:<git-sha>` and `:latest`
3. Updates image tags in `k8s/app/*.yaml` with the commit SHA
4. Commits the manifest update back (`[skip ci]`)
5. ArgoCD detects the diff and redeploys automatically

## Database Schema

**`weather_short`**

| Column        | Type         |
|---------------|--------------|
| id            | SERIAL PK    |
| city          | VARCHAR(100) |
| time          | TIMESTAMP    |
| temperature_c | NUMERIC(5,2) |
| temperature_f | NUMERIC(5,2) |

**`weather_long`** — 39 columns covering full location metadata, temperature, feels-like, wind, pressure, precipitation, humidity, visibility, UV, and solar radiation. See `k8s/postgres/cluster.yaml` for the full DDL.

## Secrets

| Secret name            | Namespace     | Keys                   | Purpose                       |
|------------------------|---------------|------------------------|-------------------------------|
| `weather-api-secret`   | `weather-app` | `api_key`              | WeatherAPI key (set manually) |
| `db-credentials`       | `weather-app` | `username`, `password` | PostgreSQL app credentials    |
| `postgres-credentials` | `postgres`    | `username`, `password` | CloudNativePG cluster init    |

> Secrets in this repo contain placeholder values. Replace them before deploying to any non-dev environment. Consider using AWS Secrets Manager or an external secret operator for production.

## Repository Structure

```
.
├── .github/workflows/
│   ├── ci.yml              # PR validation (terraform fmt + python syntax)
│   └── build-push.yml      # Build, push to ECR, update manifests
├── k8s/
│   ├── app/                # Producer, consumer, MSK config, secrets
│   ├── argocd/             # app-of-apps + child application manifests
│   └── postgres/           # CloudNativePG cluster + DDL
├── services/
│   ├── producer/           # WeatherAPI poller
│   ├── consumer_short/     # Minimal field consumer
│   └── consumer_long/      # Full 39-field consumer
└── terraform/              # VPC, EKS, MSK, ECR
```
