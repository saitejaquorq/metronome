# Data Model

<!-- sdlc:auto:start entities -->
### users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | citext | False | — | False |
| password_hash | text | False | — | False |
| email_verified | boolean | False | — | False |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| token_hash | text | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |
| created_at | timestamptz | False | — | False |

### trips

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| destination | text | False | — | False |
| start_date | date | False | — | False |
| end_date | date | False | — | False |
| created_at | timestamptz | False | — | False |

### items

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| trip_id | uuid | False | trips.id | False |
| type | text | False | — | False |
| title | text | False | — | False |
| item_date | date | False | — | False |
| item_time | time | False | — | True |
| details | jsonb | False | — | True |
| location_name | text | False | — | True |
| latitude | double precision | False | — | True |
| longitude | double precision | False | — | True |
| created_at | timestamptz | False | — | False |

### documents

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| item_id | uuid | False | items.id | False |
| user_id | uuid | False | users.id | False |
| filename | text | False | — | False |
| s3_key | text | False | — | False |
| content_type | text | False | — | False |
| size_bytes | bigint | False | — | False |
| created_at | timestamptz | False | — | False |

### share_links

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| trip_id | uuid | False | trips.id | False |
| token_hash | text | False | — | False |
| active | boolean | False | — | False |
| created_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| users | sessions | one-to-many |
| users | trips | one-to-many |
| trips | items | one-to-many |
| items | documents | one-to-many |
| trips | share_links | one-to-many |
| users | documents | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  users {
    uuid id PK
    citext email
    text password_hash
    boolean email_verified
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    text token_hash
    timestamptz expires_at
    timestamptz revoked_at
    timestamptz created_at
  }
  trips {
    uuid id PK
    uuid user_id FK
    text destination
    date start_date
    date end_date
    timestamptz created_at
  }
  items {
    uuid id PK
    uuid trip_id FK
    text type
    text title
    date item_date
    time item_time
    jsonb details
    text location_name
    double_precision latitude
    double_precision longitude
    timestamptz created_at
  }
  documents {
    uuid id PK
    uuid item_id FK
    uuid user_id FK
    text filename
    text s3_key
    text content_type
    bigint size_bytes
    timestamptz created_at
  }
  share_links {
    uuid id PK
    uuid trip_id FK
    text token_hash
    boolean active
    timestamptz created_at
    timestamptz revoked_at
  }
  users ||--o{ sessions : "one-to-many"
  users ||--o{ trips : "one-to-many"
  trips ||--o{ items : "one-to-many"
  items ||--o{ documents : "one-to-many"
  trips ||--o{ share_links : "one-to-many"
  users ||--o{ documents : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
