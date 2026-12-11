# 09 · Orders (customer side)

**Legacy sources:** `controllers/userController/userOrderController.js` (`cancelOrder`, `returnOrder`, `orderDetails`), `userController.loadUserDashboard` (`goto=user orders`), views `userOrders`, `orderDet`.
**Related:** admin status changes are in [14-admin-orders](14-admin-orders.md), wallet credits in [06-wallet-referral](06-wallet-referral.md), reviews from the order page in [10-reviews](10-reviews.md).

## Legacy behaviour

| Legacy route | What it does |
|---|---|
| `GET /user-dashboard?goto=user orders&page=` | The user's orders, newest first, **10 per page**, with products. Shows order id, date, status, total, and a cancel button for pending, processing and shipped orders |
| `GET /order-details?_id=` | One order (filtered by the logged-in user). Items with **current** product price and image, address, payment method, coupon and wallet lines, status. Buttons: **Download Invoice** (`window.print()`), **Cancel** (pending, processing, shipped), **Return** (delivered, with a reason dialog). For delivered orders, a review form per product |
| `PATCH /cancel-order` `{ id }` | Restocks every line (the saves aren't awaited), sets `orderStatus` and `paymentStatus` to `cancelled`. For `upi` and `wallet` orders, credits **`totalAmount`** to the wallet. COD orders get no refund, **including any wallet part** |
| `PATCH /return-order` `{ id, returnReason }` | Restocks every line, sets both statuses to `returned`, stores the reason, credits **`totalAmount`** to the wallet. No approval step, no time limit |

The server checks neither who owns the order nor its current status. Those rules exist only in the page (which buttons are shown).

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| ORD-D1 | Cancel and return accept any order id and any status. Repeating the request refunds and restocks again each time. | Look up the order by `{ _id, userId }`. Allowed transitions only (below). The status change and refund happen in one transaction, guarded by the current status in the update filter, so a repeat does nothing. |
| ORD-D2 | The refund is `totalAmount` (subtotal **before** the coupon), so customers who used a coupon get back more than they paid. | Refund what was actually paid (rules below). |
| ORD-D3 | COD orders that used the wallet lose the wallet part on cancel. | The wallet part is always refunded. |
| ORD-D4 | Returns are instant, with no time limit. | **Owner decision.** Default: keep returns instant (no approval step), but only within `RETURN_WINDOW_DAYS` (default 7) of delivery. The delivery date comes from `statusHistory`; for old orders without history, use `orderedAt`. |
| ORD-D5 | The order id uniqueness check queries `orderID` (wrong field name), so duplicates are possible. | Unique index on `orderId`; generate with `crypto.randomInt`, retry on a duplicate-key error. Keep the `ORD` + 6 digits format. |
| ORD-D6 | Restock saves aren't awaited and errors are lost. | Restock with `$inc` inside the transaction. |
| ORD-D7 | Order pages show today's price. | Use the snapshot (`items[].unitPrice`); fall back to the current price only for old orders. |
| ORD-D8 | Cancel is allowed while `shipped`. | **Keep** (legacy UI allows it). |
| ORD-D9 | No status timeline. | `statusHistory` (data model). Old orders show only the current status. |
| ORD-D10 | The invoice is a printed web page. | Keep a print-friendly invoice page. A PDF can come later. |

### Allowed customer actions

| Current `orderStatus` | Cancel | Return |
|---|---|---|
| pending, processing, shipped | ✅ | ❌ |
| delivered | ❌ | ✅ within the return window |
| cancelled, returned | ❌ | ❌ |

A Razorpay order whose payment is still `pending` can also be cancelled. It refunds only the wallet part (nothing was paid online).

### Refund rules

```
paidOnline   = paymentMethod == 'upi' && paymentStatus == 'success' ? amountPaid : 0
paidOnDeliv  = paymentMethod == 'cod' && orderStatus was 'delivered' ? amountPaid : 0
refund       = moneyFromWallet + paidOnline + paidOnDeliv
```
- The refund always goes to the **wallet** (legacy behaviour), with `reason: order_refund`, `orderId`, and `order.refund = { amount, toWallet: true, at }`.
- If `order.refund` is already set, no refund happens.
- Restock adds each line's quantity back to its size.
- The coupon isn't restored (CPN-D8).
- `paymentStatus` becomes `cancelled` or `returned` (legacy values).

> Behaviour change to announce: customers who used a coupon get back what they paid, not the pre-coupon total.

## Target API

All routes require login and only ever see the user's own orders.

| Method and path | Body | Result |
|---|---|---|
| `GET /api/v1/orders?page=` | | Paged `OrderSummary` (10 per page, newest first): `{ id, orderCode, placedAt, status, paymentStatus, payable, itemCount, firstItemImage }` |
| `GET /api/v1/orders/:id` | | `OrderDetail`: the summary plus `items[{ productId, slug, name, image, size, quantity, unitPrice, lineTotal, canReview }]`, `address`, `paymentMethod`, `subtotal`, `couponDiscount`, `couponCode`, `walletApplied`, `payable`, `refund`, `statusHistory`, `actions: { canCancel, canReturn, returnDeadline }` |
| `POST /api/v1/orders/:id/cancel` | `{ reason? }` | 200 `OrderDetail`; 409 `ORDER_NOT_CANCELLABLE` |
| `POST /api/v1/orders/:id/return` | `{ reason }` (required, 5–500 characters) | 200 `OrderDetail`; 409 `ORDER_NOT_RETURNABLE` or `RETURN_WINDOW_CLOSED` |

`:id` accepts the Mongo id or the `ORD…` code.

## Target pages

- `/orders`: a list with status badges, pagination, and an empty state.
- `/orders/[id]`: a status timeline, items (with a "Write a review" link on delivered orders), address, payment breakdown, refund line if any, and Cancel and Return buttons with confirmation dialogs (return asks for a reason). Shows "Coupons aren't restored on cancellation" next to cancel when a coupon was used.
- `/orders/[id]/invoice`: a print-friendly invoice (seller details, order code, date, address, lines, totals) and a "Print" button.

Redirect legacy URLs: `/user-dashboard?goto=user+orders` → `/orders`, `/order-details?_id=X` → `/orders/X`.

## Acceptance criteria

- Another user's order id returns 404 for view, cancel and return.
- Cancelling twice: the second request returns 409, and the wallet is credited once.
- A pending Razorpay order with subtotal 1,500, coupon 150 and wallet 300, cancelled before payment → refund 300 (wallet part only).
- The same order after payment success, cancelled → refund 1,350 (300 + 1,050), not 1,500.
- A COD order with 200 from the wallet, cancelled while processing → refund 200.
- A delivered COD order with `amountPaid 800` and no wallet, returned within 7 days → refund 800; after 7 days → `RETURN_WINDOW_CLOSED`.
- Cancel and return restock exactly the ordered quantities per size.
- The order detail shows the price paid even after the product's price changes.
