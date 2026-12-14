<div align="center">
  <img src=".github/assets/banner.png" alt="StockSense banner" width="100%" />
</div>

<h1 align="center">StockSense</h1>

<p align="center"><b>Double-entry stock, inspired by Odoo.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=20232A" alt="React 19" />
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 17" />
  <img src="https://img.shields.io/badge/Vite-SPA-646CFF?logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Odoo%20x%20LPU-2026-714B67" alt="Odoo x LPU 2026" />
</p>

<p align="center">
  <a href="#the-ledger">The ledger</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#data-model">Data model</a> ·
  <a href="#security">Security</a>
</p>

---

A double-entry stock ledger. Stock moves are written only when a document is validated, so the ledger never holds draft rows. Two apps share one PostgreSQL database: a Next.js server app and a Vite React SPA.

## At a glance

| App | Folder | Port | What it is |
|---|---|---|---|
| Next.js server app | `app/`, `modules/`, `db/` | 3000 | Pages, Server Actions, REST route handlers |
| Vite React SPA | `Frontend/` | 5173 | Separate UI that calls `/api` |

No ORM. No cloud service.

## The ledger

```mermaid
flowchart LR
    D[Draft document<br/>receipt · delivery · transfer · adjustment] --> V{Validate}
    V -->|insufficient stock| X[Rollback]
    V -->|ok| M[Write stock_moves]
    M --> Q[Update stock_quants]
    Q --> H[History + KPIs]
    D -.draft lines.-> L[operation_lines]
```

| Document | Reference | Effect |
|---|---|---|
| Receipt | `REC-` | Vendor → location |
| Delivery | `DEL-` | Location → customer |
| Transfer | `TRF-` | Location → location |
| Adjustment | `ADJ-` | Inventory gain / loss |

Reference numbers come from PostgreSQL sequences. Only a manager can validate a document, adjust stock, cancel a document, or change products and locations.

## Quick start

```bash
npm install
npm run dev
```

`npm run dev` runs `scripts/start-all.js`, which:

1. Starts Next with `node server.js`. It bootstraps PostgreSQL first.
2. Starts the Vite app in `Frontend/` on port 5173. Vite proxies `/api` to `http://localhost:3000`.

Open http://localhost:5173 for the SPA, or http://localhost:3000 for the Next pages.

The database step reuses a reachable PostgreSQL (`DATABASE_URL`, or localhost port 5440). Otherwise it starts an embedded PostgreSQL 17 cluster in `data/pgdata`, applies `db/schema.sql` and `db/seed.sql` (both idempotent), and seeds the demo accounts with bcrypt hashes.

### Demo accounts

| Role | Email | Password |
|---|---|---|
| Inventory manager | `manager@stocksense.dev` | `Manager@123` |
| Warehouse staff | `staff@stocksense.dev` | `Staff@123` |

### Scripts

| Command | Job |
|---|---|
| `npm run dev` | Next server plus Vite SPA |
| `npm run dev:backend` | Next server only |
| `npm run dev:frontend` | Vite SPA only |
| `npm run start` | Next server, production mode |
| `npm run setup` | Create and seed the database only |
| `npm run user:create` | Create a user |
| `npm test` | Engine and concurrency suite |
| `npm run verify:auth` | Check the auth flow |
| `npm run build:frontend` | Build the SPA |

## Data model

| Table | Role |
|---|---|
| `users` | Accounts, roles, OTP reset fields |
| `locations` | Zones plus virtual parties: vendor, customer, inventory loss |
| `products` | Catalog with a minimum stock threshold |
| `stock_quants` | Balance per product and location |
| `operations` | Document header and workflow status |
| `stock_moves` | Append-only ledger: source, destination, quantity, time |
| `operation_lines` | Lines held while a document is a draft |

## REST routes

Server Actions do the work for the Next pages. The SPA uses these route handlers under `app/api`:

`/api/auth/{login,signup,logout,me,forgot-password,reset-password}` · `/api/dashboard` · `/api/history` · `/api/locations` · `/api/products` · `/api/products/[id]` · `/api/operations` · `/api/operations/{receipts,deliveries,transfers,adjustments}` · `/api/operations/[id]` · `/api/operations/[id]/advance` · `/api/operations/[id]/validate`

## Security

- **Passwords** — bcrypt, 12 salt rounds (`modules/auth/service.js`).
- **Sessions** — AES-256-GCM encrypted token in an HttpOnly, SameSite=Strict cookie, checked against the database on each request.
- **SQL** — hand-written parameterized queries through `pg`.
- **Input** — Zod schemas on actions and route handlers.
- **Rate limits** — in-memory counters for login, signup and password reset.
- **Roles** — manager and staff.

## Tests

```bash
npm test
```

`scripts/test-engines.js` runs against a separate `stocksense_test` database and prints PASS and FAIL lines. It covers auth, RBAC, document flows, insufficient-stock rollback, double validation and parallel deliveries.

## Configuration

Copy `.env.example` to `.env` to change defaults.

| Name | Default | Use |
|---|---|---|
| `DATABASE_URL` | embedded cluster | Your own PostgreSQL 13+ |
| `PG_PORT` | 5440 | Embedded cluster port |
| `PG_HOST` | localhost | Host |
| `PG_USER` | postgres | User |
| `PG_PASSWORD` | stocksense | Password |
| `PG_DATABASE` | stocksense | Database name |
| `PORT` | 3000 | Next server port |
| `AUTH_SECRET` | generated into `data/.auth-secret` | Session key |
| `SHOW_OTP_IN_UI` | `1` in development | Show the reset code on screen |

## Project structure

```text
server.js                  Entry: bootstrap the DB, then start Next
db/                        pool, transaction helper, config, schema, seed
modules/
  auth/                    service, encrypted sessions, RBAC, rate limiter
  security/                Zod schemas, error handling
  products/                products, locations, stock levels
  engine/                  receipt, delivery, transfer, adjustment posting
  operations/              dashboard KPIs, move history
app/
  actions/                 Server Actions: auth, products, operations
  api/                     route handlers (REST)
components/                shell, KPI grid, tables, forms, badges
Frontend/                  Vite + React + TypeScript SPA
scripts/                   DB bootstrap, seed, tests, port cleanup
data/pgdata/               embedded database files
bugsreport.txt             bug log
```

## Repo notes

- `.gitignore` lists `data/`, `.next/` and `.env*`, but `data/pgdata/`, `data/.auth-secret` and `.next/` are already tracked, so they stay in history. Treat `data/.auth-secret` as exposed: set `AUTH_SECRET` instead of using it.
- The embedded database folder is large. It is for local demos. Use `DATABASE_URL` for a real server.
- Password reset codes show in the UI because no mail service is used. Set `SHOW_OTP_IN_UI=0` and add a mailer before any real deployment.
- Draft lines cannot be edited after creation. Partial picking is not implemented.
