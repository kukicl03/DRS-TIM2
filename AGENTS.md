# AGENTS.md

Guidance for AI coding agents working on this repository.

## Project

University project for _Distribuirani računarski sistemi 2026/2027_: a platform for sharing mountain hiking trails (staze), logging trail crossings (prelasci), and showing summit weather.

**Source of truth:** [`docs/SPEC.md`](docs/SPEC.md) (Markdown rewrite of `docs/spec.pdf`). Read the relevant section before implementing a feature. If this file and the spec disagree, the spec wins. Values marked "npr." in the spec are examples, not fixed requirements: put them in configuration.

The spec and UI are in Serbian. Keep user-facing text in Serbian unless told otherwise; code identifiers may be in English.

## Status

The repo has no application code yet. When you add the first parts of the stack, update this file with the real folder layout and commands (install, run, test, lint, docker).

## Architecture (fixed by the spec)

Four components, **each in its own Docker container**:

| Component | Technology            | Notes                                                                      |
| --------- | --------------------- | -------------------------------------------------------------------------- |
| Client    | React (with **Vite**) | Talks **only** to Engine, via REST + WebSocket                             |
| Engine    | Python **Flask**      | Only component that touches DB, Redis and the weather API                  |
| Database  | **PostgreSQL**        | Accessed via an **ORM** (SQLAlchemy)                                       |
| Redis     | Redis                 | Cache, login blocking, token blacklist, circuit breaker state, alert dedup |

External: public weather API (e.g. Open-Meteo), called **only by Engine, never by the client**.

The app must be runnable **across multiple machines** (graded), so never hardcode `localhost`; take all hosts/URLs from environment variables.

## Hard rules

- **No SQLite**, ever, not even for tests or local dev.
- Passwords are stored **hashed** only.
- Validate input on **both** client and server.
- Use JWT auth. Logout = blacklist the token in Redis until it expires.
- 3 failed logins → temporary block via a Redis key with TTL.
- Secrets and config (JWT secret, DB/Redis URLs, SMTP, API keys, thresholds) live in **environment variables**, never in code or git.
- CORS allows only the client URL.
- Python work happens in a virtual environment (venv/pipenv).
- Store images outside the container filesystem (e.g. Cloudinary or the DB), not on local disk.

## Roles and permissions

- **planinar** (hiker): default role for new users.
- **autor** (author): may create trails. Granted only when an admin approves a request. A rejection needs a reason, and the user is emailed either way. Admins see requests in real time over WebSocket.
- **administrator**: lists and deletes users, decides on author requests, sees totals, generates the PDF report.
- Only the trail's own author may edit or delete it. Users edit and delete only their own crossing logs.

Enforce permissions in Engine, not just in the UI.

## Things that must run in separate processes

Use multiprocessing or a worker, never inline in the HTTP request:

- PDF report generation
- sending email (role decisions, new-comment notifications to the trail author)
- the periodic severe-weather check (e.g. every 30 min)

## Redis usage checklist

Every cache needs a **defined TTL and invalidation strategy**. Document both next to the code.

- Popular trails list and top authors list: invalidate on new rating, new trail, or deletion.
- Weather forecast: key = summit coordinates **rounded to 2 decimals**, short TTL (e.g. 30 min) plus a longer-TTL fallback copy (e.g. 6 h). Never invalidate manually, **except when a trail's summit coordinates change**.
- Circuit breaker state (closed/open/half-open) is stored in Redis with TTL, so it is shared across all workers.
- Severe-weather alerts are deduplicated per trail+event with a TTL key.

## Weather integration

- Every call has a timeout and goes through the circuit breaker (see SPEC §3.6.2).
- When the breaker is open, serve the fallback copy **flagged as possibly stale**, or a "forecast unavailable" message.
- Weather failures must **never break the rest of the trail page**.
- The alert worker checks only trails with at least one follower, uses the same cache and breaker, skips the cycle if the API is down, pushes alerts over WebSocket, **and** saves them to the DB notification list.

## Real-time events (WebSocket)

- Admin: new author-role requests.
- Trail followers: a new crossing was logged on a followed trail.
- Trail followers: severe-weather alert (trail name + event type).

In production use a WebSocket-capable server (e.g. gunicorn with eventlet/gevent).

## Git

- Don't commit directly to `main`. Use a branch and a PR.
- Never commit `.env` files or credentials.
