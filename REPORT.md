# CSS4005 Final Project Report

## 0. Cover

| Field | Value |
|---|---|
| Student | Nurshat Shomyt |
| Student ID | TODO: add student ID |
| Course / stream | CSS4005-ENG-1 / TODO: confirm |
| Track | AWS — Own Account |
| Region / zones | ap-southeast-2 — ap-southeast-2a, ap-southeast-2b |
| Repository | https://github.com/nurshatshomyt-del/css4005-travel-grants |
| Demo video | TODO |
| Submission date | 18 December 2026 |

## 1. Variant applied

| Field | My value | Where it is applied |
|---|---|---|
| theme | Travel Grants | APP_NAME and application configuration |
| resource_prefix | ci-nurshat-shomyt-3787 | AWS resource names and tags |
| vpc_cidr | 10.194.0.0/16 | Terraform VPC configuration |
| traffic_pattern | scheduled-peaks | Capacity planning |
| rpo | 15 minutes | Backup and replication target |
| rto | 4 hours | Recovery objective |
| monthly_budget_usd | 15 | AWS Budget |
| db_engine | Self-hosted PostgreSQL | PostgreSQL EC2 instances |
| clickhouse_required | no | Not deployed |
| cluster | k3s-fixed-3-nodes | Three EC2 Kubernetes nodes |
| hpa_cpu_target | 70% | Kubernetes HPA target |
| password_min_length | 13 | Application configuration |
| password_require_symbol | yes | Password policy requirement |
| alert_cpu_pct | 70% | CloudWatch CPU alarms |
| alert_5xx_per_min | 5 | CloudWatch HTTP 5xx alarms |
| backup_retention_days | 7 | Backup retention configuration |

## 2. Architecture

### 2.1 Diagram

The platform is deployed in AWS Sydney (ap-southeast-2) across two Availability Zones.

Main components:
- VPC with CIDR 10.194.0.0/16.
- Six subnets divided into public, application, and database tiers.
- Internet Gateway.
- Application Load Balancer.
- Three EC2 instances running k3s.
- Travel Grants FastAPI application.
- Self-hosted PostgreSQL Primary and Replica EC2 instances.
- Private Amazon S3 bucket.
- GitHub Container Registry.
- AWS Systems Manager.
- Amazon CloudWatch.

Insert the architecture diagram from `docs/architecture.md`.

### 2.2 Shared responsibility

AWS is responsible for the security and operation of its underlying cloud infrastructure, including physical data centers, hardware, and managed service infrastructure.

The project owner is responsible for EC2 operating system updates, PostgreSQL administration, Kubernetes configuration, application security, IAM policies, network rules, backups, and monitoring.

Self-hosting PostgreSQL provides greater configuration control but transfers database maintenance, patching, backup verification, replication, and recovery responsibilities to the project owner.

### 2.3 Architecture Decision Records (≥ 4)

Four ADR documents are stored in `docs/adr/`:

- ADR-001: AWS Cloud Provider.
- ADR-002: k3s Kubernetes Platform.
- ADR-003: Self-Hosted PostgreSQL.
- ADR-004: Amazon S3 Storage.

Each decision should document context, decision, alternatives, and consequences. TODO: expand the existing ADR files with alternatives considered.

## 3. Networking

The VPC uses CIDR 10.194.0.0/16.

| Tier | Availability Zone | CIDR | Purpose |
|---|---|---|---|
| Public A | ap-southeast-2a | 10.194.1.0/24 | Public infrastructure |
| Public B | ap-southeast-2b | 10.194.2.0/24 | Public infrastructure |
| Application A | ap-southeast-2a | 10.194.11.0/24 | Application tier |
| Application B | ap-southeast-2b | 10.194.12.0/24 | Application tier |
| Database A | ap-southeast-2a | 10.194.21.0/24 | Database tier |
| Database B | ap-southeast-2b | 10.194.22.0/24 | Database tier |

An Internet Gateway provides connectivity for public subnets. Private application and database route tables do not currently use a NAT Gateway.

### Security groups

| Rule | Source | Port | Purpose |
|---|---|---|---|
| HTTP | Internet | 80 | Public application entry |
| HTTPS | Internet | 443 | Reserved for HTTPS configuration |
| Kubernetes NodePort | ALB security group | 30080, 30443 | Application traffic |
| PostgreSQL | Kubernetes security group | 5432 | Application database access |
| PostgreSQL replication | Database security group | 5432 | Primary/Replica communication |
| SSH | None | 22 | Public SSH access disabled |

Database instances have public IP addresses but PostgreSQL inbound access is restricted by security groups. This is not equivalent to placing them in private subnets.

A separate NACL security layer and formal external reachability tests remain TODO.

## 4. Compute, Linux and the Kubernetes cluster

The infrastructure uses Ubuntu 24.04 EC2 instances.

The k3s cluster contains:
- One control-plane node: 10.194.1.228.
- Worker 1: 10.194.1.236.
- Worker 2: 10.194.2.248.

The nodes are distributed across two Availability Zones. The cluster has one control-plane node and is therefore not an HA control-plane configuration.

AWS Systems Manager is used for remote administration. Public SSH access is disabled.

The Travel Grants application is containerized and deployed using Kubernetes Deployment resources. Its configuration includes:
- Two desired application replicas.
- CPU and memory requests and limits.
- Liveness probe on `/healthz`.
- Readiness probe on `/readyz`.
- Non-root container execution.
- Kubernetes ConfigMap and Secret.

TODO: attach final evidence for pod readiness, topology spread, HPA, rollout history, rollback, and node failure testing.

## 5. Load balancing and auto scaling

The intended traffic path is:

User → Application Load Balancer → Kubernetes NodePort 30080 → Travel Grants application pods.

The application health endpoint is `/healthz`; the readiness endpoint is `/readyz`.

The Kubernetes HPA target is 70% CPU utilization, with a minimum of two replicas.

The traffic pattern is scheduled-peaks. The fixed three-node cluster provides a documented capacity plan, while pod-level scaling is intended to respond to increased demand.

TODO:
- Confirm ALB target health.
- Confirm the health check uses `/readyz`.
- Confirm HPA operation.
- Add load-test results and latency measurements.
- Document HTTPS certificate configuration.
- Document a successful rollout and rollback.

## 6. Storage

The project includes an Amazon S3 bucket:

`ci-nurshat-shomyt-3787-travel-grants-storage`

The intended configuration includes:
- Block Public Access.
- AES256 server-side encryption.
- Versioning enabled.
- Lifecycle expiration of non-current versions after seven days.

PostgreSQL logical backups are created using `pg_dump` in custom archive format.

The backup scripts are designed to retain local backup files for seven days and upload copies to S3.

TODO: attach actual S3 configuration output, successful upload evidence, and a backup restoration test. Do not claim application attachment
elf-hosted database

The project uses self-hosted PostgreSQL on EC2 instances outside Kubernetes.

Role

Private IP

Availability Zone

Primary

10.194.1.88

ap-southeast-2a

Replica

10.194.2.242

ap-southeast-2b

The database is intended to use the roles admin, app_rw, and app_ro.

PostgreSQL replication was attempted, but successful streaming replication has not yet been confirmed. Automated failover is not implemented.

Logical backup scheduling is configured through Linux cron. The backup target retention is seven days.



The required recovery objectives are:

RPO: 15 minutes.

RTO: 4 hours.

Actual recovery performance has not yet been measured.

Self-hosted PostgreSQL vs managed database

Area

Self-hosted PostgreSQL

Amazon RDS

Backups

Owner-managed

Managed backup options

Patching

Owner-managed

Managed maintenance

Failover

Must be configured

Managed options available

Monitoring

Owner-configured

Integrated AWS metrics

Cost

EC2 and storage costs

Managed database pricing

Administration

Higher effort

Lower operational effort

Self-hosted PostgreSQL was selected to satisfy the assigned project variant and provide practical database administration experience.

8. Identity and secrets

EC2 instances use an IAM instance profile with AmazonSSMManagedInstanceCore for Systems Manager access.

The application database credentials and secret key are intended to be stored in a Kubernetes Secret rather than committed to source code.

An IAM policy was prepared to allow PostgreSQL backup uploads to the project S3 bucket.

TODO:

Confirm the PostgreSQL instance profile has the required S3 permissions.

Confirm no secrets appear in Git history, container images, user data, or Terraform outputs.

Document credential rotation.

Document the source of Kubernetes Secret values.

9. Containers and CI/CD

The application uses Docker and is published to GitHub Container Registry:

ghcr.io/nurshatshomyt-del/travel-grants

The Dockerfile uses a multi-stage build and runs the application as a non-root user.

A GitHub Actions workflow is stored at:

.github/workflows/travel-grants-ci.yml

The intended pipeline includes:

Repository checkout.

Python dependency installation.

Automated tests.

Linting.

Gitleaks secret scanning.

Docker image build.

Trivy image vulnerability scanning.

Terraform formatting and validation.

Trivy Terraform configuration scanning.

Publishing the image to GHCR.

A successful green workflow run and deployment/rollback evidence must be attached before claiming the complete CI/CD pipeline is operational.

10. Security checks — findings table

Check

Tool

Finding

Severity

Status

Secret scan

Gitleaks

Workflow configured

TODO

Awaiting run

Image scan

Trivy

Workflow configured

TODO

Awaiting run

IaC scan

Trivy config

Workflow configured

TODO

Awaiting run

Password policy

Application and PostgreSQL

Minimum length configured in app

TODO

DB enforcement unverified

Network review

Manual

Restricted database ingress

Medium

Partially implemented

Storage review

AWS S3

Private access and encryption configured in Terraform

TODO

Awaiting verification

IAM review

AWS IAM

EC2 SSM role and S3 backup policy

TODO

Awaiting verification

TLS

Manual

HTTPS not yet confirmed

TODO

Pending

11. Infrastructure as Code

Terraform is used to define AWS infrastructure.

The Terraform directory contains provider configuration, networking, security groups, IAM resources, EC2 instances, and S3 resources.

The project uses a local Terraform state file. A protected remote state backend has not yet been configured.

Terraform formatting and validation are included in the GitHub Actions workflow.

TODO:

Document the complete Terraform module structure.

Add evidence of terraform fmt and terraform validate.

Document reproducible deployment.

Document a safe teardown.

Configure protected remote state if feasible.

12. Monitoring and logging

Amazon CloudWatch is used for infrastructure monitoring.

The configured monitoring targets include:

EC2 CPU utilization above 70%.

ALB HTTP 5xx errors above five per minute.

Unhealthy ALB targets.

Application target HTTP 5xx errors.

A CloudWatch dashboard named Travel-Grants-Monitoring is intended to display EC2 CPU metrics.

TODO:

Confirm all alarms exist.

Add at least four verified alarm configurations.

Add a screenshot of an alarm entering ALARM and returning to OK.

Add centralized application logs.

Demonstrate tracing a request using request_id.

Add application and database performance metrics.

13. High availability, Well-Architected and cost

Zone-failure drill

The infrastructure spans two Availability Zones. The Kubernetes cluster contains nodes in both zones.

A complete zone-failure drill and successful database failover have not yet been demonstrated.

Well-Architected review

Operational Excellence: Terraform and GitHub Actions provide infrastructure automation and application delivery. Operational runbooks and complete automated deployment evidence remain improvements.

Security: IAM roles, restricted security groups, SSM, encrypted storage, and Kubernetes Secrets provide security controls. Database credential rotation and full security scanning remain to be verified.

Reliability: The system spans two Availability Zones and uses three Kubernetes nodes. The single control-plane node and unverified PostgreSQL replication are important reliability limitations.

Performance Efficiency: Docker, Kubernetes, an intended ALB configuration, and a 70% HPA target provide a foundation for performance management. Load testing is still required.

Cost Optimization: The project uses a fixed-size k3s cluster and avoids NAT Gateway costs. AWS Budgets and S3 lifecycle management support cost awareness. EC2 runtime costs must be monitored.

Sustainability: Lightweight k3s and resource requests/limits reduce unnecessary resource consumption. Further instance right-sizing is recommended.

Cost

The monthly project budget is USD 15.

TODO:

Add AWS Pricing Calculator estimate for 24/7 operation.

Add actual AWS spend.

Add budget notification evidence.

Document at least three cost optimizations.

Add proof of resource teardown.

14. Reflection

The most challenging part of the project was integrating multiple infrastructure layers: Terraform, EC2, Kubernetes, PostgreSQL, IAM, S3, and GitHub Actions.

The project provided practical experience with cloud networking, Linux administration, container orchestration, infrastructure as code, database administration, and monitoring.

The main improvements for a future version would be:

Use a highly available Kubernetes control plane.

Complete PostgreSQL streaming replication and automatic failover.

Move database instances into private subnets.

Configure a protected remote Terraform state backend.

Implement HTTPS and centralized logging.

Complete automated deployment and rollback testing.

Perform documented backup restoration and availability drills.

Sources and tools used

CSS4005 Final Project Assignment.

CSS4005 Final Project Report Template.

AWS Documentation.

Terraform Documentation.

Kubernetes Documentation.

PostgreSQL Documentation.

Docker Documentation.

GitHub Actions Documentation.

OpenAI ChatGPT — used for technical explanations, troubleshooting assistance, command guidance, and report drafting.
