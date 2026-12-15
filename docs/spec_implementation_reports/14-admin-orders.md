# Spec 14: Admin Orders — Implementation Report

- **Spec:** [docs/migration/specs/14-admin-orders.md](../migration/specs/14-admin-orders.md)
- **Branch:** `spec/14-admin-orders` (base: `main`)
- **Pull Request:** [#15](https://github.com/gopakumar-k-a/my-shop/pull/15)
- **Merged Commit:** `dda8593` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49611445895`, `3m2s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/adminOrders.ts` with `ADMIN_ORDERS_PAGE_SIZE = 20`, `ADMIN_TARGET_ORDER_STATUSES`, `adminOrderListQuerySchema`, `adminOrderStatusUpdateSchema`, `AdminOrderSummary`, and `AdminOrderDetail`.
- Extended `ErrorCode` with `PAYMENT_PENDING` and `OrderStatusHistoryItem` with optional `byUserId` / `byUserName`.

### `apps/api`
- Added optional `byUserId` (`ref: 'user'`) on `statusHistory` in `apps/api/src/models/order.model.ts` (`AORD-D4`).
- Built `apps/api/src/modules/admin/admin.orders.service.ts`, controller, and router (`GET /api/v1/admin/orders`, `GET /api/v1/admin/orders/:id`, `POST /api/v1/admin/orders/:id/status`) mounted under `/api/v1/admin/orders`:
  - Strict forward-only transition map (`pending -> processing/cancelled`, `processing -> shipped/cancelled`, `shipped -> delivered/cancelled`), blocking unpaid Razorpay orders with `409 PAYMENT_PENDING` (`AORD-D2`).
  - Transactional cancellation reusing `computeOrderRefundAmount()` (`AORD-D1`, `AORD-D3`), size-level restock, atomic single-credit wallet refund, and double-cancel prevention.
  - COD delivery automatically sets `paymentStatus: 'success'` while Razorpay payments remain untouched by status updates (`AORD-D2`).
  - Search by order code / customer email / phone plus status, method, payment status, IST date range, and `?customer=` filters (`AORD-D5`, `AORD-D7`), plus non-blocking status emails (`shipped`, `delivered`, `cancelled`, `AORD-D6`).

### `apps/web`
- Built `/admin/orders` (`AdminOrdersView.tsx`) with search, filters, `?customer=` filter badge, and 20/page pagination.
- Built `/admin/orders/[id]` (`AdminOrderDetailView.tsx`) showing allowed next-status buttons, refund confirmation dialog on cancel, customer card link, Razorpay IDs, and admin-attributed status timeline.

## Acceptance Criteria & Verification

- [x] `delivered -> pending`/`processing` returns `409 INVALID_TRANSITION` — `apps/api/src/modules/admin/admin.orders.test.ts`
- [x] Cancelling the same order twice refunds and restocks once (second returns `409 INVALID_TRANSITION`) — `admin.orders.test.ts`
- [x] Unpaid Razorpay order refused with `409 PAYMENT_PENDING` on move to `processing`; cancelling refunds only wallet part — `admin.orders.test.ts`
- [x] Delivering a COD order sets `paymentStatus: 'success'` — `admin.orders.test.ts`
- [x] Every admin change records `by: 'admin'`, `byUserId`, and resolved `byUserName` in `statusHistory` — `admin.orders.test.ts`
- [x] `status=shipped&paymentMethod=cod` returns only matching orders — `admin.orders.test.ts`
- [x] `/admin/orders` and `/admin/orders/[id]` Playwright suite — `apps/web/e2e/adminOrders.spec.ts` (passed in CI run `49611445895`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 20 files / 67 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49611445895`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `AORD-D1`..`AORD-D7`.
- **Advancing immediately to Spec 15 (`15-admin-users`).**
