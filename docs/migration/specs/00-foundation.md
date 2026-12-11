# 00 · Foundation (Phase 1)

**Legacy sources:** `index.js`, `package.json`, `middleware/errorHandler.js`, `.gitignore`.
**Defines:** everything in [00-architecture.md](../00-architecture.md) that later specs rely on. No customer feature is built here.

## Scope

### Workspace (`my-shop` root)
- npm workspaces: `apps/api`, `apps/web`, `packages/shared`.
- TypeScript everywhere (`strict: true`). A shared base `tsconfig`.
- ESLint + Prettier at the root. Scripts: `dev` (runs both apps), `build`, `lint`, `typecheck`, `test`.
- `.gitignore` already covers `node_modules/`, `.env`, `dist/`; add `.next/`, `coverage/`, `uploads/`.
- `.env.example` files as listed in [00-architecture.md](../00-architecture.md#configuration).
- Node version pinned in `.nvmrc` and `engines` (current LTS).

### `packages/shared`
- Constants: `SIZES = ['s','m','l']`, `ORDER_STATUSES`, `PAYMENT_STATUSES`, `PAYMENT_METHODS`, `BANNER_SLOTS`, `MAX_QTY_PER_LINE`, `INDIAN_STATES`.
- `ErrorCode` enum and the error body type.
- Zod helpers: `objectId`, `pagination` (`page`, `limit`), `paged<T>` response type.

### `apps/api`
- Express app factory (`createApp()`) separate from `server.ts`, so tests can start it without a port.
- Config: load env vars and validate them with Zod at startup; refuse to start if any are missing.
- MongoDB connection with Mongoose. Mongoose models for **every** collection in [01-data-model.md](../01-data-model.md), matching the legacy schemas plus the new optional fields (later specs add behaviour, not schemas).
- Middleware: `helmet`, JSON body (100 kB limit), request id, `pino-http` logging (no bodies), `validate(schema)` for body, query and params, `requireUser`, `requireAdmin` (JWT from the `session` cookie or `Authorization: Bearer`, `tokenVersion` checked against the user), rate limiter, Origin check on state-changing requests, error handler producing the error body, 404 handler.
- Routes: `GET /api/v1/health` → `{ status: 'ok', db: 'up'|'down' }`. An empty `/api/v1/admin` router already mounted behind `requireAdmin`.
- `lib/`: `mailer` (interface + Nodemailer implementation + an in-memory fake for tests), `storage` (interface + local-disk implementation serving `/media/*`), `logger`.
- Tests: Vitest + Supertest + mongodb-memory-server (replica set mode, so transactions work). A test helper that creates a user or admin and returns an authenticated agent.

### `apps/web`
- Next.js (App Router, TypeScript, Tailwind).
- `next.config`: rewrite `/api/:path*` → `${API_ORIGIN}/api/:path*`; security headers.
- `lib/api.ts`: a fetch wrapper used by both server and client components (server side forwards the `cookie` header; errors become a typed `ApiError` with the `ErrorCode`).
- Layout: header (logo, search box, links, account and cart icons as placeholders), footer, a toast provider.
- `middleware.ts`: protects `/account`, `/cart`, `/checkout`, `/wishlist`, `/orders` (→ `/login?next=`) and `/admin` (→ `/admin/login`). Until spec 01 exists, it only checks that the `session` cookie is present.
- `not-found.tsx` and `error.tsx`.
- Playwright set up with one smoke test: the home page loads and `/api/v1/health` returns OK through the proxy.

### CI (`.github/workflows/ci.yml`)
- On push and pull request: `npm ci`, `lint`, `typecheck`, `test` (API), `build` (both apps). Playwright smoke test against the built apps.

## Out of scope
Any feature endpoint or page (they belong to specs 01–16). Deployment (Phase 6).

## Acceptance criteria

- `npm install && npm run dev` starts the API on 4000 and the web app on 3000.
- `GET http://localhost:3000/api/v1/health` returns `{ status: 'ok', db: 'up' }` through the Next.js proxy.
- The API refuses to start, with a clear message, when `MONGODB_URI` or `JWT_SECRET` is missing.
- An unknown API route returns 404 with the standard error body; a thrown error returns 500 with `INTERNAL` and a request id, and the stack is logged, not returned.
- `requireUser` returns 401 with no token, 401 with a token whose `tokenVersion` is old, and 403 for a blocked user; `requireAdmin` returns 403 for a customer (tested with the test helper).
- A POST with a foreign `Origin` header is rejected.
- Every Mongoose model loads a legacy document from a fixture without validation errors.
- `npm run lint`, `typecheck`, `test` and `build` all pass, and CI is green on the PR.
