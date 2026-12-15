# Spec 15: Admin Users — Implementation Report

- **Spec:** [docs/migration/specs/15-admin-users.md](../migration/specs/15-admin-users.md)
- **Branch:** `spec/15-admin-users` (base: `main`)
- **Pull Request:** [#16](https://github.com/gopakumar-k-a/my-shop/pull/16)
- **Merged Commit:** `cbe63a3` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49614191045`, `3m2s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/adminUsers.ts` with `ADMIN_USERS_PAGE_SIZE = 20`, `adminUserListQuerySchema`, `adminUserStatusUpdateSchema`, `AdminUserSummary`, and `AdminUserDetail`.
- Added `ErrorCode.CANNOT_BLOCK_ADMIN` in `packages/shared/src/errors.ts`.

### `apps/api`
- Implemented `apps/api/src/modules/admin/admin.users.service.ts`, controller, and router (`GET /api/v1/admin/users`, `GET /api/v1/admin/users/:id`, `PATCH /api/v1/admin/users/:id/status`) mounted under `/api/v1/admin/users`:
  - Customer-only scoping (`{ isAdmin: false }`) for list, search (name/email/phone), total count, and detail endpoints (`AUSR-D1`).
  - Customer detail aggregating addresses, wallet balance, referral stats, `orderCount`, `totalSpent` (excluding cancelled/failed), `openOrderCount`, and recent orders (`AUSR-D3`).
  - Block/unblock handler that increments `tokenVersion` atomically when blocking so existing sessions invalidate immediately, while rejecting attempts to block admin accounts with `409 CANNOT_BLOCK_ADMIN` (`AUSR-D2`).

### `apps/web`
- Built `/admin/users` (`AdminUsersView.tsx`) with search, active/blocked status filter, matching total count, 20/page pagination, and inline confirmation dialog on Block.
- Built `/admin/users/[id]` (`AdminUserDetailView.tsx`) showing customer identity, wallet & referral summary, addresses, recent orders with link to filtered `/admin/orders?customer=<id>`, and Block/Unblock controls.

## Acceptance Criteria & Verification

- [x] Customer-only list (`isAdmin: false`) with matching `total` count and zero admin accounts returned — `apps/api/src/modules/admin/admin.users.test.ts`
- [x] Blocking increments `tokenVersion` so existing customer JWTs immediately receive `401` on `/api/v1/auth/me` and future logins return `403` — `admin.users.test.ts`
- [x] Unblocking restores login access — `admin.users.test.ts`
- [x] Attempting to block an admin (or self) fails with `409 CANNOT_BLOCK_ADMIN` and leaves target unblocked — `admin.users.test.ts`
- [x] `/admin/users` and `/admin/users/[id]` Playwright suite — `apps/web/e2e/adminUsers.spec.ts` (passed in CI run `49614191045`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 21 files / 68 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49614191045`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `AUSR-D1`..`AUSR-D3`.
- **Advancing immediately to Spec 16 (`16-admin-banners`).**
