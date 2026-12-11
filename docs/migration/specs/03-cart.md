# 03 · Cart

**Legacy sources:** `controllers/userController/userCartController.js`, `helper/cartHelper.js`, view `cart`.
**Related:** stock is checked again at checkout ([08-checkout-payments](08-checkout-payments.md)).

## Legacy behaviour

- Login is required for every cart route. There's no guest cart.
- One cart document per user: `products: [{ productId, quantity, size }]`. Prices aren't stored; the cart shows each product's current `salePrice`.

| Legacy route | What it does |
|---|---|
| `GET /user-cart` | Cart page. `?errMessage=true` shows a stock warning (set when checkout found a stock problem) |
| `GET /add-to-cart?productId&qty&size` | If `qty` ≤ stock for that size: adds to the matching product and size line, or creates a line, then redirects to the cart. Otherwise redirects back to the product page **with no message** |
| `DELETE /remove-product?cartId=<index>` | Removes the line at that **array position** |
| `PATCH /cart-quantity?productId&operation=inc\|dec&size` | `inc` if below stock for that size; `dec` if above 1. **Never sends a response** |

`cartHelper.updateQuantity(userId)` returns true only if the cart has lines and every line's quantity is ≤ stock and stock > 0. Checkout uses it.
`cartHelper.cartTotal(userId)` = Σ quantity × current `salePrice`.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| CART-D1 | Adding checks only the new quantity against stock, not existing quantity + new, so the cart can hold more than stock. | Check the combined quantity. Return 409 `INSUFFICIENT_STOCK` with `available`. |
| CART-D2 | Adding is a GET request (prefetching a link could add items). | `POST`. |
| CART-D3 | Removing by array position removes the wrong line if the cart changed in another tab. | Use the line's `_id`. |
| CART-D4 | The quantity endpoint never responds, so the page waits until timeout. | Return the updated cart. |
| CART-D5 | Hidden or blocked products can be added and bought. | Adding a hidden product returns 404. Lines whose product has since been hidden are flagged `UNAVAILABLE` and block checkout until removed. |
| CART-D6 | No limit per line. | At most 10 per line (`MAX_QTY_PER_LINE` in shared constants), and never above stock. |
| CART-D7 | Adding with insufficient stock fails silently. | The product page shows the error message. |

## Target API

All routes require login.

| Method and path | Body | Result |
|---|---|---|
| `GET /api/v1/cart` | | `Cart` |
| `POST /api/v1/cart/items` | `{ productId, size: 's'\|'m'\|'l', quantity }` | 200 `Cart` (merges into the existing line for that product and size) |
| `PATCH /api/v1/cart/items/:itemId` | `{ quantity }` (1…10) | 200 `Cart`; 409 `INSUFFICIENT_STOCK` |
| `DELETE /api/v1/cart/items/:itemId` | | 200 `Cart` |

**Cart:**
```
{
  items: [{ id, product: ProductCard, size, quantity, unitPrice, lineTotal,
            issue: null | 'OUT_OF_STOCK' | 'INSUFFICIENT_STOCK' | 'UNAVAILABLE', available }],
  itemCount,       // sum of quantities, for the header badge
  subtotal,        // sum of lineTotal for lines without an issue
  canCheckout      // items.length > 0 and no line has an issue
}
```

The `cartTotal` and `updateQuantity` helpers become one `cartService.evaluate(userId)` that checkout reuses.

## Target pages

- `/cart`: lines with image, name, size, unit price, a quantity stepper (disabled at the limits), line total, and remove. A summary with subtotal and a "Checkout" button (disabled when `canCheckout` is false, with the reason shown on the affected lines). An empty state with a link to the shop.
- Header: cart icon with `itemCount`.
- Product page: "Add to cart" shows a toast and updates the header count; it doesn't navigate away. Logged-out users are sent to `/login?next=<product url>`.

## Acceptance criteria

- With stock M = 3 and 2 in the cart, adding 2 more returns `INSUFFICIENT_STOCK` with `available: 1`.
- Adding the same product and size twice gives one line with the combined quantity.
- Two tabs: removing line A in tab 1, then removing line B in tab 2 by id, removes exactly A and B.
- When an admin blocks a product that's in a cart, the line shows `UNAVAILABLE` and `canCheckout` is false.
- Every cart endpoint returns a response, and every request gets a reply.
- Anonymous requests get 401.
