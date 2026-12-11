# 07 · Coupons

**Legacy sources:** `controllers/adminController/couponController.js`, `userOrderController.loadCheckout` (eligible coupon list), `userOrderController.couponDetails` (apply), `userOrderController.placeOrder` (use), views `admin/coupon`, `user/checkout`.

## Legacy behaviour

### Admin
| Legacy route | What it does |
|---|---|
| `GET /admin/coupon` | All coupons, newest first, with add and edit modals |
| `POST /admin/coupon` | `{ couponName, minPurchase, limitOfCoupon, expiryDate, description, flat, discount }`. Name trimmed and **uppercased**; rejected if the name exists. 200 `{ message: 'Coupon added successfully' }` or `'Coupon name already exists'` |
| `PATCH /admin/coupon` | Same fields plus `id`. Rejects a name used by another coupon (`{ message: 'failed' }`) |
| `PATCH /admin/coupon-status` | `{ couponId, status }` sets `isActive` |

No server validation of the numbers: both `flat` and `discount` can be set, a percentage can exceed 100, values can be negative, and the expiry date can be in the past.

### Customer (checkout)
- **Eligible coupons shown at checkout:** the user isn't in `users`, `limit > 0`, `minimumPurchase ≤ cart subtotal`, `expiryDate > now`, `isActive`.
- **Apply** (`GET /get-coupon-data?name&total`): finds the coupon by **exact** name, and `total` is whatever the page currently shows.
  - The user already used it: `alreadyApplied`.
  - `flatOffer > 0`: the discount is `flatOffer`; if that exceeds `total`: `cantApply`.
  - Otherwise `discountPercent`: the discount is `total × percent / 100`; the browser floors it with `parseInt`.
  - Not found: `notFound`.
  - It does **not** check `isActive`, `expiryDate`, `limit` or `minimumPurchase`.
- **Use:** at order placement, if the browser says a coupon was used, the user is pushed onto `users` and `limit` is decremented by 1. The order stores `couponStatus`, `moneyFromCoupon`, `couponName`, `couponType` (`flat` or `percentage`) and `couponDiscount` (face value), **all from the browser**.
- One coupon per order. Each user can use each coupon once.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| CPN-D1 | Apply ignores active, expiry, limit and minimum purchase. | All rules are checked when quoting **and** again inside the order transaction. |
| CPN-D2 | The name lookup is case-sensitive, but names are stored uppercased, so typing `save10` fails. | Uppercase and trim the input. |
| CPN-D3 | The total and the discount come from the browser. | The discount is computed on the server from the cart subtotal. |
| CPN-D4 | The `limit` decrement isn't atomic, so the last use can be taken twice. | One atomic update: filter `{ _id, isActive: true, limit: { $gt: 0 }, users: { $ne: userId }, expiryDate: { $gt: now } }`, update `{ $inc: { limit: -1 }, $push: { users: userId } }`. If it updates nothing: `COUPON_UNAVAILABLE`. |
| CPN-D5 | `discountPrice` means the discount for flat coupons but the remaining price for percentage ones. | One field, `discount` (rupees off), everywhere. |
| CPN-D6 | No admin validation. | Exactly one of `flatOffer` (≥ 1) or `discountPercent` (1–90). `minimumPurchase` ≥ 0. `limit` ≥ 1. `expiryDate` in the future on create. For flat coupons, `minimumPurchase` must be ≥ `flatOffer`. |
| CPN-D7 | No cap on percentage discounts. | Optional `maxDiscount`. |
| CPN-D8 | A cancelled or returned order keeps the coupon used. | **Keep legacy behaviour** (the coupon stays used and the limit isn't restored). Write it on the order page: "Coupons aren't restored on cancellation". |

## Discount rules (new)

```
subtotal = Σ quantity × current salePrice              (cart lines with no issue)
if flat:        discount = flatOffer
if percentage:  discount = floor(subtotal × discountPercent / 100), capped at maxDiscount if set
discount = min(discount, subtotal)
```
A coupon is applicable when: active, not expired, `limit > 0`, user hasn't used it, `subtotal ≥ minimumPurchase`.
The wallet is applied **after** the coupon (see spec 08).

## Target API

| Method and path | Result |
|---|---|
| `GET /api/v1/checkout/coupons` | Coupons applicable to the current cart: `[{ code, description, type, value, minimumPurchase, expiresAt, discount }]` |
| Applying a coupon | Part of `POST /api/v1/checkout/quote` (`couponCode`), see spec 08. Errors: `COUPON_NOT_FOUND`, `COUPON_EXPIRED`, `COUPON_INACTIVE`, `COUPON_ALREADY_USED`, `COUPON_LIMIT_REACHED`, `COUPON_MIN_PURCHASE` (with `minimumPurchase`) |
| `GET /api/v1/admin/coupons?page=&status=active\|inactive\|expired` | Paged list with `usedCount` (`users.length`) |
| `POST /api/v1/admin/coupons` | `{ code, description, type: 'flat'\|'percentage', value, maxDiscount?, minimumPurchase, limit, expiryDate }`. 409 `COUPON_CODE_TAKEN` |
| `PATCH /api/v1/admin/coupons/:id` | Same, partial |
| `PATCH /api/v1/admin/coupons/:id/status` | `{ isActive }` |

The API maps `type` and `value` to the legacy fields: `flat` → `flatOffer = value, discountPercent = 0`; `percentage` → `discountPercent = value, flatOffer = 0`.

## Target pages

- Checkout: a coupon input with an "Apply" button, a list of applicable coupons (click to apply), the applied coupon shown as a removable chip, and the discount line in the summary.
- `/admin/coupons`: a table (code, type and value, min purchase, uses left, used count, expiry, status toggle), and a create/edit dialog with validation.

## Acceptance criteria

- `save10` applies the coupon `SAVE10`.
- An expired, inactive or exhausted coupon, or one already used by this user, is rejected at quote **and** at order placement, even if it was valid when quoted.
- With `limit: 1` and two users placing orders at the same moment, exactly one order gets the coupon. The other gets `COUPON_UNAVAILABLE`, and its order isn't created.
- A 10% coupon on a ₹1,999 subtotal gives a ₹199 discount. With `maxDiscount: 150` it gives ₹150.
- A ₹500 flat coupon is rejected for a ₹400 subtotal (minimum purchase check) and never makes the total negative.
- Admin can't create a coupon with both types, a percentage over 90, or a past expiry.
