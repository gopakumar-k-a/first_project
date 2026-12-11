# 06 · Wallet and referral

**Legacy sources:** `models/walletModel.js`, `userController.checkOtp` (referral rewards), `userController.loadUserDashboard` (`goto=user wallet`), `userOrderController.walletApply`, `placeOrder`, `cancelOrder`, `returnOrder`, `adminController/orderController.changeOrderStatus`, views `userWallet`, `userSidebar`, `checkout`.
**Related:** how the wallet is used at checkout is in [08-checkout-payments](08-checkout-payments.md); refunds are in [09-orders](09-orders.md) and [14-admin-orders](14-admin-orders.md).

## Legacy behaviour

### Wallet
- One wallet per user: `{ balance, history: [{ amount, type: 'credit'|'debit', createdAt }] }`.
- Created at registration (see below). Also created on the fly when a refund finds no wallet.
- **Credits:** referral rewards; refunds of `order.totalAmount` on a customer cancel (only for `upi` and `wallet` orders), on any customer return, and on an admin cancel (only `upi` and `wallet` orders).
- **Debits:** at order placement, `moneyFromWallet` as **sent by the browser**.
- Every change is read → modify → `save()`, with no atomic update.
- `GET /user-dashboard?goto=user wallet` shows the balance and the whole history. The `sort`, `skip` and `limit` in the query apply to wallet documents, not to history entries, so they do nothing.
- Checkout `GET /get-wallet-data?total&couponCheck` returns `moneyRequired = min(balance, total)` and a display-only remaining balance. With no wallet the request **never gets a response**; with `total ≤ 0` it throws (`moneyRequired` isn't defined in that branch).

### Referral
- Every user gets a `referralCode` at registration (4 digits + 2 characters), shown in the account sidebar with a copy button.
- Registering with a valid code: the **referrer** gets a ₹50 credit (wallet created if missing), and the **new user** starts with a ₹100 balance and one ₹100 credit entry.
- Registering without a code (or with an invalid one): the new user's wallet starts at ₹0.
- No other conditions: rewards are paid at sign-up, with no limit per referrer.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| WAL-D1 | Read-modify-write updates, so two simultaneous changes can lose one. | Every change goes through `walletService.credit` and `walletService.debit`, which use one atomic `findOneAndUpdate` with `$inc` and `$push`, and run inside the caller's transaction. Debits use the filter `balance >= amount` and fail with `INSUFFICIENT_WALLET_BALANCE`. |
| WAL-D2 | The debit amount comes from the browser, and a negative value adds money (PAY-D1). | Amounts are computed on the server and must be positive integers. |
| WAL-D3 | History entries have no reason or order link. | New entries include `reason` and `orderId` (see data model). The UI shows "Refund for ORD123456" and similar. Old entries show "Credit" or "Debit". |
| WAL-D4 | History isn't sorted or paged. | Newest first, 20 per page. |
| WAL-D5 | Refund amounts are wrong (they refund `totalAmount`, the subtotal before coupon). | Defined in [09-orders](09-orders.md#refund-rules). |
| WAL-D6 | The wallet endpoint hangs or throws (see above). | Replaced by the checkout quote (spec 08). |
| WAL-D7 | No wallet for some users. | Create it lazily on first read or first credit (upsert). M6 reports existing inconsistencies. |
| REF-D1 | Rewards are paid at sign-up with no limits, so creating throwaway accounts earns money. | **Open question for the owner.** Default: keep legacy amounts (₹50 referrer, ₹100 new user) and timing, but make the amounts configurable (`REFERRAL_REFERRER_REWARD`, `REFERRAL_REFEREE_REWARD`), and cap rewards at 20 per referrer. A stricter option is to pay the referrer only after the new user's first delivered order. |

## Target API

| Method and path | Result |
|---|---|
| `GET /api/v1/me/wallet?page=` | `{ balance, history: { items: [{ id, amount, type, reason, orderId, orderCode, createdAt }], page, totalPages } }` |
| `GET /api/v1/me/referral` | `{ code, rewardsEarned, referredCount }` |

Internal (not HTTP):
```
walletService.credit(userId, amount, reason, { orderId?, session })
walletService.debit(userId, amount, reason, { orderId?, session })   // throws INSUFFICIENT_WALLET_BALANCE
referralService.applyAtRegistration(newUserId, referralCode, { session })
```

## Target pages

- `/account/wallet`: balance at the top, history table (date, description, +/− amount), pagination.
- `/account`: referral code with copy and share buttons ("Share your code and get ₹50 when a friend signs up; they get ₹100").

## Acceptance criteria

- Two debits that together exceed the balance, sent at the same time: one succeeds and one fails. The balance never goes negative.
- A negative or fractional amount can't reach `walletService`.
- Registration with a valid referral code: referrer +50 with reason `referral_reward`; new user balance 100 with reason `signup_bonus`. Both happen, or neither does, together with creating the user.
- After 20 rewards a referrer gets no more (if the cap is adopted).
- The wallet history is newest first and paged.
- For every wallet, the sum of credits minus debits in the history equals the balance (checked by a test helper after each scenario).
