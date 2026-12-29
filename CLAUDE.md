# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

orbit is a public personal CRM: a React client on GitHub Pages (`https://sagargupta.online/orbit/`) and a FastAPI backend on Vercel (`https://orbit-api-eight.vercel.app`), with OAuth sign-in and data scoped to the signed-in user.

## Run and check

```
pnpm install
pnpm run setup
pnpm run dev          # backend 8000, frontend 5173, /api proxied
pnpm run check        # lint, type-check, backend tests
```

CI also runs `uv run ruff format --check src/ tests/` in `backend/`, which `check` leaves out, then applies every migration to an empty SQLite database and runs `alembic check`. The frontend has no tests.

## Deploy

- Pages: `deploy-frontend.yml` on every push to `main`. It reads the repo variable `VITE_API_BASE_URL`; without it the built app calls `sagargupta.online/api/...` and sign-in shows "Could not reach the server".
- Vercel project `orbit-api`, git-linked: it deploys every push to `main`, frontend-only ones too, and does not wait for CI. Env changes apply only after a redeploy.
- Database: Neon project `orbit` (Singapore). The `migrate` job in `ci.yml` applies migrations after all checks pass, with the repo secret `ORBIT_DATABASE_URL` (the direct, non-pooled URL). The app can go live before that job runs, so a migration must work with the code on both sides of it.
- Set on Vercel: `ORBIT_ENVIRONMENT`, `ORBIT_FRONTEND_URL`, `ORBIT_DATABASE_URL` (pooled), `ORBIT_JWT_SECRET_KEY`, `ORBIT_GITHUB_CLIENT_ID`, `ORBIT_GITHUB_CLIENT_SECRET`. The last four are sensitive and cannot be read back.
- GitHub OAuth app `orbit`, redirect URI `https://sagargupta.online/orbit/auth/callback/github`. Google sign-in is in the code but not configured.

## Gotchas

- `backend/requirements.txt` is what Vercel installs, and its first line `.` installs the `src/orbit` package. After a runtime dependency change, regenerate it with `uv export --no-dev --no-hashes --no-emit-project --no-annotate` and keep the header and the `.` line.
- A serverless runtime may skip the FastAPI lifespan, so `get_http_client` in `api/deps.py` builds the client lazily. Keep that fallback.
- Frontend dependencies live in `frontend/package.json`; the root `package.json` only runs both sides.

## Rules here

- For anything not settled here, follow ledger-sync: routers in `api/`, business logic in `core/`, schemas in `schemas/`, user-scoped queries (another user's row is a 404), database-agnostic SQL, shared primitives from `frontend/src/components/ui/`.
- Phone first: tables turn into stacked cards on small screens.
- No new npm or Python dependency without asking first.
- `frontend/DESIGN.md` is the visual spec. `docs/ROADMAP.md` ranks the next features.
