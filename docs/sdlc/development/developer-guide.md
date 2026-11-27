# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `7bd0de2` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
metronome is a Quorq AI SDLC generated travel-itinerary-manager project containing two independent apps in one repo: a Vite + React 19 SPA (frontend/) whose screens were already designed and approved and currently run entirely on seeded sample data, and a FastAPI 0.115 service (backend/) that has no approved architecture yet beyond a health-check endpoint and SQLAlchemy/Pydantic scaffolding ready for models, schemas and routers to be added. The backend defaults to a local SQLite file so it runs with no external database, while a docker-compose file provides an optional Postgres 16 container for later use.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for Vite 6 / React 19 / npm)
- Python 3.12
- pip
- Docker and docker-compose (optional, only needed to run the Postgres container in docker-compose.yml)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository
2. cd frontend && npm install
3. cd backend && pip install -r requirements.txt
4. (optional) copy .env.example to .env and adjust values such as ALLOWED_ORIGINS or DATABASE_URL before starting the backend
5. (optional) docker compose up -d db  # starts the Postgres 16 container if you want to point DATABASE_URL at it instead of the default SQLite file
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| frontend dev | `cd frontend && npm run dev` | Starts the Vite dev server for the React SPA |
| frontend build | `cd frontend && npm run build` | Bundles the app with Vite (does not typecheck) |
| frontend preview | `cd frontend && npm run preview` | Serves the production build locally |
| backend dev | `cd backend && uvicorn app.main:app --reload` | Runs the FastAPI service locally with auto-reload, creating the SQLite schema on startup |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `.devcontainer` | VS Code devcontainer configuration for a consistent development environment |
| `.quorq` | Quorq platform metadata (handoff.json) for the AI SDLC pipeline |
| `frontend` | Vite + React 19 single-page app with the approved, generated screens |
| `frontend/src` | Application source: entry point, shared lib (api client, UI/icon vocabulary), styles |
| `frontend/e2e` | Playwright end-to-end specs and support helpers |
| `backend` | FastAPI service: app package, routers, models/schemas, tests, Dockerfile |
| `backend/app` | Application code: main.py entrypoint, database.py engine/session, models.py, schemas.py, routers/ package |
| `backend/tests` | Pytest unit and integration tests (currently covers the health check) |
| `docker-compose.yml` | Defines an optional local Postgres 16 service for the backend |
| `README.md` | Top-level instructions for running both apps |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend: one router per architecture component that owns endpoints, under app/routers/, registered in main.py
- Backend: every generated-but-unimplemented route returns a typed StubResponse (schemas.py) instead of raising, keeping the service startable and its OpenAPI spec complete
- Backend: SQLAlchemy models all inherit the shared Base from app/database.py; app/main.py imports models before calling create_all
- Backend: database access is via the get_db() request-scoped session dependency; DATABASE_URL env var selects the database (defaults to local SQLite)
- Backend: CORS allowed origins come from the ALLOWED_ORIGINS env var (comma separated), falling back to the Vite dev server origins
- Backend code is linted/formatted with ruff (ruff.toml)
- Frontend: path alias @/ maps to frontend/src (tsconfig.json, vite.config.ts)
- Frontend: screens render seeded sample data and are not yet wired to the backend; frontend/src/lib/api.ts is the seam (apiFetch, API_BASE_URL, session token helpers) for connecting a screen to a real endpoint
- Frontend: component tests live beside the components they test and are picked up by Vitest's src/**/*.{test,spec}.{ts,tsx} pattern; Playwright e2e specs live in e2e/ and are excluded from Vitest
- Frontend code is linted with ESLint and formatted with Prettier (.prettierrc, eslint.config.js)
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `cd backend && pytest` | Runs unit and integration tests (tests/) including the health-check test |
| backend lint | `cd backend && ruff check .` | Lints the backend Python code |
| backend format | `cd backend && ruff format .` | Formats the backend Python code |
| frontend unit tests | `cd frontend && npm test` | Runs Vitest component tests in jsdom |
| frontend e2e tests | `cd frontend && npm run test:e2e:install && npm run test:e2e` | Installs the Chromium browser then runs Playwright acceptance tests; boots the backend (from backend/.venv) and a built/served frontend unless E2E_BASE_URL is set |
| frontend lint | `cd frontend && npm run lint` | Runs ESLint over the app; this is the gate the platform enforces during development |
| frontend typecheck | `cd frontend && npm run typecheck` | Runs tsc --noEmit; not run by npm run build |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Frontend calls to the backend are blocked by CORS | Set the ALLOWED_ORIGINS env var for the backend to a comma-separated list including the frontend's origin; in local dev the backend already allows http://localhost:5173 and http://127.0.0.1:5173 by default |
| pytest fails with 'ModuleNotFoundError: app' when run from the wrong directory | Run pytest from backend/ so pytest.ini's pythonpath = . puts that directory on sys.path |
| npm run test:e2e fails because no browser is installed | Run npm run test:e2e:install first to fetch Chromium for Playwright |
| Backend data isn't persisting where expected / Postgres container seems unused | The backend defaults to a local sqlite:///./app.db file regardless of docker-compose.yml; set DATABASE_URL to point at the Postgres service (started with docker compose up -d db) to use it instead |
| npm run build succeeds but the app is broken at runtime due to type errors | Run npm run typecheck (tsc --noEmit) separately, since build does not typecheck |
<!-- sdlc:auto:end troubleshooting -->
