# 08 · Checkout and payments

**Legacy sources:** `controllers/userController/userOrderController.js` (`loadCheckout`, `couponDetails`, `walletApply`, `placeOrder`, `onlinePayment`), `helper/cartHelper.js`, view `user/checkout.ejs` (all the money math runs in its inline scripts).
**Related:** [03-cart](03-cart.md), [05-addresses](05-addresses.md), [06-wallet-referral](06-wallet-referral.md), [07-coupons](07-coupons.md), [09-orders](09-orders.md).

This is the highest-risk module. **The browser never sends an amount the server trusts.**

## Legacy behaviour

### Checkout page (`GET /checkout`)
1. `updateQuantity` checks stock for every cart line. Any problem redirects to `/user-cart?errMessage=true`.
2. Renders the cart (current prices), the user's addresses (radio buttons, by index), the applicable coupons, and the wallet balance (only if a wallet exists).

### In the browser (`checkout.ejs`)
- **Coupon:** calls `/get-coupon-data` with the displayed total, then subtracts the discount from the displayed total.
- **Wallet checkbox:** calls `/get-wallet-data` with the displayed total, subtracts `moneyRequired` from it. If the total reaches 0, the COD, UPI and coupon sections are hidden. Unchecking reloads the page (which also drops the coupon).
- **Payment methods:** Cash on Delivery (`cod`, default) and "UPI" (`upi`, which is really Razorpay checkout and supports every Razorpay method). If the wallet covers everything, the method sent is `wallet`.
- An address must exist. Otherwise "please add a address before proceeding".
- A SweetAlert "Place Order?" confirmation, then:
  - **COD or wallet:** `POST /place-order` straight away.
  - **Razorpay:** `POST /online-payment { totalAmount: <displayed total> }` → the server checks stock and creates a Razorpay order for `parseInt(totalAmount) × 100` paise, INR, receipt `"order_rcptid_11"` → the browser opens Razorpay checkout with a **hard-coded test key** → on success the handler calls `POST /place-order` with `razId = <razorpay order id>`. No payment id and no signature are sent. On failure, seven `alert()` popups appear.

### Placing the order (`POST /place-order`)
Body from the browser: `paymentMethod, indexOfAddress, razId, amountPaid, walletStatus, moneyFromWallet, couponStatus, moneyFromCoupon, couponName, couponType, couponDiscount` (plus an unused `totalAmount`).
1. Stock check again; failure gives `{ message: 'noStock' }`, and the browser goes to the cart.
2. `totalAmount = cartTotal()` (the server-computed subtotal).
3. `paymentStatus`: `upi` → `success`, `wallet` → `success`, `cod` → `pending`.
4. Address = `user.address[indexOfAddress]`.
5. `orderId = 'ORD' + 6 random digits` (the uniqueness check is broken, see ORD-D5).
6. For each line: `product.size[size].quantity -= quantity` and save (one product at a time).
7. If `walletStatus`: wallet balance −= `moneyFromWallet`, plus a debit entry.
8. If `couponStatus`: push the user onto the coupon's `users`, and `limit--`.
9. Save the order with every field as sent. Empty the cart. `{ message: 'success' }` → the browser goes to the order list.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| PAY-D1 | Wallet, coupon and paid amounts come from the browser. A negative `moneyFromWallet` increases the balance; any coupon amount can be claimed. | The server computes every amount (the quote, below). The order request carries only **choices**: address, coupon code, use wallet yes or no, payment method. |
| PAY-D2 | Razorpay orders are marked paid without verifying anything. | Mark paid only after **HMAC-SHA256 signature verification** (`razorpay_order_id + "|" + razorpay_payment_id` with the key secret), or the `payment.captured` / `order.paid` **webhook** (verified with the webhook secret). |
| PAY-D3 | The Razorpay amount comes from the browser. | The Razorpay order amount = the server's `payable × 100`. When marking paid, also check the payment's amount and currency match. |
| PAY-D4 | Stock is checked, then decremented separately per product, so two buyers can both get the last item and stock can go negative. | A conditional decrement per line: `updateOne({ _id, ['size.'+s+'.quantity']: { $gte: q } }, { $inc: { ['size.'+s+'.quantity']: -q } })`. If any line matches nothing, the transaction aborts with `OUT_OF_STOCK`. |
| PAY-D5 | No transaction, so a failure part-way leaves stock decremented, the wallet debited, or the coupon used, with no order. | One **MongoDB transaction** (Atlas supports them) covers stock, coupon, wallet, order creation and emptying the cart. |
| PAY-D6 | If the browser closes after paying but before `/place-order`, the customer has paid and there's no order. | The order is created **before** payment (reserving stock) and marked paid by the verify call **or** the webhook, whichever comes first. Unpaid orders expire (below). |
| PAY-D7 | The receipt is always `order_rcptid_11`. | Receipt = our `orderId`. |
| PAY-D8 | The address is picked by array position; no address crashes the request. | `addressId`; 400 `ADDRESS_REQUIRED`. |
| PAY-D9 | Blocked products can be bought. | Lines with an issue (spec 03) block checkout. |
| PAY-D10 | The test key is hard-coded in the view; seven `alert()`s on failure. | The quote and order responses carry the public key id. Failure shows one message with "Try again" and "Choose another method". |
| PAY-D11 | Orders store no price snapshot. | Store `items[].unitPrice`, `name` and `image` (data model). |
| PAY-D12 | COD is allowed for any amount. | **Keep**, but add a config value `COD_MAX_AMOUNT` (default off). |

## Order of calculation (new)

```
subtotal       = Σ quantity × salePrice                   (spec 03)
couponDiscount = per spec 07, or 0
afterCoupon    = subtotal − couponDiscount
walletApplied  = useWallet ? min(walletBalance, afterCoupon) : 0
payable        = afterCoupon − walletApplied
paymentMethod  = payable == 0 ? 'wallet' : chosen ('cod' | 'razorpay')
```
Legacy order fields are written as: `totalAmount = subtotal`, `moneyFromCoupon = couponDiscount`, `moneyFromWallet = walletApplied`, `amountPaid = payable`, `paymentMethod = 'upi'` for Razorpay (the legacy enum value), `razorId = razorpay order id` or `"nill"`.

## Target API

| Method and path | Body | Result |
|---|---|---|
| `POST /api/v1/checkout/quote` | `{ addressId?, couponCode?, useWallet }` | `Quote`. Read-only. The page calls it whenever a choice changes |
| `POST /api/v1/orders` | `{ addressId, couponCode?, useWallet, paymentMethod: 'cod'\|'razorpay', expectedPayable }` | 201 `{ order, payment? }`. Recomputes the quote; if it differs from `expectedPayable`: 409 `PRICE_CHANGED` with the new quote. Other errors: `OUT_OF_STOCK`, `COUPON_*`, `INSUFFICIENT_WALLET_BALANCE`, `ADDRESS_REQUIRED`, `CART_EMPTY` |
| `POST /api/v1/payments/razorpay/verify` | `{ orderId, razorpayOrderId, razorpayPaymentId, razorpaySignature }` | 200 `{ order }`. Idempotent. 400 `PAYMENT_VERIFICATION_FAILED` |
| `POST /api/v1/payments/razorpay/webhook` | Razorpay event | 200. Raw-body route, signature checked, idempotent |
| `POST /api/v1/orders/:id/payment/retry` | | A new Razorpay order for an unpaid, unexpired order |

**Quote:** `{ items, subtotal, coupon: { code, discount } | null, walletBalance, walletApplied, payable, paymentMethods: ['cod','razorpay'] or ['wallet'], issues: [], razorpayKeyId }`.

**`POST /orders` with `cod` or `wallet`:** in one transaction: decrement stock, use the coupon, debit the wallet (`reason: order_payment`), create the order (`orderStatus: pending`; `paymentStatus: pending` for COD, `success` for wallet), empty the cart. Then send a confirmation email (outside the transaction).

**With `razorpay`:** the same transaction, but `paymentStatus: pending`, then create the Razorpay order (amount `payable × 100`, receipt `orderId`) and return `payment: { keyId, razorpayOrderId, amount, currency: 'INR' }`. The cart is emptied when the order is created.

**Marking paid** (verify or webhook): `findOneAndUpdate({ _id, paymentStatus: 'pending' }, { paymentStatus: 'success', razorpayPaymentId, razorpaySignatureVerifiedAt })`. The second caller finds nothing and returns the current order.

**Expiry:** a job every 5 minutes finds Razorpay orders still `paymentStatus: pending` after **30 minutes**. Before cancelling, it asks Razorpay for the order's payments: if one was captured, it marks the order paid; otherwise it cancels the order, restocks, refunds `walletApplied` to the wallet (`reason: order_refund`), and adds `statusHistory { status: 'cancelled', by: 'system' }`. The coupon stays used (same as CPN-D8).

## Target pages

- `/checkout`: address cards (default preselected, "Add new" dialog), coupon box, "Use wallet balance (₹X available)" toggle, payment method radio buttons (hidden when the wallet covers everything), and a summary (subtotal, coupon, wallet, **payable**) that always comes from the latest quote. "Place order" is disabled while a quote is loading.
- Razorpay: load `checkout.js` only on this page. The handler calls verify, then goes to `/orders/[id]?placed=1`. On dismiss or failure: the order stays pending, and the page shows retry options until it expires.
- `/orders/[id]?placed=1`: an order confirmation banner.

## Acceptance criteria

Each one is an API integration test, with Razorpay calls mocked at the HTTP boundary.

- **COD:** ₹1,500 subtotal, no coupon or wallet → order with `amountPaid 1500`, `paymentStatus pending`, stock decremented, cart empty.
- **Wallet covers everything:** balance 2,000, subtotal 1,500 → `paymentMethod wallet`, wallet 500, one debit of 1,500 with `orderId`.
- **Wallet + Razorpay:** balance 300, subtotal 1,500, 10% coupon → discount 150, wallet 300, payable 1,050; the Razorpay order amount is 105,000 paise.
- **Tampering:** sending `moneyFromWallet: -5000` or any amount fields has no effect (they aren't in the schema; extra fields are rejected).
- **No verification, no payment:** an order with `paymentMethod razorpay` stays `pending` until a valid signature or webhook arrives; an invalid signature returns 400 and changes nothing.
- **Verify and webhook both arrive:** the order is marked paid once, with one `statusHistory` entry.
- **Last item race:** stock 1, two simultaneous orders → exactly one succeeds; the other gets `OUT_OF_STOCK`, with its wallet and coupon untouched.
- **Price changed between quote and order:** 409 `PRICE_CHANGED`, no order.
- **Expiry:** an unpaid Razorpay order older than 30 minutes is cancelled, its stock restored and its wallet portion refunded, **unless** Razorpay reports a captured payment, in which case it's marked paid.
- **Snapshot:** the order stores each line's unit price; later price changes don't change the order's totals or display.
