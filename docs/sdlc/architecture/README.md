# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-COMP-WEB · approved · source: architecture:web

React 19 single-page app is the sole user-facing client, covering auth, dashboard, trip timeline, item editor, map view, document upload/preview and the read-only shared view.

Responsive web UI built with React 19. Stores the server-issued session token client-side and sends it as an Authorization: Bearer header on every API call. Screens: auth screens, dashboard, trip timeline, item editor, map view, document upload/preview, read-only shared view.

### ARCH-COMP-API · approved · source: architecture:api

FastAPI 0.115 backend is the single JSON API for accounts, sessions, trips, timeline items, documents and share links.

Responsibilities: validates input, enforces per-owner authorization, hashes passwords, issues/revokes opaque session tokens, brokers S3 upload/download via pre-signed URLs, and sends transactional email (verification, password reset) via SendGrid.

### ARCH-COMP-DB · approved · source: architecture:db

PostgreSQL 16 is the durable relational store of record for all application data.

Stores users, sessions, trips, items, documents metadata and share links. Enforces ownership and date relationships and cascades deletes on account/trip/item removal.

### ARCH-COMP-STORAGE · approved · source: architecture:storage

Amazon S3 holds uploaded tickets, confirmations and PDFs privately, outside the database.

Per-user document storage accessed only through the API via time-limited pre-signed URLs, so files never pass through or live in PostgreSQL. Document metadata (filename, s3_key, content_type, size_bytes) is kept in the documents table; the file bytes live only in S3.

**Related:** ARCH-COMP-API, ARCH-COMP-DB

### ARCH-COMP-MAPS · approved · source: architecture:maps

Google Maps Platform provides place search/geocoding and map rendering for item location pins.

Called directly from the browser with a configured API key for place search, geocoding and map rendering of item pins (latitude/longitude on items).

### ARCH-COMP-EMAIL · approved · source: architecture:email

SendGrid delivers transactional account verification and password-reset email.

Used for reliable delivery of verification and password-reset messages triggered by the API.

### ARCH-CP-AUTH · approved · source: architecture:critical-path:Sign up and sign in

Defines the sign-up and sign-in flow, including validation, password hashing, duplicate-email rejection, and opaque session token issuance.

New visitor registers: email is validated, password is hashed, duplicate email is rejected. Registered user signs in and receives an opaque session token in the response body; the SPA stores this token and replays it as a Bearer token on subsequent requests. Backed by POST /auth/signup and POST /auth/login.

**Related:** ARCH-COMP-API, ARCH-COMP-DB

### ARCH-CP-ADD-ITEM · approved · source: architecture:critical-path:Add item to a trip day

Defines how an owner adds a typed item to a trip day, with per-type validation and time ordering.

Owner adds a typed item (flight, accommodation, activity, transport, note) to a day within the trip's date range. Required fields per type are validated and the item is placed in the day's timeline in time order. Backed by POST /trips/{trip_id}/items.

**Related:** ARCH-COMP-API, ARCH-COMP-DB

### ARCH-CP-DOCUMENT · approved · source: architecture:critical-path:Attach and download a document

Defines the document attach/download flow enforcing type/size limits and owner-or-shared-viewer access.

Owner uploads a document; type and size are enforced; the file is stored privately in S3 with metadata in PostgreSQL. Download is served through a short-lived pre-signed URL; non-owners without an active share are denied. Backed by POST /items/{item_id}/documents and GET /documents/{document_id}/download.

**Related:** ARCH-COMP-STORAGE, ARCH-COMP-API, ARCH-COMP-DB

### ARCH-CP-SHARE · approved · source: architecture:critical-path:Open a shared read-only trip

Defines how a companion opens a view-only shared trip link and how revoked/invalid tokens are handled.

A companion opens a view-only link; the API resolves the token to an active share and returns the trip timeline, pins and document references in read-only form, or a not-available response when the share is revoked or invalid. Backed by GET /share/{token}.

**Related:** ARCH-COMP-API, ARCH-COMP-DB

### ARCH-CP-DELETE · approved · source: architecture:critical-path:Delete account and data

Defines full-account deletion: cascading removal of all owned data, S3 objects, and session revocation.

Signed-in user confirms deletion. The API cascades removal of trips, items, pins, share links and document metadata, deletes the corresponding S3 objects, and ends all active sessions so former credentials and prior share links no longer work. Backed by DELETE /account.

**Related:** ARCH-COMP-API, ARCH-COMP-DB, ARCH-COMP-STORAGE

### ARCH-DATA-MODEL · approved · source: architecture:entities

Six-table relational schema models users, sessions, trips, items, documents and share links with ownership and cascade relationships.

users(id, email, password_hash, email_verified, created_at); sessions(id, user_id, token_hash, expires_at, created_at); trips(id, user_id, destination, start_date, end_date, created_at); items(id, trip_id, type, title, day_date, start_time, details, place_name, place_address, latitude, longitude, created_at); documents(id, item_id, filename, s3_key, content_type, size_bytes, created_at); share_links(id, trip_id, token, active, created_at). PostgreSQL 16 enforces ownership and date relationships and cascades deletes on account/trip/item removal.

### ARCH-API-AUTH · approved · source: architecture:endpoints:auth/account

Endpoints for account lifecycle, authentication and session validation.

POST /auth/signup - create account, reject duplicate/invalid email or password with field-level errors, return opaque session token. POST /auth/login - sign in, generic error on invalid credentials, return opaque session token. POST /auth/logout - revoke current session token. GET /me - return signed-in user's profile for session validation. DELETE /account - permanently delete account, all owned data and documents, revoke all sessions.

**Related:** ARCH-CP-AUTH, ARCH-CP-DELETE

### ARCH-API-TRIPS · approved · source: architecture:endpoints:trips

Endpoints for listing, creating, viewing, editing and deleting trips.

GET /trips - list signed-in user's trips with destination/dates; empty list for new users. POST /trips - create trip, requires destination and end_date on or after start_date else field errors. GET /trips/{trip_id} - get one owned trip with day-by-day timeline, items and pins. PATCH /trips/{trip_id} - edit destination/dates; warns when new dates exclude days that still have items, client confirms before save. DELETE /trips/{trip_id} - delete an owned trip and all its items, pins and documents after explicit confirmation.

**Related:** ARCH-CP-ADD-ITEM

### ARCH-API-ITEMS · approved · source: architecture:endpoints:items

Endpoints for adding, editing and deleting timeline items within a trip.

POST /trips/{trip_id}/items - add a typed item to a day within the trip range; validates required fields per type, orders by time. PATCH /items/{item_id} - edit an item's details, type or day; new day must be within trip range, moving it reassigns the day. DELETE /items/{item_id} - delete an owned item with its pin and documents after explicit confirmation.

**Related:** ARCH-CP-ADD-ITEM

### ARCH-API-DOCUMENTS · approved · source: architecture:endpoints:documents

Endpoints for uploading, downloading and removing item documents.

POST /items/{item_id}/documents - upload a document to an owned item; enforces allowed type and size limit, rejects disallowed type/oversize with a reason; stored privately in S3. GET /documents/{document_id}/download - returns a short-lived pre-signed URL to the file for the owner or an active shared viewer, denied otherwise. DELETE /documents/{document_id} - removes a document from the item and deletes it from storage after confirmation.

**Related:** ARCH-CP-DOCUMENT

### ARCH-API-SHARE · approved · source: architecture:endpoints:share

Endpoints for enabling, revoking and viewing a trip's read-only share link.

POST /trips/{trip_id}/share - enable sharing and generate (or return) a view-only link token for the trip. DELETE /trips/{trip_id}/share - revoke sharing so the link stops working. GET /share/{token} - public read-only view of a shared trip's timeline, pins and document list; returns not-available for revoked/invalid tokens.

**Related:** ARCH-CP-SHARE

### ARCH-DEPLOYMENT · approved · source: architecture:deployment-nodes

Six-node AWS-centric deployment topology with the SPA and API on separate origins.

spa-host: React 19 static SPA on static hosting (AWS Amplify Hosting / S3 + CloudFront), its own origin. api-service: FastAPI 0.115 under Uvicorn on AWS App Runner (container), its own origin. postgres: PostgreSQL 16 on Amazon RDS. document-bucket: Amazon S3 private bucket. sendgrid: SaaS transactional email. google-maps: SaaS maps/geocoding API called directly from the browser. Because the SPA and API run on separate origins, sessions use server-side opaque Bearer tokens rather than same-origin cookies.

**Related:** ARCH-COMP-WEB, ARCH-COMP-API, ARCH-COMP-DB, ARCH-COMP-STORAGE, ARCH-COMP-MAPS, ARCH-COMP-EMAIL

### ARCH-TECH-FRONTEND · approved · source: architecture:technology-decision:Frontend

React 19 chosen for the SPA over Vue and Svelte to support a stateful timeline/editor/map/upload experience and meet the mobile-browser requirement.

Rationale: the timeline, item editor, map view and document preview form a stateful single-page experience; React 19's component model and mature map/upload ecosystem fit directly, and its responsive libraries cover the mobile-browser requirement (NFR-009). Alternatives considered: Vue, Svelte. Served as a static SPA on its own origin, reading the API base URL from VITE_API_BASE_URL.

**Related:** US-001, US-002

### ARCH-TECH-BACKEND · approved · source: architecture:technology-decision:Backend

FastAPI 0.115 chosen for the API over Django REST Framework and Flask for its request validation and auto-generated docs.

Rationale: the workload is well-scoped JSON endpoints for accounts, trips, items, documents and share links; FastAPI 0.115 gives request validation that protects trip/item data and auto-generated docs that speed React wiring, and enforces owner-only access and opaque session tokens centrally. Alternatives considered: Django REST Framework, Flask.

### ARCH-TECH-DATABASE · approved · source: architecture:technology-decision:Database

PostgreSQL 16 chosen over MySQL and SQLite for its relational modeling, cascading deletes and jsonb support.

Rationale: data is naturally relational (users own trips, trips contain dated items, items carry pins and document references, share links grant read-only access); PostgreSQL 16 models ownership and date relationships, cascades deletes for account/trip removal, and holds optional per-item structured details in jsonb without extra tooling. Alternatives considered: MySQL, SQLite.

### ARCH-TECH-CLOUD · approved · source: architecture:technology-decision:Cloud

AWS chosen over Google Cloud and Azure as a single provider for S3 storage, managed PostgreSQL and app hosting.

Rationale: one provider supplies S3 document storage, managed PostgreSQL (RDS) and app hosting (App Runner) with a low-cost starting tier, matching a free-at-launch global consumer product that can grow region by region. Alternatives considered: Google Cloud, Azure.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web | React SPA | React 19 | Responsive web UI: auth screens, dashboard, trip timeline, item editor, map view, document upload/preview, and read-only shared view. Stores the session token and sends it as Authorization: Bearer on every API call. | api, maps |
| api | FastAPI Backend | FastAPI 0.115 | JSON API for accounts, sessions, trips, timeline items, documents and share links. Validates input, enforces per-owner authorization, hashes passwords, issues/revokes opaque session tokens, brokers S3 upload/download and sends transactional email. | db, storage, email |
| db | PostgreSQL Database | PostgreSQL 16 | Durable relational store for users, sessions, trips, items, documents metadata and share links, enforcing ownership and date relationships and cascading deletes on account/trip/item removal. | — |
| storage | Document Object Storage | Amazon S3 (AWS) | Private per-user storage of uploaded tickets/confirmations/PDFs, accessed through the API via time-limited pre-signed URLs so files stay out of the database. | — |
| maps | Maps Provider | Google Maps Platform | Place search/geocoding and map rendering for item location pins; called from the browser with the configured API key. | — |
| email | Transactional Email | SendGrid | Delivers account verification and password-reset messages reliably. | — |

```mermaid
graph TD
  c_web["React SPA"]
  c_api["FastAPI Backend"]
  c_db["PostgreSQL Database"]
  c_storage["Document Object Storage"]
  c_maps["Maps Provider"]
  c_email["Transactional Email"]
  c_web --> c_api
  c_web --> c_maps
  c_api --> c_db
  c_api --> c_storage
  c_api --> c_email
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Sign up and sign in

New visitor registers (email validated, password hashed, duplicate email rejected) and is signed in; registered user signs in and receives an opaque session token returned in the response body, which the SPA stores and replays as a Bearer token.

- **Components:** web, api, db, email
- **Modules:** auth_router, auth_service, password_hasher, session_store, email_sender
- **Key functions:** sign_up(email, password), sign_in(email, password), hash_password(password), verify_password(password, hash), create_session(user_id), send_verification_email(user)

```mermaid
sequenceDiagram
  participant U as Browser (web)
  participant A as API
  participant D as PostgreSQL
  U->>A: POST /auth/signup email, password
  A->>D: find user by email
  D-->>A: none
  A->>A: hash password
  A->>D: insert user, insert session
  A-->>U: 201 token in body
  U->>U: store token and send Authorization Bearer next
```

### Add item to a trip day

Owner adds a typed item to a day within the trip's date range; required fields per type are validated and the item is placed in the day's timeline in time order.

- **Components:** web, api, db
- **Modules:** item_router, ownership_guard, item_service
- **Key functions:** require_owner(user, trip_id), create_item(trip_id, type, day_date, time, details), validate_item_fields(type, details), list_timeline(trip_id)

```mermaid
sequenceDiagram
  participant U as Browser (web)
  participant A as API
  participant D as PostgreSQL
  U->>A: POST /trips/id/items Bearer token
  A->>A: resolve session, load trip
  A->>A: check owner and day in range
  A->>A: validate required fields for type
  A->>D: insert item
  D-->>A: item row
  A-->>U: 201 item ordered by day and time
```

### Attach and download a document

Owner uploads a document (type/size enforced) stored privately in S3 with metadata in PostgreSQL; download is served through a short-lived pre-signed URL, and non-owners without a share are denied.

- **Components:** web, api, db, storage
- **Modules:** document_router, ownership_guard, upload_validator, s3_client
- **Key functions:** validate_upload(content_type, size), put_object(key, bytes), create_presigned_url(key), assert_can_access(user_or_share, item)

```mermaid
sequenceDiagram
  participant U as Browser (web)
  participant A as API
  participant S as S3
  participant D as PostgreSQL
  U->>A: POST /items/id/documents file
  A->>A: validate type and size
  A->>S: put object private key
  A->>D: insert document metadata
  A-->>U: 201 document listed
  U->>A: GET /documents/id/download
  A->>A: check owner or active share
  A->>S: create presigned url
  A-->>U: 200 presigned url
```

### Open a shared read-only trip

A companion opens a view-only link; the API resolves the token to an active share and returns the trip timeline, pins and document references in read-only form, or a not-available response when revoked/invalid.

- **Components:** web, api, db, storage
- **Modules:** share_router, share_service
- **Key functions:** resolve_share(token), get_shared_trip(token), assert_share_active(share)

```mermaid
sequenceDiagram
  participant V as Viewer (web)
  participant A as API
  participant D as PostgreSQL
  V->>A: GET /share/token
  A->>D: find active share by token
  D-->>A: share or none
  alt active
    A->>D: load trip items and pins
    A-->>V: 200 read-only trip
  else revoked or invalid
    A-->>V: 404 trip not available
  end
```

### Delete account and data

Signed-in user confirms deletion; the API cascades removal of trips, items, pins, share links and document metadata, deletes S3 objects, and ends all active sessions so former credentials and prior links no longer work.

- **Components:** web, api, db, storage
- **Modules:** account_router, account_service, s3_client, session_store
- **Key functions:** delete_account(user_id), collect_document_keys(user_id), delete_objects(keys), revoke_all_sessions(user_id)

```mermaid
sequenceDiagram
  participant U as Browser (web)
  participant A as API
  participant D as PostgreSQL
  participant S as S3
  U->>A: DELETE /account confirm Bearer token
  A->>D: collect document keys for user
  A->>S: delete objects
  A->>D: delete user cascade trips items pins shares sessions
  A-->>U: 204 signed out everywhere
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| spa-host | React 19 static SPA | Static hosting (AWS Amplify Hosting / S3 + CloudFront) on its own origin | CDN-served static assets | dev |
| api-service | FastAPI 0.115 under Uvicorn | AWS App Runner (container) on its own origin | 1 instance in dev, horizontal later | dev |
| postgres | PostgreSQL 16 | Amazon RDS for PostgreSQL 16 | Single instance (dev tier) | dev |
| document-bucket | Amazon S3 | S3 private bucket | Managed | dev |
| sendgrid | SendGrid | SaaS transactional email | Managed | dev |
| google-maps | Google Maps Platform | SaaS maps/geocoding API called from the browser | Managed | dev |

| Source | Target | Protocol |
|---|---|---|
| spa-host | api-service | HTTPS (Authorization: Bearer) |
| spa-host | google-maps | HTTPS |
| api-service | postgres | TLS (PostgreSQL wire) |
| api-service | document-bucket | HTTPS (AWS SDK / pre-signed URLs) |
| api-service | sendgrid | HTTPS (SendGrid API) |
| spa-host | document-bucket | HTTPS (pre-signed URL download) |

```mermaid
graph LR
  n_spa_host["spa-host<br/>React 19 static SPA"]
  n_api_service["api-service<br/>FastAPI 0.115 under Uvicorn"]
  n_postgres["postgres<br/>PostgreSQL 16"]
  n_document_bucket["document-bucket<br/>Amazon S3"]
  n_sendgrid["sendgrid<br/>SendGrid"]
  n_google_maps["google-maps<br/>Google Maps Platform"]
  n_spa_host -->|"HTTPS (Authorization: Bearer)"| n_api_service
  n_spa_host -->|"HTTPS"| n_google_maps
  n_api_service -->|"TLS (PostgreSQL wire)"| n_postgres
  n_api_service -->|"HTTPS (AWS SDK / pre-signed URLs)"| n_document_bucket
  n_api_service -->|"HTTPS (SendGrid API)"| n_sendgrid
  n_spa_host -->|"HTTPS (pre-signed URL download)"| n_document_bucket
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
