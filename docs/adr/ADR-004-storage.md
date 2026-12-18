# ADR-004: Amazon S3 Storage

## Status
Accepted

## Context
The application requires persistent object storage and backup capabilities.

## Decision
A private Amazon S3 bucket is used with encryption, versioning, public access blocking, and lifecycle management.

## Consequences
S3 provides durable object storage. Application integration and automated backup delivery must be verified separately.
