<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because The timeline, item editor, map view and document preview are a stateful single-page experience; React 19's component model and mature map/upload ecosystem fit directly and its responsive libraries cover the mobile-browser requirement (NFR-009). Served as a static SPA on its own origin, reading the API base URL from VITE_API_BASE_URL.

## Consequences

A SPA requires explicit client-side auth state (storing the opaque Bearer token) and routing, which this design handles with react-router and a token store rather than cookies.
<!-- sdlc:auto:end adr -->