---
name: datapipe-shopping-feed-vs-shopify
description: Match Merchant Center products to Shopify variants by ID through Datapipe, list price, stock and approval gaps by clicks, and propose Shopify fixes. Use for Google Shopping price mismatches.
---

# Google Shopping products vs Shopify

Match Google's price and stock to the store by ID and rank gaps by clicks. A gap doesn't show which side is wrong.

## Settings

- Project, Merchant Center account, Shopify store: the only one, or ask.
- Product ID format: detected on the first run; never titles.
- Fulfillment location: the only active one that fulfills online orders, or ask.
- Excluded from the feed: none.
- Log sheet: none. One sheet row per day.
- Scheduled changes: append the log row only.

First run: confirm these and end with the settings line. Scheduled run: never ask; if project or ID format is missing, reply with one line naming it and this format. Suggest every morning.

Run the Datapipe Shopping feed vs Shopify check. Settings: project <name>; Merchant Center <account>; Shopify <store>; product ID format <shopify pattern | SKU | variant ID>; fulfillment location <name and ID>; excluded <products or none>; log sheet <tab or none>.

## Steps

1. Merchant Center and Shopify are required; Google Sheets is optional. Shopify missing: stop. Merchant Center missing or failing: give the add link, never invent Google's side, and only check Shopify IDs: blank, duplicate and case-only-different SKUs; untracked, sold-out, compare-at, draft and archived variants; which ID formats could work.
2. IDs start with the dataset name. Read `merchant-center`:
   - `product_status` (current): `offer_id`, `title`, `price`, `currency`, `availability`, `status`, `issues` (a count).
   - `products`, last 28 complete days: `offer_id`, `clicks` (free and paid together; no row means 0).
   - `item_issues` for products not `ELIGIBLE`: `offer_id`, `issue`, `attribute`.

   Over 20,000 rows is an error. Read `shopify` (current):
   - `variants_graphql`: `legacyResourceId`, `product.id`, `product.title`, `title`, `sku`, `price`, `compareAtPrice` (units, not cents), `shopCurrency`, `inventoryQuantity`, `inventoryItem.id`, `updatedAt`.
   - `inventory_items`: `id`, `tracked` (text). `products_graphql`: `id`, `status`.
3. First run: test `shopify_<country or ZZ>_<product ID>_<variant ID>` (any case), exact trimmed SKU, and variant ID. Pick the one matching over half the products and at least twice the next best; show five pairs and ask. If none, show ten IDs beside ten SKUs and ask; on a scheduled run, stop. Strip `online:<language>:<country>:` from pasted IDs. Case-only and shared SKUs go to "Check by hand". Each offer gets its own line.
4. Normalize availability (lowercase, underscores). Sold out means tracked and quantity 0 or less. First group that fits:
   1. Not in Shopify.
   2. Out of stock on Google, store has stock or doesn't track it.
   3. In stock on Google, sold out in the store.
   4. Preorder or backorder: check by hand; Google needs a date.
   5. Other currency: not a mismatch; never convert.
   6. Check the sale price: prices differ and there's a compare-at price.
   7. Price differs by $0.01 or more, rounded to cents.
   8. Not eligible or limited: `NOT_ELIGIBLE_OR_DISAPPROVED`, or `ELIGIBLE_LIMITED` with issues.
   9. Matches.

   Then "Missing from Google": variants of `ACTIVE` products with no offer, less exclusions. Sort by 28-day clicks.
5. Suggest an owner; don't decide.
   - Price differs, changed in the last 3 days: Google may be behind. Feed manager.
   - Unchanged longer, with a Google price issue: page and feed differ. Store team.
   - Group 3: read `stock_by_location` with `locationId` (the full `locations.id`) (`location.id`, `quantities.available`, `.on_hand`, `.committed`, `.incoming`); check `location.id`. Store team if a delivery wasn't counted, otherwise feed.
   - Group 2 with tracked stock: feed manager.
   - Matches but flagged: the page itself.

   Ask the store team if sold-out pages take orders.
6. Call gaps new only against the last log row.
7. In chat only, per product, once a person confirms Shopify is wrong and gives the value: `shopify.variant.price` (`price`, `compare_at_price`; keep compare-at) or `shopify.variant.inventory` (`location_id`: the location's numeric `locations.legacyResourceId`; `quantity`). The record is the numeric variant ID. Re-read first; if changed, ask again. Log with `google-sheets.row.append`; no formulas. Feed fixes and reviews stay with the feed manager, page fixes with the store team.

## Output

Heading; short answer with share of clicks; table (product, group, Google, Shopify, clicks, owner), up to 25 rows, then a count; issues; missing, other currency, check by hand; changes; data notes. Without Merchant Center: ID check, changes, data notes.

If groups 1-8 are empty, nothing is new and nothing failed, reply with one line: products checked, all matching, clicks covered.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
