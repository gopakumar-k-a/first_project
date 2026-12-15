# Spec 04: Wishlist — Implementation Report

- **Spec:** [docs/migration/specs/04-wishlist.md](../migration/specs/04-wishlist.md)
- **Branch:** `spec/04-wishlist` (base: `main`)
- **Pull Request:** [#5](https://github.com/gopakumar-k-a/my-shop/pull/5)
- **Merged Date:** 2026-12-15
- **CI Status:** Passed (`ci`, run `49560622327`, `3m5s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/wishlist.ts` with `wishlistItemInputSchema`, `wishlistItemParamsSchema`, `WishlistItem`, `WishlistResponse`, and `WishlistItemResponse`.
- Added `wishlistedSizes: Size[]` to `ProductDetail` in `packages/shared/src/catalog.ts`.

### `apps/api`
- Added `optionalUser` middleware in `apps/api/src/middleware/auth.ts` and wired it into `GET /api/v1/products/:slug` so logged-in users receive `wishlistedSizes` directly in product detail responses.
- Added `wishlist.service.ts`, `wishlist.controller.ts`, and `wishlist.routes.ts` mounted under `/api/v1/wishlist` (guarded by `requireUser`):
  - `GET /api/v1/wishlist`: computes `inCart` dynamically against the user's cart without writing to MongoDB (`WISH-D2`), and flags hidden/removed products with `unavailable: true` (`WISH-D4`).
  - `POST /api/v1/wishlist/items`: validates visibility (`404` if hidden), returns `201` on creation and `200` idempotently if already saved (`WISH-D3`).
  - `DELETE /api/v1/wishlist/items/:itemId`: removes by subdocument `_id` (`WISH-D1`).
  - `DELETE /api/v1/wishlist/items?productId=&size=`: supports product page heart toggle without needing the line id.

### `apps/web`
- Added `/wishlist` page (`WishlistView`) displaying saved items with size badge, stock status, `"Add to cart"` / `"In cart"` toggle, and remove action.
- Added Wishlist heart link in `Header.tsx`.
- Wired `ProductDetailView` heart button (`Save to wishlist` / `Remove from wishlist`) to follow the selected size and redirect anonymous clicks to `/login?next=<product>`.
- Updated `apps/web/src/app/(shop)/products/[slug]/page.tsx` to bypass Next.js Data Cache (`cache: 'no-store'`) when a session cookie is present so `wishlistedSizes` never leaks across users.

## Acceptance Criteria & Verification

- [x] Adding the same product and size twice leaves one line and returns 200 the second time — `apps/api/src/modules/wishlist/wishlist.test.ts` (`adds idempotently (201 then 200), computes inCart without DB writes (WISH-D2), and exposes wishlistedSizes`)
- [x] Loading the wishlist doesn't write to the database — `apps/api/src/modules/wishlist/wishlist.test.ts` (`adds idempotently (201 then 200), computes inCart without DB writes (WISH-D2), and exposes wishlistedSizes`)
- [x] `inCart` is true exactly when the cart has a line with the same product and size — `apps/api/src/modules/wishlist/wishlist.test.ts` (`adds idempotently (201 then 200), computes inCart without DB writes (WISH-D2), and exposes wishlistedSizes`)
- [x] Removing by id removes only that line — `apps/api/src/modules/wishlist/wishlist.test.ts` (`removes by id or productId+size and flags unavailable when hidden after adding`)
- [x] Anonymous requests get 401 — `apps/api/src/modules/wishlist/wishlist.test.ts` (`rejects anonymous requests with 401 on all wishlist endpoints`)
- [x] Web `/wishlist`, size-following heart toggle, and wishlist-to-cart flow — `apps/web/e2e/wishlist.spec.ts` (passed in CI Playwright run `49560622327`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 4 tests; `@my-shop/api`: 10 files / 36 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49560622327`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `WISH-D1` through `WISH-D5`.
- **Defaults used:** None.
- **Follow-ups:** None.
