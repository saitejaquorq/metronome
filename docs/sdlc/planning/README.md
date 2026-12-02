# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Email/password account creation, sign-in, session security, and account/data deletion.

Social login and single sign-on are out of scope for this MVP. Assumption noted: the app runs its web pages and its API on separate web addresses, so session security is expressed as checkable outcomes rather than cookie mechanisms.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Create, view, edit and delete trips, each with a destination and travel dates; personal dashboard lists only the signed-in user's trips.

Trips are private to their owner unless shared. Payments are out of scope: the app is free to use at launch (assumption: a freemium model via Stripe would only be introduced if monetized later).

**Related:** US-005, US-006, US-007, US-008

### EPIC-003 · approved · source: planning:EPIC-003

Within a trip, organize flights, accommodation, activities, transport and notes as items on a day-by-day timeline spanning the trip dates; items can be added, edited and deleted.

Auto-import/parsing of confirmations and in-app booking are out of scope.

**Related:** US-009, US-010, US-011, US-012

### EPIC-004 · approved · source: planning:EPIC-004

Items can optionally carry a location pin that is shown on a map.

Maps use a third-party provider (assumption: Google Maps or Mapbox) configured with an API key such as <maps-provider-api-key>; this is an external dependency.

**Related:** US-013, US-014

### EPIC-005 · approved · source: planning:EPIC-005

Users can attach documents (tickets, confirmations, PDFs) to items.

Files are stored privately per user (assumption: S3-compatible object storage) and are only accessible to the owner and, for shared trips, within the read-only view.

**Related:** US-015, US-016, US-017

### EPIC-006 · approved · source: planning:EPIC-006

A trip owner can share a read-only view of a trip with travel companions via a view-only link.

Recipients cannot edit, and real-time collaborative editing is out of scope.

**Related:** US-018, US-019

### EPIC-007 · approved · source: planning:EPIC-007

Cross-cutting outcomes for the MVP: the product is a responsive web application usable on mobile browsers, and each user's trips and data are private to them unless shared via a view-only link.

Assumption: no native iOS/Android apps. These assumptions should be visible in the delivered product's behaviour.

**Related:** US-020, US-021
<!-- sdlc:auto:end narrative -->
