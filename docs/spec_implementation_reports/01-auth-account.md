# Spec 01: Auth and account — Implementation Report

- **Spec:** [docs/migration/specs/01-auth-account.md](../migration/specs/01-auth-account.md)
- **Branch:** `spec/01-auth-account` (base: `main`)
- **Pull Request:** [#2](https://github.com/gopakumar-k-a/my-shop/pull/2)
- **Merged Date:** 2026-12-15
- **CI Status:** Passed (`ci`, run `49555142103`, `2m38s`)

## What Was Implemented

### `packages/shared`
- Added `ErrorCode.INVALID_CREDENTIALS` and `ErrorCode.REFERRAL_NOT_FOUND` in `packages/shared/src/errors.ts`.
- Added `packages/shared/src/auth.ts` with Zod validation schemas (`registerStartSchema`, `registerVerifySchema`, `otpResendSchema`, `loginSchema`, `forgotPasswordSchema`, `forgotPasswordVerifySchema`, `resetPasswordSchema`, `updateProfileSchema`, `changePasswordSchema`), `splitFullName()`, and response/user TypeScript interfaces.

### `apps/api`
- Added Mongoose models `OtpChallengeModel` (`otp_challenges` with 10-minute TTL index) and `ResetTokenModel` (`reset_tokens` with 15-minute TTL index and unique `tokenHash`).
- Added `walletService` (`ensureWallet`, `credit`, `debit`) in `apps/api/src/modules/wallet/wallet.service.ts` and `referralService` + `generateUniqueReferralCode` in `apps/api/src/modules/auth/referral.service.ts`.
- Added `auth.service.ts`, `auth.controller.ts`, and `auth.routes.ts` mounted under `/api/v1/auth` and `/api/v1/me`:
  - `POST /api/v1/auth/register/start`
  - `POST /api/v1/auth/register/verify` (transactional user + wallet + referral creation)
  - `POST /api/v1/auth/otp/resend` (30s cooldown, 5/hr cap)
  - `POST /api/v1/auth/login` (unified customer + admin login)
  - `POST /api/v1/auth/logout`
  - `GET /api/v1/auth/me`
  - `POST /api/v1/auth/password/forgot`
  - `POST /api/v1/auth/password/verify`
  - `POST /api/v1/auth/password/reset` (single-use reset token, increments `tokenVersion`)
  - `PATCH /api/v1/me` (uses token user id only; enforces phone uniqueness)
  - `POST /api/v1/me/password` (verifies current password, increments `tokenVersion`, rotates cookie)
- Added route-level rate limiters per IP and per email on login, OTP, and password-reset endpoints.

### `apps/web`
- Added `/login` (`LoginForm` with `?next=` support), `/register` (`RegisterForm` with inline OTP step & 30s resend countdown), `/forgot-password` (`ForgotPasswordForm` 3-step flow).
- Added `/account` (`AccountOverview` with profile inline edit, referral code copy, sign out) and `/account/security` (`SecurityForm` change password), both server-guarded via `requireServerUser()`.
- Added legacy redirects in `next.config.ts`: `/user-dashboard` → `/account`, `/otp` → `/register`.

## Acceptance Criteria & Verification

- [x] Registering with a new email and phone sends one email; correct code creates user, wallet, and logs user in — `apps/api/src/modules/auth/auth.test.ts` (`registers a user with OTP, creates a wallet, logs in, and sets session cookie`)
- [x] Wrong code 5 times locks the challenge; code older than 10 minutes is rejected — `apps/api/src/modules/auth/auth.test.ts` (`locks OTP challenge after 5 wrong codes and rejects expired codes`)
- [x] Registering with `Test@Example.com` when `test@example.com` exists returns `EMAIL_TAKEN` — `apps/api/src/modules/auth/auth.test.ts` (`rejects duplicate case-insensitive email, duplicate phone, and unknown referral code`)
- [x] Unknown referral code returns a field error and nothing is created — `apps/api/src/modules/auth/auth.test.ts` (`rejects duplicate case-insensitive email, duplicate phone, and unknown referral code`)
- [x] Login with wrong password and login with unknown email return the same response — `apps/api/src/modules/auth/auth.test.ts` (`returns identical error for wrong password and unknown email, handles blocked users & admins, and logs out`)
- [x] Blocked user gets `ACCOUNT_BLOCKED` on login and existing session gets 403 on next request — `apps/api/src/modules/auth/auth.test.ts` (`returns identical error for wrong password and unknown email, handles blocked users & admins, and logs out`)
- [x] `POST /auth/password/reset` without a valid reset token returns 401 even right after a code was sent — `apps/api/src/modules/auth/auth.test.ts` (`requires verified resetToken for password reset (AUTH-D1) and invalidates old cookies`)
- [x] After a password reset, a cookie issued before the reset gets 401 — `apps/api/src/modules/auth/auth.test.ts` (`requires verified resetToken for password reset (AUTH-D1) and invalidates old cookies`)
- [x] `PATCH /me` changes only the logged-in user with no way to pass another user's id — `apps/api/src/modules/auth/auth.test.ts` (`updates only the authenticated user profile and enforces phone uniqueness (AUTH-D2, AUTH-D6)`)
- [x] Taking a phone number belonging to another user returns `PHONE_TAKEN` — `apps/api/src/modules/auth/auth.test.ts` (`updates only the authenticated user profile and enforces phone uniqueness (AUTH-D2, AUTH-D6)`)
- [x] Login, OTP and forgot-password endpoints return 429 after the rate limit — `apps/api/src/modules/auth/auth.test.ts` (`returns 429 RATE_LIMITED on login, OTP, and forgot-password endpoints after limit`)
- [x] Web auth pages, validation, and legacy URL redirects — `apps/web/e2e/auth.spec.ts` (passed in CI Playwright run `49555142103`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 3 tests; `@my-shop/api`: 7 files / 25 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`4 passed`: `smoke.spec.ts` + `auth.spec.ts`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `AUTH-D1` through `AUTH-D11`.
- **Defaults used (`REF-D1`):** Referral rewards default to ₹50 (referrer) and ₹100 (new user) at sign-up, capped at 20 rewards per referrer (`REFERRAL_REFERRER_REWARD`, `REFERRAL_REFEREE_REWARD`, `REFERRAL_MAX_REWARDS`).
- **Deferred to Spec 06:** Customer wallet history/referral endpoints (`GET /api/v1/me/wallet`, `GET /api/v1/me/referral`) and `/account/wallet` page.
