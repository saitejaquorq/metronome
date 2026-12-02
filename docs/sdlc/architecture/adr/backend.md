<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-02

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because The API is well-bounded JSON over accounts, trips, items, documents and share links; FastAPI 0.115 gives Pydantic validation that guards trip/item payloads and auto-generated docs that speed React wiring.

## Consequences

Async file handling and S3 presigning are explicit code rather than framework magic; kept simple with a thin storage module.
<!-- sdlc:auto:end adr -->