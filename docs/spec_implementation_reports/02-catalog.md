# Spec 02: Catalog (home, shop, product page) — Implementation Report

- **Spec:** [docs/migration/specs/02-catalog.md](../migration/specs/02-catalog.md)
- **Branch:** `spec/02-catalog` (base: `main`)
- **Pull Request:** [#3](https://github.com/gopakumar-k-a/my-shop/pull/3)
- **Merged Date:** 2026-12-15
- **CI Status:** Passed (`ci`, run `49557034261`, `2m4s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/catalog.ts` with `PRODUCT_SORTS`, `productListQuerySchema` (supporting repeatable `category`, `brand`, `league`, `team` ObjectIds, `q` capped at 100 chars, `sort`, `page`, `limit <= 48`), `ProductCard`, `ProductDetail`, `HomeCatalogResponse`, `CatalogFiltersResponse`, `computeDiscountPercent()`, and `escapeRegex()`.

### `apps/api`
- Added `catalog.service.ts`, `catalog.controller.ts`, and `catalog.routes.ts` mounted under `/api/v1/catalog` and `/api/v1/products`:
  - `GET /api/v1/catalog/home`: active banners (`home1`, `home2`, `cricketCat`, `footballCat`), 6 newest visible products, and active brands.
  - `GET /api/v1/catalog/filters`: active categories, brands, leagues, and teams.
  - `GET /api/v1/products`: aggregation with `$lookup` over brand/category/league/team (`CAT-D1`), active relation & product visibility filtering, escaped regex search (`CAT-D3`), `price.salePrice` sorting (`CAT-D2`), and pagination (`limit=12` default, max 48).
  - `GET /api/v1/products/:slug`: accepts slug or legacy ObjectId, returns 404 for invalid/hidden products or hidden parents (`CAT-D4`, `CAT-D8`), hides exact stock above 5 (`lowStock` only when 1–5), and builds up to 8 visible related products (same team first, then same brand, excluding self).

### `apps/web`
- Updated `next.config.ts` to proxy `/media/:path*` → `${API_ORIGIN}/media/:path*`.
- Implemented `/` (`revalidate = 60`), `/shop` (server-rendered filter sidebar + mobile drawer, sort select, URL pagination, empty state with Clear filters, `/shop?keyword=` redirect), `/products/[slug]` (`revalidate = 60`, image zoom & thumbnails, size stock states, `generateMetadata` title/description/`og:image`, Product JSON-LD, reviews, related jerseys).
- Implemented `/single-product-view` Route Handler (`apps/web/src/app/single-product-view/route.ts`) issuing HTTP `301` redirects to `/products/<slug>` (or `404` when missing/invalid/hidden).
- Added `/sitemap.xml` (`apps/web/src/app/sitemap.ts`) and `/robots.txt` (`apps/web/src/app/robots.ts`).

## Acceptance Criteria & Verification

- [x] Searching for a brand name (e.g. `"adidas"`) returns that brand's visible products — `apps/api/src/modules/catalog/catalog.test.ts` (`searches by brand/team/league/category name (CAT-D1) and safely escapes regex (CAT-D3)`) & `apps/web/e2e/catalog.spec.ts`
- [x] `price_asc` returns products in ascending `salePrice` order across pages — `apps/api/src/modules/catalog/catalog.test.ts` (`sorts by price_asc across pages (CAT-D2) and excludes hidden products`)
- [x] Searching for `(a+)+$` returns quickly and finds nothing — `apps/api/src/modules/catalog/catalog.test.ts` (`searches by brand/team/league/category name (CAT-D1) and safely escapes regex (CAT-D3)`)
- [x] Blocked product, or product in a blocked category/league/brand, isn't in lists or search and returns 404 — `apps/api/src/modules/catalog/catalog.test.ts` (`returns 404 for hidden products or invalid ids and hides exact stock > 5`) & `apps/web/e2e/catalog.spec.ts`
- [x] Related products never include the current product or hidden products — `apps/api/src/modules/catalog/catalog.test.ts` (`returns 404 for hidden products or invalid ids and hides exact stock > 5`)
- [x] Home page shows only active banners and active brands — `apps/api/src/modules/catalog/catalog.test.ts` (`returns only active banners, brands, and filters on home and filters endpoints`)
- [x] Every product page has a unique `<title>`, meta description, `og:image`, and is in the sitemap — `apps/web/e2e/catalog.spec.ts` (`product SEO metadata, sitemap inclusion, hidden 404, and 301 legacy redirect`)
- [x] Visiting a legacy product URL ends on the slug URL with a 301 — `apps/web/e2e/catalog.spec.ts` (`product SEO metadata, sitemap inclusion, hidden 404, and 301 legacy redirect`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 4 tests; `@my-shop/api`: 8 files / 29 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49557034261`: `smoke.spec.ts`, `auth.spec.ts`, `catalog.spec.ts`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `CAT-D1` through `CAT-D9`.
- **Defaults used:** None.
- **Deferred to Specs 03 & 04:** Add to cart and wishlist toggle buttons on `/products/[slug]` show placeholder toast feedback until cart and wishlist APIs are built.
