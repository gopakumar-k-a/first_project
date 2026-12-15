# 14 · Admin: orders

**Legacy sources:** `controllers/adminController/orderController.js`, views `admin/allOrders`, `singleOrderDetails`, `orderDetails`.
**Related:** refund rules in [09-orders](09-orders.md#refund-rules), payments in [08-checkout-payments](08-checkout-payments.md).

## Legacy behaviour

| Legacy route | What it does |
|---|---|
| `GET /admin/all-orders?page=` | Every order, newest first, **10 per page**: order id, total, status, payment method, date, view link |
| `GET /admin/single-order-details?_id=` | One order with the customer and products: items, address, payment details, coupon and wallet, and a **status dropdown** |
| `GET /admin/order-details?id=<userId>` | All orders of one user (linked from the user list), each with a status dropdown. The page also contains leftover theme placeholder content |
| `PATCH /admin/change-order-status` `{ idOforder, orderStatusSelect }` | Sets the status to **any** of pending, processing, shipped, delivered, cancelled, from **any** current status |

Side effects of a status change:
- **To `cancelled`:** restocks every line (saves not awaited), sets `paymentStatus: cancelled`, and for `upi` and `wallet` orders credits `totalAmount` to the wallet. Choosing `cancelled` again **repeats the restock and refund**.
- **COD orders:** `paymentStatus` becomes `pending` for pending, processing or shipped; `success` for delivered; `cancelled` for cancelled.
- **UPI and wallet orders:** `paymentStatus` becomes `success` for any status except cancelled, so an **unpaid** Razorpay order would be marked paid by an admin status change.
- An order can go back from `delivered` or `cancelled` to `pending`, with no restock reversal and no refund reversal.
- `returned` isn't offered in the dropdown.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| AORD-D1 | Any status can change to any other; cancelling again refunds and restocks again. | Allowed transitions only (table below). Cancellation uses the same transactional, idempotent cancel service as the customer (spec 09). |
| AORD-D2 | A status change marks Razorpay orders paid. | Status changes never set `paymentStatus: success` for Razorpay; only payment verification does (spec 08). COD becomes `success` when delivered (legacy behaviour kept). |
| AORD-D3 | The refund amount is `totalAmount`. | Refund rules from spec 09. |
| AORD-D4 | No record of who changed what. | `statusHistory` entries with `by: 'admin'` and the admin's user id. Optional note. |
| AORD-D5 | No search or filters. | Search by order code, customer email or phone; filter by status, payment method, payment status, date range. 20 per page. |
| AORD-D6 | No customer notification. | Email the customer on shipped, delivered and cancelled (a simple template; failures are logged and don't block the change). |
| AORD-D7 | The per-user order page duplicates the order list. | Replaced by the order list filtered by customer (`?customer=<userId>`). |

### Allowed admin transitions

| From | To |
|---|---|
| pending | processing, cancelled |
| processing | shipped, cancelled |
| shipped | delivered, cancelled |
| delivered | (none; returns are a customer action, spec 09) |
| cancelled, returned | (none) |

Moving a Razorpay order whose payment is still `pending` to `processing` or beyond is refused (409 `PAYMENT_PENDING`).

## Target API (all `requireAdmin`)

| Method and path | Notes |
|---|---|
| `GET /api/v1/admin/orders?q&status&paymentMethod&paymentStatus&customer&from&to&page` | Paged: `{ id, orderCode, customer: { id, name, email }, placedAt, status, paymentMethod, paymentStatus, payable, itemCount }` |
| `GET /api/v1/admin/orders/:id` | The customer `OrderDetail` (spec 09) plus customer contact details, `razorpayOrderId`, `razorpayPaymentId`, and `statusHistory` with admin names |
| `POST /api/v1/admin/orders/:id/status` | `{ status, note? }` → 200 order; 409 `INVALID_TRANSITION` or `PAYMENT_PENDING` |

## Target pages

- `/admin/orders`: a table with filters, search, and status and payment badges.
- `/admin/orders/[id]`: order details, a timeline, customer card (link to the customer's other orders), payment card (Razorpay ids), and **action buttons for the allowed next statuses only** (for example "Mark as shipped"), with confirmation for cancel showing the refund amount.

## Acceptance criteria

- `delivered → pending` returns `INVALID_TRANSITION`.
- Cancelling the same order twice refunds and restocks once.
- An unpaid Razorpay order can't be moved to processing; cancelling it refunds only the wallet part.
- Delivering a COD order sets `paymentStatus: success`.
- Every change adds a `statusHistory` entry with the admin's id.
- Filtering by `status=shipped&paymentMethod=cod` returns only matching orders.

## UI/UX parity requirement
Match the legacy admin layout, tables, cards, and detail UX (`public/admin-assets/css/main.css`, `views/admin/sideNav.ejs`, `views/admin/header.ejs`, `views/admin/allOrders.ejs`, `views/admin/singleOrderDetails.ejs`) using Next.js/React components while enforcing `AORD-D1`..`AORD-D7`.
