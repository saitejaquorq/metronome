# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Covers email/password account creation, sign-in, session security, and account/data deletion. Social login and SSO are explicitly out of scope for the MVP.

Assumption noted: web pages and API are served from separate addresses, so session security is expressed as checkable outcomes rather than cookie mechanics. Stories in this epic: US-001, US-002, US-003, US-004.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Covers creating, viewing, editing and deleting trips (destination plus start/end dates) and a personal dashboard listing the signed-in user's own trips.

Trips are private to their owner unless shared. Payments are out of scope; the app is free to use at launch (assumption: a freemium Stripe model would only be introduced if monetized later). Stories in this epic: US-005, US-006, US-007, US-008.

**Related:** US-005, US-006, US-007, US-008

### EPIC-003 · approved · source: planning:EPIC-003

Covers organizing flights, accommodation, activities, transport and notes as items on a day-by-day timeline spanning the trip's dates, with add/edit/delete support.

Auto-import/parsing of confirmations and in-app booking are explicitly out of scope. Stories in this epic: US-009, US-010, US-011, US-012.

**Related:** US-009, US-010, US-011, US-012

### EPIC-004 · approved · source: planning:EPIC-004

Covers attaching an optional location pin to an item and viewing a trip's pinned locations on a map.

Maps use a third-party provider (assumption: Google Maps or Mapbox) configured with an API key such as <maps-provider-api-key>; this is an external dependency. Stories in this epic: US-013, US-014.

**Related:** US-013, US-014

### EPIC-005 · approved · source: planning:EPIC-005

Covers uploading, viewing/downloading, and removing documents (tickets, confirmations, PDFs) attached to items.

Files are stored privately per user (assumption: S3-compatible object storage), accessible only to the owner and, for shared trips, within the read-only view. Stories in this epic: US-015, US-016, US-017.

**Related:** US-015, US-016, US-017

### EPIC-006 · approved · source: planning:EPIC-006

Covers a trip owner generating a view-only link to share a trip with travel companions, and companions viewing that trip read-only.

Recipients cannot edit; real-time collaborative editing is out of scope. Stories in this epic: US-018, US-019.

**Related:** US-018, US-019

### EPIC-007 · approved · source: planning:EPIC-007

Covers cross-cutting MVP outcomes: a responsive web app usable on mobile and desktop browsers, and privacy of each user's trips and data unless explicitly shared.

Assumption: no native iOS/Android apps at this stage. Stories in this epic: US-020, US-021.

**Related:** US-020, US-021

### SPRINT-1 · approved · source: planning:Sprint 1

Sprint 1 goal: core authentication -- signup, login, logout and session expiry. Capacity: 20 points.

Scope: US-001 (8pts, backend-agent) with tasks US-001-T1 (signup endpoint + password hashing/validation), US-001-T2 (users table migration), US-001-T3 (sign-up form UI, frontend-agent), US-001-T4 (signup flow tests, qa-agent); US-002 (5pts, backend-agent); US-003 (5pts, backend-agent). Plan version 1, approved.

**Related:** US-001, US-002, US-003

### SPRINT-2 · approved · source: planning:Sprint 2

Sprint 2 goal: trip creation, dashboard, trip editing and deletion. Capacity: 20 points.

Scope: US-005 (3pts, backend-agent), US-006 (3pts, frontend-agent), US-007 (5pts, backend-agent), US-008 (5pts, backend-agent). Plan version 1, approved.

**Related:** US-005, US-006, US-007, US-008

### SPRINT-3 · approved · source: planning:Sprint 3

Sprint 3 goal: day-by-day timeline with item create/edit/delete. Capacity: 20 points.

Scope: US-009 (5pts, frontend-agent), US-010 (5pts, backend-agent), US-011 (5pts, backend-agent), US-012 (3pts, backend-agent). Plan version 1, approved.

**Related:** US-009, US-010, US-011, US-012

### SPRINT-4 · approved · source: planning:Sprint 4

Sprint 4 goal: location pins, trip map view and document attachments. Capacity: 20 points.

Scope: US-013 (5pts, integration-agent), US-014 (3pts, frontend-agent), US-015 (5pts, integration-agent), US-016 (3pts, backend-agent), US-017 (2pts, backend-agent). Plan version 1, approved.

**Related:** US-013, US-014, US-015, US-016, US-017

### SPRINT-5 · approved · source: planning:Sprint 5

Sprint 5 goal: read-only trip sharing and cross-user privacy enforcement. Capacity: 20 points.

Scope: US-018 (5pts, backend-agent), US-019 (5pts, frontend-agent), US-021 (8pts, security-agent) with tasks US-021-T1 (ownership authorization checks on trip/item/document endpoints, backend-agent), US-021-T2 (cross-user access integration tests, qa-agent), US-021-T3 (verify share-link access does not leak edit capability, security-agent). Plan version 1, approved.

**Related:** US-018, US-019, US-021

### SPRINT-6 · approved · source: planning:Sprint 6

Sprint 6 goal: account deletion and responsive mobile/desktop polish. Capacity: 20 points.

Scope: US-004 (8pts, backend-agent) with tasks US-004-T1 (cascading DELETE /account endpoint covering trips, items, documents, share_links, sessions), US-004-T2 (delete associated S3 objects), US-004-T3 (account settings deletion confirmation UI, frontend-agent), US-004-T4 (tests for post-deletion sign-in failure and revoked share links, qa-agent); US-020 (8pts, frontend-agent) with tasks US-020-T1 (responsive layout for dashboard/timeline), US-020-T2 (responsive layout for map/document views), US-020-T3 (QA pass across breakpoints, qa-agent). Plan version 1, approved.

**Related:** US-004, US-020
<!-- sdlc:auto:end narrative -->
