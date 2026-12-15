# 15 · Admin: users

**Legacy sources:** `adminController.loadUsersList`, `blockUser`, `unBlockUser`, `middleware/userAuth.isUserBlock`, view `admin/usersList`.

## Legacy behaviour

| Legacy route | What it does |
|---|---|
| `GET /admin/edit-users?page=` | Customers (`isAdmin: false`), newest first, **5 per page**: name, email, phone, joined date, status, block or unblock button, link to their orders (`/admin/order-details?id=`) |
| `PATCH /admin/block-user?_id=` | `isActive: false` |
| `PATCH /admin/unblock-user?_id=` | `isActive: true` |

- The page count uses the count of **all** users, including admins, so there can be an empty last page.
- A blocked user is logged out on their next request (`isUserBlock` clears the session) and can't log in ("Cannot Login You are Blocked by the Admin").
- Nothing stops an admin from blocking an admin, but the list only shows customers.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| AUSR-D1 | Wrong page count. | Count with the same filter as the list. |
| AUSR-D2 | No search; 5 per page. | Search by name, email or phone; filter by status; 20 per page. |
| AUSR-D3 | Blocking relies on checking the user on every request. | Blocking increments `tokenVersion` (spec 01), so the user's existing token stops working. |
| AUSR-D4 | Block and unblock are separate routes with the id in the query. | `PATCH /admin/users/:id/status { isActive }`. Refuse to block admins or yourself (409 `CANNOT_BLOCK_ADMIN`). |
| AUSR-D5 | No user detail. | A detail view: profile, addresses, wallet balance and history, referral code and how many people they referred, order count and total spent. |
| AUSR-D6 | Pending orders of a blocked user are untouched. | **Keep** (admin decides per order). Show a warning on the user page listing their open orders. |

## Target API (all `requireAdmin`)

| Method and path | Notes |
|---|---|
| `GET /api/v1/admin/users?q&status&page` | `{ id, name, email, phone, joinedAt, isActive, orderCount }` |
| `GET /api/v1/admin/users/:id` | Detail as in AUSR-D5 |
| `PATCH /api/v1/admin/users/:id/status` | `{ isActive }` |

## Target pages

- `/admin/users`: a table with search, status filter, and block and unblock toggle (with confirmation).
- `/admin/users/[id]`: profile, addresses, wallet, referrals, and recent orders (link to the filtered order list).

## Acceptance criteria

- Blocking a user makes their next API request return 403, and login returns `ACCOUNT_BLOCKED`.
- Unblocking lets them log in again.
- Blocking an admin returns 409.
- The page count matches the number of customers.

## UI/UX parity requirement
Match the legacy admin layout, user table, and confirmation UX (`public/admin-assets/css/main.css`, `views/admin/sideNav.ejs`, `views/admin/header.ejs`, `views/admin/usersList.ejs`) using Next.js/React components while enforcing `AUSR-D1`..`AUSR-D6`.
