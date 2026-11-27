# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Stand up accounts (signup, login, session expiry) and let a traveler create a trip and view its day-by-day timeline.

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Sign up with email and password | 5 | backend-agent | — |
| US-002 | Story | Sign in with email and password | 3 | backend-agent | US-001 |
| US-003 | Story | Sign out and session expiry | 3 | backend-agent | US-002 |
| US-005 | Story | Create a trip | 3 | backend-agent | US-001 |
| US-009 | Story | View a day-by-day trip timeline | 5 | frontend-agent | US-005 |

## Sprint 2: Sprint 2

Deliver the trips dashboard, trip editing with date-range warnings, and full item add/edit support.

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-006 | Story | View my trips dashboard | 3 | frontend-agent | US-005 |
| US-007 | Story | Edit a trip | 5 | backend-agent | US-005, US-010 |
| US-010 | Story | Add an item to a trip day | 5 | backend-agent | US-009 |
| US-011 | Story | Edit an item | 5 | backend-agent | US-010 |

## Sprint 3: Sprint 3

Add item deletion, location pins with map view, and document attachment/viewing.

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-012 | Story | Delete an item | 3 | backend-agent | US-010 |
| US-013 | Story | Add a location pin to an item | 5 | integration-agent | US-010 |
| US-014 | Story | View trip locations on a map | 3 | frontend-agent | US-013 |
| US-015 | Story | Attach a document to an item | 5 | integration-agent | US-010 |
| US-016 | Story | View and download my attached documents | 3 | backend-agent | US-015 |

## Sprint 4: Sprint 4

Complete document removal, trip deletion, read-only sharing links, the shared read-only view, and responsive layout.

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-008 | Story | Delete a trip | 3 | backend-agent | US-005, US-010, US-013, US-015 |
| US-017 | Story | Remove an attached document | 2 | backend-agent | US-015 |
| US-018 | Story | Share a trip via a view-only link | 5 | backend-agent | US-005, US-009 |
| US-019 | Story | Open a shared trip in read-only mode | 5 | frontend-agent | US-018, US-013, US-015 |
| US-020 | Story | Use the app responsively on mobile and desktop browsers | 5 | frontend-agent | US-006, US-009, US-014, US-016 |

## Sprint 5: Sprint 5

Harden cross-user privacy enforcement and ship full account/data deletion with cascading cleanup.

Capacity: 20 points · Committed: 13

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-004 | Story | Delete my account and data | 8 | backend-agent | US-001, US-003, US-005, US-010, US-015, US-018 |
| ↳ US-004-T1 | Task | Implement cascading deletion of trips, items, documents and share_links on account removal | — | backend-agent | — |
| ↳ US-004-T2 | Task | Remove associated S3 objects on account deletion | — | backend-agent | — |
| ↳ US-004-T3 | Task | Invalidate active sessions and share links on account deletion | — | backend-agent | — |
| US-021 | Story | Keep trips private to their owner | 5 | security-agent | US-005, US-010, US-015, US-018 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
