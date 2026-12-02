<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-02

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure

## Decision Outcome

Chosen option: AWS, because One provider supplies S3 document storage, managed RDS PostgreSQL 16 and container hosting with a low starting tier, matching the free-at-launch, grow-by-region goal.

## Consequences

Some AWS-specific configuration (IAM, presigned URLs); isolated inside the storage module to keep the app portable.
<!-- sdlc:auto:end adr -->