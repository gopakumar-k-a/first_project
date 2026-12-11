# 01 · Auth and account

**Legacy sources:** `controllers/userController/userController.js` (register, OTP, login, logout, forgot password, dashboard, profile update), `middleware/userAuth.js`, `utility/nodeMailer.js`, `utility/hashPassword.js`, `helper/referralCode.js`, views `register`, `otp`, `login`, `forgotPassword`, `userDashboard`, `userSidebar`.
**Related:** referral rewards are in [06-wallet-referral](06-wallet-referral.md). Admin login is in [12-admin-auth-dashboard](12-admin-auth-dashboard.md).

## Legacy behaviour

| Legacy route | What it does |
|---|---|
| `GET /register` | Register form: first name, last name, email, phone, password, optional referral code |
| `POST /register` | Rejects if the email exists (exact, case-sensitive) or the phone exists. Hashes the password, stores everything **in the session**, emails a 6-digit OTP, renders the OTP page |
| `GET /otp` | OTP page |
| `POST /verifyotp` | One endpoint for **both** flows, chosen by session flags. **Register:** if the OTP matches, creates the user with a new referral code, creates their wallet, applies referral rewards, clears the session keys, redirects to `/login?sMessage=Registration Successfull`. **Forgot password:** if it matches, renders the forgot-password page in "set new password" mode |
| `POST /resend-otp` | New OTP for whichever flow is active, emailed again |
| `GET /login`, `POST /login` | Email and password required; email format checked. Looks up `{ email, isAdmin: false }`. Blocked users get "Cannot Login You are Blocked by the Admin". Wrong password: "incorrect password". Unknown email: "incorrect email or password". On success, sets `session.userEmail` and `session.userId` and redirects to `/` |
| `GET /logout` | Destroys the session and redirects to `/login` |
| `GET /forgot-password` | Forgot-password page |
| `POST /forgot-password-send-otp` | 400 "user Not Found !" if the email is unknown; otherwise stores the OTP and email in the session and emails the OTP |
| `PATCH /changePass` | Sets the password of `session.FEmail` to the new one |
| `GET /user-dashboard?goto=account overview` | Shows the name (split on the space into first and last), email, phone, and the user's referral code with a copy button (sidebar) |
| `POST /user-dashboard?goto=user update&_id=` | Updates name and phone. The email field is sent but **ignored** |
| `POST /user-dashboard?goto=password update&_id=` | Checks the current password, sets the new one |

**Blocked users:** `isUserBlock` runs before every customer route. If the logged-in user has been blocked, it clears the session, so the next request is anonymous.

**OTP email:** subject "OTP For your verification", body "Enter this OTP to register on jersy man … Your OTP is: NNNNNN". The same text is used for password reset.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| AUTH-D1 | `PATCH /changePass` only needs `session.FEmail`, which is set when the OTP is **sent**, not when it's verified. Anyone can reset any account's password without the OTP. | Verifying the OTP returns a short-lived **reset token** (15 min, single use). The reset endpoint requires it. |
| AUTH-D2 | Profile update has no login check and takes the user id from `?_id=`. | `PATCH /me` with the id from the token. |
| AUTH-D3 | Password change also takes `?_id=` and has no login check (the current password is still required). | `POST /me/password`, id from the token. |
| AUTH-D4 | OTPs are stored in plain text in the session, never expire, allow unlimited attempts, and are made with `Math.random`. | Store a hash in the `otp_challenges` collection, 10-minute expiry (TTL index), 5 attempts, `crypto.randomInt`. Resend needs a 30-second cooldown and is capped at 5 per hour per email. |
| AUTH-D5 | Login and forgot-password reveal whether an email is registered. | Login always says "Incorrect email or password". Forgot password always says "If that email has an account, we've sent a code". |
| AUTH-D6 | Phone uniqueness on profile update uses `count > 1`, so a user can take a phone number that another single user already has. | Reject if any **other** user has the phone. |
| AUTH-D7 | Email comparison is case-sensitive and emails aren't normalised. | Trim and lowercase emails everywhere; unique index (see data model M3). |
| AUTH-D8 | `POST /register` crashes if `referralCode` is missing (`undefined.toUpperCase()`). An invalid referral code is silently ignored. | `referralCode` is optional. If one is given and doesn't exist, return a field error "Referral code not found". |
| AUTH-D9 | No server-side password rules. | At least 8 characters, at most 72 (bcrypt limit). Same rule in the shared Zod schema. |
| AUTH-D10 | Errors are passed as query strings (`?message=`). | JSON errors (see [00-architecture.md](../00-architecture.md#api-conventions)). |
| AUTH-D11 | Login rejects admins (`isAdmin: false`), and admins use a separate login. | One login endpoint for everyone. The token carries the role; the admin panel requires `role: admin`. The admin login page calls the same endpoint. |

## Target API

| Method and path | Body | Result |
|---|---|---|
| `POST /api/v1/auth/register/start` | `{ firstName, lastName, email, phone, password, referralCode? }` | 202 `{ challengeId }`. 409 `EMAIL_TAKEN` or `PHONE_TAKEN`; 400 `REFERRAL_NOT_FOUND`. Stores the pending registration (with the **hashed** password) in the challenge |
| `POST /api/v1/auth/register/verify` | `{ challengeId, code }` | 201, sets the session cookie (logs the user in). Creates the user, wallet and referral rewards **in one transaction** (see spec 06). 400 `OTP_INVALID` with `attemptsLeft`; 410 `OTP_EXPIRED` |
| `POST /api/v1/auth/otp/resend` | `{ challengeId }` | 202. 429 `OTP_COOLDOWN` with `retryAfter` |
| `POST /api/v1/auth/login` | `{ email, password }` | 200 `{ user }` and sets the cookie. 401 `INVALID_CREDENTIALS`; 403 `ACCOUNT_BLOCKED` (only after the password is correct) |
| `POST /api/v1/auth/logout` | | 204, clears the cookie |
| `GET /api/v1/auth/me` | | `{ id, name, firstName, lastName, email, phone, role, referralCode }` or 401 |
| `POST /api/v1/auth/password/forgot` | `{ email }` | 202 always. Sends a code only if the account exists and isn't blocked |
| `POST /api/v1/auth/password/verify` | `{ email, code }` | 200 `{ resetToken }` |
| `POST /api/v1/auth/password/reset` | `{ resetToken, newPassword }` | 204. Increments `tokenVersion`, which logs out all sessions |
| `PATCH /api/v1/me` | `{ firstName, lastName, phone }` | 200 `{ user }`. 409 `PHONE_TAKEN`. Email can't be changed (same as legacy) |
| `POST /api/v1/me/password` | `{ currentPassword, newPassword }` | 204. 400 `WRONG_PASSWORD`. Increments `tokenVersion` and issues a new cookie for this session |

`otp_challenges`: `{ _id, purpose: 'register' | 'reset', email, codeHash, attempts, expiresAt, lastSentAt, sendCount, payload }`, with a TTL index on `expiresAt`.

Name handling: store `name` as `firstName + ' ' + lastName` (legacy compatible). Split back on the **first** space, so "Mary Ann Smith" gives first name "Mary" and last name "Ann Smith". Legacy keeps only the second word.

## Target pages

| Route | Notes |
|---|---|
| `/register` | Form, then an OTP step on the same page (no separate `/otp` URL). "Resend code" with a countdown |
| `/login` | Supports `?next=/checkout` so the user lands back where they were |
| `/forgot-password` | Three steps: email → code → new password |
| `/account` | Overview: name, email, phone, referral code with a copy button. Edit name and phone inline |
| `/account/security` | Change password |
| Middleware | Pages under `/account`, `/cart`, `/checkout`, `/wishlist` and `/orders` redirect to `/login?next=…` when there's no session |

Redirect legacy URLs: `/user-dashboard` → `/account`, `/forgot-password` stays, `/otp` → `/register`.

## Acceptance criteria

- Registering with a new email and phone sends one email. The correct code creates the user, a wallet, and logs the user in.
- A wrong code 5 times locks the challenge. A code older than 10 minutes is rejected.
- Registering with `Test@Example.com` when `test@example.com` exists returns `EMAIL_TAKEN`.
- An unknown referral code returns a field error, and nothing is created.
- Login with a wrong password and login with an unknown email return the same response.
- A blocked user gets `ACCOUNT_BLOCKED` on login, and their existing session gets 403 on its next request.
- `POST /auth/password/reset` without a valid reset token returns 401, **even right after a code was sent** (AUTH-D1).
- After a password reset, a cookie issued before the reset gets 401.
- `PATCH /me` changes only the logged-in user. There's no way to pass another user's id (AUTH-D2).
- Taking a phone number that belongs to another user returns `PHONE_TAKEN`.
- Login, OTP and forgot-password endpoints return 429 after the rate limit.
