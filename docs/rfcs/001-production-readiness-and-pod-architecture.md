# RFC-001: Production Readiness Gaps & Print-on-Demand (POD) Architecture

- **Status:** Draft (Pending owner decisions)
- **Date:** 2026-12-16
- **Applies to:** `my-shop` (`packages/shared`, `apps/api`, `apps/web`)
- **Related:** [TRACKER.md](../migration/TRACKER.md), [01-data-model.md](../migration/01-data-model.md)

## 1. Context

Phases 1–5B (Specs `00`–`17`) of the `first_project` → `my-shop` migration are implemented and merged on `my-shop` `main`. Before cutting over real production traffic—and before adding a **Print-on-Demand (POD)** manufacturing/fulfillment workflow—this RFC captures the gaps observed in the current application and the architectural changes required to decide before implementation.

---

## 2. Production Readiness Gaps (Current Storefront & Backend)

| Area | Current State in `my-shop` | Gap / Risk in Production | Proposed Resolution |
|---|---|---|---|
| **Cloud Media Storage** | `env.ts` declares `STORAGE_DRIVER: 'local' \| 's3' \| 'cloudinary'`, but `storage.ts` and `app.ts` only wire `LocalDiskStorage`. | Ephemeral container disks lose uploaded product/brand/banner images across deploys or multi-instance scaling. | Implement S3 / Cloudflare R2 or Cloudinary adapter behind the existing `Storage` interface (`save`, `delete`, `getPublicUrl`). |
| **Shipping Rules & Tracking** | `checkout.service.ts` computes `payable = subtotal - couponDiscount - walletApplied`; `order.model.ts` lacks shipping/AWB fields. | Cannot configure free-shipping thresholds, pincode serviceability, weight/flat delivery fees, or show courier tracking links. | Add shipping fee calculation to `buildQuote()`, pincode/serviceability checks, and `{ carrier, trackingNumber, trackingUrl, shippedAt }` on `OrderModel`. |
| **Tax / GST Breakdown** | Order & invoice amounts store raw prices without tax breakdown. | GST-compliant tax invoices require taxable value + CGST/SGST or IGST split per state and HSN/SAC metadata. | Add configurable tax rate(s), store tax snapshot on `OrderModel` at purchase time, and render GST fields on `/orders/[id]/invoice`. |
| **Razorpay Source Refunds** | Customer cancel and return in `orders.service.ts` credit wallet (`refund.toWallet: true`) only. | Online UPI/Card customers may legally or contractually expect original-method bank/card refunds instead of store credit. | Integrate Razorpay Refunds API for prepaid online orders (with optional instant wallet-credit toggle where permitted). |
| **Email Transport** | `mailer.ts` (`NodemailerMailer`) hardcodes `service: 'gmail'` using `MAIL_USER` + `MAIL_APP_PASSWORD`. | Gmail app-password accounts face strict daily send limits and lower transactional deliverability. | Support standard SMTP (`MAIL_HOST`, `MAIL_PORT`) or API mail providers (AWS SES / Resend / Postmark). |
| **Rate Limiter Backing Store** | `rateLimit.ts` uses default in-memory `express-rate-limit` store. | Counters reset on restart and are not shared across horizontal API replicas. | Attach Redis store (`rate-limit-redis`) when `REDIS_URL` is configured. |
| **Startup Seeder Guard** | `server.ts` invokes `seedCatalogIfNeeded()` unconditionally after MongoDB connect. | Demo products/categories/banners could be re-inserted in production if matching records are deleted. | Gate `seedCatalogIfNeeded()` behind `SEED_DEMO_DATA=true` or `NODE_ENV === 'development'`, and complete Phase 6 `M1`–`M9` migration scripts before cutover. |
| **Storefront Legal & SEO Pages** | `/about` and `/contact` exist; policy pages do not. | Payment gateway onboarding (Razorpay KYC) and consumer rules require accessible policies. | Add `/privacy-policy`, `/terms`, `/refund-policy`, and `/shipping-policy` routes linked in the footer. |
| **Monitoring & Observability** | Pino structured logging exists; no external crash/alert sink. | Unhandled production errors or failed webhooks go unnoticed without alerting. | Add Sentry / OpenTelemetry error & trace reporting plus webhook failure alerts. |
| **Inner-View 1:1 Parity Pass** | Shared Limupa & Evara CSS/assets are loaded and chrome/home/auth/cart-summary/zoom are styled; inner cards/tables still use Tailwind defaults. | Visual styling discrepancy between home/header vs. shop sidebar, checkout, account subpages, and inner admin panels. | Complete a follow-up class-markup parity pass across inner storefront & admin components while keeping Spec `01`–`17` invariants and Playwright selectors intact. |

---

## 3. Print-on-Demand (POD) Architecture & Required Changes

The current system assumes **stocked, pre-manufactured jerseys** (`SIZES = ['s', 'm', 'l']`, immediate stock decrement at checkout, self-serve cancel in `processing`, and 7-day instant return). Introducing POD changes the catalog, cart, upload pipeline, checkout, and order lifecycle as outlined below.

### 3.1 Catalog & Variant Model (`constants.ts`, `product.model.ts`)
- **Expanded Sizing & Attributes:** Extend `SIZES` beyond `['s', 'm', 'l']` (e.g., `['xs', 's', 'm', 'l', 'xl', 'xxl']` + kids/fit/sleeve/color variants).
- **Fulfillment Mode per Product (`fulfillmentType`):**
  - `'stocked'` — existing fixed inventory behavior.
  - `'pod_blank'` — blank base garment stock (shared `blankSkuId` inventory) printed in-house on order.
  - `'pod_vendor'` — drop-shipped / made-to-order via an external POD partner (skip decrementing per-product size inventory at checkout).
- **Print Spec (`podTemplate`):** Printable zones (`front`, `back`, `sleeve`), allowed customization types (`customText` for player name + jersey number, `customArtwork` upload), print bounding-box/DPI requirements, mockup overlay coordinates, and server-authoritative add-on print fees.

### 3.2 Cart Line Identity & Order Snapshots (`cart.model.ts`, `order.model.ts`, `cart.service.ts`)
- **Stop Merging by `(productId, size)` Alone:** Currently two size-`M` jerseys merge into `quantity: 2`. Personalized items (e.g., `NAME #10` vs `NAME #18`) **must remain separate line items**.
- **Line-Item Customization Payload & Hash:** Add `customization` (`{ customName?, customNumber?, fontStyle?, color?, artworkFileKey?, previewImageUrl?, printFee }`) plus a deterministic `customizationHash` to `CartModel.products[]` and `OrderModel.items[]`.
- **Immutable Purchase Snapshot:** Freeze `customization`, calculated `unitPrice` (base + print surcharge), and artwork keys inside `OrderModel.items[]` at order creation so subsequent template edits never alter historical orders.

### 3.3 Artwork Upload Pipeline & Live Customizer
- **Separate Print Files from Display Thumbnails:** Unlike `admin.uploads.ts` (which resizes and converts to `WebP`), POD requires storing **lossless print-ready files** (`PNG` / `PDF` / `SVG` at 300 DPI, higher max size e.g. 25 MB) in **private** object storage (S3/R2) accessible via time-limited signed URLs for production staff or POD vendor APIs.
- **Storefront Customizer UI:** Add an interactive canvas/SVG previewer on `/products/[slug]` (player name/number typography + optional logo placement) so buyers see a live mockup before adding to cart.

### 3.4 Checkout, Cancellation & Return Policy Adjustments (`checkout.service.ts`, `orders.service.ts`)
- **Restrict COD for Personalized POD Items:** Customized items (name/number or uploaded artwork) cannot be resold if refused on delivery. Restrict `computePaymentMethods()` to prepaid methods (`razorpay`, `wallet`) whenever the cart contains a customized POD item (or enforce partial prepayment).
- **Extended Order State Machine (`ORDER_STATUSES`):**
  ```
  pending -> artwork_pending -> queued_for_print -> printing -> quality_check -> shipped -> delivered
  ```
  Plus `print_failed` / `reprint` recovery paths.
- **Lock Customer Self-Cancel Once Printing Starts:** Allow self-serve cancellation only while `orderStatus` is in `['pending', 'artwork_pending', 'queued_for_print']`; reject once `printing` begins (`409 ORDER_NOT_CANCELLABLE`).
- **Defect-Only Returns on Custom POD:** Disable instant `"changed mind"` self-returns (`canReturn`) for customized items; replace with a **"Report defect / wrong print"** workflow requiring evidence photos and admin review.

### 3.5 Admin Production Queue & External Printer Integration
- **Admin Print Queue (`/admin/production`):** Filter paid POD orders ready to print, export batch production CSVs / print sheets (order code, size, custom name/number), and download signed print-ready artwork files.
- **Async POD Vendor Connector (if outsourcing e.g. Qikink / Printrove / Printful / Gelato):** Submit fulfillment jobs asynchronously only after `paymentStatus === 'success'`, persist vendor job IDs/errors, and ingest vendor webhooks to advance order status and AWB tracking.

---

## 4. Decisions Needed Before Implementation

1. **Storage Provider:** S3 / Cloudflare R2 vs. Cloudinary?
2. **POD Fulfillment Model:** In-house printing (`pod_blank` on shared blank inventory) vs. 3rd-party API drop-shipper (`pod_vendor`), or hybrid?
3. **POD Payment & Refund Policy:** Disable COD completely for customized orders or allow partial advance? Wallet vs. Razorpay source refunds for cancellations/defects?
4. **Customization Scope for v1:** Name + Number typography only, or full customer image/SVG artwork upload?
5. **Shipping & GST Rules:** Flat/threshold delivery fees and GST slab configuration (e.g., 5% / 12% apparel rules)?
