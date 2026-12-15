# Spec 11: Content & Contact — Implementation Report

- **Spec:** [docs/migration/specs/11-content-contact.md](../migration/specs/11-content-contact.md)
- **Branch:** `spec/11-content-contact` (base: `main`)
- **Pull Request:** [#12](https://github.com/gopakumar-k-a/my-shop/pull/12)
- **Merged Commit:** `9359c3a` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49584710210`, `3m9s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/content.ts` with `contentBannerQuerySchema`, `contactSchema` (strict Zod validation for name 2–80, email, subject 3–120, message 10–2,000, and `website` honeypot), `sanitizeBannerTargetUrl()` (allowing only relative `/...` paths or `https://` URLs), and DTOs.
- Extended `HomeCatalogResponse` in `packages/shared/src/catalog.ts` with `home1Slides?: CatalogBanner[]` and added `ErrorCode.MAIL_FAILED`.

### `apps/api`
- Created `apps/api/src/modules/content/banners.helper.ts` (`queryLiveBanners`) filtering by `isActive` and `startDate`/`endDate` windows (`CNT-D1`), sorting by latest `startDate` then creation ID (`CNT-D2`), selecting up to 3 slides for `home1` and 1 per slot otherwise, and sanitizing `targetUrl`.
- Built `apps/api/src/modules/content/content.service.ts`, controller, and routes (`GET /api/v1/content/banners?slot=...` and `POST /api/v1/contact` with 5/hr/IP rate limiting, silent 202 honeypot ignore, HTML-escaped email body + plain text + `replyTo`, and awaited delivery throwing `502 MAIL_FAILED` on error `CNT-D3`–`CNT-D6`).
- Updated `catalog.service.ts` `getHomeCatalog()` to reuse `queryLiveBanners()`.

### `apps/web`
- Added `HomeHeroCarousel.tsx` on `/` (`app/page.tsx`) supporting multi-slide `home1` carousels and clean empty fallback.
- Created `/about` (`apps/web/src/app/about/page.tsx`) rendering the live `about` banner and concise brand copy (`CNT-D7`).
- Created `/contact` (`apps/web/src/app/contact/page.tsx`, `ContactForm.tsx`) with inline validation, hidden honeypot input, success confirmation, and persistent form state + `"Try again"` button on error.
- Added `Account` link (`prefetch={false}`) to `Footer.tsx`.

## Acceptance Criteria & Verification

- [x] Expired (`endDate` yesterday) and scheduled (`startDate` tomorrow) banners hidden; newer banner wins per slot; `javascript:` URLs stripped — `apps/api/src/modules/content/content.test.ts`
- [x] Contact message containing `<b>hi</b>` escaped to `&lt;b&gt;hi&lt;/b&gt;` in HTML while preserving plain text and `replyTo` — `content.test.ts`
- [x] Mailer failure returns `502 MAIL_FAILED` — `content.test.ts`
- [x] Honeypot returns `202` without sending email; 6th request from one IP returns `429 RATE_LIMITED` — `content.test.ts`
- [x] `/about`, `/contact`, and footer links render cleanly and submit form — `apps/web/e2e/content.spec.ts` (passed in CI run `49584710210`, 25 Playwright tests passing)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 17 files / 63 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49584710210`, 25 passed)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `CNT-D1`..`CNT-D7`.
- **Phase 4 Complete!** Proceeding to Phase 5 (`12-admin-auth-dashboard` through `16-admin-banners`).
