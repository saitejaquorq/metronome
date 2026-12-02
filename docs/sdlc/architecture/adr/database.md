<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-02

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Ownership and date relationships (users own trips, trips contain dated items, items reference documents and pins) map cleanly to relational tables with cascading deletes for account/data removal; jsonb holds per-type item details without extra tooling.

## Consequences

Relational schema requires migrations as item types evolve; Alembic (already scaffolded) manages this.
<!-- sdlc:auto:end adr -->