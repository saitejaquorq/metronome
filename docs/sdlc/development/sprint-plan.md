# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Core authentication: signup, login, logout and session expiry

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Sign up with email and password | 8 | backend-agent | — |
| ↳ US-001-T1 | Task | Implement POST /auth/signup endpoint with password hashing and validation | — | backend-agent | — |
| ↳ US-001-T2 | Task | Add users table migration | — | backend-agent | — |
| ↳ US-001-T3 | Task | Build sign-up form UI with field-level validation errors | — | frontend-agent | — |
| ↳ US-001-T4 | Task | Write signup flow tests covering duplicate email and invalid input | — | qa-agent | — |
| US-002 | Story | Sign in with email and password | 5 | backend-agent | US-001 |
| US-003 | Story | Sign out and session expiry | 5 | backend-agent | US-002 |

## Sprint 2: Sprint 2

Trip creation, dashboard, trip editing and deletion

Capacity: 20 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-005 | Story | Create a trip | 3 | backend-agent | US-002 |
| US-006 | Story | View my trips dashboard | 3 | frontend-agent | US-005 |
| US-007 | Story | Edit a trip | 5 | backend-agent | US-005 |
| US-008 | Story | Delete a trip | 5 | backend-agent | US-005 |

## Sprint 3: Sprint 3

Day-by-day timeline with item create/edit/delete

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-009 | Story | View a day-by-day trip timeline | 5 | frontend-agent | US-005 |
| US-010 | Story | Add an item to a trip day | 5 | backend-agent | US-009 |
| US-011 | Story | Edit an item | 5 | backend-agent | US-010 |
| US-012 | Story | Delete an item | 3 | backend-agent | US-010 |

## Sprint 4: Sprint 4

Location pins, trip map view and document attachments

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-013 | Story | Add a location pin to an item | 5 | integration-agent | US-010 |
| US-014 | Story | View trip locations on a map | 3 | frontend-agent | US-013 |
| US-015 | Story | Attach a document to an item | 5 | integration-agent | US-010 |
| US-016 | Story | View and download my attached documents | 3 | backend-agent | US-015 |
| US-017 | Story | Remove an attached document | 2 | backend-agent | US-015 |

## Sprint 5: Sprint 5

Read-only trip sharing and cross-user privacy enforcement

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-018 | Story | Share a trip via a view-only link | 5 | backend-agent | US-005 |
| US-019 | Story | Open a shared trip in read-only mode | 5 | frontend-agent | US-018, US-009, US-013, US-015 |
| US-021 | Story | Keep trips private to their owner | 8 | security-agent | US-005, US-010, US-015, US-018 |
| ↳ US-021-T1 | Task | Add ownership authorization checks to trip, item and document endpoints | — | backend-agent | — |
| ↳ US-021-T2 | Task | Add integration tests verifying cross-user access is denied for trips, items and documents | — | qa-agent | — |
| ↳ US-021-T3 | Task | Verify share-link scoped access does not leak edit capability | — | security-agent | — |

## Sprint 6: Sprint 6

Account deletion and responsive mobile/desktop polish

Capacity: 20 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-004 | Story | Delete my account and data | 8 | backend-agent | US-003, US-018 |
| ↳ US-004-T1 | Task | Implement DELETE /account endpoint cascading trips, items, documents, share_links and sessions | — | backend-agent | — |
| ↳ US-004-T2 | Task | Delete associated S3 objects for all user documents | — | backend-agent | — |
| ↳ US-004-T3 | Task | Build account settings deletion confirmation UI | — | frontend-agent | — |
| ↳ US-004-T4 | Task | Add tests verifying post-deletion sign-in failure and revoked share links | — | qa-agent | — |
| US-020 | Story | Use the app responsively on mobile and desktop browsers | 8 | frontend-agent | US-006, US-009, US-013, US-015 |
| ↳ US-020-T1 | Task | Apply responsive layout to dashboard and trip timeline views | — | frontend-agent | — |
| ↳ US-020-T2 | Task | Apply responsive layout to map and document views | — | frontend-agent | — |
| ↳ US-020-T3 | Task | QA pass across mobile and desktop breakpoints for all core actions | — | qa-agent | — |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
