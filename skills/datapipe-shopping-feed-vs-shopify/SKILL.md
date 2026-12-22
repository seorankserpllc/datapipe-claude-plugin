---
name: datapipe-shopping-feed-vs-shopify
description: Match Merchant Center products to Shopify variants by ID through Datapipe, list price, stock and approval gaps by clicks, and propose Shopify fixes. Use for Google Shopping price mismatches.
---

# Google Shopping products vs Shopify

When the price or stock Google holds for a product differs from the store, Google can limit or disapprove the product, and shoppers land on pages they can't buy from. Merchant Center shows what Google holds, its approval status and the clicks. Shopify shows what the store actually has. Only side by side, matched by ID, do the gaps show, and the clicks say which to fix first. The read shows that the two sides differ, not which one is wrong, so this job lists the evidence for each gap and changes Shopify only after a person confirms Shopify is the wrong side.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes. Field IDs and quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Merchant Center account, Shopify store | the only connection of each, or ask | An agency project can hold several. |
| Product ID format | detected on the first run (step 3) | `shopify pattern` (shopify_US_8101_4501: product ID, then variant ID), `SKU`, or `variant ID`. Never product titles: two variants share a title. |
| Fulfillment location | the only active location that fulfills online orders, or ask | Stock changes are made at one location; product totals mix locations. |
| Excluded from the feed | none | Shopify products the team keeps out of Google on purpose (gift cards, samples), so they aren't listed as missing every day. |
| Log sheet | none | A Google Sheets tab with one row per day. It's the only way a run knows what is new since yesterday. |
| Changes on a scheduled run | append the day's row to the log sheet only | Price and stock fixes need a person to say which side is right. |

**First run with someone in the chat:** confirm the project, accounts and location, detect the ID format and show the evidence, ask which Shopify products are kept out of Google on purpose, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project or product ID format is missing, stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources

Call `list_sources`. Merchant Center (`merchant-center`) and Shopify are required; Google Sheets is optional. If Shopify is missing, stop. If Merchant Center is missing or fails, stop the comparison, give the add link, and still run the Shopify ID check below, because it's what breaks matching later. Never fill in Google's side from the store or from memory.

**Shopify ID check** (when Merchant Center is missing; otherwise these show up in steps 3–4): read the three Shopify datasets from step 2 and list variants with a blank SKU, a SKU on two variants, SKUs that differ only by case, variants whose stock isn't tracked (not sold out, whatever the quantity), sold-out tracked variants, variants with a compare-at price, and variants of draft or archived products. Say which ID formats the store's data could support. Label the figures as Sample data where they are.

### 2. Read both sides

- Merchant Center `product_status` (current, dates don't apply): product ID, title, price, currency, availability, approval status, item issues, click potential, feed label.
- Merchant Center `products` for the last 28 complete days: product ID, clicks, impressions. Days follow the account's time zone; clicks count free listings and Shopping ads together.
- Merchant Center `item_issues` for products that aren't `ELIGIBLE`: issue, product attribute, severity, resolution.
- Shopify `variants_graphql`, `inventory_items` and `products_graphql` (current records), joined by inventory item ID and product ID.

### 3. Detect or apply the ID format

On the first run, try each format on every Merchant Center product: the pattern `shopify_<country or ZZ>_<product ID>_<variant ID>` (any case) against the variant's Legacy ID and its product's Legacy ID; the variant SKU, trimmed, exact; the variant Legacy ID alone. Pick the format that matches over half the products and at least twice the next best. Show five matched pairs and ask the person to confirm. If none is clearly ahead, show ten Merchant Center IDs beside ten SKUs and ask how the feed builds its IDs; on a scheduled run, stop and say the format needs confirming. Never fall back to titles. If Merchant Center isn't connected yet and the person pastes product IDs, run the same test on those; first strip a leading `online:<language>:<country>:` (Merchant Center's full product ID), since only the part after it is the feed's ID.

Then match with the confirmed format only. A SKU that matches only when case is ignored, and a SKU shared by two variants, go to "Check by hand", never to a match. One variant can sit behind several offers (`shopify_US_…` and `shopify_CA_…`, or an older country ID and a newer `ZZ` one); each offer gets its own line.

### 4. Sort each offer into one group

Normalize availability first: lowercase, spaces and hyphens to `_`, so `IN_STOCK`, `in stock` and `in_stock` are the same. A variant is sold out only when its inventory is tracked and its quantity is 0 or less. Check in this order and stop at the first that fits, because a stock gap makes a price comparison meaningless:

1. **Not in Shopify:** no variant matches.
2. **Out of stock on Google, store has stock:** Google `out_of_stock`, and the variant isn't sold out (or stock isn't tracked).
3. **In stock on Google, sold out in the store:** Google `in_stock` and the variant is sold out.
4. **Preorder or backorder:** Google needs an availability date shown on the page; check by hand.
5. **Other currency:** the offer's currency isn't the store currency. Listed apart, never called a mismatch, never converted.
6. **Check the sale price:** prices differ and the variant has a compare-at price. Google expects the regular price and the sale price separately.
7. **Price differs:** the two prices differ by $0.01 or more after rounding both to cents.
8. **Not eligible or limited:** approval status `NOT_ELIGIBLE_OR_DISAPPROVED`, or `ELIGIBLE_LIMITED` with item issues, with the issue text from `item_issues`.
9. **Matches.**

Then list **Missing from Google**: variants of `ACTIVE` products with no offer, less the excluded products. Sort the review list by 28-day clicks, highest first.

### 5. Say which side looks wrong

Give the evidence and a suggested owner; don't decide.

- Price differs and the Shopify variant changed in the last 3 days: Google probably hasn't processed the new price yet. Owner: whoever manages the feed (resubmit if it's still different tomorrow).
- Price differs, the variant hasn't changed for longer, and Google reports a price issue: Google found a different price on the page than in the feed. Owner: the store team decides which price is right; a sale entered as a price cut instead of a compare-at price is a common cause.
- In stock on Google, sold out in the store: read `stock_by_location` for the fulfillment location and show available, on hand, committed and incoming. Owner: the store team if a delivery wasn't counted; otherwise the feed must send out of stock.
- Out of stock on Google with tracked stock in the store: the update hasn't reached Google. Owner: the feed manager.

Products set to keep selling when sold out aren't visible in the variant read; name any sold-out variant whose page still takes orders as a question for the store team. A product that matches on both sides and is still flagged by Google points at the page itself (structured data, prices loaded by a script, another currency); say so.

### 6. New since yesterday

If the log sheet is set, read its last row and mark products newly disapproved and new gaps since then. Without it, list the current state and call nothing new.

### 7. Changes

Follow the change steps in `references/datapipe-tools.md`.

- `shopify.variant.price` and `shopify.variant.inventory` are proposed only in chat runs, product by product, after the person confirms Shopify is the wrong side and gives the right value (the regular price, or the counted quantity at the location). Keep the compare-at price unless they say otherwise. Re-read the variant and its stock just before proposing; if either changed since the read, show the new value and ask again.
- On a scheduled run, append the day's row to the log sheet if the settings allow (date, products checked, matched, in each group, clicks on listed products, disapproved product IDs). Everything else goes in the report as a recommendation.

Feed fixes, resubmits, item issues and review requests are made in Merchant Center or the feed app by whoever manages the feed; page and theme fixes stay with the store team. Say so in the report.

## Output

```
**Shopping feed vs Shopify, <date>** (<project>)
<One or two sentences: how many products need a look, their share of the 28-day clicks, the biggest gap.>

| Product | Group | Google | Shopify | Clicks, 28 days | Suggested owner |
(review list, up to 25 rows, then a count of the rest)

**Merchant Center issues** (not eligible or limited, with the issue text)
**Missing from Google**, **Other currency**, **Check by hand** (only the lists that have rows)
**Changes**: proposed, waiting for approval, done, or recommended.
**Data notes**: read time, click dates and time zone, ID format, products matched and unmatched, location, anything that failed.
```

If no product is in groups 1–8, nothing is new since the last log row and nothing failed, reply with one line: products checked, all matching, and the clicks covered.

If Merchant Center is missing, keep the heading, say in the first sentence that the comparison needs Merchant Center with the add link, then give the **Shopify ID check** list, **Changes** (none) and **Data notes**. No table, no Google figures.

On a first run, finish with the settings line:

```
Run the Datapipe Shopping feed vs Shopify check. Settings: project <name>; Merchant Center <account>; Shopify <store>; product ID format <shopify pattern | SKU | variant ID>; fulfillment location <name and ID>; excluded <products or none>; log sheet <tab or none>.
```

Fill in what the run settled and leave the rest as the placeholder, saying what settles it (for example the ID format, once Merchant Center is added).

Suggest running it daily in the morning: a wrong price or stock status can get a product limited the same day.

## Example

`references/example-report.md` shows a report on example data. Use it for tone and layout, never for numbers.
