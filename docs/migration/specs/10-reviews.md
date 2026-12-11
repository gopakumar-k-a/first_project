# 10 · Reviews

**Legacy sources:** `controllers/userController/userReviewController.js`, `models/productModel.js` (`review[]`, `avgRating`), views `orderDet` (review form on delivered orders), `singleProduct` (review list).

## Legacy behaviour

- Reviews are embedded in the product: `review: [{ userId, comment, rating, createdAt }]`, plus `avgRating`.
- `POST /createProductReview` `{ rating, comment, productId }` (login required):
  - If this user already reviewed this product: `{ userExist: 'user review exists' }`.
  - Otherwise appends the review, then `avgRating = Σ ratings / count` (written as `(Σ / (count × 5)) × 5`).
- The form appears only on the order detail page for **delivered** orders. The server doesn't check that the user bought the product.
- The product page lists reviews with the reviewer's name (populated from `review.userId`) and shows `avgRating` as stars.
- No editing, no deleting, no admin moderation. No validation of `rating` (it could be 0, 10 or text) or of `comment`.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| REV-D1 | No purchase check. | Only users with a **delivered** order containing the product can review it (a "verified purchase"). Otherwise 403 `REVIEW_NOT_ALLOWED`. |
| REV-D2 | No validation. | `rating` is an integer 1–5; `comment` is 3–1,000 characters, trimmed, stored as plain text (escaped when rendered). |
| REV-D3 | One review per user, and it can never change. | Keep one per user per product, but allow the author to **edit** or **delete** it. |
| REV-D4 | `avgRating` is recomputed in application code after a read (two simultaneous reviews can both be lost). | Add the review with an atomic `$push` guarded by `review.userId: { $ne: userId }`, then recompute `avgRating` and `reviewCount` with an aggregation update on the same document. Round `avgRating` to 1 decimal when returning it. |
| REV-D5 | No moderation. | Admin can hide a review: new optional field `review[].hidden`. Hidden reviews aren't returned and don't count towards the average. (The admin UI for this is a small addition to [13-admin-catalog](13-admin-catalog.md).) |
| REV-D6 | The product page loads every review with the product. | Return the newest 5 with the product; the rest come from a paged endpoint. |

## Target API

| Method and path | Body | Result |
|---|---|---|
| `GET /api/v1/products/:slug/reviews?page=` | | `{ avgRating, reviewCount, distribution: {1..5: count}, items: [{ id, authorName, rating, comment, createdAt, isMine }] }`. `authorName` is the first name and last initial only ("Gopa K.") |
| `POST /api/v1/products/:id/reviews` | `{ rating, comment }` | 201. 409 `REVIEW_EXISTS`; 403 `REVIEW_NOT_ALLOWED` |
| `PATCH /api/v1/products/:id/reviews/mine` | `{ rating?, comment? }` | 200 |
| `DELETE /api/v1/products/:id/reviews/mine` | | 204 |
| `PATCH /api/v1/admin/products/:id/reviews/:reviewId` | `{ hidden }` | 200 (admin) |

`OrderDetail.items[].canReview` (spec 09) is true when the order is delivered and the user hasn't reviewed that product yet.

## Target pages

- Product page: the average, the count, a rating distribution bar, the newest reviews, and "Show more". A "Verified purchase" label on every review (all new ones are).
- `/orders/[id]`: "Write a review" per delivered item opens a dialog with a star picker and a comment box. "Edit your review" when one exists.

## Acceptance criteria

- A user without a delivered order containing the product gets 403.
- A second review by the same user returns 409; editing changes the average correctly.
- Ratings of 4 and 5 give `avgRating 4.5` and `reviewCount 2`. Hiding the 5 gives `4.0` and `1`.
- `rating: 6` and an empty comment are rejected.
- A comment containing `<script>` is shown as text.
