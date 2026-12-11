# 11 · Content: banners on the storefront, About and Contact

**Legacy sources:** `userController.loadHome`, `loadAbout`, `loadContact`, `contactUsMessage`, `utility/nodeMailer.js` (`contactUsMailSender`), views `home`, `about`, `contact`, `footer`.
**Related:** banner management is in [16-admin-banners](16-admin-banners.md).

## Legacy behaviour

### Banners on the storefront
The home and About pages load **every** banner and pick by `name` (the slot) and `isActive`:

| Slot | Where |
|---|---|
| `home1` | Home hero |
| `cricketCat` | Home, left category tile |
| `footballCat` | Home, right category tile |
| `home2` | Home, wide banner lower on the page |
| `about` | About page header and image |

Each banner shows its image, `title`, `subtitle`, `description`, and links to `targetUrl`. If several active banners share a slot, the view renders all of them in that spot. `startDate` and `endDate` are ignored.

### About (`GET /about`)
Static text from the theme plus the `about` banner.

### Contact (`GET /contact`, `POST /contact`)
- Form: `customerName`, `customerEmail`, `contactSubject`, `contactMessage`.
- Sends a Gmail message to the hard-coded `jersymanauth@gmail.com`, with `from` set to the customer's email (Gmail replaces it with the sending account) and the customer's input **inserted into the HTML unescaped**.
- Redirects to `/contact?message=email send successfully` **before** the send finishes, so failures are never shown.
- Logs the whole request body.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| CNT-D1 | Banner dates are ignored. | A banner shows when `isActive` and (`startDate` is empty or ≤ now) and (`endDate` is empty or ≥ now). |
| CNT-D2 | Several active banners in one slot all render. | Per slot, show the one with the latest `startDate` (then the latest created). Admin sees a warning when a slot has more than one live banner. Exception: `home1` may show **up to 3** as a carousel. |
| CNT-D3 | Contact input is inserted into the email HTML unescaped. | Escape everything; send plain text plus escaped HTML. Set `replyTo` to the customer's email, and `from` to our own sending address. |
| CNT-D4 | Success is shown before sending; failures are lost. | Await the send. 502 `MAIL_FAILED` on failure, and the form keeps its contents. |
| CNT-D5 | No validation, no rate limit, no spam protection. | Zod: name 2–80, valid email, subject 3–120, message 10–2,000. Rate limit: 5 per hour per IP. A hidden honeypot field. |
| CNT-D6 | The inbox is hard-coded. | `CONTACT_INBOX` env var. |
| CNT-D7 | The About page is mostly placeholder theme text. | **Owner to supply** real About text. Until then, a short placeholder of our own; don't copy the theme's text. |

## Target API

| Method and path | Result |
|---|---|
| `GET /api/v1/catalog/home` | Includes `banners` per slot (spec 02) |
| `GET /api/v1/content/banners?slot=about` | The live banner for one slot |
| `POST /api/v1/contact` | `{ name, email, subject, message, website }` (`website` is the honeypot and must be empty) → 202 |

**Banner (public):** `{ id, slot, title, subtitle, description, imageUrl, targetUrl }`.
`targetUrl` must be a relative path (`/shop?category=…`) or an `https://` URL; anything else is ignored.

## Target pages

- `/`: banner slots as in spec 02, with fallbacks when a slot is empty (hide the section rather than show a gap).
- `/about`: the `about` banner plus the text.
- `/contact`: the form with inline validation, a success message after sending, and an error message with "try again".
- Footer: links to Shop, About, Contact, and Account pages.

## Acceptance criteria

- A banner with `endDate` yesterday isn't shown; one with `startDate` tomorrow isn't shown.
- Two live banners in `cricketCat`: only the newer one is shown.
- A contact message containing `<b>hi</b>` arrives as literal text; the email's reply-to is the customer.
- A mail-server failure returns an error, and the page says so.
- The 6th message in an hour from one IP returns 429; a filled honeypot is accepted (202) but not sent.
