# 12 · Admin: login, dashboard and sales report

**Legacy sources:** `controllers/adminController/adminController.js` (`loadLogin`, `checkAdmin`, `logout`, `loadDashboard`, `loadSalesReport`, `dateOfSalesReport`), `middleware/adminAuth.js`, views `admin/adminLogin`, `adminDashboard`, `salesReport`, `sideNav`, `header`.

## Legacy behaviour

### Login
- `GET /admin`: login page (already logged-in admins are redirected to the dashboard).
- `POST /admin` `{ email, password }`: both required, email format checked, looks up `{ email, isAdmin: true }`, compares the password, sets `session.isAdmin = email`, redirects to `/admin/dashboard`. Errors re-render the page with a message. An **unknown email crashes** (`null.isAdmin`), giving a 500.
- `GET /admin/logout`: destroys the **whole session**, which also logs out a customer session in the same browser.
- Every other admin route uses `adminAuth.isLogin` (redirect to `/admin`), **except `POST /admin/edit-league`** (ADM-D1, see spec 13).
- There's no way to create an admin in the app: an admin is a user document with `isAdmin: true`, set directly in the database.

### Dashboard (`GET /admin/dashboard`)
- Cards: total orders, total products, total categories, **this month's revenue** (sum of `totalAmount` for every order this month, **any status**, including cancelled), **total collection** (sum of `totalAmount` where `paymentStatus = success`).
- Charts (Chart.js): new users, orders and products **per month**, grouped by month number only, so all years are added together. An order-status chart: pending, processing, shipped, delivered, cancelled (returned isn't counted).
- A print button (`window.print()`).

### Sales report (`GET /admin/salesreport?fromDate&toDate&page`)
- Range defaults to the last 30 days. Filter: `orderedAt >= from && orderedAt < to`, where `to` is midnight at the **start** of the chosen day, so the last day is excluded.
- A table, 15 per page: number, order id, customer name, total, status, date, view link. A second, unpaged table is used for printing.
- Summary: total orders, counts per status, COD and UPI order counts, COD and UPI amounts with `paymentStatus success`. **Total revenue = COD success + UPI success**, so wallet-paid orders are left out.
- "Download" is `window.print()`.
- `POST /admin/dateofsalesreport` only redirects with the dates in the query.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| ADM-D2 | An unknown admin email crashes login. | Same login endpoint as customers (spec 01, AUTH-D11). The admin page checks `role === 'admin'` in the response; non-admins see "This account doesn't have admin access". |
| ADM-D3 | Admin logout also logs out the customer session. | One cookie, one identity. Logging out logs out (an admin is one user). |
| ADM-D4 | No way to create an admin. | A CLI script `npm run admin:create -- --email …` (prompts for a password) and `admin:grant --email …`. No HTTP endpoint. |
| ADM-D5 | This month's revenue includes cancelled and returned orders. | Revenue definitions below, used by both the dashboard and the sales report. |
| ADM-D6 | Monthly charts add all years together. | Charts take a `year` (default the current year) and group by year and month. |
| ADM-D7 | The status chart leaves out `returned`. | Include every status. |
| ADM-D8 | The sales report excludes the "to" day. | Inclusive range: `orderedAt >= startOfDay(from)` and `< startOfDay(to + 1 day)`, in **Asia/Kolkata** time. |
| ADM-D9 | Sales report revenue leaves out wallet payments. | Revenue definitions below. Show the split by method (COD, Razorpay, wallet). |
| ADM-D10 | "Download" just prints. | **CSV export** of the report rows plus a print-friendly page. (PDF and Excel later if needed.) |
| ADM-D11 | Admin login isn't rate-limited. | Same limits as customer login. Also log admin logins (time, IP). |

### Revenue definitions (new, one implementation)

- **Gross sales:** Σ `subtotal` (legacy `totalAmount`) of orders placed in the range, excluding orders cancelled before payment.
- **Net revenue:** Σ (`moneyFromWallet` + `amountPaid` if paid) − Σ `refund.amount`, for orders in the range. "Paid" means Razorpay `success`, wallet, or COD delivered.
- **Discounts:** Σ `moneyFromCoupon`.
- **Orders by status** and **by payment method**: counts.

These match the order and refund rules in specs 08 and 09. Legacy orders without `refund` use: refunded if the status is `cancelled` or `returned` and the payment method isn't COD. Note this in the UI as "estimated for orders before <cutover date>".

## Target API (all `requireAdmin`)

| Method and path | Result |
|---|---|
| `GET /api/v1/admin/dashboard?year=` | `{ cards: { ordersTotal, productsTotal, categoriesTotal, revenueThisMonth, revenueAllTime }, monthly: { users[12], orders[12], products[12], revenue[12] }, ordersByStatus: { pending…returned } }` |
| `GET /api/v1/admin/reports/sales?from=&to=&page=` | `{ range, summary: { grossSales, netRevenue, discounts, ordersByStatus, byMethod: { cod:{count,amount}, razorpay:{…}, wallet:{…} } }, items: [{ id, orderCode, customerName, customerEmail, placedAt, status, paymentMethod, subtotal, discount, wallet, payable }], page, totalPages }` |
| `GET /api/v1/admin/reports/sales.csv?from=&to=` | `text/csv` with every row in the range |

## Target pages

- `/admin/login`: email and password form (uses the shared login endpoint).
- `/admin`: the dashboard: cards, a year picker, line and bar charts (Recharts), a status donut chart.
- `/admin/reports/sales`: a date range picker with presets (today, 7 days, 30 days, this month, custom), summary cards, a paged table, "Export CSV", and "Print".
- The admin layout: sidebar (Dashboard, Orders, Products, Catalog setup, Coupons, Banners, Users, Sales report), top bar with the admin's name and logout. Every `/admin/*` page is guarded by middleware (redirect to `/admin/login`) **and** the API (403).

## Acceptance criteria

- A customer token gets 403 on every `/api/v1/admin/*` route (one test loops over the whole admin router).
- Logging in with an unknown email returns 401, not 500.
- A cancelled-before-payment order doesn't count towards revenue; a returned order's refund is subtracted.
- A report for 1 to 1 March includes orders placed at 23:30 IST on 1 March.
- The dashboard's monthly orders for March 2026 don't include March 2025.
- The CSV has one row per order in the range, and its totals match the summary.
