# StockSense — Inventory Management System

A double-entry stock ledger, inspired by Odoo. Stock moves are written only when a
document is validated, so the ledger never holds draft rows.

There are two apps in this repo:

| App | Folder | Port | What it is |
| --- | --- | --- | --- |
| Next.js server app | `app/`, `modules/`, `db/` | 3000 | Pages, Server Actions and REST route handlers |
| Vite React SPA | `Frontend/` | 5173 | Separate UI that calls the `/api` routes |

Both talk to one PostgreSQL database. No ORM, no cloud service.

## Quick start

```bash
npm install
npm run dev
```

`npm run dev` runs `scripts/start-all.js`, which:

1. Starts the Next server with `node server.js`. It bootstraps PostgreSQL first.
2. Starts the Vite app in `Frontend/` on port 5173. Vite proxies `/api` to
   `http://localhost:3000`.

Open http://localhost:5173 for the SPA, or http://localhost:3000 for the Next
pages.

The database step:

- Reuses a reachable PostgreSQL (`DATABASE_URL`, or localhost port 5440).
- Otherwise starts an embedded PostgreSQL 17 cluster in `data/pgdata`.
- Applies `db/schema.sql` and `db/seed.sql`, which are idempotent.
- Seeds the demo accounts with bcrypt hashes.

### Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Inventory manager | `manager@stocksense.dev` | `Manager@123` |
| Warehouse staff | `staff@stocksense.dev` | `Staff@123` |

### Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Next server plus Vite SPA |
| `npm run dev:backend` | Next server only |
| `npm run dev:frontend` | Vite SPA only |
| `npm run start` | Next server, production mode |
| `npm run setup` | Create and seed the database only |
| `npm run user:create` | Create a user |
| `npm test` | Engine and concurrency test suite |
| `npm run verify:auth` | Check the auth flow |
| `npm run build:frontend` | Build the SPA |

## Layout

```
server.js                  Entry: bootstrap the DB, then start Next
db/                        pg pool, transaction helper, config, schema, seed
modules/
  auth/                    service, encrypted sessions, RBAC, rate limiter
  security/                Zod schemas, error handling
  products/                products, locations, stock levels
  engine/                  receipt, delivery, transfer and adjustment posting
  operations/              dashboard KPIs, move history
app/
  actions/                 Server Actions: auth, products, operations
  api/                     Route handlers (REST)
  (pages)                  /, /login, /stock, /products, /locations,
                           /receipts, /deliveries, /transfers, /adjustments,
                           /history
components/                Shell, KPI grid, tables, forms, badges
Frontend/                  Vite + React + TypeScript SPA, own router and pages
scripts/                   DB bootstrap, seed, tests, port cleanup
data/pgdata/               Embedded database files
bugsreport.txt             Bug log
```

## REST routes

The Server Actions do the work for the Next pages. The SPA uses these route
handlers under `app/api`:

`/api/auth/{login,signup,logout,me,forgot-password,reset-password}`,
`/api/dashboard`, `/api/history`, `/api/locations`, `/api/products`,
`/api/products/[id]`, `/api/operations`,
`/api/operations/{receipts,deliveries,transfers,adjustments}`,
`/api/operations/[id]`, `/api/operations/[id]/advance`,
`/api/operations/[id]/validate`.

## Data model

| Table | Role |
| --- | --- |
| `users` | Accounts, roles, OTP reset fields |
| `locations` | Zones plus virtual parties: vendor, customer, inventory loss |
| `products` | Catalog with a minimum stock threshold |
| `stock_quants` | Balance per product and location |
| `operations` | Document header and workflow status |
| `stock_moves` | Append-only ledger: source, destination, quantity, time |
| `operation_lines` | Lines held while a document is a draft |

Reference numbers come from PostgreSQL sequences: `REC-`, `DEL-`, `TRF-`, `ADJ-`.

## Security

- Passwords: bcrypt, salt rounds 12 (`modules/auth/service.js`).
- Sessions: AES-256-GCM encrypted token in an HttpOnly, SameSite=Strict cookie
  (`modules/auth/session.js`), checked against the DB on each request.
- SQL: hand-written parameterized queries through `pg`.
- Input: Zod schemas on actions and route handlers.
- Rate limits: in-memory counters for login, signup and password reset.
- Roles: manager and staff. Only a manager can validate a document, adjust stock,
  cancel a document, or change products and locations.

## Tests

```bash
npm test
```

`scripts/test-engines.js` runs against a separate `stocksense_test` database and
prints PASS and FAIL lines. It covers auth, RBAC, document flows, insufficient
stock rollback, double validation and parallel deliveries.

## Configuration

Copy `.env.example` to `.env` to change defaults.

| Name | Default | Use |
| --- | --- | --- |
| `DATABASE_URL` | embedded cluster | Use your own PostgreSQL 13+ |
| `PG_PORT` | 5440 | Embedded cluster port |
| `PG_HOST` | localhost | Host |
| `PG_USER` | postgres | User |
| `PG_PASSWORD` | stocksense | Password |
| `PG_DATABASE` | stocksense | Database name |
| `PORT` | 3000 | Next server port |
| `AUTH_SECRET` | generated into `data/.auth-secret` | Session key |
| `SHOW_OTP_IN_UI` | `1` in development | Show the reset code on screen |

## Repo notes

- `.gitignore` lists `data/`, `.next/` and `.env*`, but `data/pgdata/`,
  `data/.auth-secret` and `.next/` are already tracked, so they stay in history.
  Treat `data/.auth-secret` as exposed: set `AUTH_SECRET` instead of using it.
- The embedded database folder is large. It is meant for local demo use; use
  `DATABASE_URL` for a real server.
- Password reset codes are shown in the UI because no mail service is used. Set
  `SHOW_OTP_IN_UI=0` and plug in a mailer before any real deployment.
- Draft lines cannot be edited after creation. Partial picking is not implemented.
