# NexusROSA

[![ROSA](https://img.shields.io/badge/ROSA-HCP-EE0000?logo=redhat&logoColor=white)](https://aws.amazon.com/rosa/)
[![Open Liberty](https://img.shields.io/badge/Open%20Liberty-24.x-0099CC?logo=openliberty&logoColor=white)](https://openliberty.io/)
[![Terraform](https://img.shields.io/badge/Terraform-1.7+-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![ECR](https://img.shields.io/badge/Registry-Amazon%20ECR-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/ecr/)

> **This project is the cloud companion to [NexusLiberty](https://github.com/jconover/nexusliberty).
> It deploys the same Open Liberty workload to ROSA HCP on AWS, documenting
> exactly what changes — and what doesn't — between on-premises OCP and
> managed OpenShift on AWS.**

The centerpiece of this repo is **[`docs/rosa-vs-okd-delta.md`](docs/rosa-vs-okd-delta.md)** —
a layer-by-layer comparison that a platform architect could hand to their team
as a migration decision guide.

---

## ⚠️ Cost Warning — Read First

> **ROSA HCP bills the moment the cluster is created.** Control plane, worker
> nodes, NAT gateway, Route53 hosted zone, and ECR storage all accrue charges
> even when you are not using them.
>
> **When you finish a working session, run:**
>
> ```bash
> make cluster-destroy
> ```
>
> This is the only command that stops all billing. Scaling workers to zero is
> not sufficient. See [`docs/cost-management.md`](docs/cost-management.md) for
> details and a live spend-check command.

---

## Architecture

```mermaid
flowchart LR
  Dev[Developer / GitHub] -- OIDC --> GHA[GitHub Actions]
  GHA -- docker push --> ECR[(Amazon ECR)]
  GHA -- oc apply --> ROSA

  User[End User] --> R53[Route53]
  R53 --> ALB[AWS ALB / Ingress]
  ALB --> ROSA[ROSA HCP Cluster]

  subgraph ROSA
    direction TB
    LibertyOp[Open Liberty Operator]
    Pods[Liberty Pods]
    SA[IRSA ServiceAccount]
    PVC[(EBS gp3 PVC)]
    LibertyOp --> Pods
    Pods --> SA
    Pods --> PVC
  end

  SA -- AssumeRoleWithWebIdentity --> IAM[AWS IAM Role]
  IAM --> ECR
  Pods -.-> RDS[(RDS — optional stub)]
```

## Cost Estimate

Rough, `us-east-2`, single-AZ HCP, 2 × `m5.xlarge` workers. Confirm with AWS
Pricing Calculator before running.

| Component                    | Hourly  | 8-hour session | If left running 24h |
|------------------------------|---------|----------------|---------------------|
| ROSA HCP control plane       | ~$0.25  | ~$2.00         | ~$6.00              |
| 2 × m5.xlarge workers        | ~$0.38  | ~$3.08         | ~$9.25              |
| NAT gateway + data           | ~$0.05  | ~$0.40         | ~$1.20              |
| ALB / ELB                    | ~$0.03  | ~$0.24         | ~$0.72              |
| Route53 hosted zone          | ~$0.00* | —              | ~$0.50/mo flat      |
| ECR storage (< 1 GB)         | ~$0.00  | —              | ~$0.10/mo flat      |
| **Approx total**             | **~$0.71** | **~$5.72**  | **~$17.17**         |

\* Route53 hosted zones bill monthly, not hourly. `cluster-destroy` removes it.

Full phase-1-to-4 build is expected to cost **under $25** if destroyed
between sessions.

## Prerequisites

- `aws` CLI v2, authenticated to an account with ROSA enabled
- `rosa` CLI ([install](https://console.redhat.com/openshift/downloads))
  logged in via `rosa login`
- `terraform` ≥ 1.7
- `oc` CLI ≥ 4.15
- `docker` or `podman` (local image builds)
- Red Hat account linked to AWS (one-time via `rosa create account-roles`)

## Quick Start

```bash
# 1. Provision the cluster (Phase 1)
make cluster-up

# 2. Build & push Liberty image to ECR (Phase 2)
make ecr-setup
# GitHub Actions handles build+push on main; manual option documented below.

# 3. Deploy the workload (Phase 3)
make deploy

# 4. Check spend so far
make cost-check

# 5. When done for the day — STOP BILLING
make cluster-destroy
```

## Make Targets

| Target             | Description                                                          |
|--------------------|----------------------------------------------------------------------|
| `cluster-up`       | Provision ROSA HCP via Terraform (~35–45 min)                        |
| `cluster-down`     | Scale workers to minimum — **does NOT stop all billing**             |
| `cluster-destroy`  | Full teardown — removes cluster, VPC, IAM, Route53, ECR              |
| `deploy`           | Apply ECR, IRSA, and `OpenLibertyApplication` manifests              |
| `teardown-app`     | Remove Liberty workload only (keep cluster)                          |
| `ecr-setup`        | Create ECR repo + lifecycle policy                                   |
| `cost-check`       | Print estimated spend via `aws ce get-cost-and-usage`                |

## Documentation

- **[`docs/rosa-vs-okd-delta.md`](docs/rosa-vs-okd-delta.md)** — **read this first**
- [`docs/cluster-setup.md`](docs/cluster-setup.md) — how to provision ROSA HCP
- [`docs/cost-management.md`](docs/cost-management.md) — live spend + teardown
- [`docs/runbooks/`](docs/runbooks/) — health checks, deploy, rollback

## Companion Project

The on-prem half of this story lives at
**[jconover/nexusliberty](https://github.com/jconover/nexusliberty)** —
the same Liberty workload running on a bare-metal OKD homelab cluster.
