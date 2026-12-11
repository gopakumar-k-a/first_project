# 01 · Data model

The new API uses the **same MongoDB database and collections** as legacy. Until cutover (Phase 6), changes are **add-only**: new fields and new indexes. Nothing is renamed or removed, so the legacy app keeps working against the same data and can be used as a rollback.

Collection names are the Mongoose plurals of the model names in `models/`.

Every array of subdocuments below already has an automatic `_id` per entry (Mongoose default). The new API uses those `_id`s instead of the legacy array positions, and **no data migration is needed for that**.

## users (`models/userModel.js`)

| Field | Type | Notes |
|---|---|---|
| name | String, required | Full name. Legacy stores `first + ' ' + last` and splits on the first space to edit it |
| email | String, required | Not unique in the schema; uniqueness is only checked in code |
| phone | Number, required | Stored as a number, so leading zeros and `+91` are lost |
| password | String, required | bcrypt hash, 10 rounds |
| isAdmin | Boolean, default false | Admins are users with this flag |
| isActive | Boolean, default true | `false` means blocked by an admin |
| createdAt | Date | |
| address[] | subdocs | firstName, lastName, phone, altPhone, houseName, city, state, pincode (Number), landMark, all **required** |
| referralCode | String | 4 digits + 2 uppercase letters or digits, for example `4821K7` |
| referredBy | ObjectId → user | |

**New fields:** `tokenVersion: Number = 0` (see [00-architecture.md](00-architecture.md#auth)), `emailVerifiedAt: Date` (set at registration from now on).
**New indexes:** unique on `email` (lowercased), unique on `referralCode` (sparse). Run M3 first to find duplicates.
**Keep** `phone` as a Number in the database for compatibility, but validate it as a 10-digit Indian mobile number in the API.

## products (`models/productModel.js`)

| Field | Type | Notes |
|---|---|---|
| name | String, required | Uniqueness checked in code only (exact match) |
| category, league, team, brand | ObjectId refs | |
| description | String, required | |
| size.s.quantity, size.m.quantity, size.l.quantity | Number, default 0 | **Stock per size.** Sizes are fixed: `s`, `m`, `l` |
| price.salePrice, price.regularPrice | Number, required | Rupees. `salePrice` is what the customer pays |
| imagesUrl | [String], required | File names in the uploads folder, for example `resized_1701341648481-x.jpg`. Up to 3 per upload |
| isActive | Boolean | Admin can block a product |
| catStatus, leagueStatus, brandStatus | Boolean | **Copies** of the parent category, league and brand `isActive`, so the storefront can filter without lookups. Wrong in existing data because of ACAT-D1 (fixed by M1) |
| review[] | subdocs | userId, comment, rating (1–5), createdAt |
| avgRating | Number | Recomputed when a review is added |
| createdAt | Date | |

**New fields:** `slug: String` (unique, for URLs like `/products/real-madrid-home-24`, from M4), `reviewCount: Number`.
**New indexes:** `{ isActive, catStatus, leagueStatus, brandStatus, createdAt: -1 }`, a unique `slug`, and a text index on `name` + `description` for search.
**Visible on the storefront** means `isActive && catStatus && leagueStatus && brandStatus`. The new API has one helper for this filter. Note there is no `teamStatus`: teams can't be blocked in legacy either.

## categories, leagues, teams (`models/categoryModel.js`, `leagueModel.js`, `teamModel.js`)

`{ name: String, isActive: Boolean = true, createdAt: Date }`. League and team `name` are required. Names are stored **lowercased** when created, but legacy edits don't lowercase them.
**New:** a unique index on the lowercased name for each collection (check for duplicates first).

## brands (`models/brandModel.js`)

`{ name, isActive, imageUrl (required, a 300×300 resized file name), createdAt }`.

## carts (`models/cartModel.js`, model name `Cart`)

`{ userId, products: [{ productId, quantity, size }] }`, one document per user.
**New index:** unique `userId`.
There's no price in the cart. The price always comes from the product at read time (keep it that way).

## wishlists (`models/wishlistModel.js`)

`{ userId, products: [{ productId, size: 's'|'m'|'l', addedToCart: Boolean }] }`.
`addedToCart` is derived (is the same product and size in the cart?) and legacy **writes it to the database every time the wishlist loads**. New: compute it in the response and ignore the stored field.
**New index:** unique `userId`.

## orders (`models/orderModel.js`)

| Field | Type | Notes |
|---|---|---|
| orderId | String | `ORD` + 6 random digits. Uniqueness check is broken (ORD-D5) |
| userId | ObjectId | |
| items[] | `{ productId, quantity, size }` | **No price or name snapshot.** Order pages show the product's *current* price |
| address[] | address subdoc | An **array holding one address** (copied from `user.address[i]`) |
| paymentMethod | `'cod' \| 'upi' \| 'wallet'`, required | `upi` means Razorpay. `wallet` means the wallet covered everything |
| totalAmount | Number, required | **Cart subtotal before coupon and wallet** (server-computed from current prices) |
| amountPaid | Number | Amount left after coupon and wallet, i.e. paid through Razorpay or due on delivery. **Sent by the browser** (PAY-D1) |
| paymentStatus | `pending \| success \| cancelled \| returned` | |
| orderStatus | `pending \| processing \| shipped \| delivered \| cancelled \| returned`, default `pending` | |
| razorId | String | The **Razorpay order id** (`order_...`), or the string `"nill"` for COD and wallet |
| walletStatus, moneyFromWallet | Boolean, Number | Whether the wallet was used, and how much |
| couponStatus, moneyFromCoupon, couponName, couponType, couponDiscount | | Whether a coupon was used, the rupee discount, the coupon name, `flat` or `percentage`, and the face value |
| returnReason | String | |
| orderedAt | Date | |

**New fields (written by the new API, optional on old orders):**
- `items[].unitPrice`, `items[].name`, `items[].image`: a snapshot at purchase time. For old orders without them, the API falls back to the current product.
- `subtotal` (same as `totalAmount`, written for clarity) and `payable` (same as `amountPaid`).
- `razorpayPaymentId`, `razorpaySignatureVerifiedAt`.
- `refund: { amount, toWallet: true, at }`, set once when a refund happens, which makes refunds idempotent.
- `statusHistory[]: { status, at, by: 'user'|'admin'|'system' }`.

Legacy fields keep being written with the same meaning, so the legacy admin and sales report still work during rollback.
**New indexes:** unique `orderId` (after M5), `{ userId, orderedAt: -1 }`, `{ orderedAt: -1 }`.

## wallets (`models/walletModel.js`)

`{ userId, balance: Number, history: [{ amount, type: 'credit'|'debit', createdAt }] }`, one per user (usually created at registration).
**New fields on history entries:** `reason: 'referral_reward' | 'signup_bonus' | 'order_payment' | 'order_refund' | 'admin_adjustment'` and `orderId`. Old entries have neither.
**New index:** unique `userId`.
**Rule:** the balance only changes through one service function, which does an atomic `$inc` plus `$push` and refuses to go below 0.

## coupons (`models/couponModel.js`)

| Field | Notes |
|---|---|
| name | Stored **uppercased** by admin create and edit |
| minimumPurchase | Rupees, compared with the cart subtotal |
| limit | **Remaining** uses across all users. Decremented when an order is placed |
| flatOffer / discountPercent | One of the two is set. `flatOffer` is used if it's > 0, otherwise `discountPercent` |
| users[] | Users who have used it (**untyped array**: legacy pushes the session's string userId) |
| expiryDate, isActive, description, createdAt | |

**New:** `maxDiscount: Number` (optional cap for percentage coupons). A unique index on `name`.
M2 converts `users[]` entries to ObjectIds.

## banners (`models/bannerModel.js`)

`{ name, title (required), subtitle, description, imageUrl, startDate, endDate, targetUrl, isActive }`.
`name` is really a **slot key** that the storefront looks up. The slots used are `home1`, `home2`, `cricketCat`, `footballCat` and `about`. `startDate` and `endDate` are stored but **ignored** by the storefront (CNT-D1).
**New:** `slot` with enum of those five values (M8 copies it from `name`).

## Images

- Product, brand and banner images are **file names** stored in the database. The files are in `first_project/public/admin-assets/uploads/` (about 190 files, tracked in git). Both the original upload and the `resized_` copy are kept. The database points at the resized copy, except for banners, which point at the uploaded cropped file.
- The folder also contains files that aren't catalog images (for example personal photos). **Only migrate files the database refers to** (M7).
- The new API stores the same file names and builds URLs as `PUBLIC_MEDIA_BASE_URL + '/' + fileName`. New uploads get random names (`<uuid>.webp`) instead of `<timestamp>-<originalname>`.

## Migration scripts

Put these in `apps/api/scripts/migrate/`. Each one is **idempotent**, has a `--dry-run` that prints what it would change, and is run against a production copy before cutover.

| ID | Script | What it does |
|---|---|---|
| M1 | `recompute-product-status` | Sets `catStatus`, `leagueStatus` and `brandStatus` on every product from the current `isActive` of its category, league and brand (fixes ACAT-D1 data) |
| M2 | `normalise-coupons` | Uppercases and trims `name`; converts `users[]` to unique ObjectIds |
| M3 | `check-user-uniqueness` | Reports duplicate emails (case-insensitive), phones and referral codes. **Fix duplicates by hand**, then create the unique indexes |
| M4 | `product-slugs` | Generates a unique `slug` from `name` for each product |
| M5 | `check-order-ids` | Reports duplicate `orderId`s (possible because of ORD-D5), suffixes duplicates, creates the unique index |
| M6 | `wallet-consistency` | Reports wallets where `balance` ≠ sum of credits − debits, and users with no wallet. Report only; decide fixes by hand |
| M7 | `copy-images` | Collects every file name referenced by products, brands and banners and copies those files to the new storage. Reports references to missing files |
| M8 | `banner-slots` | Sets `slot` from `name` where it's one of the five known slots; reports the rest |
| M9 | `create-indexes` | Creates all the new indexes listed above, after M3 and M5 pass |
