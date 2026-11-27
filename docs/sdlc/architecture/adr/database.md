<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Data is naturally relational (users own trips, trips contain dated items, items carry pins and document references, share links grant read-only access); PostgreSQL 16 models ownership and date relationships, cascades deletes for account/trip removal, and holds optional per-item structured details in jsonb without extra tooling.

## Consequences

Needs a managed instance (RDS) rather than an embedded file, which is justified by the privacy, cascade-delete and relational-integrity requirements.
<!-- sdlc:auto:end adr -->