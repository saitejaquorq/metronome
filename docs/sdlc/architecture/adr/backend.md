<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because The workload is well-scoped JSON endpoints for accounts, trips, items, documents and share links; FastAPI 0.115 gives request validation that protects trip/item data and auto-generated docs that speed React wiring. It enforces owner-only access and opaque session tokens centrally.

## Consequences

Being async and lean, cross-cutting concerns (sessions, ownership guard, S3 brokering) are assembled from libraries rather than a batteries-included framework, which this design lists explicitly in packages.
<!-- sdlc:auto:end adr -->