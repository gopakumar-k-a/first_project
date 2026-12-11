# 05 · Addresses

**Legacy sources:** `controllers/userController/userAddressController.js`, views `userAddress`, `addressEdit`, `checkout` (address modals).
**Related:** checkout picks an address ([08-checkout-payments](08-checkout-payments.md)). Orders copy the chosen address.

## Legacy behaviour

Addresses are embedded in the user document (`user.address[]`). Fields, **all required** by the schema: `firstName, lastName, phone, altPhone, houseName, city, state, pincode, landMark`.

| Legacy route | What it does |
|---|---|
| `POST /add-address?_id=<userId>&from=checkout` | Adds an address to the user **named in the query string**. Redirects to `/checkout` if `from=checkout`, otherwise to the address page (and when `from=checkout` it tries to redirect **twice**, which errors) |
| `GET /edit-user-address?index=` | Edit page for the address at that position |
| `POST /edit-user-address` `{ index, …fields, from }` | Replaces the address at `index`. Redirects to the dashboard or checkout, **then also calls** `res.send('success')` (headers-already-sent error) |
| `DELETE /edit-user-address?index=` | Removes the address at that position |
| `GET /user-dashboard?goto=user address` | Address list with add, edit and delete |

On a validation error (a missing required field) the handler has no `next(error)` call, so the request **hangs**.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| ADDR-D1 | Add takes the user id from `?_id=`, so anyone logged in can add addresses to another account. | User id from the token. |
| ADDR-D2 | Edit and delete by array position. | Use the address's `_id`. |
| ADDR-D3 | Double responses; validation errors hang. | Validate with Zod; 400 with field errors; one response. |
| ADDR-D4 | `altPhone` and `landMark` are required. | Optional. The Mongoose schema in the new API must make them optional too; legacy documents already have values. |
| ADDR-D5 | No format checks. | `phone` and `altPhone`: 10-digit Indian mobile. `pincode`: 6 digits, not starting with 0. `state`: one of the Indian states and union territories (list in `packages/shared`). Names 1–50 characters; `houseName` 1–120; `city` 1–60; `landMark` ≤ 120. |
| ADDR-D6 | No default address; checkout preselects the first. | Add `isDefault` (new optional field). The first address added becomes the default. Checkout preselects the default. |
| ADDR-D7 | No limit. | At most 10 addresses per user. |

## Target API

All routes require login.

| Method and path | Body | Result |
|---|---|---|
| `GET /api/v1/me/addresses` | | `Address[]`, default first |
| `POST /api/v1/me/addresses` | `AddressInput` | 201 `Address` |
| `PATCH /api/v1/me/addresses/:id` | partial `AddressInput` | 200 `Address` |
| `DELETE /api/v1/me/addresses/:id` | | 204. If it was the default, the oldest remaining address becomes the default |
| `POST /api/v1/me/addresses/:id/default` | | 200 |

**Address:** `{ id, firstName, lastName, phone, altPhone?, houseName, city, state, pincode, landMark?, isDefault }`.
Phone and pincode go to the database as Numbers (legacy compatible) and come back as strings.

Deleting an address doesn't affect past orders, because orders keep their own copy.

## Target pages

- `/account/addresses`: cards with edit, delete (with confirmation), and "Set as default".
- An address form component shared by the account page and checkout (checkout opens it in a dialog and selects the new address after saving).

## Acceptance criteria

- No address endpoint accepts a user id; another user's address id returns 404.
- A missing `altPhone` or `landMark` is accepted; a 5-digit pincode returns a field error.
- Deleting the default address makes another one the default.
- The 11th address returns 409 `ADDRESS_LIMIT`.
- Editing an address after an order was placed doesn't change the order's address.
