# Spec 10: Reviews — Implementation Report

- **Spec:** [docs/migration/specs/10-reviews.md](../migration/specs/10-reviews.md)
- **Branch:** `spec/10-reviews` (base: `main`)
- **Pull Request:** [#11](https://github.com/gopakumar-k-a/my-shop/pull/11)
- **Merged Commit:** `f4cf0c9` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49581737317`, `2m46s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/reviews.ts` with `REVIEWS_PAGE_SIZE = 5`, `reviewListQuerySchema`, `reviewProductIdParamsSchema`, `reviewSlugParamsSchema`, `reviewModerationParamsSchema`, `createReviewSchema`, `updateReviewSchema`, `moderateReviewSchema`, `PublicReviewItem`, `ReviewDistribution`, and `ProductReviewsResponse`.
- Extended `ErrorCode` with `REVIEW_EXISTS` and added `myReview` to `OrderDetailItem` in `packages/shared/src/orders.ts`.

### `apps/api`
- Added optional `hidden` field to `reviewSchema` in `apps/api/src/models/product.model.ts` (`REV-D5`).
- Built `apps/api/src/modules/reviews/reviews.service.ts`, controller, and routes:
  - `GET /api/v1/products/:slug/reviews?page=` (`avgRating`, `reviewCount`, star `distribution`, formatted `"First L."` author names, excluding hidden reviews)
  - `POST /api/v1/products/:id/reviews` (verified delivered purchase check `REV-D1`, atomic `$push` guarded by `'review.userId': { $ne: userId }` returning `409 REVIEW_EXISTS`, atomic aggregation pipeline update for `avgRating` rounded to 1 decimal and `reviewCount` `REV-D4`)
  - `PATCH /api/v1/products/:id/reviews/mine` and `DELETE /api/v1/products/:id/reviews/mine` (`204`, `REV-D3`)
  - `PATCH /api/v1/admin/products/:id/reviews/:reviewId` (`{ hidden }`, admin moderation excluding hidden reviews from `avgRating`/`reviewCount` `REV-D5`).
- Updated `catalog.service.ts` (`REV-D6`: newest 5 visible reviews formatted as `"First L."`) and `orders.service.ts` (`myReview` state for delivered orders).

### `apps/web`
- Created `apps/web/src/components/reviews/ProductReviewsSection.tsx` on `/products/[slug]` with average rating, count, 1–5 star distribution bars, `"Verified purchase"` badges, inline edit/delete for own reviews, XSS-safe plain-text JSX rendering, and `"Show more reviews"` pagination.
- Updated `OrderDetailView.tsx` on `/orders/[id]` with an inline review dialog ("Write a review" / "Edit your review") for delivered items.

## Acceptance Criteria & Verification

- [x] User without a delivered order containing the product gets 403 `REVIEW_NOT_ALLOWED` — `apps/api/src/modules/reviews/reviews.test.ts`
- [x] Duplicate review returns 409 `REVIEW_EXISTS`; editing/deleting updates `avgRating` & `reviewCount` atomically — `reviews.test.ts`
- [x] Ratings 4 and 5 produce `avgRating 4.5`, `reviewCount 2`; hiding the 5 produces `4.0` and `1` — `reviews.test.ts`
- [x] `rating: 6` and blank comments rejected with 400 — `reviews.test.ts`
- [x] `<script>` comment stored and rendered as literal escaped text without execution — `reviews.test.ts` & `apps/web/e2e/reviews.spec.ts` (passed in CI run `49581737317`, 23 Playwright tests passing)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 16 files / 61 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49581737317`, 23 passed)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `REV-D1`..`REV-D6`.
- **Follow-ups:** Admin review visibility UI will be surfaced alongside admin product management in Spec 13 (`13-admin-catalog`).
