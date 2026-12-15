# Spec 09: Orders (customer side) — Implementation Report

- **Spec:** [docs/migration/specs/09-orders.md](../migration/specs/09-orders.md)
- **Branch:** `spec/09-orders` (base: `main`)
- **Pull Request:** [#10](https://github.com/gopakumar-k-a/my-shop/pull/10)
- **Merged Commit:** `a1df8a1` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49579322964`, `2m57s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/orders.ts` with `ORDERS_PAGE_SIZE = 10`, `orderListQuerySchema`, `orderLookupParamsSchema`, `cancelOrderSchema`, `returnOrderSchema`, `OrderSummary`, `OrderDetailItem`, `OrderRefundInfo`, `OrderActions`, and `OrderDetail`.
- Extended `ErrorCode` in `packages/shared/src/errors.ts` with `ORDER_NOT_CANCELLABLE`, `ORDER_NOT_RETURNABLE`, and `RETURN_WINDOW_CLOSED`.

### `apps/api`
- Added `RETURN_WINDOW_DAYS` env config defaulting to `7` (`ORD-D4`) in `apps/api/src/config/env.ts`.
- Created `apps/api/src/modules/orders/orders.service.ts`, controller, and router (`GET /api/v1/orders`, `GET /api/v1/orders/:id`, `POST /api/v1/orders/:id/cancel`, `POST /api/v1/orders/:id/return`) scoped strictly to `req.user.id`, accepting Mongo ObjectId or `ORD...` codes, preserving immutable `unitPrice` snapshots (`ORD-D7`), computing exact paid refunds (`moneyFromWallet + paidOnline + paidOnDelivery`) and transactional size-level restocks (`ORD-D1`, `ORD-D2`, `ORD-D3`, `ORD-D6`), enforcing `RETURN_WINDOW_DAYS` (`ORD-D4`), and keeping coupons consumed (`CPN-D8`).

### `apps/web`
- Created `/orders` (`apps/web/src/app/orders/page.tsx`) with 10/page pagination, status/payment badges, first-item image thumbnails, and empty state.
- Extended `/orders/[id]` (`OrderDetailView.tsx`) with status timeline (`ORD-D9`), "Write a review" links on delivered items (`canReview`), refund card, and interactive Cancel (showing coupon non-restoration notice) & Return (5–500 character reason) dialogs.
- Created print-friendly `/orders/[id]/invoice` (`apps/web/src/app/orders/[id]/invoice/page.tsx` + `PrintInvoiceButton.tsx`).
- Added `Orders` tab link in `AccountNav.tsx` and legacy query redirects (`/user-dashboard?goto=user orders` → `/orders`, `/order-details?_id=...` → `/orders/:id`) in `next.config.ts`.

## Acceptance Criteria & Verification

- [x] Another user's order ID returns 404 on view, cancel, and return — `apps/api/src/modules/orders/orders.test.ts`
- [x] Double cancel (concurrent & sequential): second returns 409 `ORDER_NOT_CANCELLABLE` and wallet credited once — `orders.test.ts`
- [x] Pending Razorpay (subtotal 1,500, coupon 150, wallet 300) cancelled before payment → refund 300 — `orders.test.ts`
- [x] Paid Razorpay cancelled → refund 1,350 (not 1,500) — `orders.test.ts`
- [x] Processing COD with wallet 200 cancelled → refund 200 — `orders.test.ts`
- [x] Delivered COD (paid 800, no wallet) returned within 7 days → refund 800; after 7 days → `RETURN_WINDOW_CLOSED` — `orders.test.ts`
- [x] Cancel and return restock exact per-size quantities, and order detail shows original `unitPrice` even after product price edits — `orders.test.ts`
- [x] Web `/orders`, `/orders/[id]`, `/orders/[id]/invoice`, and cancel flow — `apps/web/e2e/orders.spec.ts` (passed in CI run `49579322964`, 21 Playwright tests passing)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 15 files / 59 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49579322964`, 21 passed)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `ORD-D1`..`ORD-D10`.
- **Defaults used (`ORD-D4`):** Instant returns within `RETURN_WINDOW_DAYS` (default `7` days).
- **Phase 3 Complete!** Proceeding to Phase 4 (`10-reviews`).
