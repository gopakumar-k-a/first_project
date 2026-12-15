# Spec 17: Legacy UI and UX Parity (Phase 5B) — Implementation Report

- **Spec:** [docs/migration/specs/17-legacy-ui-ux-parity.md](../migration/specs/17-legacy-ui-ux-parity.md)
- **Branch:** `spec/17-legacy-ui-ux-parity` (base: `main`)
- **Pull Request:** [#18](https://github.com/gopakumar-k-a/my-shop/pull/18)
- **Merged Commit:** `13f3e33` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49621737223`, `2m57s`)

## What Was Implemented

### Scoped Legacy Assets & CSS Isolation (`apps/web`)
- Copied Limupa storefront static assets (`style.css`, `css/*`, `fonts/*`, `images/*`) from `first_project/public/` into `apps/web/public/legacy/`, plus `parity-overrides.css`.
- Copied Evara admin static assets (`css/*`, `fonts/*`, `imgs/*`) from `first_project/public/admin-assets/` into `apps/web/public/admin-assets/`, plus `parity-overrides.css`.
- Restructured Next.js App Router layouts so CSS & chrome never collide:
  - Created `apps/web/src/app/(storefront)/layout.tsx` grouping all customer/public routes (`/`, `/shop`, `/products/*`, `/cart`, `/wishlist`, `/checkout`, `/account*`, `/orders*`, `/login`, `/register`, `/forgot-password`, `/about`, `/contact`), loading Limupa stylesheets (`precedence="storefront"`) and rendering the storefront `<Header />` and `<Footer />`.
  - Updated `apps/web/src/app/layout.tsx` to strip storefront chrome from the root layout.
  - Created `apps/web/src/app/admin/layout.tsx` loading `/admin-assets/css/main.css` + `/admin-assets/css/parity-overrides.css` (`precedence="admin"`) strictly for `/admin/*`.

### Storefront & Admin Visual Parity (Zero jQuery DOM Mutation)
- **Storefront Chrome (`Header.tsx`, `HeaderCartLink.tsx`, `Footer.tsx`):** Reproduced the Limupa header (logo, `#fed700` search bar & navigation strip, wishlist link, red cart pill with live count badge, pure-React mobile menu drawer) and shipping/brand/payment footer while preserving all accessibility labels and `prefetch={false}` links.
- **Home & Catalog (`HomeHeroCarousel.tsx`, `(storefront)/page.tsx`, `ProductCard.tsx`, `ProductDetailView.tsx`):** Matched Limupa `.slider-with-banner`, `.li-blog-single-item` category banner tiles, `.single-product-wrap` product cards, and pure-React cursor-tracking image zoom (`transformOrigin`) on product detail pages.
- **Auth, Account, Cart & Contact (`(storefront)/login`, `register`, `forgot-password`, `contact`, `AccountNav.tsx`, `CartView.tsx`):** Styled with Limupa `.login-form`, `.contact-main-page`, `.li-blog-archive-item` navigation tabs, and `.cart-page-total` checkout summary panel.
- **Admin Chrome (`AdminShell.tsx`, `AdminLoginForm.tsx`):** Reproduced Evara's `.navbar-aside`, `.main-wrap`, `.main-header`, and centered `.card-login` login card with pure-React mobile sidebar toggling.

## Acceptance Criteria & Verification

- [x] Storefront routes load `/legacy/*` CSS/images/fonts with HTTP 200 and zero `/admin-assets/` leakage — `apps/web/e2e/parity.spec.ts`
- [x] `/admin/login` loads `/admin-assets/*` CSS/logo with HTTP 200 and zero `/legacy/` CSS or storefront chrome — `apps/web/e2e/parity.spec.ts`
- [x] `npm run lint`, `npm run typecheck`, `npm test`, and `npm run build` pass cleanly across workspaces
- [x] Full Chromium E2E test suite passes in CI (`run 49621737223`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 22 files / 69 tests)
- `npm run build` — passed
- `npm run test:e2e` — parity, smoke, auth, catalog, content passed locally (`9 passed, 1 skipped`); full Chromium E2E suite passed in CI (`run 49621737223`)

## Defects Fixed, Defaults & Follow-ups
- **All Phase 1–5B specs (`00`–`17`) are now complete and merged to `main`.**
- Remaining phase in [TRACKER.md](../migration/TRACKER.md): **Phase 6: Data migration and cutover** (migration scripts `M1`–`M9`, media copy, production-copy E2E, cutover).
