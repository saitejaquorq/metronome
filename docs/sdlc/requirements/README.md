# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology-stack

Product owner approved an exact technology stack: FastAPI backend, PostgreSQL database, AWS cloud, React frontend.

- Backend: FastAPI 0.115 -- clean, fast Python framework for JSON APIs over accounts, trips, items, uploads and share links, with built-in request validation and auto-generated docs.
- Cloud: AWS -- S3-compatible storage for uploaded tickets/PDFs, managed PostgreSQL, and app hosting under one roof with a low-cost starting tier for a free-at-launch, global-consumer product.
- Database: PostgreSQL 16 -- models relational ownership (users own trips, trips contain dated items, items carry location pins and document references, share links grant read-only access), enforces per-user privacy and supports account-deletion cleanly.
- Frontend: React 19 -- supports the single interactive page (drag items into a day-by-day timeline, open a map, preview documents) with no reloads, and a mature responsive/mobile ecosystem.

### REQ-SERVICES · approved · source: requirements:runtime-needs

Three external services are required at runtime: file storage, maps, and transactional email, each with named env vars.

- File storage: Amazon S3 (saas) -- env AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET; stores ticket/confirmation/PDF uploads privately per user, cheaply, outside the database.
- Maps: Google Maps Platform (custom) -- env GOOGLE_MAPS_API_KEY; displays maps and geocodes places for item location pins.
- Email: SendGrid (saas) -- env SENDGRID_API_KEY; delivers verification and password-reset email for email/password accounts.
Required API keys overall: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, GOOGLE_MAPS_API_KEY, S3_BUCKET, SENDGRID_API_KEY.

### REQ-SCOPE · approved · source: requirements:scope

Delivery scope is lightweight, version 1, covering email/password trip planning, timelines, maps, documents and read-only sharing; booking, parsing, collaboration, weather/calendar and native apps are excluded.

In scope: email and password sign-up/login; creating multiple trips with dates and destination; day-by-day trip timeline; adding flights, accommodation, activities, transport and notes as items; editing/deleting trips and items; personal trips dashboard; trips private to their owner; email/password accounts only (no social/SSO).
Out of scope: in-app search/booking of flights, hotels or activities through providers; automatic parsing of confirmation emails/PDFs to build itineraries; real-time multi-user collaborative editing; weather forecasts and calendar export/sync (.ics, Google/Apple calendar); native iOS/Android apps.

### REQ-FEAT-ACCOUNTS · approved · source: requirements:functional:sign-in-accounts

Email/password account lifecycle: sign up, sign in, sign out, and full account/data deletion.

- Sign up with email and password: creates and signs in a new account when email/password meet validation rules; existing email, bad email format, or weak password blocks creation and names the field to fix.
- Sign in: correct email+password reaches the trips dashboard; incorrect credentials keep the user signed out with a generic invalid-credentials message (no hint which field was wrong).
- Sign out: ends the session so private pages require signing in again.
- Delete account and data: from account settings, confirmed deletion permanently removes account, trips, items and uploaded documents and ends active sessions; former credentials no longer sign in afterward.

### REQ-FEAT-DASHBOARD · approved · source: requirements:functional:trips-dashboard

A personal dashboard to create, view, edit and delete trips, each with a destination and date range.

- Create a trip: requires destination and start/end dates where end is on/after start; missing destination or bad date order blocks saving and names the field; new trips appear alongside existing ones.
- View dashboard: shows only the signed-in user's own trips with destination and dates; never other users' trips; empty state invites creating the first trip when none exist.
- Edit a trip: owner can change destination/dates; if new dates no longer cover a day with items, the owner is warned before saving.
- Delete a trip: owner confirms explicitly; deletion removes the trip and all its items, location pins and attached documents from the dashboard.

### REQ-FEAT-TIMELINE · approved · source: requirements:functional:trip-timeline-items

A day-by-day timeline per trip holding typed items (flight, accommodation, activity, transport, note) that can be added, edited and deleted.

- View day-by-day timeline: one day entry per date in the trip's range, in chronological order, with items under their day in time order.
- Add an item: choose type and provide details; missing required detail blocks saving and names the field; timed items are ordered relative to the day's other items.
- Edit an item: owner changes details, type or day; moving an item to a different day (within trip range) shows it under the new day and removes it from the old.
- Delete an item: owner confirms explicitly; deletion removes the item plus its location pin and attached documents.

### REQ-FEAT-MAPS · approved · source: requirements:functional:maps-locations

Items can optionally carry a location pin, viewable individually and together on a trip map.

- Add a location pin: owner searches for/selects a place to save as an item's location, shown as a pin on the item and the trip map; location is optional and an item without one stays valid with no pin.
- View trip locations on a map: owner opens the trip's map view to see all pinned locations together; shows an empty map or no-locations message when nothing is pinned.

### REQ-FEAT-DOCS · approved · source: requirements:functional:documents

Owners can upload, view/download, and remove documents (tickets, PDFs) attached to items.

- Attach a document: upload of an allowed file type/size is stored privately and listed on the item.
- View and download documents: owner opens/downloads an attached document and receives the same file uploaded.
- Remove a document: owner confirms removal, which deletes it from storage and from the item's list.

### REQ-FEAT-SHARING · approved · source: requirements:functional:sharing

Trip owners can generate and revoke a view-only share link; companions with a valid link see a read-only trip.

- Share via view-only link: owner enables sharing to generate a copyable link, and can revoke sharing so the link stops working and no longer shows the trip.
- Open a shared trip read-only: a companion with a valid, active link views the day-by-day timeline, pinned locations and attached documents with no add/edit/delete options; a revoked or invalid link shows a not-available message with no trip content.

### NFR-001 · approved · source: requirements:NFR-001

[security] Passwords are stored only as hashes, never in plain text.

A user's password cannot be read back from the system; only a hash is retained.

### NFR-002 · approved · source: requirements:NFR-002

[security] Sessions expire and end on sign-out or account deletion.

A signed-in session ends on sign-out, after expiry, and on account deletion; after that, private pages or the API require signing in again.

### NFR-003 · approved · source: requirements:NFR-003

[security] Sign-in failures reveal nothing about which field was wrong.

A generic invalid-credentials message is shown on sign-in failure, without revealing whether the email or the password was incorrect.

### NFR-004 · approved · source: requirements:NFR-004

[privacy] Trips are private to their owner.

Each traveler sees and changes only their own trips and items; another signed-in user attempting to view or edit them via app or API is denied because they are not the owner and the trip is not shared with them.

### NFR-005 · approved · source: requirements:NFR-005

[privacy] Account deletion permanently removes all personal data.

Confirmed deletion permanently removes account, trips, items, location pins and uploaded documents, ends active sessions, and former credentials no longer allow sign-in.

### NFR-006 · approved · source: requirements:NFR-006

[security] Documents are accessible only to the owner or an active share.

Uploaded documents are stored privately per user; a non-owner without an active share on the trip is denied access when attempting to open a document directly.

### NFR-007 · approved · source: requirements:NFR-007

[security] Revoked or invalid share links show nothing.

A view-only link stops working once sharing is revoked, the trip is deleted, or the owner's account is deleted; opening it tells the viewer the trip is not available and shows no trip content.

### NFR-008 · approved · source: requirements:NFR-008

[security] Upload size and type limits are enforced on documents.

Document uploads are accepted only when the file is an allowed type and within the allowed size; oversized or disallowed-type files are rejected with the reason shown.

### NFR-009 · approved · source: requirements:NFR-009

[usability] The app is responsive on mobile and desktop browsers.

Dashboard, trip timeline, map and document views adapt to both small mobile screens and larger desktop screens, with all core actions remaining usable on each.

### NFR-010 · approved · source: requirements:NFR-010

[availability] Map outages degrade gracefully without losing item data.

If the maps provider cannot be reached or no API key is configured, opening a trip with pins still shows each item's saved location details and tells the traveler the map is temporarily unavailable, without losing any item data.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-11-27

**Capabilities in scope:** Email and password sign-up and login, Create multiple trips with dates and destination, Day-by-day trip timeline, Add flights, accommodation, activities, transport and notes as items, Edit and delete trips and items, Personal trips dashboard, Trips kept private to their owner, Email/password accounts (no social or single sign-on)

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The server's job here is well-defined: manage accounts, trips, timeline items, document uploads, and view-only share links. FastAPI is a clean, fast Python framework for exactly these JSON APIs, with built-in request validation that protects your trip/item data and auto-generated API docs that speed up wiring the React front end to it. |
| cloud | AWS | You already plan to store uploaded tickets and PDFs in S3-compatible storage, and your audience is global consumers at modest scale. AWS gives you that document storage, a managed PostgreSQL database, and app hosting under one roof with a free/low-cost starting tier, so a free-at-launch product stays cheap and can grow region by region as your travelers do. |
| database | PostgreSQL | Your data is naturally relational — users own trips, trips contain dated items, items carry location pins and document references, and share links grant read-only access. PostgreSQL models these ownership and date relationships reliably, enforces that a user only sees their own trips, and handles the per-user privacy and account-deletion you asked for without bolting on extra tools. |
| frontend | React | Your product is a single, interactive web app where travelers drag items into a day-by-day timeline, open a map, and preview attached documents — all on the same page without reloads. React is built for exactly this kind of stateful, component-heavy interface, and because the app must work well in a phone browser for travelers on the go, React's mature responsive ecosystem and map/upload libraries get you there directly. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Accounts and Authentication

Email/password account creation, sign-in, session security, and account/data deletion. Social login and single sign-on are out of scope for this MVP. Note (assumption): the app runs its web pages and its API on separate web addresses, so session security is expressed as checkable outcomes rather than cookie mechanisms.

### US-001: Sign up with email and password

**Priority:** critical

> As a individual traveler, I want to create an account using my email address and a password, so that I can start planning and saving my own trips.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am a new visitor on the sign-up page | I submit a valid email address and a password that meets the minimum requirements | my account is created, my password is stored only as a hash (never in plain text), and I am signed in |
| AC-002 | I am on the sign-up page | I submit an email address that already has an account | the account is not created and I see a message telling me the email is already in use |
| AC-003 | I am on the sign-up page | I submit an invalid email format or a password that fails the minimum requirements | the account is not created and I see which field needs correcting |

### US-002: Sign in with email and password

**Priority:** critical

> As a registered traveler, I want to sign in with my email and password, so that I can access my private trips.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have a registered account | I submit my correct email and password | I am signed in and taken to my trips dashboard |
| AC-005 | I am on the sign-in page | I submit an incorrect email or password | I am not signed in and I see a generic message that the credentials are invalid without revealing which field was wrong |

### US-003: Sign out and session expiry

**Priority:** high

> As a signed-in traveler, I want my session to end when I sign out or after it expires, so that no one else using my device can reach my trips.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | I am signed in | I choose to sign out | my session ends and reaching any private page requires signing in again |
| AC-007 | I have a session that has passed its expiry period | I attempt to access a private page or the API | the request is refused and I am asked to sign in again |

### US-004: Delete my account and data

**Priority:** medium

> As a registered traveler, I want to delete my account together with my trips, items and uploaded documents, so that I control my personal data and can remove it when I no longer need the service.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | I am signed in and on my account settings | I confirm deletion of my account | my account, trips, items and uploaded documents are permanently removed and any active sessions end |
| AC-009 | my account has just been deleted | I try to sign in with the former credentials | sign-in fails because the account no longer exists |
| AC-010 | I had shared a view-only link to a trip before deleting my account | someone opens that link afterward | the trip is no longer accessible through it |

## EPIC-002: Trip Management and Dashboard

Create, view, edit and delete trips, each with a destination and travel dates. A personal dashboard lists the signed-in user's trips. Trips are private to their owner unless shared. Payments are out of scope: the app is free to use at launch (assumption: a freemium model via Stripe would only be introduced if monetized later).

### US-005: Create a trip

**Priority:** critical

> As a signed-in traveler, I want to create a trip with a destination and start and end dates, so that I have a container to organize that trip's plans.

| ID | Given | When | Then |
|---|---|---|---|
| AC-011 | I am signed in | I create a trip with a destination, a start date and an end date where the end date is on or after the start date | the trip is saved to my account and appears on my dashboard |
| AC-012 | I am creating a trip | I leave the destination empty or set an end date earlier than the start date | the trip is not saved and I see which field to correct |
| AC-013 | I already have one or more trips | I create another trip | it is added alongside my existing trips without affecting them |

### US-006: View my trips dashboard

**Priority:** high

> As a signed-in traveler, I want to see a dashboard of all my trips, so that I can find and open the trip I want to work on.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | I am signed in and have created trips | I open my dashboard | I see only my own trips, each showing its destination and dates |
| AC-015 | I am signed in and have not created any trips | I open my dashboard | I see an empty state inviting me to create my first trip |
| AC-016 | I am signed in | I open my dashboard | trips belonging to other users are never shown |

### US-007: Edit a trip

**Priority:** high

> As a signed-in traveler, I want to edit a trip's destination and dates, so that my trip stays accurate when plans change.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I own a trip | I change its destination or dates and save with valid values | the updated details are stored and shown on the dashboard and trip view |
| AC-018 | I own a trip that has timeline items | I change the trip dates so the trip no longer covers a day that has items | I am warned that items fall outside the new date range before the change is saved |

### US-008: Delete a trip

**Priority:** medium

> As a signed-in traveler, I want to delete a trip I no longer need, so that my dashboard stays relevant.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | I own a trip | I confirm deletion | the trip and all its items, location pins and attached documents are removed and it no longer appears on my dashboard |
| AC-020 | I am about to delete a trip | I am asked to confirm | the trip is only deleted after I explicitly confirm |

## EPIC-003: Day-by-Day Timeline and Items

Within a trip, the user organizes flights, accommodation, activities, transport and notes as items on a day-by-day timeline spanning the trip dates. Items can be added, edited and deleted. Auto-import/parsing of confirmations and in-app booking are out of scope.

### US-009: View a day-by-day trip timeline

**Priority:** critical

> As a signed-in traveler, I want to see my trip laid out as a day-by-day timeline, so that I understand what happens on each day.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I own a trip with start and end dates | I open the trip | I see one day entry for each date in the trip's range in chronological order |
| AC-022 | I own a trip with items assigned to specific days | I view the timeline | each item appears under its assigned day in time order |

### US-010: Add an item to a trip day

**Priority:** critical

> As a signed-in traveler, I want to add a flight, accommodation, activity, transport or note to a day, so that I can build up the trip's plans manually.

| ID | Given | When | Then |
|---|---|---|---|
| AC-023 | I own a trip and am viewing a day | I add an item, choose its type (flight, accommodation, activity, transport or note) and provide its details | the item is saved under that day and appears on the timeline |
| AC-024 | I am adding an item | I omit a required detail for the chosen item type | the item is not saved and I see which field to complete |
| AC-025 | I am adding an item with a time | I save it | it is placed in the day's timeline in time order relative to the day's other items |

### US-011: Edit an item

**Priority:** high

> As a signed-in traveler, I want to edit an item's details, type or day, so that my itinerary reflects the latest plan.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | I own an item on a trip | I change its details and save with valid values | the updated item is shown on the timeline |
| AC-027 | I own an item | I move it to a different day within the trip's date range | it appears under the new day and is removed from the old one |

### US-012: Delete an item

**Priority:** medium

> As a signed-in traveler, I want to delete an item I no longer need, so that my timeline stays accurate.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | I own an item | I confirm deletion | the item and its location pin and attached documents are removed from the timeline |
| AC-029 | I am about to delete an item | I am asked to confirm | the item is only deleted after I explicitly confirm |

## EPIC-004: Maps and Location Pins

Items can optionally carry a location pin that is shown on a map. Maps use a third-party provider (assumption: Google Maps or Mapbox) configured with an API key such as <maps-provider-api-key>; this is an external dependency.

### US-013: Add a location pin to an item

**Priority:** medium

> As a signed-in traveler, I want to attach a location to an item and see it on a map, so that I know where each stop is.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | I own an item | I search for or select a place and save it as the item's location | the item shows a location pin and that pin appears on the map for the trip |
| AC-031 | I own an item without a location | I view it | no pin is shown and the item remains valid because a location is optional |
| AC-032 | the configured maps provider cannot be reached or no API key is configured | I open a trip with location pins | I am shown the item's saved location details and told the map is temporarily unavailable, without losing any item data |

### US-014: View trip locations on a map

**Priority:** low

> As a signed-in traveler, I want to see all of a trip's pinned locations on one map, so that I can understand the geography of my trip.

| ID | Given | When | Then |
|---|---|---|---|
| AC-033 | I own a trip where several items have location pins | I open the trip's map view | all pinned item locations are shown on the map |
| AC-034 | I own a trip where no items have location pins | I open the map view | I see an empty map or a message that no locations have been pinned yet |

## EPIC-005: Document Attachments

Users can attach documents (tickets, confirmations, PDFs) to items. Files are stored privately per user (assumption: S3-compatible object storage) and are only accessible to the owner and, for shared trips, within the read-only view.

### US-015: Attach a document to an item

**Priority:** medium

> As a signed-in traveler, I want to upload documents such as tickets or PDFs to an item, so that my confirmations are kept alongside the plan.

| ID | Given | When | Then |
|---|---|---|---|
| AC-035 | I own an item | I upload a document of an allowed file type and size | the document is stored privately and listed on the item |
| AC-036 | I am uploading a document | the file exceeds the allowed size or is of a disallowed type | the upload is rejected and I see the reason |

### US-016: View and download my attached documents

**Priority:** medium

> As a signed-in traveler, I want to open or download documents I attached, so that I can access my confirmations while traveling.

| ID | Given | When | Then |
|---|---|---|---|
| AC-037 | I own an item with an attached document | I open or download that document | I receive the file I uploaded |
| AC-038 | I am not the owner and the trip is not shared with me | I attempt to access the document directly | access is denied |

### US-017: Remove an attached document

**Priority:** low

> As a signed-in traveler, I want to delete a document from an item, so that I can remove outdated or incorrect files.

| ID | Given | When | Then |
|---|---|---|---|
| AC-039 | I own an item with an attached document | I confirm removing the document | the document is deleted from storage and no longer listed on the item |

## EPIC-006: Read-Only Trip Sharing

A trip owner can share a read-only view of a trip with travel companions via a view-only link. Recipients cannot edit, and real-time collaborative editing is out of scope.

### US-018: Share a trip via a view-only link

**Priority:** high

> As a trip owner, I want to generate a view-only link for a trip, so that I can share my plans with travel companions without letting them change anything.

| ID | Given | When | Then |
|---|---|---|---|
| AC-040 | I own a trip | I enable sharing | a view-only link is generated that I can copy and send |
| AC-041 | I have generated a view-only link | I revoke sharing for that trip | the link stops working and opening it no longer shows the trip |

### US-019: Open a shared trip in read-only mode

**Priority:** high

> As a travel companion with a view-only link, I want to view a shared trip's timeline, locations and documents without editing, so that I can follow the plans.

| ID | Given | When | Then |
|---|---|---|---|
| AC-042 | I have a valid, active view-only link | I open it | I see the trip's day-by-day timeline, pinned locations and attached documents in read-only form |
| AC-043 | I am viewing a trip through a view-only link | I look for ways to change the trip or its items | no editing, adding or deleting actions are available to me |
| AC-044 | I have a link whose sharing has been revoked or that is invalid | I open it | I am told the trip is not available and no trip content is shown |

## EPIC-007: Platform and Privacy Baseline

Cross-cutting outcomes for the MVP: the product is a responsive web application usable on mobile browsers (assumption: no native iOS/Android apps), and each user's trips and data are private to them unless shared via a view-only link. These assumptions should be visible in the delivered product's behaviour.

### US-020: Use the app responsively on mobile and desktop browsers

**Priority:** medium

> As a traveler on the go, I want the app to work in both mobile and desktop browsers, so that I can manage trips from whatever device I have with me.

| ID | Given | When | Then |
|---|---|---|---|
| AC-045 | I open the app in a mobile browser | I view my dashboard, a trip timeline, a map or a document list | the layout adapts to the small screen and all core actions remain usable |
| AC-046 | I open the app in a desktop browser | I use the same features | the layout adapts to the larger screen without loss of function |

### US-021: Keep trips private to their owner

**Priority:** critical

> As a signed-in traveler, I want my trips to be private unless I share them, so that other users cannot see or change my plans.

| ID | Given | When | Then |
|---|---|---|---|
| AC-047 | I own trips | another signed-in user tries to view or edit them through the app or the API | access is denied because they are not the owner and the trip is not shared with them |
| AC-048 | a trip has not been shared via a view-only link | anyone other than the owner attempts to open it | they cannot see any of its content |
<!-- sdlc:auto:end epics -->
