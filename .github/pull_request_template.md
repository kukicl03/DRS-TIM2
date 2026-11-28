## Summary

<!-- What does this PR do and why? 1–3 sentences. Link the docs/SPEC.md section it implements. -->

Closes #

## Changes

<!-- Main changes, grouped by area. Delete areas that don't apply. -->

- **Engine (Flask):** <!-- REST endpoints, WebSocket events, permissions -->
- **Client (React + Vite / Angular):**
- **Database (PostgreSQL/MySQL, SQLAlchemy):** <!-- new tables/columns; migration included? -->
- **Redis:** <!-- new keys: name pattern, TTL, invalidation trigger -->
- **Workers / processes:** <!-- email, PDF report, severe-weather check -->
- **Docker:** <!-- Dockerfile / docker-compose changes -->
- **Docs:**

## How to test

<!-- Steps a reviewer can follow to see it working, starting from `docker compose up`. Mention any seed data or env vars needed. -->

1.
2.

## Screenshots

<!-- For UI changes: before/after screenshots or a short recording. Delete if not applicable. -->

## Checklist

- [ ] Tests added or updated, and passing (`pytest`)
- [ ] Lint and typecheck pass (Engine: `ruff`; Client: `npm run lint` + `tsc`, or `ng lint` for Angular)
- [ ] Input validated on **both** client and server
- [ ] Permissions enforced in Engine (role checks; only the owner edits/deletes their trail or log)
- [ ] Database migration included (if models changed); no SQLite anywhere
- [ ] New Redis cache has a TTL and an invalidation strategy
- [ ] Weather API is called only from Engine, through the timeout + circuit breaker
- [ ] Slow work (email, PDF, weather check) runs in a separate process, not in the HTTP request
- [ ] All components still build and run with Docker; no hardcoded `localhost` (hosts come from env vars)
- [ ] `docs/SPEC.md` updated (if scope, data model or API changed)
- [ ] No breaking API change, or it's marked with `!` and explained above
- [ ] No secrets or `.env` files committed
