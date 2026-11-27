<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure

## Decision Outcome

Chosen option: AWS, because One provider supplies S3 document storage, managed PostgreSQL (RDS) and app hosting (App Runner) with a low-cost starting tier, matching a free-at-launch global consumer product that can grow region by region.

## Consequences

Ties operations to AWS services; the design keeps the API portable by talking to S3 and Postgres through standard SDKs/drivers.
<!-- sdlc:auto:end adr -->