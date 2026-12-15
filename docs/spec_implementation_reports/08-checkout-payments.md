# Spec 08: Checkout and payments — Implementation Report

- **Spec:** [docs/migration/specs/08-checkout-payments.md](../migration/specs/08-checkout-payments.md)
- **Branch:** `spec/08-checkout-payments` (base: `main`)
- **Pull Request:** [#9](https://github.com/gopakumar-k-a/my-shop/pull/9)
- **Merged Commit:** `09833be` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49576610508`, `3m18s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/checkout.ts` with `CHECKOUT_PAYMENT_CHOICES`, strict `.strict()` Zod schemas (`checkoutQuoteSchema`, `placeOrderSchema`, `verifyRazorpaySchema`, `checkoutOrderIdParamsSchema`) rejecting client-supplied amount fields (`moneyFromWallet`, `amountPaid`, `totalAmount`), and checkout/order snapshot DTOs.
- Extended `ErrorCode` in `packages/shared/src/errors.ts` with `ADDRESS_REQUIRED`, `CART_EMPTY`, `INSUFFICIENT_WALLET_BALANCE`, `PAYMENT_VERIFICATION_FAILED`, `COD_LIMIT_EXCEEDED`, `ORDER_EXPIRED`, and `PAYMENT_ALREADY_COMPLETED`.

### `apps/api`
- Added optional `COD_MAX_AMOUNT` env config (`apps/api/src/config/env.ts`, `PAY-D12`, off by default) and sparse unique index on `orderId` + sparse index on `razorId` in `apps/api/src/models/order.model.ts` (`ORD-D5`).
- Created `apps/api/src/db/transaction.ts` (`runInTransaction`) providing full MongoDB multi-document ACID transactions on replica sets (`MongoMemoryReplSet`, Atlas) with automatic fallback on standalone topologies (such as CI `mongo:7`).
- Built `apps/api/src/modules/checkout/razorpay.client.ts` using native `fetch` against Razorpay Orders/Payments APIs plus timing-safe HMAC-SHA256 verification (`razorpay_order_id|razorpay_payment_id` and webhook `X-Razorpay-Signature`).
- Built `apps/api/src/modules/checkout/checkout.service.ts`, controller, and routes:
  - `POST /api/v1/checkout/quote` (read-only quote calculation)
  - `POST /api/v1/orders` (`ORDxxxxxx`, conditional stock `$inc`, atomic coupon reservation, atomic wallet debit, cart clearing, `PRICE_CHANGED` guard, compensating rollback on gateway initialization error, confirmation email)
  - `GET /api/v1/orders/:id`
  - `POST /api/v1/orders/:id/payment/retry`
  - `POST /api/v1/payments/razorpay/verify` and raw-body `POST /api/v1/payments/razorpay/webhook` (idempotent atomic `pending -> success` transition with one `statusHistory` entry)
  - `expireUnpaidRazorpayOrders()` scheduled every 5 minutes in `apps/api/src/server.ts` (handles 30-minute pending Razorpay expiry with gateway capture reconciliation vs cancel + restock + wallet refund).

### `apps/web`
- Created `/checkout` (`apps/web/src/app/checkout/page.tsx`, `apps/web/src/components/checkout/CheckoutView.tsx`) reusing `AddressForm`, live quote updates on coupon/wallet changes, hiding COD/Razorpay radios when wallet covers 100%, dynamically loading `checkout.js` only on checkout/order retry, and handling failure retry UI (`PAY-D10`).
- Created `/orders/[id]` (`apps/web/src/app/orders/[id]/page.tsx`, `apps/web/src/components/orders/OrderDetailView.tsx`) with `?placed=1` confirmation banner, payment summary, delivery address, items, and retry payment button.

## Acceptance Criteria & Verification

- [x] COD ₹1,500 subtotal → `amountPaid 1500`, `paymentStatus pending`, stock decremented, cart emptied — `apps/api/src/modules/checkout/checkout.test.ts`
- [x] Wallet covers everything (2,000 balance / 1,500 subtotal) → `paymentMethod wallet`, balance 500, single debit with `orderId` — `apps/api/src/modules/checkout/checkout.test.ts`
- [x] Wallet + 10% coupon + Razorpay (1,050 payable) → Razorpay `/v1/orders` called at HTTP boundary for 105,000 paise — `apps/api/src/modules/checkout/checkout.test.ts`
- [x] Tampering (`moneyFromWallet: -5000` / extra fields) rejected with 400 `VALIDATION_ERROR` — `packages/shared/src/index.test.ts` & `checkout.test.ts`
- [x] Invalid Razorpay signature/webhook rejected with 400 leaving order pending; simultaneous verify + webhook mark order paid once with one `statusHistory` entry — `checkout.test.ts`
- [x] Concurrent `stock: 1` race allows exactly one buyer and returns `409 OUT_OF_STOCK` with loser wallet and coupon untouched — `checkout.test.ts`
- [x] Unpaid Razorpay retry & 30-minute expiry sweep restocking and refunding wallet — `checkout.test.ts`
- [x] Web `/checkout` and `/orders/[id]?placed=1` E2E flow — `apps/web/e2e/checkout.spec.ts` (passed in CI run `49576610508`, 19 Playwright tests passing)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 14 files / 56 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49576610508`, 19 passed)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `PAY-D1`..`PAY-D12`, `ORD-D5`.
- **Defaults used (`PAY-D12`):** `COD_MAX_AMOUNT` optional and off by default unless set in env.
- **Follow-ups for Spec 09 (`09-orders`):** Orders list `/orders`, `/orders/[id]` full customer cancel/return/review/timeline actions, `/orders/[id]/invoice`, and legacy URL redirects.
