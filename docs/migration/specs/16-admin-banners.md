# 16 · Admin: banners

**Legacy sources:** `controllers/adminController/bannerController.js`, `utility/multer.js`, views `admin/banner`, `editBanner` (Cropper.js).
**Related:** how banners show on the storefront is in [11-content-contact](11-content-contact.md).

## Legacy behaviour

| Legacy route | What it does |
|---|---|
| `GET /admin/banner` | All banners: image, name (slot), title, dates, status, edit, block or unblock. An add form with a Cropper.js crop step |
| `POST /admin/banner-image` | Multipart (`croppedImage` plus `name, title, subtitle, description, targetedUrl, startDate, endDate`). Saves the cropped upload **as is** (not resized). Responds after an artificial **500 ms delay**. **Without an image it never responds** |
| `GET /admin/banner/edit?id=` | Edit page with the dates formatted for date inputs |
| `POST /admin/banner/edit` | Updates the fields; replaces the image if a new cropped one is uploaded (the old file stays on disk). The `name` (slot) **can't be changed** after creation |
| `PATCH /admin/block-banner` `{ id, operation: 'block'\|… }` | `block` sets `isActive: false`; anything else sets it to `true` |

`name` is a free-text field, but the storefront only uses `home1`, `home2`, `cricketCat`, `footballCat` and `about`. A typo means the banner never appears. Banners can't be deleted.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| ABAN-D1 | The slot is free text. | `slot` is a dropdown of the 5 known slots (`packages/shared`), and it can be changed on edit. |
| ABAN-D2 | Creating without an image hangs. | The image is required on create: 400 `IMAGE_REQUIRED`. |
| ABAN-D3 | The 500 ms delay. | Remove it. |
| ABAN-D4 | No crop size per slot; images aren't resized. | Each slot has a fixed aspect ratio and output size in shared constants (for example `home1` 1920×700, `cricketCat` and `footballCat` 800×500, `home2` 1920×500, `about` 1200×600; check these against the current designs). Crop on the client with `react-easy-crop`, then resize and convert to WebP on the server. |
| ABAN-D5 | Old images stay on disk; banners can't be deleted. | Replacing an image deletes the old file. Add delete (with confirmation). |
| ABAN-D6 | No validation of dates or URL. | `endDate ≥ startDate`; both optional. `targetUrl` is a relative path or an `https://` URL. Title 1–80, subtitle ≤ 120, description ≤ 300. |
| ABAN-D7 | Nothing shows which banner is live. | The list shows a status for each: Live, Scheduled, Expired or Disabled (dates + `isActive`, spec 11), and warns when a slot has more than one live banner. |

## Target API (all `requireAdmin`)

| Method and path | Notes |
|---|---|
| `GET /api/v1/admin/banners?slot=` | Every banner with `liveStatus` |
| `POST /api/v1/admin/banners` | `{ slot, title, subtitle?, description?, imageFileName, targetUrl?, startDate?, endDate?, isActive }`. Upload the image first through `POST /admin/uploads?kind=banner&slot=…` (spec 13) |
| `PATCH /api/v1/admin/banners/:id` | Partial |
| `PATCH /api/v1/admin/banners/:id/status` | `{ isActive }` |
| `DELETE /api/v1/admin/banners/:id` | 204; deletes the image file |

The API writes `slot` **and** the legacy `name` (same value), so the legacy storefront still finds them during rollback.
Every write triggers storefront revalidation (tag `home`, and `about` for that slot).

## Target pages

- `/admin/banners`: grouped by slot, each card showing the image preview, title, dates, live status, toggle, edit and delete.
- `/admin/banners/new` and `/admin/banners/[id]`: a form with a slot picker; the image cropper uses that slot's aspect ratio; a preview of how it will look on the storefront.

## Acceptance criteria

- Creating without an image returns 400 immediately.
- A banner created for `cricketCat` appears in that tile on the home page (after revalidation) when live, and not when scheduled for tomorrow.
- Replacing a banner's image deletes the old file.
- `targetUrl: "javascript:alert(1)"` is rejected.
- A new banner has both `slot` and `name` set to the same value.

## UI/UX parity requirement
Match the legacy admin layout, banner cards/table, and crop/edit UX (`public/admin-assets/css/main.css`, `views/admin/sideNav.ejs`, `views/admin/header.ejs`, `views/admin/banner.ejs`, `views/admin/editBanner.ejs`) using Next.js/React components (with `react-easy-crop` replacing Cropper.js) while enforcing `ABAN-D1`..`ABAN-D7`.
