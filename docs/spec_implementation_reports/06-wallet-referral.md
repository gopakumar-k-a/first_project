# Spec 06: Wallet and referral — Implementation Report

- **Spec:** [docs/migration/specs/06-wallet-referral.md](../migration/specs/06-wallet-referral.md)
- **Branch:** `spec/06-wallet-referral` (base: `main`)
- **Pull Request:** [#7](https://github.com/gopakumar-k-a/my-shop/pull/7)
- **Merged Date:** 2026-12-15
- **CI Status:** Passed (`ci`, run `49567573334`, `9m0s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/wallet.ts` with `WALLET_REASONS`, `walletQuerySchema`, `WalletReason`, `WalletHistoryItem`, `WalletResponse`, and `ReferralSummaryResponse`.

### `apps/api`
- Extended `walletService` (`apps/api/src/modules/wallet/wallet.service.ts`) with `getWallet(userId, page, limit)` (lazy upsert creation if missing, newest-first sorting, 20/page pagination, `orderCode` lookup from `OrderModel`) and `getReferralSummary(userId)` (`code`, `rewardsEarned`, `referredCount`), alongside existing atomic `credit` / `debit` / `ensureWallet`.
- Added `wallet.controller.ts` and `wallet.routes.ts` mounted under `/api/v1/me` (`GET /api/v1/me/wallet`, `GET /api/v1/me/referral`, guarded by `requireUser`).

### `apps/web`
- Added `/account/wallet` (`apps/web/src/app/(account)/account/wallet/page.tsx`) showing wallet balance, newest-first transaction history table with reason-aware descriptions (`Refund for ORD...`, `Referral reward`, `Signup bonus`, and `Credit`/`Debit` fallback for legacy entries), and pagination.
- Updated `AccountNav.tsx` with a `Wallet` tab and updated `AccountOverview.tsx` + `/account/page.tsx` to show referral stats (`referredCount`, `rewardsEarned`) and copy/share buttons.
- Fixed Next.js client router prefetch caching of unauthenticated 307 redirects on protected `Header` links (`/account`, `/wishlist`, `/cart`) with `prefetch={false}` and full navigation on login/register/logout.

## Acceptance Criteria & Verification

- [x] Two concurrent debits exceeding balance: one succeeds, one fails, balance never negative — `apps/api/src/modules/wallet/wallet.test.ts` (`handles concurrent debits atomically so balance never goes negative`)
- [x] Negative or fractional amount rejected by `walletService` — `apps/api/src/modules/wallet/wallet.test.ts` (`rejects negative, zero, and fractional amounts in walletService`)
- [x] Registration with valid referral code credits referrer +50 (`referral_reward`) and new user 100 (`signup_bonus`) atomically — `apps/api/src/modules/wallet/wallet.test.ts` (`applies referral rewards transactionally or rolls back completely on failure`)
- [x] After 20 rewards a referrer gets no more — `apps/api/src/modules/auth/auth.test.ts` (`applies referral rewards transactionally and stops rewarding referrer after cap`)
- [x] Wallet history is newest first and paged — `apps/api/src/modules/wallet/wallet.test.ts` (`returns wallet balance lazily, newest-first history paged at 20, and orderCode`)
- [x] Sum of credits minus debits equals balance — `assertWalletConsistent` helper in `apps/api/src/modules/wallet/wallet.test.ts`
- [x] Web `/account/wallet` and `/account` referral UI — `apps/web/e2e/wallet.spec.ts` (passed in CI run `49567573334`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 4 tests; `@my-shop/api`: 12 files / 45 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49567573334`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `WAL-D1`, `WAL-D2`, `WAL-D3`, `WAL-D4`, `WAL-D6`, `WAL-D7`, `REF-D1`.
- **Defaults used (`REF-D1`):** ₹50 referrer / ₹100 new user at sign-up, capped at 20 rewards per referrer.
- **Deferred to Specs 08 & 09:** Checkout wallet quote (`WAL-D6` / Spec 08) and order refund calculations (`WAL-D5` / Spec 09).
