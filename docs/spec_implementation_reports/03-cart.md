# Spec 03: Cart — Implementation Report

- **Spec:** [docs/migration/specs/03-cart.md](../migration/specs/03-cart.md)
- **Branch:** `spec/03-cart` (base: `main`)
- **Pull Request:** [#4](https://github.com/gopakumar-k-a/my-shop/pull/4)
- **Merged Date:** 2026-12-15
- **CI Status:** Passed (`ci`, run `49558820439`, `2m29s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/cart.ts` with `addCartItemSchema`, `updateCartItemSchema`, `cartItemParamsSchema`, `CartItemIssue`, `CartItem`, and `Cart` types.

### `apps/api`
- Added `cart.service.ts`, `cart.controller.ts`, and `cart.routes.ts` mounted under `/api/v1/cart` (guarded by `requireUser`):
  - `GET /api/v1/cart`: evaluates the user's cart (`cartService.evaluate(userId)`), flagging `UNAVAILABLE`, `OUT_OF_STOCK`, or `INSUFFICIENT_STOCK`, computing `itemCount`, `subtotal` (healthy lines), and `canCheckout`.
  - `POST /api/v1/cart/items`: validates product visibility (`404` if hidden), merges into existing `(productId, size)` line, enforces `MAX_QTY_PER_LINE` (`409 QTY_LIMIT`) and combined stock (`409 INSUFFICIENT_STOCK` with remaining `available`), and returns the updated `Cart`.
  - `PATCH /api/v1/cart/items/:itemId`: updates quantity by subdocument `_id` (`CART-D3`), checks visibility & stock, and returns the updated `Cart` (`CART-D4`).
  - `DELETE /api/v1/cart/items/:itemId`: atomically pulls line by `_id` (`CART-D3`) and returns the updated `Cart`.

### `apps/web`
- Added `CartProvider` and `HeaderCartLink` in `layout.tsx` / `Header.tsx` to keep the header cart badge synced across login, registration, logout, product add-to-cart, and cart edits.
- Wired `ProductDetailView` "Add to cart" button (`POST /api/v1/cart/items`) with toast feedback, header badge update without navigation, error display on stock failure (`CART-D7`), and `/login?next=<product>` redirect when unauthenticated.
- Added `/cart` (`CartView`) with quantity stepper, item issue alerts, remove button, subtotal summary, disabled checkout gating when `!canCheckout`, and empty state.
- Added `/user-cart` → `/cart` redirect in `next.config.ts`.

## Acceptance Criteria & Verification

- [x] With stock M = 3 and 2 in the cart, adding 2 more returns `INSUFFICIENT_STOCK` with `available: 1` — `apps/api/src/modules/cart/cart.test.ts` (`checks combined stock when adding (CART-D1), merges lines, and enforces MAX_QTY_PER_LINE (CART-D6)`)
- [x] Adding the same product and size twice gives one line with the combined quantity — `apps/api/src/modules/cart/cart.test.ts` (`checks combined stock when adding (CART-D1), merges lines, and enforces MAX_QTY_PER_LINE (CART-D6)`)
- [x] Two tabs: removing line A then removing line B by id removes exactly A and B — `apps/api/src/modules/cart/cart.test.ts` (`updates quantity with response (CART-D4) and removes items by _id across tabs (CART-D3)`)
- [x] When an admin blocks a product in a cart, the line shows `UNAVAILABLE` and `canCheckout` is false — `apps/api/src/modules/cart/cart.test.ts` (`rejects adding hidden product with 404 and flags UNAVAILABLE when blocked after adding (CART-D5)`)
- [x] Every cart endpoint returns a response, and every request gets a reply — `apps/api/src/modules/cart/cart.test.ts`
- [x] Anonymous requests get 401 — `apps/api/src/modules/cart/cart.test.ts` (`rejects anonymous requests with 401 on all cart endpoints`)
- [x] Web `/cart`, header badge, add-to-cart login redirect, and `/user-cart` redirect — `apps/web/e2e/cart.spec.ts` (passed in CI Playwright run `49558820439`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 4 tests; `@my-shop/api`: 9 files / 33 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49558820439`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `CART-D1` through `CART-D7`.
- **Defaults used:** None.
- **Deferred to Spec 08:** `/checkout` route linked by the Checkout button.
