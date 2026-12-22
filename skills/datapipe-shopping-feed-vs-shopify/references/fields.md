# Fields for this job

Shopify fields were checked with `list_fields` and `query_data` on the Sample project on 2026-12-03. Merchant Center isn't in the Sample project, so its fields were checked only from the production code (`lib/merchant-datasets.ts`, `lib/connect/merchant.ts`). Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## Merchant Center (`merchant-center`), checked from code only

### Dataset `product_status`

One row per product in the account right now. Report dates don't apply, but `start` and `end` are still required: use today for both.

| Field ID | Meaning |
|---|---|
| `product_status.offer_id` | Product ID, such as `shopify_US_8101_4501` or a SKU |
| `product_status.title` | Product title |
| `product_status.price` | Price in currency units (Datapipe converts Google's micros) |
| `product_status.currency` | Price currency, such as `USD` |
| `product_status.availability` | Availability as Google holds it. Google's values are `in_stock`, `out_of_stock`, `preorder`, `backorder`; normalize case, spaces and hyphens before comparing. |
| `product_status.status` | `ELIGIBLE`, `ELIGIBLE_LIMITED`, `PENDING` or `NOT_ELIGIBLE_OR_DISAPPROVED` |
| `product_status.issues` | Number of item issues (a count) |
| `product_status.click_potential` | `HIGH`, `MEDIUM` or `LOW`; write it in words |
| `product_status.feed_label` | Feed label, often the country |

```json
{"project": "<project>", "source": "merchant-center", "level": "product_status",
 "dimensions": ["product_status.offer_id", "product_status.title", "product_status.currency", "product_status.availability", "product_status.status", "product_status.click_potential", "product_status.feed_label"],
 "metrics": ["product_status.price", "product_status.issues"],
 "start": "2026-12-03", "end": "2026-12-03"}
```

### Dataset `products` (Product performance)

One row per product for the report dates. Dates follow the Merchant Center account's time zone. Clicks and impressions are free listings and Shopping ads together.

| Field ID | Meaning |
|---|---|
| `products.offer_id` | Product ID |
| `products.title` | Product title |
| `products.clicks` | Clicks |
| `products.impressions` | Impressions |

```json
{"project": "<project>", "source": "merchant-center", "level": "products",
 "dimensions": ["products.offer_id", "products.title"], "metrics": ["products.clicks", "products.impressions"],
 "start": "2026-11-05", "end": "2026-12-02"}
```

A product with no performance row had no impressions in the period: give it 0 clicks.

### Dataset `item_issues`

One row per issue on a product right now: `item_issues.offer_id`, `item_issues.title`, `item_issues.status`, `item_issues.issue`, `item_issues.issue_code`, `item_issues.attribute` (the product attribute, such as price or availability), `item_issues.severity`, `item_issues.disapproved_countries`, `item_issues.demoted_countries`, `item_issues.resolution`. Use it for the issue text; the `issues` count alone doesn't say what's wrong.

Each Merchant Center dataset stops at 20,000 rows with an error rather than a partial answer. Merchant Center is read-only in Datapipe; no change actions were found for it in the production code.

## Shopify (`shopify`), checked live on the Sample project

All four datasets are the store's current records; the report dates don't filter them.

### `variants_graphql`

| Field ID | Meaning |
|---|---|
| `variants_graphql.id` | Variant GID, such as `gid://shopify/ProductVariant/45910220000000` |
| `variants_graphql.legacyResourceId` | Numeric variant ID, the last number in a `shopify_…` product ID |
| `variants_graphql.product.id` | Product GID; its last number is the product ID |
| `variants_graphql.product.title`, `variants_graphql.title` | Product and variant title (`Default Title` when there's one variant) |
| `variants_graphql.sku` | SKU |
| `variants_graphql.price`, `variants_graphql.compareAtPrice` | Prices in the store currency, as numbers in currency units (`34`, not cents); compare-at is `null` when empty |
| `variants_graphql.shopCurrency` | Store currency |
| `variants_graphql.inventoryQuantity` | Total across locations; can be negative (oversold), as `-2` in the Sample data |
| `variants_graphql.inventoryItem.id` | Join key to `inventory_items.id` |
| `variants_graphql.updatedAt` | Last change, UTC |

```json
{"project": "<project>", "source": "shopify", "level": "variants_graphql",
 "dimensions": ["variants_graphql.id", "variants_graphql.legacyResourceId", "variants_graphql.product.id", "variants_graphql.product.title", "variants_graphql.title", "variants_graphql.sku", "variants_graphql.shopCurrency", "variants_graphql.inventoryItem.id", "variants_graphql.updatedAt"],
 "metrics": ["variants_graphql.price", "variants_graphql.compareAtPrice", "variants_graphql.inventoryQuantity"],
 "start": "2026-12-03", "end": "2026-12-03"}
```

### `inventory_items` and `products_graphql`

- `inventory_items.id`, `inventory_items.sku`, `inventory_items.tracked`: tracked comes back as the text `"true"` or `"false"`. In the Sample data gift cards are untracked with 0 units; they aren't sold out.
- `products_graphql.id`, `products_graphql.legacyResourceId`, `products_graphql.title`, `products_graphql.status` (`ACTIVE`, `DRAFT`, `ARCHIVED`), `products_graphql.productType`.

### `locations` and `stock_by_location`

- `locations.id`, `locations.legacyResourceId`, `locations.name`, `locations.isActive`, `locations.fulfillsOnlineOrders` (text `"true"`/`"false"`). The Sample store has two active locations that fulfill online orders, so the fulfillment location must be chosen.
- `stock_by_location` needs `locationId` (the location GID) and the dimension `stock_by_location.location.id`. Quantities: `stock_by_location.quantities.available`, `.on_hand`, `.committed`, `.incoming`. Available can be negative. Incoming has no arrival date.

```json
{"project": "<project>", "source": "shopify", "level": "stock_by_location", "locationId": "gid://shopify/Location/71204000000",
 "dimensions": ["stock_by_location.location.id", "stock_by_location.item.id", "stock_by_location.item.sku", "stock_by_location.item.tracked"],
 "metrics": ["stock_by_location.quantities.available", "stock_by_location.quantities.on_hand", "stock_by_location.quantities.committed", "stock_by_location.quantities.incoming"],
 "start": "2026-12-03", "end": "2026-12-03"}
```

Check that every row's `location.id` is the one you asked for. In the Sample data, asking for the second location returned the first location's rows; on a live store Datapipe refuses a mismatched answer, but the check costs nothing.

## Changes (checked with `list_change_actions` on the Sample project and in the production code)

- `shopify.variant.price`: record is the variant's numeric ID; fields `price` and `compare_at_price` (a number such as `149.00`; an empty compare-at removes it).
- `shopify.variant.inventory`: record is the variant's numeric ID; fields `location_id` (the location's numeric Legacy ID) and `quantity` (the new available quantity). If Shopify's count changed after the read, nothing is changed.
- Google Sheets `google-sheets.row.append` for the log row. Use `list_fields` for the tab's columns and `list_change_actions` for the exact fields. Never write formulas.

All of these are switched off in the Sample project and it's read-only anyway: show what you would propose instead.

## Errors you may see

- A source that isn't in the project returns "This source has no usable live connection in this project." Check `list_sources` to tell "not added" (give `https://trydatapipe.com/app/connections?source=merchant-center`) from "needs reconnecting".
- "Merchant Center can't be read from Datapipe right now" is a temporary Google-side problem: report it and stop the comparison for this run.
