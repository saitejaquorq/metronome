# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-COMP-FRONTEND · approved · source: architecture:components:frontend

React 19 single-page app serving sign-in, dashboard, timeline, map, document upload/preview and read-only shared views; deployed as a static build.

Responsive SPA stores the opaque session token and sends it as Authorization: Bearer on every API call. Built with Vite, reads API base URL from VITE_API_BASE_URL. Deployment node: static build served from its own origin via S3 + CloudFront.

**Related:** REQ-FEAT-DASHBOARD, REQ-FEAT-TIMELINE, REQ-FEAT-MAPS, REQ-FEAT-DOCS, REQ-FEAT-SHARING

### ARCH-COMP-BACKEND · approved · source: architecture:components:backend

FastAPI 0.115 JSON API for accounts, sessions, trips, items, location pins, document upload/download via S3 presigned access, and share links; enforces ownership and share-link access.

Deployment node: Uvicorn under a container host (ECS/App Runner), Python 3.12.

**Related:** REQ-FEAT-ACCOUNTS, REQ-FEAT-DASHBOARD, REQ-FEAT-TIMELINE, REQ-FEAT-DOCS, REQ-FEAT-SHARING, NFR-004, NFR-006

### ARCH-COMP-DATABASE · approved · source: architecture:components:database

PostgreSQL 16 stores users, sessions, trips, items, document metadata and share links, enforcing ownership and date relationships.

Deployment node: Amazon RDS for PostgreSQL 16.

**Related:** NFR-004, NFR-005

### ARCH-COMP-STORAGE · approved · source: architecture:components:object_storage

Amazon S3 stores uploaded ticket/confirmation/PDF files privately per user, accessed via time-limited presigned URLs.

Deployment node: private S3 bucket, presigned access only.

**Related:** REQ-FEAT-DOCS, NFR-006, NFR-008

### ARCH-COMP-MAPS · approved · source: architecture:components:maps

Google Maps Platform displays maps, geocodes/searches places and renders trip location pins in the browser.

Deployment node: external SaaS (browser JS + geocoding).

**Related:** REQ-FEAT-MAPS, NFR-010

### ARCH-COMP-EMAIL · approved · source: architecture:components:email

SendGrid delivers account verification and password-reset emails.

Deployment node: external SaaS transactional email.

**Related:** REQ-FEAT-ACCOUNTS

### ARCH-PATH-AUTH · approved · source: architecture:critical_paths:sign-up-sign-in

Sign up/sign in flow: email validated, password stored only as a hash, opaque session token issued and stored by the SPA as a Bearer token.

Visitor creates an account (email validated, password hashed) and is issued an opaque session token. Sign-in validates credentials with a generic error on failure and returns a token the SPA stores and sends as Bearer. Authentication uses server-side sessions with an opaque bearer token because the SPA and API are served from separate origins.

**Related:** REQ-FEAT-ACCOUNTS, NFR-001, NFR-003

### ARCH-PATH-TIMELINE · approved · source: architecture:critical_paths:build-timeline

Opening a trip returns one day entry per date in range with items ordered by time; adding a typed item validates per type and places it in time order.

Owner opens a trip, the API returns one day entry per date in range with items ordered by time; owner adds a typed item validated per type and placed in time order.

**Related:** REQ-FEAT-TIMELINE

### ARCH-PATH-DOCUMENTS · approved · source: architecture:critical_paths:attach-retrieve-document

Document upload enforces type/size and stores under a private S3 key; retrieval checks owner or active share and returns a short-lived presigned URL.

Owner uploads a document (type/size enforced) stored in S3 under a private key; retrieval checks owner or active share and returns a short-lived presigned URL.

**Related:** REQ-FEAT-DOCS, NFR-006, NFR-008

### ARCH-PATH-SHARING · approved · source: architecture:critical_paths:share-open-readonly

Sharing mints an opaque link token for read-only viewing of timeline, pins and documents; revoking or deleting the trip invalidates it.

Owner enables sharing to mint an opaque link token; a visitor opens it and sees timeline, pins and documents read-only; revoking or deleting the trip invalidates the link.

**Related:** REQ-FEAT-SHARING, NFR-007

### ARCH-DATA-MODEL · approved · source: architecture:entities

Relational schema: users, sessions, trips, items, documents, share_links.

- users: id, email, password_hash, email_verified, created_at
- sessions: id, user_id, token_hash, expires_at, revoked_at, created_at
- trips: id, user_id, destination, start_date, end_date, created_at
- items: id, trip_id, type, title, item_date, item_time, details, location_name, latitude, longitude, created_at
- documents: id, item_id, user_id, filename, s3_key, content_type, size_bytes, created_at
- share_links: id, trip_id, token_hash, active, created_at, revoked_at

**Related:** REQ-FEAT-ACCOUNTS, REQ-FEAT-DASHBOARD, REQ-FEAT-TIMELINE, REQ-FEAT-DOCS, REQ-FEAT-SHARING

### ARCH-API-AUTH · approved · source: architecture:endpoints:auth-account

Endpoints for signup, login, logout, session check and account deletion.

- POST /auth/signup -- create account and start session; validates email format/uniqueness and password rules; stores only a password hash.
- POST /auth/login -- authenticate and issue an opaque session token in the body.
- POST /auth/logout -- revoke the current session token server-side.
- GET /auth/me -- return the signed-in user; refuses expired or revoked tokens.
- DELETE /account -- permanently delete account with trips, items, documents and share links, and end all sessions.

**Related:** REQ-FEAT-ACCOUNTS

### ARCH-API-TRIPS · approved · source: architecture:endpoints:trips

Endpoints to create, list, get, edit and delete trips and fetch their timeline.

- POST /trips -- create a trip; end_date must be on/after start_date and destination is required.
- GET /trips -- list the signed-in user's trips for the dashboard.
- GET /trips/{trip_id} -- get one owned trip.
- GET /trips/{trip_id}/timeline -- one day entry per date in range with items in time order.
- PATCH /trips/{trip_id} -- edit destination/dates; warns (via warn flag) when new dates exclude days that have items.
- DELETE /trips/{trip_id} -- delete a trip with its items, pins and documents after explicit confirmation.

**Related:** REQ-FEAT-DASHBOARD

### ARCH-API-ITEMS · approved · source: architecture:endpoints:items

Endpoints to add, edit and delete typed timeline items.

- POST /trips/{trip_id}/items -- add a typed item (flight, accommodation, activity, transport, note) with per-type required fields.
- PATCH /items/{item_id} -- edit an item's details, type or day within the trip range.
- DELETE /items/{item_id} -- delete an item with its location pin and documents after confirmation.

**Related:** REQ-FEAT-TIMELINE

### ARCH-API-DOCS · approved · source: architecture:endpoints:documents

Endpoints to upload, list, download and delete item documents.

- POST /items/{item_id}/documents -- upload a document (multipart); rejects disallowed types or oversized files.
- GET /items/{item_id}/documents -- list documents on an owned item.
- GET /documents/{document_id}/download -- return a short-lived presigned URL if requester is owner or holds an active share token.
- DELETE /documents/{document_id} -- remove a document from the item and delete it from S3.

**Related:** REQ-FEAT-DOCS, NFR-006, NFR-008

### ARCH-API-SHARE · approved · source: architecture:endpoints:sharing

Endpoints to enable/revoke sharing and view a shared trip publicly read-only.

- POST /trips/{trip_id}/share -- enable sharing and return the view-only link token.
- DELETE /trips/{trip_id}/share -- revoke sharing so the link stops working.
- GET /shared/{token} -- public read-only view of a trip's timeline, pins and documents for a valid active link; 404 when revoked or invalid.

**Related:** REQ-FEAT-SHARING, NFR-007

### ARCH-TECH-FRONTEND · approved · source: architecture:technology_decisions:frontend

React 19 chosen over Vue/Svelte for the stateful single-page timeline/drag/map/document-preview experience.

Built with Vite and responsive CSS; reads API base URL from VITE_API_BASE_URL.

### ARCH-TECH-BACKEND · approved · source: architecture:technology_decisions:backend

FastAPI 0.115 chosen over Django REST Framework/Flask for well-bounded JSON over accounts, trips, items, documents and share links.

Pydantic validation guards trip/item payloads; auto-generated docs speed React wiring.

### ARCH-TECH-DATABASE · approved · source: architecture:technology_decisions:database

PostgreSQL 16 chosen over MySQL/SQLite for relational ownership/date modeling with cascading deletes.

jsonb holds per-type item details without extra tooling; cascading deletes support account/data removal.

### ARCH-TECH-CLOUD · approved · source: architecture:technology_decisions:cloud

AWS chosen over Google Cloud/Azure for one-provider S3 + managed RDS PostgreSQL + container hosting at a low starting tier.

Matches the free-at-launch, grow-by-region goal.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| frontend | Web SPA | React 19 | Responsive single-page app for sign-in, trips dashboard, day-by-day timeline, item editing, map view, document upload/preview and read-only shared views. Stores the opaque session token and sends it as Authorization: Bearer on every API call. | backend, maps |
| backend | Itinerary API | FastAPI 0.115 | JSON API for accounts, sessions, trips, timeline items, location pins, document upload/download via S3 presigned access, and view-only share links. Enforces per-user ownership and share-link access. | database, object_storage, email |
| database | Relational Database | PostgreSQL 16 | Stores users, sessions, trips, items, documents metadata and share links, enforcing ownership and date relationships. | — |
| object_storage | Document Storage | Amazon S3 | Stores uploaded ticket/confirmation/PDF files privately per user, accessed via time-limited presigned URLs. | — |
| maps | Maps Provider | Google Maps Platform | Displays maps, geocodes/searches places and renders trip location pins in the browser. | — |
| email | Transactional Email | SendGrid | Delivers account verification and password-reset emails. | — |

```mermaid
graph TD
  c_frontend["Web SPA"]
  c_backend["Itinerary API"]
  c_database["Relational Database"]
  c_object_storage["Document Storage"]
  c_maps["Maps Provider"]
  c_email["Transactional Email"]
  c_frontend --> c_backend
  c_frontend --> c_maps
  c_backend --> c_database
  c_backend --> c_object_storage
  c_backend --> c_email
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Sign up and sign in

A visitor creates an account (email validated, password stored only as a hash) and is issued an opaque session token; sign-in validates credentials with a generic error and returns a token the SPA stores and sends as Bearer.

- **Components:** frontend, backend, database, email
- **Modules:** auth.router, auth.service, auth.security, sessions.repository
- **Key functions:** signup(email, password), hash_password(password), login(email, password), issue_session(user_id), verify_bearer(token)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as API
  participant D as PostgreSQL
  participant M as SendGrid
  U->>A: POST /auth/signup email+password
  A->>D: check email unique
  A->>A: hash password
  A->>D: insert user + session
  A->>M: send verification email
  A-->>U: 201 token in body
  U->>A: GET /trips Authorization Bearer token
  A->>D: validate session not expired
  A-->>U: 200 trips
```

### Build the day-by-day timeline

Owner opens a trip, the API returns one day entry per date in range with items ordered by time; owner adds a typed item validated per type and placed in time order.

- **Components:** frontend, backend, database
- **Modules:** trips.router, items.router, items.service, items.repository
- **Key functions:** get_timeline(trip_id, user_id), add_item(trip_id, type, payload), validate_item(type, payload), move_item(item_id, new_date)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as API
  participant D as PostgreSQL
  U->>A: GET /trips/{id}/timeline Bearer token
  A->>D: load trip verify owner
  A->>D: load items ordered by date and time
  A-->>U: 200 days with items
  U->>A: POST /trips/{id}/items type+details
  A->>A: validate required fields for type
  A->>D: insert item
  A-->>U: 201 item
```

### Attach and retrieve a document

Owner uploads a document (type/size enforced) stored in S3 under a private key; retrieval checks owner or active share and returns a short-lived presigned URL.

- **Components:** frontend, backend, object_storage, database
- **Modules:** documents.router, documents.service, storage.s3_client
- **Key functions:** upload_document(item_id, file), enforce_type_and_size(file), presign_download(document_id, requester), delete_document(document_id)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as API
  participant S as S3
  participant D as PostgreSQL
  U->>A: POST /items/{id}/documents multipart file
  A->>A: validate type and size
  A->>S: put object private key
  A->>D: insert document metadata
  A-->>U: 201 document
  U->>A: GET /documents/{id}/download Bearer or share token
  A->>D: check owner or active share
  A->>S: create presigned GET url
  A-->>U: 200 presigned url
```

### Share and open a read-only trip

Owner enables sharing to mint an opaque link token; a visitor opens it and sees timeline, pins and documents read-only; revoking or deleting invalidates it.

- **Components:** frontend, backend, database, object_storage
- **Modules:** share.router, share.service, share.repository
- **Key functions:** create_share(trip_id), revoke_share(trip_id), resolve_share(token), get_public_trip(token)

```mermaid
sequenceDiagram
  participant V as Visitor SPA
  participant A as API
  participant D as PostgreSQL
  V->>A: GET /shared/{token}
  A->>D: find active share link
  alt active
    A->>D: load trip timeline pins documents
    A-->>V: 200 read-only trip
  else revoked or invalid
    A-->>V: 404 not available
  end
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Host | React 19 static build served from its own origin (S3 + CloudFront static hosting) | Static assets | CDN edge cache | dev |
| API Service | FastAPI 0.115 under Uvicorn on a container host (ECS/App Runner) | Python 3.12 | 1 instance in dev, horizontal later | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single instance (dev tier) | dev |
| Document Bucket | Amazon S3 (private bucket, presigned access) | S3 | Managed | dev |
| Maps Provider | Google Maps Platform (browser JS + geocoding) | External SaaS | Managed | dev |
| Email Provider | SendGrid transactional email | External SaaS | Managed | dev |

| Source | Target | Protocol |
|---|---|---|
| SPA Host | API Service | HTTPS (Authorization: Bearer) |
| SPA Host | Maps Provider | HTTPS |
| API Service | Database | PostgreSQL/TLS |
| API Service | Document Bucket | HTTPS (SDK + presigned URLs) |
| API Service | Email Provider | HTTPS |

```mermaid
graph LR
  n_SPA_Host["SPA Host<br/>React 19 static build served from its own origin (S3 + CloudFront static hosting)"]
  n_API_Service["API Service<br/>FastAPI 0.115 under Uvicorn on a container host (ECS/App Runner)"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Document_Bucket["Document Bucket<br/>Amazon S3 (private bucket, presigned access)"]
  n_Maps_Provider["Maps Provider<br/>Google Maps Platform (browser JS + geocoding)"]
  n_Email_Provider["Email Provider<br/>SendGrid transactional email"]
  n_SPA_Host -->|"HTTPS (Authorization: Bearer)"| n_API_Service
  n_SPA_Host -->|"HTTPS"| n_Maps_Provider
  n_API_Service -->|"PostgreSQL/TLS"| n_Database
  n_API_Service -->|"HTTPS (SDK + presigned URLs)"| n_Document_Bucket
  n_API_Service -->|"HTTPS"| n_Email_Provider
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
