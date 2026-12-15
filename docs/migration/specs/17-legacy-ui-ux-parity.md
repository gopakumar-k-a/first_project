# 17 · Legacy UI and UX parity (Phase 5B)

**Legacy sources:** `public/style.css`, `public/css/*`, `public/fonts/*`, `public/images/*`, `public/admin-assets/*`, all views in `views/user/*.ejs` and `views/admin/*.ejs`.
**Related:** [00-foundation](00-foundation.md) through [16-admin-banners](16-admin-banners.md).

## Goal

Reproduce the **exact visual design, theme stylesheets, typography, layout structure, and user-facing UX** of `first_project` inside `my-shop/apps/web` across every storefront and admin route — without compromising any security, XSS, concurrency, validation, or API guarantees delivered in Specs `00`–`16`.

## Design & technical rules

| Rule | How to implement in Next.js / React |
|---|---|
| Exact storefront visuals (`Limupa` Bootstrap 4 theme) | Copy `first_project/public/style.css`, `public/css/*`, `public/fonts/*`, and static theme UI `public/images/*` into `my-shop/apps/web/public/legacy/`. Load storefront CSS **only** in the storefront layout/route group so it never collides with `/admin`. |
| Exact admin visuals (`Evara Backend` Bootstrap theme) | Copy `first_project/public/admin-assets/css/*`, `fonts/*`, `imgs/*` into `my-shop/apps/web/public/admin-assets/`. Load admin CSS **only** in `/admin` routes (`apps/web/src/app/admin/layout.tsx` or scoped route group). |
| No jQuery DOM hijacking | Do **not** load jQuery plugins (`owl.carousel`, `nice-select`, `meanmenu`, `slick`) to mutate React DOM. Build carousels, dropdowns, mobile drawers, zoom/thumbnail switchers, tabs, and confirmation modals cleanly with React state while reusing the exact legacy CSS class names and markup structure. |
| Keep all Spec `01`–`16` invariants intact | Keep server-authoritative pricing (`checkout.service`), JWT auth + `middleware.ts`, `prefetch={false}` on protected `<Link>`s, React JSX escaping (`<script>` renders as literal text), Zod client/server validation, and clean error states (never restore raw `alert()` spam or broken form redirects). |
| Exact UX flows & copy parity | Match the step-by-step layout, buttons, labels, sidebar navigation (`views/user/userSidebar.ejs`, `views/admin/sideNav.ejs`), badge styles, modals/confirmation flows, and responsive behavior of every legacy view below. |

## View-by-view parity checklist

### Storefront (`views/user/*.ejs` → `apps/web/src/`)
1. **Shared chrome:** `views/user/header.ejs` + `views/user/footer.ejs` (top bar, logo, search bar + category dropdown or query submit, wishlist/cart badges, mini-cart link, primary navbar, footer columns & newsletter/links).
2. **Home (`/`, `views/user/home.ejs`):** Hero slider (`home1`, up to 3 active slides with overlay text & Shop Now CTA), cricket & football category banner tiles (`cricketCat`, `footballCat`), latest products carousel/grid (`salePrice` + crossed `regularPrice`), mid-page `home2` wide banner, and brand showcase strip.
3. **Shop (`/shop`, `views/user/productListing.ejs`):** Left filter sidebar (categories, brands, leagues, price sort, search query) + responsive product grid, wishlist/quick-view actions, and pagination bar matching legacy layout.
4. **Product detail (`/products/[slug]`, `views/user/singleProduct.ejs`):** Main image gallery with interactive zoom preview on hover/click, thumbnail strip, size selector pills (`S / M / L`), quantity stepper, Add to Cart + Wishlist toggle, tabbed Description / Reviews section (`#reviews`), rating summary, and Related Products row.
5. **Auth (`/login`, `/register`, `/forgot-password`, `views/user/{login,register,otp,forgotPassword}.ejs`):** Exact Limupa card/two-column form layout while keeping OTP countdown/cooldown and generic error security guarantees.
6. **Account dashboard (`/account*`, `views/user/{userSidebar,userDashboard,userAddress,addressEdit,userWallet,userOrders,orderDet}.ejs`):** Shared `userSidebar` layout wrapping Profile Overview + Referral share card, Addresses list/add/edit cards, Wallet balance + transaction table + referral card, Security password change, Orders list, Order Detail + timeline + review modal + printable Invoice.
7. **Cart & Wishlist (`/cart`, `/wishlist`, `views/user/{cart,wishlist}.ejs`):** Exact Limupa table layout (thumbnail, product link, size badge, unit price, quantity controls, line total, stock notices, coupon/totals summary box).
8. **Checkout (`/checkout`, `views/user/checkout.ejs`):** Exact Limupa two-column accordion/card flow (address selection + Add New Address modal/panel, coupon box + available coupons, wallet toggle, payment radio group hidden when wallet covers 100%, summary card, Razorpay modal).
9. **Content pages (`/about`, `/contact`, `views/user/{about,contact}.ejs`):** `about` banner & section layout, and Limupa contact info column + form layout.

### Admin (`/admin/*`, `views/admin/*.ejs` → `apps/web/src/app/admin/`)
1. **Shell (`views/admin/sideNav.ejs`, `views/admin/header.ejs`):** Fixed left Evara sidebar (`Dashboard`, `Products`, `Categories/Catalog`, `Orders`, `Users`, `Coupons`, `Banners`) + top header with admin user menu & logout, using `admin-assets/css/main.css`.
2. **Login (`/admin/login`, `views/admin/adminLogin.ejs`):** Exact Evara centered login card.
3. **Dashboard (`/admin`, `views/admin/adminDashboard.ejs`):** 4 KPI summary cards, Revenue/Sales interactive chart (daily/weekly/monthly/yearly), and top-selling/sales report layout.
4. **Catalog, Orders, Users, Coupons, Banners (`/admin/products*`, `/admin/catalog`, `/admin/orders*`, `/admin/users*`, `/admin/coupons`, `/admin/banners*`):** Apply Evara `.card`, `.table-responsive`, badge, filter bar, and action button styling from `productList.ejs`, `addProduct.ejs`, `editProduct.ejs`, `CategoryManagement.ejs`, `allOrders.ejs`, `singleOrderDetails.ejs`, `usersList.ejs`, `coupon.ejs`, `banner.ejs`, `editBanner.ejs`.

## Verification & acceptance criteria

- All static stylesheets/fonts/images load without 404s or console MIME errors across storefront and `/admin` routes (`apps/web/public/legacy/` and `apps/web/public/admin-assets/`).
- Storefront CSS does not leak onto `/admin/*`, and admin CSS does not leak onto `/` or `/shop`.
- `npm run lint`, `npm run typecheck`, `npm test`, and `npm run build` pass across all workspaces.
- All existing and updated Playwright E2E tests (`npm run test:e2e`) pass in CI Chromium covering login, catalog/product detail, cart, wishlist, addresses, wallet, coupons, checkout, orders, reviews, contact, and admin flows.
