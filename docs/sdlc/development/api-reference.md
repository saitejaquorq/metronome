# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| GET | /health | health | `backend/app/main.py:84` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /account
- DELETE /documents/{document_id}
- DELETE /items/{item_id}
- DELETE /trips/{trip_id}
- DELETE /trips/{trip_id}/share
- GET /documents/{document_id}/download
- GET /me
- GET /share/{token}
- GET /trips
- GET /trips/{trip_id}
- PATCH /items/{item_id}
- PATCH /trips/{trip_id}
- POST /auth/login
- POST /auth/logout
- POST /auth/signup
- POST /items/{item_id}/documents
- POST /trips
- POST /trips/{trip_id}/items
- POST /trips/{trip_id}/share
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `7bd0de2`
<!-- sdlc:auto:end source -->
