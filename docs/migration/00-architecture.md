# 00 · Target architecture and conventions

Applies to every spec. A spec only repeats something from here when it differs.

## Legacy architecture (for reference)

- One Express 4 app (`index.js`) that renders EJS views and serves `public/`.
- Sessions with `express-session` and the default **in-memory store**, so all users are logged out on every restart and it can't run more than one process.
- Session keys in use: `userEmail`, `userId` (customer), `isAdmin` (admin email), and during registration or password reset `fullname`, `email`, `phoneno`, `password`, `referralCode`, `ROtp`, `registerOtp`, `FOtp`, `FEmail`, `forgotOtp`, `lEmail`.
- Routes: customer routes on `/` (`routes/user_routes/userRoute.js`), admin routes on `/admin` (`routes/admin_routes/adminRoute.js`).
- Results are passed back to pages as query-string messages (`?message=`, `?sMessage=`, `?errMessage=`, `?csMessage=` and so on), or as JSON `{ message: 'success' | 'noStock' | ... }` with HTTP 200 even on failure.
- Uploads: Multer to `public/admin-assets/uploads`, resized with Sharp to `resized_<timestamp>-<originalname>`, served at `/upload/<file>` and at `/admin-assets/uploads/<file>`.
- Hosted on AWS with Nginx, PM2 and Certbot (from the README).

## Target stack

| Layer | Choice | Why |
|---|---|---|
| Web | **Next.js (App Router) + TypeScript** | Server-rendered product and category pages for search engines and link previews |
| Styling | Tailwind CSS + a small component set (for example shadcn/ui) | Replaces the Bootstrap theme, jQuery plugins and Shoelace |
| API | **Express + TypeScript** | Closest to the legacy code, so controllers can be ported rather than rewritten |
| Database | MongoDB Atlas + Mongoose | Same collections as legacy (see [01-data-model.md](01-data-model.md)) |
| Validation | **Zod**, in a shared package | One schema validates the form in the browser and the request on the server |
| Payments | Razorpay (Orders API, checkout.js, signature check, webhook) | Same provider as legacy |
| Email | Nodemailer (Gmail app password for now) behind a `mailer` interface | Easy to swap to a transactional provider later |
| Images | Sharp for resizing, behind a `storage` interface: local disk in dev, object storage (S3 or Cloudinary) in prod | Local disk doesn't survive redeploys or scale past one server |
| Tests | Vitest + Supertest + mongodb-memory-server (API); Playwright (web) | |

## Repo layout (`my-shop`)

```
my-shop/
├── apps/
│   ├── api/                 Express JSON API
│   │   └── src/
│   │       ├── config/      env loading (validated with Zod at startup)
│   │       ├── modules/     one folder per spec: auth, catalog, cart, orders, ...
│   │       │   └── <module>/  routes.ts, controller.ts, service.ts, model.ts, *.test.ts
│   │       ├── middleware/  auth, requireAdmin, validate, errorHandler, rateLimit
│   │       └── lib/         mailer, storage, razorpay, logger
│   └── web/                 Next.js app
│       └── src/app/
│           ├── (shop)/      storefront routes
│           ├── (account)/   logged-in customer routes
│           └── admin/       admin panel
├── packages/
│   └── shared/              Zod schemas, shared types, constants (sizes, order statuses)
├── .github/workflows/ci.yml
└── package.json             npm workspaces
```

Business rules live in `service.ts`. Controllers only read the request, call the service and shape the response. That keeps rules testable without HTTP.

## How the web app talks to the API

- The browser only calls **`/api/*` on the Next.js origin**. `next.config` rewrites `/api/:path*` to the Express server (`API_ORIGIN`). Cookies are therefore first-party and there is no CORS setup in production.
- Server components fetch the API directly (`API_ORIGIN`) and forward the incoming `cookie` header, so logged-in pages render on the server.
- Public catalog pages (home, shop, product) are server-rendered and cached with `revalidate` (for example 60 seconds). Admin changes call `revalidatePath` or `revalidateTag` so they show up immediately.

## Auth

- **Customers and admins are the same `users` collection**, with `isAdmin` (legacy) mapped to a role check.
- Login issues a **JWT in an `httpOnly`, `Secure`, `SameSite=Lax` cookie** named `session`, valid for 7 days. Payload: `{ sub: userId, role: 'user' | 'admin', tv: tokenVersion }`.
- `tokenVersion` is a new number field on the user. Blocking a user, changing or resetting a password, or "log out everywhere" increments it, which invalidates existing tokens. This replaces the legacy `isUserBlock` middleware, which looked up the user on every request.
- The API also accepts `Authorization: Bearer <jwt>`, so a future mobile app can use the same endpoints.
- Middleware: `requireUser` (401 if no valid token, 403 if the user is blocked) and `requireAdmin` (403 unless role is admin).
- **Every route that reads or changes a user's data takes the user id from the token, never from the query or body.** Most of the legacy access bugs come from `req.query._id`.

## API conventions

- Base path `/api/v1`. Admin endpoints are under `/api/v1/admin/*`, and the whole router is guarded by `requireAdmin`.
- JSON only. Resource-style routes (`GET /products/:id`, `POST /cart/items`), replacing the legacy verbs-in-paths (`/add-to-cart`, `/block-product`).
- **Use HTTP status codes properly.** Legacy returns 200 with `{ message: 'noStock' }`. New: 409 with an error code.
- Error body:
  ```json
  { "error": { "code": "OUT_OF_STOCK", "message": "Only 2 left in size M", "details": { } } }
  ```
  Codes are constants in `packages/shared` so the web app can show the right message.
- Request bodies, query strings and route params are validated with Zod. Invalid input gets 400 `VALIDATION_ERROR` with the field errors in `details`.
- Lists: `?page=1&limit=20`. Response: `{ items, page, limit, total, totalPages }`.
- Ids in URLs are Mongo ObjectIds, validated. Array positions (legacy `?index=`, `?cartId=`, `?wishIndex=`, `?img_index=`) are replaced by subdocument `_id`s, because positions shift when two tabs edit at once.
- Money is a whole number of **rupees** in the API and the database (legacy compatible). All rounding happens on the server with `Math.round`. Razorpay amounts are converted to paise at the Razorpay boundary only.

## Errors and logging

- One error handler. It turns known errors into the format above and anything else into 500 `INTERNAL`, logging the stack with a request id. The legacy app renders `error/500` and often hangs instead (handlers that never respond, `next(err)` with an undefined `err`).
- Log with `pino`. No `console.log` of request bodies (legacy logs bodies that include passwords and contact messages).

## Platform defects

| ID | Legacy behaviour | Decision |
|---|---|---|
| PLAT-D1 | No rate limits on login, OTP or contact; OTPs never expire; no CSRF; Multer accepts any file of any size | Rate-limit auth, OTP and contact endpoints per IP and per email. OTPs expire after 10 minutes, with at most 5 attempts. CSRF: `SameSite=Lax` cookie plus a check that the `Origin` header matches the site, on every state-changing request. Uploads accept JPEG, PNG and WebP only, 5 MB per file. |
| PLAT-D2 | Session store is in memory | Stateless JWT (above). |
| PLAT-D3 | `nocache` on every response, including static assets | Cache static assets normally. API responses send `Cache-Control: no-store` only where the data is private. |
| PLAT-D4 | Secrets committed in history; Razorpay key id hard-coded in `checkout.ejs` | All config from env vars, validated at startup. The public Razorpay key id comes from the API at checkout. |
| PLAT-D5 | `helmet` not used | Use `helmet` on the API and security headers in `next.config`. |

## Configuration

`apps/api/.env.example`:
```
NODE_ENV=development
PORT=4000
MONGODB_URI=
JWT_SECRET=
WEB_ORIGIN=http://localhost:3000
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=
MAIL_USER=
MAIL_APP_PASSWORD=
CONTACT_INBOX=
STORAGE_DRIVER=local        # local | s3 | cloudinary
UPLOAD_DIR=./uploads
PUBLIC_MEDIA_BASE_URL=http://localhost:4000/media
```

`apps/web/.env.example`:
```
API_ORIGIN=http://localhost:4000
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

Legacy names, for mapping: `ATLAS_CONNECTION_STRING` → `MONGODB_URI`, `SECRET_KEY` → `JWT_SECRET`, `RAZOR_KEY_ID` and `RAZOR_KEY_SECRET` → `RAZORPAY_*`, `EMAIL_USER` and `EMAIL_PASSWORD` → `MAIL_*`. The contact inbox `jersymanauth@gmail.com` is hard-coded in legacy and becomes `CONTACT_INBOX`.

## UI notes

- The legacy storefront is a purchased Bootstrap + jQuery theme (`public/css`, `public/js`, `public/html`), and the admin uses a separate admin theme (`public/admin-assets`). Neither is ported. Rebuild the screens in Tailwind, keeping the same pages and information.
- Shoelace, jQuery plugins (Owl and Slick carousels, Nice Select, Magnific Popup, MagicZoom), SweetAlert and Cropper.js are replaced with React equivalents: an Embla carousel, a dialog component, toasts, and `react-easy-crop` for banner and brand cropping.
- Every page needs loading, empty and error states. Legacy pages often render blank or crash when data is missing.
