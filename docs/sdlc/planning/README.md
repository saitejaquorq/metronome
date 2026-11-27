# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Covers email/password account creation, sign-in, session security, and account/data deletion for travelers.

Goal: let travelers sign up, sign in, and securely end sessions, and let them delete their account and all associated data. Social login and single sign-on are explicitly out of scope for this MVP. Assumption noted in the epic: the web app and API run on separate web addresses, so session security is expressed as checkable outcomes rather than specific cookie mechanics. The plan breaks US-004 into three implementation tasks: US-004-T1 (cascading deletion of trips, items, documents and share_links on account removal), US-004-T2 (removal of associated S3 objects on account deletion), and US-004-T3 (invalidation of active sessions and share links on account deletion).

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Covers creating, viewing, editing and deleting trips, plus a personal dashboard listing the signed-in user's trips.

Goal: give each traveler a private container (trip, with destination and travel dates) to organize plans, and a dashboard to find and manage their trips. Trips are private to their owner unless shared. Payments are out of scope: the app is free to use at launch, with a noted assumption that a freemium model via Stripe would only be introduced if the product is monetized later.

**Related:** US-005, US-006, US-007, US-008

### EPIC-003 · approved · source: planning:EPIC-003

Covers the day-by-day trip timeline and manual management of flights, accommodation, activities, transport and notes as items on it.

Goal: let travelers see their trip laid out day by day and manually add, edit and delete items of five types (flight, accommodation, activity, transport, note) against specific days. Auto-import/parsing of confirmations and in-app booking are explicitly out of scope for this epic.

**Related:** US-009, US-010, US-011, US-012

### EPIC-004 · approved · source: planning:EPIC-004

Covers optional location pins on items and a map view showing a trip's pinned locations.

Goal: let travelers attach an optional location to an item and see pinned locations on a map, including a trip-level map showing all pins. Maps depend on a third-party provider (assumption: Google Maps or Mapbox) configured with an API key placeholder such as <maps-provider-api-key>; this is called out as an external dependency.

**Related:** US-013, US-014

### EPIC-005 · approved · source: planning:EPIC-005

Covers uploading, viewing/downloading, and removing documents (tickets, confirmations, PDFs) attached to items.

Goal: let travelers keep confirmations and tickets alongside their itinerary items by uploading, retrieving and deleting documents. Files are stored privately per user (assumption: S3-compatible object storage) and are only accessible to the owner and, for shared trips, within the read-only view.

**Related:** US-015, US-016, US-017

### EPIC-006 · approved · source: planning:EPIC-006

Covers generating a view-only link so a trip owner can share a trip read-only with travel companions.

Goal: let a trip owner generate and revoke a view-only share link, and let recipients view the trip's timeline, locations and documents without any editing capability. Real-time collaborative editing is explicitly out of scope.

**Related:** US-018, US-019

### EPIC-007 · approved · source: planning:EPIC-007

Cross-cutting MVP baseline: the app must be a responsive web app usable on mobile and desktop browsers, and user data must stay private unless explicitly shared.

Goal: ensure the delivered product visibly behaves per two assumptions -- it is a responsive web application with no native iOS/Android apps, and each user's trips and data are private to them unless shared via a view-only link.

**Related:** US-020, US-021

### SPRINT-1 · approved · source: planning:Sprint 1

First sprint: stand up accounts (signup, login, session expiry) and let a traveler create a trip and view its day-by-day timeline.

Goal (verbatim): "Stand up accounts (signup, login, session expiry) and let a traveler create a trip and view its day-by-day timeline." Capacity: 20 points. Story linkage inferred from the goal wording maps to US-001, US-002, US-003 (accounts/session) and US-005, US-009 (trip creation and timeline view); the plan input does not provide an explicit sprint-to-story assignment table.

**Related:** US-001, US-002, US-003, US-005, US-009

### SPRINT-2 · approved · source: planning:Sprint 2

Second sprint: deliver the trips dashboard, trip editing with date-range warnings, and full item add/edit support.

Goal (verbatim): "Deliver the trips dashboard, trip editing with date-range warnings, and full item add/edit support." Capacity: 20 points. Story linkage inferred from the goal wording maps to US-006 (dashboard), US-007 (trip edit with date-range warning), US-010 and US-011 (item add/edit); the plan input does not provide an explicit sprint-to-story assignment table.

**Related:** US-006, US-007, US-010, US-011

### SPRINT-3 · approved · source: planning:Sprint 3

Third sprint: add item deletion, location pins with map view, and document attachment/viewing.

Goal (verbatim): "Add item deletion, location pins with map view, and document attachment/viewing." Capacity: 20 points. Story linkage inferred from the goal wording maps to US-012 (item deletion), US-013 and US-014 (location pins/map view), US-015 and US-016 (document attachment/viewing); the plan input does not provide an explicit sprint-to-story assignment table.

**Related:** US-012, US-013, US-014, US-015, US-016

### SPRINT-4 · approved · source: planning:Sprint 4

Fourth sprint: complete document removal, trip deletion, read-only sharing links, the shared read-only view, and responsive layout.

Goal (verbatim): "Complete document removal, trip deletion, read-only sharing links, the shared read-only view, and responsive layout." Capacity: 20 points. Story linkage inferred from the goal wording maps to US-017 (document removal), US-008 (trip deletion), US-018 and US-019 (sharing link and shared read-only view), US-020 (responsive layout); the plan input does not provide an explicit sprint-to-story assignment table.

**Related:** US-017, US-008, US-018, US-019, US-020

### SPRINT-5 · approved · source: planning:Sprint 5

Fifth sprint: harden cross-user privacy enforcement and ship full account/data deletion with cascading cleanup.

Goal (verbatim): "Harden cross-user privacy enforcement and ship full account/data deletion with cascading cleanup." Capacity: 20 points. Story linkage inferred from the goal wording maps to US-021 (privacy enforcement) and US-004 (account/data deletion with cascading cleanup, implemented via tasks US-004-T1, US-004-T2, US-004-T3); the plan input does not provide an explicit sprint-to-story assignment table.

**Related:** US-021, US-004
<!-- sdlc:auto:end narrative -->
