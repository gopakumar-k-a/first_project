# Spec 07: Coupons — Implementation Report

- **Spec:** [docs/migration/specs/07-coupons.md](../migration/specs/07-coupons.md)
- **Branch:** `spec/07-coupons` (base: `main`)
- **Pull Request:** [#8](https://github.com/gopakumar-k-a/my-shop/pull/8)
- **Merged Commit:** `d047f5b` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49572506587`, `2m22s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/coupons.ts` with `COUPON_TYPES`, `COUPON_ADMIN_STATUSES`, `adminCouponCreateSchema`, `adminCouponUpdateSchema`, `adminCouponStatusSchema`, `adminCouponListQuerySchema`, `couponIdParamsSchema`, `EligibleCoupon`, `AdminCoupon`, and `computeCouponDiscount()` (including percentage floor rounding and optional `maxDiscount` cap).
- Extended `ErrorCode` in `packages/shared/src/errors.ts` with `COUPON_NOT_FOUND`, `COUPON_INACTIVE`, `COUPON_LIMIT_REACHED`, `COUPON_MIN_PURCHASE`, `COUPON_UNAVAILABLE`, and `COUPON_CODE_TAKEN`.

### `apps/api`
- Created `apps/api/src/modules/coupons/coupons.service.ts` (`listEligibleForCart`, `quoteCouponForUser`, `consumeCouponAtomically`, `adminListCoupons`, `adminCreateCoupon`, `adminUpdateCoupon`, `adminSetCouponStatus`).
- Implemented case-insensitive uppercase code normalization, single-use enforcement (`users: { $nin: [userId, userObjId] }`), atomic `$inc: { limit: -1 }` / `$push: { users }` claim with `409 COUPON_UNAVAILABLE`, and full Zod create/update validations (`percentage <= 90`, `flat` `minimumPurchase >= value`, future expiry on creation).
- Mounted `GET /api/v1/checkout/coupons` (`requireUser`) and `/api/v1/admin/coupons` CRUD + status routes (`requireUser` + `requireAdmin`) in `apps/api/src/routes/admin.ts` and `apps/api/src/app.ts`.

### `apps/web`
- Added `requireServerAdmin()` in `apps/web/src/lib/auth.ts`.
- Created `/admin/coupons` (`apps/web/src/app/admin/coupons/page.tsx`, `apps/web/src/components/admin/AdminCouponsView.tsx`) with status filter tabs (`All`, `Active`, `Inactive`, `Expired`), create/edit coupon form with client Zod validation, and enable/disable toggle.

## Acceptance Criteria & Verification

- [x] `save10` matches `SAVE10` — `apps/api/src/modules/coupons/coupons.test.ts`
- [x] Expired, inactive, exhausted, or already-used coupons rejected at quote and checkout consumption — `apps/api/src/modules/coupons/coupons.test.ts`
- [x] Concurrent `limit: 1` claim succeeds once and rejects the loser with `409 COUPON_UNAVAILABLE` — `apps/api/src/modules/coupons/coupons.test.ts`
- [x] 10% on ₹1,999 = ₹199; with `maxDiscount: 150` = ₹150 — `packages/shared/src/index.test.ts` & `apps/api/src/modules/coupons/coupons.test.ts`
- [x] ₹500 flat coupon rejected for ₹400 cart (`COUPON_MIN_PURCHASE`) — `apps/api/src/modules/coupons/coupons.test.ts`
- [x] `/admin/coupons` guards and CRUD/filter/toggle flows — `apps/web/e2e/coupons.spec.ts` (passed in CI run `49572506587`, 17 Playwright tests passing)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 5 tests; `@my-shop/api`: 13 files / 49 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49572506587`, 17 passed)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `CPN-D1`..`CPN-D8`.
- **Defaults used (`CPN-D8`):** Consumed coupon use is not restored automatically on cancellation/refund.
- **Checkout coupon selector UI:** Deferred to `/checkout` in Spec 08 (`checkout-payments`).
