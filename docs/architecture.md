# Travel Grants — Cloud Architecture

## Architecture Overview

The Travel Grants platform is deployed on AWS in the Sydney region (ap-southeast-2).

The infrastructure uses a custom VPC with CIDR block 10.194.0.0/16 across two Availability Zones.

## Main Components

1. **Networking:** AWS VPC, Internet Gateway, public, application, and database subnets across two Availability Zones.
2. **Load Balancing:** Application Load Balancer receives HTTP traffic and forwards requests to Kubernetes NodePort 30080.
3. **Compute:** Three EC2 instances form a fixed-size k3s Kubernetes cluster.
4. **Application:** Travel Grants runs as a containerized FastAPI application with two desired replicas.
5. **Database:** PostgreSQL is hosted separately from Kubernetes on EC2 instances.
6. **Storage:** Private S3 bucket with encryption, versioning, and lifecycle configuration.
7. **Monitoring:** Amazon CloudWatch dashboards and alarms.
8. **Management:** AWS Systems Manager provides remote instance administration without public SSH access.

## Architecture Diagram

```mermaid
flowchart TB
    User[Users] --> ALB[Application Load Balancer]

    subgraph AWS[AWS ap-southeast-2]
        subgraph VPC[VPC 10.194.0.0/16]
            ALB --> CP[Control Plane EC2]
            ALB --> W1[Worker 1 EC2]
            ALB --> W2[Worker 2 EC2]

            CP --> K3S[k3s Kubernetes Cluster]
            W1 --> K3S
            W2 --> K3S

            K3S --> APP[Travel Grants FastAPI Pods]

            APP --> PG[PostgreSQL Primary]
            PG -. Planned replication .-> REPLICA[PostgreSQL Replica]

            PG --> BACKUP[Backup Script]
            BACKUP --> S3[Private S3 Bucket]
        end

        SSM[AWS Systems Manager] --> CP
        CW[CloudWatch Monitoring] --> K3S
        CW --> ALB
    end
```

## Availability and Security

The infrastructure spans two Availability Zones. Kubernetes uses three fixed EC2 nodes. PostgreSQL is hosted outside Kubernetes. Database access is restricted through security groups.

The S3 bucket uses server-side encryption, versioning, public access blocking, and lifecycle management.

## Limitations

The Kubernetes cluster has one control-plane node and two worker nodes. It is not an HA control-plane configuration. Database streaming replication and application readiness must be verified before claiming full database high availability.

