# 13 · Admin: products and catalog setup

**Legacy sources:** `controllers/adminController/productController.js`, `utility/multer.js`, views `admin/productList`, `addProduct`, `editProduct`, `CategoryManagement`, `updateCat`.
**Related:** the storefront visibility rule in [02-catalog](02-catalog.md); image storage in [00-architecture.md](../00-architecture.md) and [01-data-model.md](../01-data-model.md#images).

## Legacy behaviour

### Products
| Legacy route | What it does |
|---|---|
| `GET /admin/product-list?page=` | **5 per page**, newest first. Name, image, price, stock, status, edit and block buttons |
| `GET /admin/add-product` | Form with category, league, team and brand dropdowns (**all**, including blocked ones), name, description, stock for S, M and L, sale and regular price, up to 3 images |
| `POST /admin/add-product` | Rejects an exact duplicate name. Resizes each image to **470×470** (`resized_<file>`), keeping the original too. Creates the product. Redirects with a message |
| `GET /admin/edit-product?_id=` | Edit form (dropdowns show **active** ones only) |
| `POST /admin/edit-product?_id=` | Up to 3 **new** images are resized and **appended**. Every other field is overwritten. No duplicate-name check |
| `DELETE /admin/edit-product?pr_id&img_index` | Removes the image at that position from `imagesUrl` (the file stays on disk). A product can end up with **no images** |
| `GET /admin/block-product?_id&status=block\|unblock` | Sets `isActive`. The unblock branch is `status = 'unblock'` (assignment), so any value other than `block` unblocks |

No checks on prices (sale price can be above regular, negative values allowed), stock or image types.

### Categories, leagues, teams, brands (one page: `GET /admin/category-management`)
| Entity | Create | Rename | Block or unblock |
|---|---|---|---|
| Category | `POST /add-category` (lowercased, unique) | `POST /edit-cat` | `GET /blockCategory`, `GET /unblockCategory` |
| League | `POST /add-league` (lowercased, unique; reads the field named `categoryName`) | `POST /edit-league` (**no admin check**) | `GET /blockLeague`, `GET /unblockLeague` |
| Team | `POST /add-team` (lowercased, unique) | `POST /edit-team` | none |
| Brand | `POST /add-brand` with an image, resized to **300×300**, unique name (case-sensitive) | `POST /edit-brand` (name only; errors use the team message keys) | `GET /block-brand`, `GET /unblock-brand` |

Blocking a parent should hide its products by setting the product's `catStatus`, `leagueStatus` or `brandStatus`. In practice:
- **Category block** updates products where `_id = categoryId` (wrong field), so **no products are hidden**. **Category unblock** sets `catStatus: false` (wrong value) on the same non-matching filter.
- **League block** works (`league: id`). **League unblock** uses `_id = leagueId` (wrong field), so products **stay hidden**.
- **Brand** block and unblock work.

Renames don't lowercase (create does) and don't check case-insensitive duplicates. Messages go back through query strings (`csMessage`, `ceMessage`, …; `bsMessage` actually reads `beMessage`).

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| ACAT-D1 | Category block and unblock and league unblock update the wrong products (see above). | One function, `setParentStatus(kind, id, isActive)`, updates the parent and `updateMany({ [kind]: id }, { [kind+'Status']: isActive })` in one transaction. M1 fixes existing data. |
| ADM-D1 | `POST /admin/edit-league` has no admin check. | Every admin route is under `requireAdmin` at the router level (no per-route guards to forget). |
| ACAT-D2 | Block and unblock are GET requests; any status other than `block` unblocks. | `PATCH …/status { isActive: boolean }`. |
| ACAT-D3 | No validation of products. | Name 3–120, unique **case-insensitively**, checked on edit too. Description 10–5,000. `regularPrice ≥ salePrice ≥ 1`, integers. Stock per size: integers 0–10,000. Category, league, team and brand must exist and be **active**. 1–6 images. |
| ACAT-D4 | Images: any type or size; originals kept; deleted images stay on disk; a product can lose all its images. | JPEG, PNG or WebP, ≤ 5 MB. Convert to WebP, resize to 1,000×1,000 (detail) and 400×400 (card), don't keep the original. Deleting removes the file. Image order can be changed (first = cover). At least 1 image is always required. |
| ACAT-D5 | Image delete and reorder use array positions. | Images are addressed by file name. |
| ACAT-D6 | Category, league and team names are lowercased on create but not on rename; brand names are case-sensitive. | Store names **as typed** (display case), enforce uniqueness on the lowercased name for all four. M-script check for duplicates before adding the indexes. |
| ACAT-D7 | Teams can't be blocked. | Keep (no `teamStatus` on products). Teams can be renamed and deleted only if no product uses them. |
| ACAT-D8 | Nothing can be deleted. | Category, league, team and brand can be deleted only when **no product** refers to them (409 `IN_USE` with the count). Products are never deleted, only blocked (orders refer to them). |
| ACAT-D9 | 5 products per admin page, no search. | 20 per page; search by name; filter by category, brand and status; sort by newest, name, price or stock. Low-stock badge when any size is ≤ 5. |
| ACAT-D10 | Changes don't show on the storefront until its pages are re-rendered. | After any write, call the web app's revalidation (tags `product:<slug>`, `products`, `home`). |

## Target API (all `requireAdmin`)

| Method and path | Notes |
|---|---|
| `GET /api/v1/admin/products?q&category&brand&status&sort&page` | Paged list including blocked products, with exact stock per size |
| `GET /api/v1/admin/products/:id` | Full product, including every review (with `hidden`) |
| `POST /api/v1/admin/products` | JSON body; images uploaded first (below) and referenced by file name |
| `PATCH /api/v1/admin/products/:id` | Partial update. A name change regenerates the slug and keeps the old one as a redirect alias |
| `PATCH /api/v1/admin/products/:id/status` | `{ isActive }` |
| `PUT /api/v1/admin/products/:id/images` | `{ images: string[] }`: the full ordered list. Files removed from the list are deleted |
| `POST /api/v1/admin/uploads` | `multipart/form-data`, field `file`, `?kind=product\|brand\|banner` → `{ fileName, url }` |
| `GET/POST /api/v1/admin/{categories\|leagues\|teams\|brands}` | List (with `productCount`) and create. Brands need `imageFileName` |
| `PATCH /api/v1/admin/{…}/:id` | Rename (brands: name and image) |
| `PATCH /api/v1/admin/{categories\|leagues\|brands}/:id/status` | `{ isActive }`: cascades to products |
| `DELETE /api/v1/admin/{…}/:id` | 409 `IN_USE` if any product refers to it |
| `PATCH /api/v1/admin/products/:id/reviews/:reviewId` | `{ hidden }` (spec 10) |

## Target pages

- `/admin/products`: a table with thumbnail, name, brand, sale and regular price, stock S/M/L (low-stock badge), status toggle, edit; search and filters.
- `/admin/products/new` and `/admin/products/[id]`: one form. Image uploader with drag to reorder and a preview; inline validation; "View on store" link.
- `/admin/catalog`: four tabs (Categories, Leagues, Teams, Brands), each with a table (name, products using it, status toggle, rename, delete) and an add form. Brands have a logo uploader with a square crop.

## Acceptance criteria

- Blocking a category hides all its products from the storefront; unblocking shows them again (unless another parent is blocked).
- Blocking and unblocking a league or brand works the same way.
- Every admin catalog route returns 403 for customers, including renaming a league.
- A product with `salePrice > regularPrice`, an unknown category, or no images is rejected.
- Renaming a product to an existing name in a different case is rejected.
- Removing an image from a product deletes the file; a product can't be saved with zero images.
- Deleting a brand that's used by products returns 409 with the count.

## UI/UX parity requirement
Match the legacy admin visual layout and UX (`public/admin-assets/css/main.css`, `views/admin/sideNav.ejs`, `views/admin/header.ejs`, `views/admin/productList.ejs`, `views/admin/addProduct.ejs`, `views/admin/editProduct.ejs`, `views/admin/CategoryManagement.ejs`, `views/admin/updateCat.ejs`) using React/Next.js components without dropping validation or server guarantees. Any remaining visual differences from earlier admin pages are unified in [17-legacy-ui-ux-parity](17-legacy-ui-ux-parity.md).
