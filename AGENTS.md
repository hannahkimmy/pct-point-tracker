# PC Points Attendance System

A single Node.js/Express web app (`server.js`) that serves both a JSON API and a static frontend (`public/index.html`). Data lives in an embedded SQLite database via `better-sqlite3` — there is no separate database server, cache, or queue to run.

## Cursor Cloud specific instructions

### Services
- One process only: the Express server. Start it with `npm run dev` (dev mode, `NODE_ENV=development`) or `npm start`. It listens on `PORT` (default `3000`) and serves the UI at `http://localhost:3000`. There are no other services to run.

### Database & seed data (non-obvious)
- The SQLite file (`./pcpoints.sqlite`, overridable with `DATABASE_PATH`) is auto-created and auto-migrated on server startup, and is gitignored — so a fresh checkout starts with an empty DB and no login accounts.
- To get usable login accounts, seed the DB (scripts are in `package.json`): `npm run seed:vpcomms` creates the level-3 VP Communications admin (`pct.vpcommunications@gmail.com` / `hannahisverypretty`), and `npm run import:csv:members` imports ~130 members from `members.csv` (default password `pctattendance`). Plain `npm run import:csv` prefers `members.csv` when present, otherwise falls back to the empty `Fall 25 Active Directory-Grid view.csv`.
- Seed scripts are idempotent-ish: `seed:vpcomms` skips if the account exists; the CSV import updates existing rows instead of duplicating.

### Auth / env notes
- `JWT_SECRET` has an insecure dev fallback, so login works locally without any `.env`. Leave `NODE_ENV` unset/`development` for local HTTP — in `production` the auth cookie is set `secure: true` and requires HTTPS, which breaks plain-HTTP localhost login.
- `DATABASE_URL` (PostgreSQL) appears only in docs/`.env.example`; the running server ignores it and always uses SQLite.

### Creating an event (non-obvious UI)
- In the UI, events are created through the **"Take Attendance"** button (not a separate "create event" screen); it opens a modal that both creates the event and records attendance. The API equivalent is `POST /api/events`.

### Lint / test / build
- There is no linter, test framework, or build step configured (no `lint`/`test` scripts in `package.json`, no bundler — the frontend is a static file). "Build" is a no-op; running the app is `npm run dev`.
