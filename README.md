# Feldman Warehouse

A demo web app for managing a maintenance workshop and its spare-parts warehouse. The interface is in Hebrew (RTL).
It was built as a learning project and is **not** a production system.

![Warehouse screen: pick a worker, search for an item, see stock levels and low-stock alerts](docs/screenshot.png)

On the first run the app creates a local database with sample workers, machines and inventory items, so you can try it right away.

## Features

**Warehouse and inventory**
- Items sorted by shelf, with price, supplier details, notes and a one-click supplier phone link
- Stock in/out transactions with a full transaction history
- Low-stock alerts (can be toggled per item)
- Worker management (add, edit, remove)
- CSV export that opens correctly in Excel

**Maintenance**
- Machine list, routine tasks with worker sign-off, and breakdown reports with photo upload
- Audit log, and admin override of log entries with a recorded reason

## Tech stack

Node.js, Express, SQLite (local file) with an optional [Turso](https://turso.tech) cloud database via `@libsql/client`,
`multer` for uploads, and a plain HTML/CSS/JS frontend (no build step).

## Run it locally

```bash
npm install
npm start
```

Then open http://localhost:3000. On Windows you can also double-click `START_APP.bat`.

Optional environment variables:

| Variable | Purpose |
|---|---|
| `PORT` | Server port (default `3000`) |
| `ADMIN_PASSWORD` | Admin password (default `admin123`, **demo only**: always set your own) |
| `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN` | Use a Turso cloud database instead of the local SQLite file |

## Notes

- This is a demo: the default admin password is public, and there is no real user authentication.
  Do not deploy it with real data as is.
- The `feldman-warehouse/` subfolder is an older copy of the app, kept for history.
