<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-02

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because The timeline, drag interactions, map view and document preview are a stateful single-page experience on one screen; React 19 with a Vite build and responsive CSS delivers this and reads the API base URL from VITE_API_BASE_URL.

## Consequences

A SPA needs client-side routing and token handling in the browser; mitigated by storing the opaque token and attaching it as a Bearer header on each request.
<!-- sdlc:auto:end adr -->