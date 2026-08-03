# AGENTS.md

## Cursor Cloud specific instructions

This is a single-process Node.js/Express app ("PC Points Attendance System") with an
embedded SQLite database (`better-sqlite3`) and a static vanilla-JS SPA in
`public/index.html` (styled via the Tailwind CDN). There is no separate database
service and no build step. Standard commands live in `package.json` scripts and
`README.md`; prefer those over duplicating them.

### Services

| Service | Command | Notes |
|---|---|---|
| Express web server + embedded SQLite | `npm run dev` (or `npm start`) | Serves REST API (`/api/*`) and the SPA on `http://localhost:3000`. `dev` sets `NODE_ENV=development`. |

- The SQLite DB file (`pcpoints.sqlite`, git-ignored) is auto-created/migrated on
  server start by `db.js`. Delete it to reset all data.
- There is **no automated test framework** and no lint config. `Tests.js` and the
  other Apps Script files (`Main.js`, `Constants.js`, `Functions.js`, `Docs.js`) are
  legacy Google Apps Script code and cannot run under Node.
- No `.env` loader (no `dotenv`); env vars must be exported in the shell. All are
  optional locally — sensible defaults exist for `PORT`, `JWT_SECRET`, `DATABASE_PATH`.
- The frontend loads Tailwind from `https://cdn.tailwindcss.com` at runtime; the UI
  renders unstyled if outbound CDN access is blocked (the API still works).

### Seeding data (optional, but needed to exercise real flows)

- `npm run seed:vpcomms` — creates the VP Communications admin (`vpcomm` /
  `pct.vpcommunications@gmail.com`, password `hannahisverypretty`, role level 3).
  Alternatively `POST /api/bootstrap-admin` once while the DB is empty.
- `npm run import:csv` — bulk-imports ~130 members (level 0, password `pctattendance`).
- The seed/import/export CLI scripts share the same SQLite file as the server, so run
  them while the server is stopped or expect them to operate on the live DB file.

### Role levels

0 = member (view own points) · 1 = leadership (take attendance / manage events) ·
2 = exec (view all points) · 3 = VP Communications (manage users, reset semester).
