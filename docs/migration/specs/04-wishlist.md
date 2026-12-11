# 04 · Wishlist

**Legacy sources:** `controllers/userController/userWishlistController.js`, `helper/wishlistHelper.js`, views `wishlist`, `singleProduct`.

## Legacy behaviour

- One wishlist per user: `products: [{ productId, size, addedToCart }]`. The same product can appear once **per size**.

| Legacy route | What it does |
|---|---|
| `GET /wishlist` (login required) | Loads the wishlist, works out for each line whether that product and size is in the cart, **saves** that into `addedToCart`, and renders. The page shows "Add to cart" or "In cart" |
| `POST /add-to-wish` `{ size, prId }` (**no login middleware**) | Not logged in: `{ message: 'noUser' }`. Already there: `{ message: 'canAdd' }` (meaning *already added*). Otherwise adds the line: `{ message: 'success' }` |
| `DELETE /remove-from-wishlist?wishIndex=<index>` | Removes by array position |

The product page shows a filled heart when the product is in the wishlist **for the selected size** (`wishlistHelper.wishlistCheck`).

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| WISH-D1 | Removes by array position. | Use the line's `_id`. |
| WISH-D2 | Every page load writes to the database. | Compute `inCart` in the response and stop writing `addedToCart`. |
| WISH-D3 | `canAdd` means "already in the wishlist". | Adding is idempotent: 200 with the existing line. |
| WISH-D4 | No check that the product exists or is visible. | 404 for hidden or missing products. Lines whose product is now hidden are returned with `unavailable: true`. |
| WISH-D5 | Auth is checked inside the controller instead of middleware. | `requireUser` middleware: 401. The web app sends anonymous users to login. |

## Target API

All routes require login.

| Method and path | Body | Result |
|---|---|---|
| `GET /api/v1/wishlist` | | `{ items: [{ id, product: ProductCard, size, inCart, available, unavailable }] }` |
| `POST /api/v1/wishlist/items` | `{ productId, size }` | 201 for a new line, 200 if it already exists |
| `DELETE /api/v1/wishlist/items/:itemId` | | 204 |
| `DELETE /api/v1/wishlist/items?productId=&size=` | | 204. Lets the product page's heart toggle without knowing the line id |

The product detail response (spec 02) includes `wishlistedSizes: ('s'|'m'|'l')[]` for the logged-in user, so the heart can follow the size selector without another request.

## Target pages

- `/wishlist`: a grid of cards with image, name, size, price and stock status. "Add to cart" (calls `POST /cart/items` with quantity 1, then shows "In cart"), and remove.
- Product page: a heart toggle that follows the selected size.

## Acceptance criteria

- Adding the same product and size twice leaves one line and returns 200 the second time.
- Loading the wishlist doesn't write to the database.
- `inCart` is true exactly when the cart has a line with the same product and size.
- Removing by id removes only that line.
- Anonymous requests get 401.
