# Spec 13: Admin Products & Catalog Setup — Implementation Report

- **Spec:** [docs/migration/specs/13-admin-catalog.md](../migration/specs/13-admin-catalog.md)
- **Branch:** `spec/13-admin-catalog` (base: `main`)
- **Pull Request:** [#14](https://github.com/gopakumar-k-a/my-shop/pull/14)
- **Merged Commit:** `4ab2200` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49609070720`, `3m37s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/adminCatalog.ts` with `ADMIN_PRODUCTS_PAGE_SIZE = 20`, `TAXONOMY_KINDS`, `UPLOAD_KINDS`, `BANNER_SLOT_DIMENSIONS`, `adminProductListQuerySchema`, `adminProductCreateSchema`, `adminProductUpdateSchema`, `adminProductImagesSchema`, `adminStatusToggleSchema`, `adminTaxonomyCreateSchema`, `adminBrandCreateSchema`/`adminBrandUpdateSchema`, and admin product/taxonomy DTOs.
- Extended `ErrorCode` with `IN_USE` and `NAME_TAKEN`.

### `apps/api`
- Added `slugAliases` field and sparse index to `apps/api/src/models/product.model.ts`, and updated `catalog.service.ts` to resolve old slug aliases seamlessly.
- Added `apps/api/src/modules/admin/admin.uploads.ts` (`multer` 5 MB memory limit, JPEG/PNG/WebP check, `sharp` WebP conversion: `1000×1000` detail + `400×400` card for products, `300×300` for brands, slot dimensions for banners) plus storage deletion helper.
- Added `apps/api/src/modules/admin/admin.catalog.service.ts`, controller, routes, and storefront revalidator (`revalidate.helper.ts`):
  - Unified transactional `setParentStatus()` fixing legacy category/league/brand product cascade bugs (`ACAT-D1`)
  - Preserved display casing with case-insensitive uniqueness across products and all 4 taxonomy models (`ACAT-D6`)
  - Safe deletion checking product usage count returning `409 IN_USE` (`ACAT-D8`)
  - Product creation/editing with slug regeneration + alias retention, image reordering/deletion cleanup (`ACAT-D4`, `ACAT-D5`), and 20/page filtering & sorting (`ACAT-D9`).

### `apps/web`
- Created `apps/web/src/app/api/revalidate/route.ts` and added permanent/clean redirect for old slug aliases in `products/[slug]/page.tsx`.
- Built `/admin/catalog` (`AdminCatalogView.tsx`) with tabs (`Categories`, `Leagues`, `Teams`, `Brands`), brand logo upload, rename, status cascade toggle, and delete guard feedback.
- Built `/admin/products`, `/admin/products/new`, and `/admin/products/[id]` (`AdminProductsView.tsx`, `AdminProductForm.tsx`) with search/filters, low-stock badges, multi-image uploader/reordering, `"View on store"` link, and review moderation (`Hide`/`Show`).

## Acceptance Criteria & Verification

- [x] Category, league, and brand block/unblock cascades to storefront visibility (`catStatus`, `leagueStatus`, `brandStatus`) — `apps/api/src/modules/admin/admin.catalog.test.ts`
- [x] Every admin catalog route returns `403 FORBIDDEN` for non-admin tokens (including league rename `ADM-D1`) — `admin.catalog.test.ts`
- [x] Rejects `salePrice > regularPrice`, unknown/inactive category, and zero images with `400` — `admin.catalog.test.ts`
- [x] Case-insensitive product rename conflict returns `409 NAME_TAKEN`, non-conflicting rename keeps old slug alias — `admin.catalog.test.ts`
- [x] Removing an image deletes the file from storage; saving zero images fails — `admin.catalog.test.ts`
- [x] Deleting an in-use brand returns `409 IN_USE` with exact `productCount` — `admin.catalog.test.ts`
- [x] `/admin/products` and `/admin/catalog` Playwright suite — `apps/web/e2e/adminCatalog.spec.ts` (passed in CI run `49609070720`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 19 files / 66 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49609070720`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `ADM-D1`, `ACAT-D1`..`ACAT-D10`.
- **Advancing immediately to Spec 14 (`14-admin-orders`).**
