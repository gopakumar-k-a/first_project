# Migration tracker

One row per piece of work. Update the row in the same change that finishes it (the `/migrate-spec` skill does this automatically after merging).

**Status:** ⬜ Not started · 🚧 In progress · ✅ Merged · ⏸️ Blocked

New repo: [gopakumar-k-a/my-shop](https://github.com/gopakumar-k-a/my-shop)

## Phase 0: Prepare (manual)

| Status | Task | Notes |
|---|---|---|
| ⬜ | Rotate the secrets from the old `.env` (Atlas, `SECRET_KEY`, Razorpay, Gmail) | |
| ⬜ | `mongodump` production and restore into a dev database for `my-shop` | |
| ⬜ | Freeze `first_project` (production fixes only) | |
| ⬜ | Remove committed `node_modules/` from `first_project` (optional) | |

## Phases 1–5: Specs

| Status | # | Spec | Phase | Branch | PR | Merged | Notes |
|---|---|---|---|---|---|---|---|
| ✅ | 00 | [foundation](specs/00-foundation.md) | 1 | spec/00-foundation | [#1](https://github.com/gopakumar-k-a/my-shop/pull/1) | 2026-12-12 | Phase 1 complete. |
| ✅ | 01 | [auth-account](specs/01-auth-account.md) | 2 | spec/01-auth-account | [#2](https://github.com/gopakumar-k-a/my-shop/pull/2) | 2026-12-15 | |
| ✅ | 02 | [catalog](specs/02-catalog.md) | 2 | spec/02-catalog | [#3](https://github.com/gopakumar-k-a/my-shop/pull/3) | 2026-12-15 | |
| ✅ | 03 | [cart](specs/03-cart.md) | 2 | spec/03-cart | [#4](https://github.com/gopakumar-k-a/my-shop/pull/4) | 2026-12-15 | |
| ✅ | 04 | [wishlist](specs/04-wishlist.md) | 2 | spec/04-wishlist | [#5](https://github.com/gopakumar-k-a/my-shop/pull/5) | 2026-12-15 | |
| ✅ | 05 | [addresses](specs/05-addresses.md) | 2 | spec/05-addresses | [#6](https://github.com/gopakumar-k-a/my-shop/pull/6) | 2026-12-15 | Phase 2 complete. |
| ✅ | 06 | [wallet-referral](specs/06-wallet-referral.md) | 3 | spec/06-wallet-referral | [#7](https://github.com/gopakumar-k-a/my-shop/pull/7) | 2026-12-15 | |
| ✅ | 07 | [coupons](specs/07-coupons.md) | 3 (customer) + 5 (admin) | spec/07-coupons | [#8](https://github.com/gopakumar-k-a/my-shop/pull/8) | 2026-12-15 | [Report](../spec_implementation_reports/07-coupons.md) |
| ✅ | 08 | [checkout-payments](specs/08-checkout-payments.md) | 3 | spec/08-checkout-payments | [#9](https://github.com/gopakumar-k-a/my-shop/pull/9) | 2026-12-15 | [Report](../spec_implementation_reports/08-checkout-payments.md) |
| ✅ | 09 | [orders](specs/09-orders.md) | 3 | spec/09-orders | [#10](https://github.com/gopakumar-k-a/my-shop/pull/10) | 2026-12-15 | Phase 3 complete. [Report](../spec_implementation_reports/09-orders.md) |
| ✅ | 10 | [reviews](specs/10-reviews.md) | 4 | spec/10-reviews | [#11](https://github.com/gopakumar-k-a/my-shop/pull/11) | 2026-12-15 | [Report](../spec_implementation_reports/10-reviews.md) |
| ✅ | 11 | [content-contact](specs/11-content-contact.md) | 4 | spec/11-content-contact | [#12](https://github.com/gopakumar-k-a/my-shop/pull/12) | 2026-12-15 | Phase 4 complete. [Report](../spec_implementation_reports/11-content-contact.md) |
| ✅ | 12 | [admin-auth-dashboard](specs/12-admin-auth-dashboard.md) | 5 | spec/12-admin-auth-dashboard | [#13](https://github.com/gopakumar-k-a/my-shop/pull/13) | 2026-12-15 | [Report](../spec_implementation_reports/12-admin-auth-dashboard.md) |
| ✅ | 13 | [admin-catalog](specs/13-admin-catalog.md) | 5 | spec/13-admin-catalog | [#14](https://github.com/gopakumar-k-a/my-shop/pull/14) | 2026-12-15 | [Report](../spec_implementation_reports/13-admin-catalog.md) |
| ✅ | 14 | [admin-orders](specs/14-admin-orders.md) | 5 | spec/14-admin-orders | [#15](https://github.com/gopakumar-k-a/my-shop/pull/15) | 2026-12-15 | [Report](../spec_implementation_reports/14-admin-orders.md) |
| ✅ | 15 | [admin-users](specs/15-admin-users.md) | 5 | spec/15-admin-users | [#16](https://github.com/gopakumar-k-a/my-shop/pull/16) | 2026-12-15 | [Report](../spec_implementation_reports/15-admin-users.md) |
| ✅ | 16 | [admin-banners](specs/16-admin-banners.md) | 5 | spec/16-admin-banners | [#17](https://github.com/gopakumar-k-a/my-shop/pull/17) | 2026-12-15 | Phase 5 complete. [Report](../spec_implementation_reports/16-admin-banners.md) |
| ✅ | 17 | [legacy-ui-ux-parity](specs/17-legacy-ui-ux-parity.md) | 5B (UI/UX Parity) | spec/17-legacy-ui-ux-parity | [#18](https://github.com/gopakumar-k-a/my-shop/pull/18) | 2026-12-15 | Phase 5B complete. [Report](../spec_implementation_reports/17-legacy-ui-ux-parity.md) |

## Phase 6: Data migration and cutover

| Status | Task | Notes |
|---|---|---|
| ⬜ | Migration scripts M1–M9 written and tested on a production copy | See [01-data-model.md](01-data-model.md#migration-scripts) |
| ⬜ | Images copied to new storage (M7) | |
| ⬜ | Full end-to-end test against the production copy | |
| ⬜ | Cutover: maintenance window, final dump, scripts, deploy, smoke tests | |
| ⬜ | Domain switched; legacy kept deployable for 1 week | |
| ⬜ | `first_project` archived and made private | |

## Open owner decisions

Answer these before the spec that needs them. Until then, the spec's default is used.

| Decision | Default in spec | Needed by |
|---|---|---|
| Referral rewards: amounts, cap, paid at sign-up or after first delivered order (REF-D1) | ₹50 / ₹100 at sign-up, cap 20 | 01, 06 |
| Return window (ORD-D4) | Instant return within 7 days of delivery | 09 |
| Refund = amount paid, not pre-coupon total (ORD-D2) | Amount paid | 09 |
| Coupon kept as used after cancel or return (CPN-D8) | Kept as used | 07, 09 |
| COD maximum amount (PAY-D12) | No limit | 08 |
| Banner sizes per slot (ABAN-D4) | See spec 16 | 16 |
| About page text (CNT-D7) | Placeholder | 11 |
| Visual styling & UX parity (owner decision) | Match `first_project` UI/UX 1:1 (`views/user/*`, `views/admin/*`, `public/style.css`, `public/admin-assets/css/main.css`) | 13–17 |
