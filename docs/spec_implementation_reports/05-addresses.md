# Spec 05: Addresses — Implementation Report

- **Spec:** [docs/migration/specs/05-addresses.md](../migration/specs/05-addresses.md)
- **Branch:** `spec/05-addresses` (base: `main`)
- **Pull Request:** [#6](https://github.com/gopakumar-k-a/my-shop/pull/6)
- **Merged Date:** 2026-12-15
- **CI Status:** Passed (`ci`, run `49562427190`, `2m31s`)
- **Milestone:** Phase 2 (Customer core: specs 01–05) complete.

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/addresses.ts` with `MAX_ADDRESSES_PER_USER = 10`, `addressInputSchema`, `addressUpdateSchema`, `addressParamsSchema`, and `Address` type (validating 10-digit Indian mobile numbers, 6-digit pincodes not starting with `0`, `INDIAN_STATES`, and optional `altPhone` / `landMark`).

### `apps/api`
- Added `addresses.service.ts`, `addresses.controller.ts`, and `addresses.routes.ts` mounted under `/api/v1/me/addresses` (guarded by `requireUser`):
  - `GET /api/v1/me/addresses`: returns user's addresses sorted default-first (`Cache-Control: no-store`).
  - `POST /api/v1/me/addresses`: enforces max 10 addresses (`409 ADDRESS_LIMIT`), sets first address as default, converts phone/pincode to Numbers for legacy compatibility.
  - `PATCH /api/v1/me/addresses/:id`: updates by subdocument `_id` scoped to `req.user.id` (`404` for other users' address ids).
  - `DELETE /api/v1/me/addresses/:id`: removes by `_id` and promotes oldest remaining address to default if deleted address was default.
  - `POST /api/v1/me/addresses/:id/default`: marks chosen address as default.

### `apps/web`
- Added reusable `AddressForm` component (`apps/web/src/components/addresses/AddressForm.tsx`) for `/account/addresses` and upcoming Spec 08 checkout dialog.
- Added `/account/addresses` (`AddressesView`) with add, inline edit, delete confirmation, and "Set as default" controls, plus `"Addresses"` tab in `AccountNav`.

## Acceptance Criteria & Verification

- [x] No address endpoint accepts a user id; another user's address id returns 404 — `apps/api/src/modules/addresses/addresses.test.ts` (`scopes addresses strictly to authenticated user and returns 404 for another user address`)
- [x] Missing `altPhone` or `landMark` is accepted; a 5-digit pincode returns a field error — `apps/api/src/modules/addresses/addresses.test.ts` (`accepts optional altPhone/landMark and rejects invalid 5-digit pincode`) & `apps/web/e2e/addresses.spec.ts`
- [x] Deleting the default address makes another one the default — `apps/api/src/modules/addresses/addresses.test.ts` (`promotes oldest remaining address on default deletion and enforces limit of 10`)
- [x] The 11th address returns 409 `ADDRESS_LIMIT` — `apps/api/src/modules/addresses/addresses.test.ts` (`promotes oldest remaining address on default deletion and enforces limit of 10`)
- [x] Editing an address after an order was placed doesn't change the order's address — `apps/api/src/modules/addresses/addresses.test.ts` (`editing an address after an order was placed does not change the order snapshot`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 4 tests; `@my-shop/api`: 11 files / 41 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49562427190`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `ADDR-D1` through `ADDR-D7`.
- **Defaults used:** None.
- **Deferred to Spec 08:** Checkout address selection dialog reusing `AddressForm`.
