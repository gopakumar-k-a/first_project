# Spec 16: Admin Banners — Implementation Report

- **Spec:** [docs/migration/specs/16-admin-banners.md](../migration/specs/16-admin-banners.md)
- **Branch:** `spec/16-admin-banners` (base: `main`)
- **Pull Request:** [#17](https://github.com/gopakumar-k-a/my-shop/pull/17)
- **Merged Commit:** `eb40135` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49616870635`, `3m47s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/adminBanners.ts` with `BANNER_LIVE_STATUSES`, `BANNER_SLOT_LABELS`, `isValidBannerTargetUrl`, `normalizeBannerDateInput`, `adminBannerListQuerySchema`, `adminBannerCreateSchema`, `adminBannerUpdateSchema`, `adminBannerStatusUpdateSchema`, `AdminBannerItem`, and `AdminBannerListResponse`.
- Added `ErrorCode.IMAGE_REQUIRED` in `packages/shared/src/errors.ts`.

### `apps/api`
- Implemented `apps/api/src/modules/admin/admin.banners.service.ts`, controller, and router (`GET /api/v1/admin/banners`, `GET /api/v1/admin/banners/:id`, `POST /api/v1/admin/banners`, `PATCH /api/v1/admin/banners/:id`, `PATCH /api/v1/admin/banners/:id/status`, `DELETE /api/v1/admin/banners/:id`) mounted under `/api/v1/admin/banners`:
  - Syncs both `slot` and legacy `name` identically on creation and slot updates (`ABAN-D1`), allowing slot reassignment during edit.
  - Enforces immediate `400 IMAGE_REQUIRED` when `imageFileName` is omitted (`ABAN-D2`, zero artificial delay `ABAN-D3`).
  - Validates target URLs (relative `/...` or `https://` only, rejecting `javascript:` payloads) and merged `endDate >= startDate` bounds (`ABAN-D6`).
  - Computes `liveStatus` (`live`, `scheduled`, `expired`, `disabled`) and reports `multiLiveSlots` when more than one live banner is active in a slot (`ABAN-D7`).
  - Deletes previous stored WebP files when replacing an image or deleting a banner (`ABAN-D5`), and triggers Next.js storefront revalidation (`tags: ['home']`, `paths: ['/', '/about']`) on every write.

### `apps/web`
- Installed `react-easy-crop` and built `BannerCropper.tsx` to crop uploads cleanly to each slot's `BANNER_SLOT_DIMENSIONS` aspect ratio before calling `POST /api/v1/admin/uploads?kind=banner&slot=...` (`ABAN-D4`).
- Built `/admin/banners` (`AdminBannersView.tsx`) grouping banners by slot with `multiLiveSlots` alerts, schedule dates, live status badges, enable/disable toggle, Edit link, and Delete confirmation.
- Built `/admin/banners/new` and `/admin/banners/[id]` (`AdminBannerForm.tsx`) with live storefront preview per slot (`home1`/`home2`, category tile, `about`).

## Acceptance Criteria & Verification

- [x] Creating without an image returns `400 IMAGE_REQUIRED` immediately — `apps/api/src/modules/admin/admin.banners.test.ts`
- [x] Live `cricketCat` banner appears in `/api/v1/catalog/home`, while tomorrow-scheduled banner remains `scheduled` and hidden from storefront — `admin.banners.test.ts`
- [x] Replacing a banner's image deletes the old file from disk, and deleting removes the file — `admin.banners.test.ts`
- [x] `targetUrl: "javascript:alert(1)"` and invalid date ranges are rejected with `400 VALIDATION_ERROR` — `admin.banners.test.ts`
- [x] New banners and slot-changed banners store equal `slot` and `name` fields in MongoDB — `admin.banners.test.ts`
- [x] `/admin/banners` and `/admin/banners/new` Playwright E2E flow — `apps/web/e2e/adminBanners.spec.ts` (passed in CI run `49616870635`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 22 files / 69 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49616870635`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `ABAN-D1`..`ABAN-D7`.
- **Phase 5 complete.** Advancing immediately to Spec 17 (`17-legacy-ui-ux-parity`).
