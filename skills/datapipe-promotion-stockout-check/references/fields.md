# Fields for this job

Shopify fields were checked with `list_fields` and `query_data` on the Sample project on 2026-12-03. Google Sheets isn't in the Sample project, so it was checked only from the production code (`lib/connect/live.ts` for reads, `lib/connect/google-sheets-full-writes.ts` for changes). Call `list_fields` at the start of each run anyway and follow what it returns.

## Shopify (`shopify`)

### Variants, inventory items, products (current records)

| Field ID | Meaning |
|---|---|
| `variants_graphql.sku`, `variants_graphql.product.title`, `variants_graphql.title` | SKU, product and variant title |
| `variants_graphql.legacyResourceId` | Numeric variant ID |
| `variants_graphql.product.id` | Product GID, join to `products_graphql.id` |
| `variants_graphql.inventoryItem.id` | Join to `inventory_items.id` and `stock_by_location.item.id` |
| `variants_graphql.inventoryQuantity` | Total across all locations, shops included; can be negative. Not the number to judge a promotion on. |
| `inventory_items.tracked` | Text `"true"` or `"false"` |
| `products_graphql.status` | `ACTIVE`, `DRAFT` or `ARCHIVED` |

### Locations

`locations.id` (GID), `locations.legacyResourceId`, `locations.name`, `locations.isActive`, `locations.fulfillsOnlineOrders`. The Sample store has four: Fernway Warehouse and ShipHero Fulfillment fulfill online orders, the Alberta St shop doesn't, and a closed pop-up is inactive. With two fulfillment locations, ask which ship the promotion.

### Stock by location

Needs `locationId` (the location GID) and the dimension `stock_by_location.location.id`. One row per stocked item at that location, current; report dates don't apply.

| Field ID | Meaning |
|---|---|
| `stock_by_location.item.id`, `stock_by_location.item.sku`, `stock_by_location.item.tracked` | Item, SKU, tracked |
| `stock_by_location.quantities.available` | Available to sell; on hand less committed and other held units. Negative when oversold (the Sample store has `FW-CUT-L` at −2). |
| `stock_by_location.quantities.on_hand` | Physically there |
| `stock_by_location.quantities.committed` | Held for unfulfilled orders |
| `stock_by_location.quantities.incoming` | Expected from transfers or purchase orders, with no arrival date. Shopify keeps expected dates separately, and this read doesn't return them. |

```json
{"project": "<project>", "source": "shopify", "level": "stock_by_location", "locationId": "gid://shopify/Location/71204000000",
 "dimensions": ["stock_by_location.location.id", "stock_by_location.item.id", "stock_by_location.item.sku", "stock_by_location.item.tracked"],
 "metrics": ["stock_by_location.quantities.available", "stock_by_location.quantities.on_hand", "stock_by_location.quantities.committed", "stock_by_location.quantities.incoming"],
 "start": "2026-12-03", "end": "2026-12-03"}
```

Sample data quirk: asking for ShipHero Fulfillment returned Fernway Warehouse's rows (`location.id` …000000). Always compare `location.id` with the location asked for; if they differ, don't count those rows and say so. A live store's answer is checked by Datapipe, but the check is cheap.

### Order line items for the sales rate: dataset `order`

The `orders_graphql` dataset counts units per order but has no SKU, so per-SKU sales come from the `order` dataset, which returns one row per line item when a `line_items[]` field is selected. Fields have no dataset prefix.

| Field ID | Meaning |
|---|---|
| `name` | Order name |
| `created_at` | Created at, with offset; convert to the store time zone |
| `cancelled_at` | Empty unless cancelled; drop cancelled orders |
| `test` | `"true"` for test orders; drop them |
| `line_items[].sku` | SKU on the line |
| `line_items[].quantity` | Units ordered |
| `line_items[].current_quantity` | Units after removals; use it when present |
| `line_items[].variant_id` | Numeric variant ID (a metric); a fallback key when a line has no SKU |

```json
{"project": "<project>", "source": "shopify", "level": "order",
 "dimensions": ["name", "created_at", "cancelled_at", "test", "line_items[].sku"],
 "metrics": ["line_items[].quantity", "line_items[].current_quantity", "line_items[].variant_id"],
 "start": "2026-11-04", "end": "2026-12-03"}
```

Filter rows by `created_at` yourself: the read is meant to cover the dates asked for, but the Sample project returned 8 cancelled orders from May to October with SKUs (`NW-…`) that aren't in the Sample catalog (`FW-…`). That is the "orders don't line up with the catalog" case in step 4: pre-launch sales can't be counted on the Sample project. Shopify normally returns about the last 60 days of orders, enough for a 28-day window.

## Google Sheets (`google-sheets`), checked from code only

- `list_fields` lists each tab as a dataset `sheet:<sheet ID>` and each column as `sheet:<sheet ID>:<column position>`, named by the header in row 1 with its letter, such as `SKU (A)`. Pick columns from one tab per read. Dates don't filter Sheets reads, but `start` and `end` are required: use today for both.

```json
{"project": "<project>", "source": "google-sheets", "level": "sheet:0",
 "dimensions": ["sheet:0:0", "sheet:0:1", "sheet:0:4", "sheet:0:5"],
 "metrics": ["sheet:0:2", "sheet:0:3"],
 "start": "2026-12-03", "end": "2026-12-03"}
```

- Numbers come back as numbers; dates come back as the text the sheet shows (for example `12/10/2026` or `Dec 10`). Read the date format from a few rows and confirm it on the first run; never guess between day-first and month-first when both read as valid dates.
- Column reads leave out blank rows, and a tab over 20,000 rows is refused. To get true row numbers for a change, read the spreadsheet once with the `values` field (one result per tab, every row including blank ones), count from row 1, and find the row by its SKU and launch date.

Changes: `google-sheets.row.cells` updates cells on one row. The record is the row number (2 or higher; row 1 is the header). Field IDs are a kind and a column letter, such as `text.F` for a text value in column F; `list_change_actions` lists the exact ones the owner allowed. Never write formulas. Dropdown columns accept only their listed values, so the hold wording must match an option if the status column is a dropdown.

## Errors you may see

- "This source has no usable live connection in this project": check `list_sources`; for a missing sheet give `https://trydatapipe.com/app/connections?source=google-sheets`.
- "The approved worksheet or columns changed": the sheet's headers moved since the owner allowed changes. Report it; the owner reloads the fields on the Changes page.
