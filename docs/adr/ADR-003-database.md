# ADR-003: Self-Hosted PostgreSQL

## Status
Accepted

## Context
The project variant requires a self-hosted relational database outside Kubernetes.

## Decision
PostgreSQL is deployed on dedicated EC2 instances.

## Consequences
Database infrastructure can be managed independently from application containers. Backup and replication operations require additional administration.
