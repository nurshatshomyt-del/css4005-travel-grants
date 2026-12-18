# ADR-002: Kubernetes Platform

## Status
Accepted

## Context
The application requires container orchestration and deployment across multiple compute nodes.

## Decision
A fixed-size three-node k3s cluster was selected.

## Consequences
The lightweight Kubernetes distribution reduces resource consumption and supports application deployments across two Availability Zones. The cluster has a single control-plane node.
