# 02 · Catalog (home, shop, product page)

**Legacy sources:** `controllers/userController/userProductController.js`, `userController.loadHome`, views `home`, `productListing`, `singleProduct`, `header` (search box).
**Related:** wishlist state on the product page in [04-wishlist](04-wishlist.md), reviews in [10-reviews](10-reviews.md), banners in [11-content-contact](11-content-contact.md).

A product is **visible** when `isActive && catStatus && leagueStatus && brandStatus` (see [01-data-model.md](../01-data-model.md#products-modelsproductmodeljs)).

## Legacy behaviour

### Home (`GET /`)
- All banners (the view picks slots `home1`, `cricketCat`, `footballCat` and `home2`, active only).
- The 6 newest visible products, with brand and category.
- **All** brands, including blocked ones, as a logo strip.

### Shop (`GET /shop`)
Query: `keyword`, `sortBy`, `brandfilter`, `categoryfilter`, `page`.
- Only visible products. **3 per page.**
- Keyword: a case-insensitive regex on `name` or `description`. The query also tries `brand.name`, `team.name`, `league.name` and `category.name`, but those are ObjectIds in the product document, so **those parts never match**.
- Filters: one brand id and/or one category id.
- Sort options: `name-asc`, `name-desc`, `price-asc`, `price-desc`, `relevance`; the default is newest first. Price sorts on the whole `price` object, so it doesn't actually sort by price.
- The filter sidebar lists **all** brands and categories, including blocked ones.
- `keyword=not found` is a special value that renders "no results found".

### Search (`POST /search`)
The header search form posts `keyword`, `sortBy`, `brandFilter` and `categoryFilter`. It runs the regex over **all** products (blocked ones too). If anything matches, it redirects to `/shop?keyword=…` with the filters; otherwise to `/shop?keyword=not+found`.

### Product page (`GET /single-product-view?_id=&size=`)
- Product with brand, category, team, league, and reviews with the reviewer's user.
- `size` defaults to `m` and is used for the wishlist check and the add-to-cart link.
- **Related products:** up to 5 products of the same brand. That includes blocked products and the product itself.
- `productInWishlist` for the chosen size when logged in.
- Image zoom (MagicZoom), sale price, regular price struck through, stock per size, average rating.
- No visibility check: a blocked product still opens by direct link. An invalid id crashes the page with a 500.

## Defects and decisions

| ID | Legacy | Decision |
|---|---|---|
| CAT-D1 | Search by brand, team, league or category name never matches. | Search matches product name, description, **and** the names of brand, team, league and category. Implement with a `$lookup` pipeline, or keep a denormalised `searchText` field updated on product save and on rename. |
| CAT-D2 | Price sort doesn't work. | Sort on `price.salePrice`. |
| CAT-D3 | The keyword goes into the regex unescaped (regex injection, slow patterns). | Escape the keyword, limit it to 100 characters. |
| CAT-D4 | Blocked or hidden products open by direct link and appear in "related"; related includes the product itself. | Hidden products return 404. Related: visible only, excluding the current product, same team first, then same brand, 8 maximum. |
| CAT-D5 | Filter lists and the home brand strip include blocked brands and categories. | Active ones only. |
| CAT-D6 | 3 products per page. | 12 per page. |
| CAT-D7 | Search is a POST plus redirect, with a magic `not found` keyword. | A GET form to `/shop?q=…`; the empty state is shown when there are no results. |
| CAT-D8 | An invalid id causes a 500. | 404. |
| CAT-D9 | URLs use Mongo ids. | Product URLs use the slug: `/products/<slug>`. Legacy URLs 301-redirect. |

## Target API

| Method and path | Result |
|---|---|
| `GET /api/v1/catalog/home` | `{ banners: { home1, home2, cricketCat, footballCat }, latestProducts: ProductCard[6], brands: Brand[] }` |
| `GET /api/v1/catalog/filters` | Active `{ categories, brands, leagues, teams }`, each `{ id, name }` (brands also include `imageUrl`) |
| `GET /api/v1/products` | Query: `q`, `category`, `brand`, `league`, `team` (ids, any can repeat), `sort=newest\|name_asc\|name_desc\|price_asc\|price_desc`, `page`, `limit≤48`. Returns a paged list of `ProductCard` |
| `GET /api/v1/products/:slug` | `ProductDetail` (accepts a legacy ObjectId too, for redirects) or 404 |

**ProductCard:** `{ id, slug, name, brand: { id, name }, price: { sale, regular }, discountPercent, image, avgRating, reviewCount, inStock }`.
**ProductDetail:** ProductCard plus `{ description, category, league, team, images[], sizes: { s, m, l }: { available: boolean, lowStock: number | null }, related: ProductCard[], reviews: (see spec 10) }`.

Don't expose exact stock numbers. `lowStock` is the count only when it's 5 or fewer, for "Only 3 left".
`discountPercent = round((regular − sale) / regular × 100)`, and 0 when regular ≤ sale.

## Target pages

| Route | Rendering | Notes |
|---|---|---|
| `/` | Server-rendered, revalidates every 60 s | Hero banner (`home1`), two category banners (`cricketCat`, `footballCat`), latest products, second banner (`home2`), brand strip |
| `/shop` | Server-rendered from `searchParams` | Filter sidebar (a sheet on mobile), sort dropdown, pagination with real links, empty state with "Clear filters". The URL is the state, so filters are shareable |
| `/products/[slug]` | Server-rendered, revalidates every 60 s | Gallery with zoom, size selector (sold-out sizes disabled), quantity, Add to cart, wishlist toggle, related products, reviews. `generateMetadata` for title, description and Open Graph image. Product JSON-LD with price, availability and rating |
| `/sitemap.xml`, `/robots.txt` | Generated | All visible products and the shop page |

Legacy redirects: `/single-product-view?_id=X` → `/products/<slug of X>` (301). `/shop?keyword=…` → `/shop?q=…`.

## Acceptance criteria

- Searching for a brand name (for example "adidas") returns that brand's visible products (CAT-D1).
- `price_asc` returns products in ascending `salePrice` order across pages.
- Searching for `(a+)+$` returns quickly and finds nothing, rather than causing an error or timeout.
- A blocked product, or a product in a blocked category, league or brand, isn't in lists or search and its page returns 404.
- Related products never include the current product or hidden products.
- The home page shows only active banners and active brands.
- Every product page has a unique `<title>`, a meta description and an `og:image`, and is in the sitemap.
- Visiting a legacy product URL ends on the slug URL with a 301.
