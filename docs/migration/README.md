# jersyman → my-shop migration plan

This folder is the **source of truth** for moving the legacy Express + EJS app (this repo, `first_project`) to the new stack in `my-shop`.

- **What the app does today** is defined by the legacy code. Each spec describes that behaviour and names the files it was read from.
- **What changes** is decided in the specs. Every deviation from legacy behaviour is written down as a numbered defect with a decision. Anything not written down should behave the way the legacy app does.

If the code and a spec disagree about current behaviour, the code wins: fix the spec. If a spec and the new implementation disagree, the spec wins: fix the code or change the spec on purpose.

## Contents

| File | What it covers |
|---|---|
| [00-architecture.md](00-architecture.md) | Target stack, repo layout, API conventions, auth, errors, uploads, config |
| [01-data-model.md](01-data-model.md) | Every MongoDB collection as it is today, and the changes the new API makes |
| [specs/](specs/) | One spec per module, in build order (table below) |
| [TRACKER.md](TRACKER.md) | Status of every spec and phase, plus open owner decisions |

Build a spec with the `/migrate-spec` skill: `/migrate-spec docs/migration/specs/02-catalog.md` (or open the spec in the editor and run `/migrate-spec` with no argument).

### Module specs (build order)

| # | Spec | Area | Legacy sources |
|---|---|---|---|
| 00 | [foundation](specs/00-foundation.md) | Phase 1: workspace, API skeleton, web shell, auth middleware, CI | `index.js`, `errorHandler.js` |
| 01 | [auth-account](specs/01-auth-account.md) | Register with OTP, login, logout, forgot password, profile, change password | `userController.js`, `userAuth.js`, `nodeMailer.js`, `referralCode.js` |
| 02 | [catalog](specs/02-catalog.md) | Home page, shop (search, filter, sort, paging), product page | `userProductController.js`, `userController.loadHome` |
| 03 | [cart](specs/03-cart.md) | Cart, quantities, stock checks | `userCartController.js`, `cartHelper.js` |
| 04 | [wishlist](specs/04-wishlist.md) | Wishlist per product and size | `userWishlistController.js`, `wishlistHelper.js` |
| 05 | [addresses](specs/05-addresses.md) | Address book | `userAddressController.js` |
| 06 | [wallet-referral](specs/06-wallet-referral.md) | Wallet balance and history, referral rewards | `walletModel.js`, `userController.checkOtp`, order refunds |
| 07 | [coupons](specs/07-coupons.md) | Applying coupons at checkout, admin coupon CRUD | `couponController.js`, `userOrderController.couponDetails` |
| 08 | [checkout-payments](specs/08-checkout-payments.md) | Checkout, wallet and coupon, COD, Razorpay, placing the order | `userOrderController.js`, `checkout.ejs` |
| 09 | [orders](specs/09-orders.md) | Order history, order detail, cancel, return | `userOrderController.js`, `userController.loadUserDashboard` |
| 10 | [reviews](specs/10-reviews.md) | Product reviews and average rating | `userReviewController.js` |
| 11 | [content-contact](specs/11-content-contact.md) | Banners on the storefront, About page, Contact form | `userController`, `home.ejs`, `about.ejs`, `nodeMailer.js` |
| 12 | [admin-auth-dashboard](specs/12-admin-auth-dashboard.md) | Admin login, dashboard charts, sales report | `adminController.js`, `adminAuth.js` |
| 13 | [admin-catalog](specs/13-admin-catalog.md) | Products, images, categories, leagues, teams, brands | `productController.js` |
| 14 | [admin-orders](specs/14-admin-orders.md) | Order list, order detail, status changes | `orderController.js` |
| 15 | [admin-users](specs/15-admin-users.md) | User list, block and unblock | `adminController.js` |
| 16 | [admin-banners](specs/16-admin-banners.md) | Banner CRUD with cropped images | `bannerController.js` |

## Target in one paragraph

`my-shop` is an npm-workspaces monorepo with two apps: **`apps/web`**, a Next.js (App Router, TypeScript) storefront and admin panel, and **`apps/api`**, an Express + TypeScript JSON API using Mongoose on the **same MongoDB collections** as today. A shared package holds the Zod schemas both sides validate with. The browser only ever talks to the Next.js origin; Next.js forwards `/api/*` to Express, so auth cookies stay first-party. Details are in [00-architecture.md](00-architecture.md).

## Phases

Each phase ends with something that runs and is tested. Don't start a phase until the one before it is merged.

### Phase 0: Prepare (before writing code)

1. **Rotate every secret** that was in the committed `.env` (commit `3e5cd06`): MongoDB Atlas password, `SECRET_KEY`, Razorpay key and secret, Gmail app password. Treat the old values as public.
2. **Take a database snapshot** (`mongodump`) and restore it into a separate **dev database** for `my-shop`. The new app never points at the production database until cutover.
3. **Freeze the legacy app.** Fix only production bugs here. New features go to `my-shop`.
4. **Clean up this repo** (optional, but it makes reading easier): remove the committed `node_modules/` and add it to `.gitignore`. Note that `public/admin-assets/uploads/` holds the product images the database references, so it must be migrated, not deleted (see [01-data-model.md](01-data-model.md#images)).

### Phase 1: Foundation (`my-shop`)

- Scaffold the workspace layout, the Next.js app, the Express app and the shared package.
- API: config loading with validation, Mongo connection, error format, request validation, logging, auth middleware, health check.
- Web: layout, header and footer, the API client, auth context, error and 404 pages.
- CI: lint, type-check, tests on every push.
- **Done when:** `npm run dev` starts both apps, `/api/health` returns OK through the Next.js proxy, and CI is green.

### Phase 2: Customer core: specs 01–05

Auth and account, catalog, cart, wishlist, addresses.
**Done when:** a user can register with an OTP, log in, browse and search, add to cart and wishlist, and manage addresses, all against the dev database copy.

### Phase 3: Money: specs 06–09

Wallet, coupons (customer side), checkout, Razorpay, orders, cancel and return.
This is the riskiest phase. **Every amount is computed on the server**, and the security defects listed below are fixed here.
**Done when:** COD, Razorpay (test mode), wallet-only and wallet-plus-Razorpay orders all work. Cancel and return refund the correct amount exactly once. Integration tests cover each case.

### Phase 4: Content: specs 10–11

Reviews, banners on the storefront, About and Contact.

### Phase 5: Admin: specs 12–16

Admin login, dashboard, sales report, catalog management, orders, users, coupons (admin side), banners.
**Done when:** an admin can do everything the legacy admin panel can, and every admin endpoint rejects non-admins (there is a test for this).

### Phase 6: Data migration and cutover

1. Run the one-off migration scripts listed in [01-data-model.md](01-data-model.md#migration-scripts) against a fresh copy of production, then test the new app end to end against it.
2. Copy the product, brand and banner images to the new storage.
3. Schedule a short maintenance window: stop the legacy app, take a final `mongodump`, run the migration scripts on production, deploy `my-shop`, run smoke tests (log in, browse, COD order, Razorpay test order, admin login).
4. Point the domain at the new app. Keep the legacy app deployable for a week as a rollback, which works because the migration scripts only add data and the legacy app ignores the new fields.
5. Archive `first_project` on GitHub (and make it private, because of the `.env` in its history).

## Security defects to fix in the new app (summary)

All of these come from the legacy code. Each one is described in full in its spec.

| ID | Problem | Spec |
|---|---|---|
| AUTH-D1 | `PATCH /changePass` resets the password of the email in the session **without the OTP having been verified**. Calling send-OTP and then changePass is enough. | 01 |
| AUTH-D2 | `POST /user-dashboard?goto=user update&_id=<any>` has **no login check** and updates any user's name and phone by id. | 01 |
| ADDR-D1 | `POST /add-address?_id=<any>` adds an address to **any user** named in the query string. | 05 |
| PAY-D1 | `POST /place-order` trusts `amountPaid`, `moneyFromWallet`, `moneyFromCoupon` and `couponDiscount` from the browser. A negative `moneyFromWallet` **adds** money to the wallet. | 08 |
| PAY-D2 | UPI orders are marked `paymentStatus: 'success'` with **no Razorpay signature check**. The browser can post `paymentMethod: 'upi'` without paying. | 08 |
| PAY-D3 | The Razorpay order amount comes from the browser's `totalAmount`. | 08 |
| ORD-D1 | `PATCH /cancel-order` and `PATCH /return-order` don't check that the order belongs to the user, or what state it is in. Repeating the request **refunds the wallet again each time** and restocks again each time. | 09 |
| CPN-D1 | Applying a coupon doesn't check `isActive`, `expiryDate`, `limit` or `minimumPurchase`, so expired or disabled coupons still work. | 07 |
| ADM-D1 | `POST /admin/edit-league` has no admin check. | 13 |
| PLAT-D1 | No rate limits on login or OTP, OTPs never expire, no CSRF protection, no upload type or size limits. | 00 |

## Working rules for the migration

- **One spec, one pull request** (or a few). The PR description links the spec and lists the acceptance criteria it covers.
- **Acceptance criteria are tests.** Each "Acceptance criteria" bullet in a spec should map to an API integration test or a Playwright test.
- **Keep the database compatible** until cutover: add fields, don't rename or remove them. See [01-data-model.md](01-data-model.md).
- **Update the spec in the same PR** when the implementation teaches you something new.
