# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Sign up with email and password | US-001 | 1 | POST /auth/signup, api, db, sessions, users, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Sign in with email and password | US-002 | 1 | POST /auth/login, api, db, sessions, users, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-003 | EPIC-001 | Sign out and session expiry | US-003 | 1 | GET /me, POST /auth/logout, api, db, sessions | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-004 | EPIC-001 | Delete my account and data | US-004, US-004-T1, US-004-T2, US-004-T3 | 5 | DELETE /account, api, db, documents, items, sessions, share_links, storage, trips, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-005 | EPIC-002 | Create a trip | US-005 | 1 | GET /trips, POST /trips, api, db, trips, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-006 | EPIC-002 | View my trips dashboard | US-006 | 2 | GET /trips, api, trips, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-007 | EPIC-002 | Edit a trip | US-007 | 2 | PATCH /trips/{trip_id}, api, db, items, trips, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-008 | EPIC-002 | Delete a trip | US-008 | 4 | DELETE /trips/{trip_id}, api, db, documents, items, storage, trips | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-009 | EPIC-003 | View a day-by-day trip timeline | US-009 | 1 | GET /trips/{trip_id}, api, items, trips, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-003 | Add an item to a trip day | US-010 | 2 | POST /trips/{trip_id}/items, api, db, items, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-011 | EPIC-003 | Edit an item | US-011 | 2 | PATCH /items/{item_id}, api, db, items, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-012 | EPIC-003 | Delete an item | US-012 | 3 | DELETE /items/{item_id}, api, db, items, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-004 | Add a location pin to an item | US-013 | 3 | PATCH /items/{item_id}, api, db, items, maps, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-014 | EPIC-004 | View trip locations on a map | US-014 | 3 | items, maps, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-015 | EPIC-005 | Attach a document to an item | US-015 | 3 | POST /items/{item_id}/documents, api, db, documents, storage, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-016 | EPIC-005 | View and download my attached documents | US-016 | 3 | GET /documents/{document_id}/download, api, documents, storage | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-017 | EPIC-005 | Remove an attached document | US-017 | 4 | DELETE /documents/{document_id}, api, db, documents, storage | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-018 | EPIC-006 | Share a trip via a view-only link | US-018 | 4 | DELETE /trips/{trip_id}/share, POST /trips/{trip_id}/share, api, db, share_links, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-019 | EPIC-006 | Open a shared trip in read-only mode | US-019 | 4 | GET /share/{token}, api, documents, items, share_links, trips, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-020 | EPIC-007 | Use the app responsively on mobile and desktop browsers | US-020 | 4 | web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-021 | EPIC-007 | Keep trips private to their owner | US-021 | 5 | api, db, items, trips, users | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
