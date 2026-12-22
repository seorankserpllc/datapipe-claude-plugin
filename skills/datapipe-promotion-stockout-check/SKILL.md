---
name: datapipe-promotion-stockout-check
description: Check Shopify stock against a Google Sheets promotion plan through Datapipe, count pre-launch sales and dated deliveries, flag SKUs short at launch and propose holds. Use before a promotion.
---

# Promotion stock check

Will the store have the planned units on launch day? Compare stock, normal sales before launch and dated deliveries. Demand comes from the plan.

## Settings

- Project, Shopify store: the only one, or ask.
- Plan sheet: ask for a Google Sheets tab, or pasted rows in chat.
- Plan columns: matched by header and confirmed. SKU, launch date and planned units are required.
- Store time zone: ask, never assume.
- Fulfillment locations: active ones that fulfill online orders; ask if several.
- Look-ahead: launches from tomorrow to 21 days ahead.
- Sales window: last 28 complete store days.
- Buffer: 10% of planned units, rounded up.
- Hold wording: `Hold, replenishment after launch` or `Hold, short on plan`.
- Scheduled changes: hold status on short rows only.

First run: confirm these and three parsed rows, end with the settings line. Scheduled run: never ask; if project, plan sheet or time zone is missing, reply with one line naming it and this format. Suggest daily while a launch is within 21 days.

Run the Datapipe promotion stock check. Settings: project <name>; Shopify <store>; plan sheet <spreadsheet and tab>; columns SKU <col>, launch <col>, planned <col>, incoming units <col or none>, incoming date <col or none>, lead time <col or none>, status <col>; store time zone <IANA zone>; locations <names and IDs>.

## Steps

1. Shopify is required; Google Sheets too on a scheduled run. No sheet or pasted plan: stop and give the add link. Never estimate planned units. Confirm day-first or month-first dates. "Can't check": no SKU, no readable launch date, or planned units not a whole number above 0. Check repeat launches of a SKU in date order, carrying used stock forward.
2. Read `shopify` / `variants_graphql` (`sku`, `product.title`, `title`, `product.id`, `inventoryItem.id`), `inventory_items` (`id`, `tracked`, text "true" or "false") and `products_graphql` (`id`, `status`); IDs start with the dataset name. Match trimmed SKUs exactly. "Can't check": case-only matches, a SKU on two variants, untracked stock, draft or archived products.
3. Read `stock_by_location` with `locationId` for each location: `location.id`, `item.id`, `item.sku`, `quantities.available`, `.on_hand`, `.committed`, `.incoming`. Don't count rows with another `location.id`; say so. A = available, summed; it already excludes committed orders and can be negative. Incoming has no date, so it counts only if the plan dates it.
4. Read `order` (no ID prefix): `name`, `created_at`, `cancelled_at`, `test`, and under `line_items[].`: `sku`, `quantity`, `current_quantity` (use when present), `variant_id` (if no SKU). Read one extra UTC day each side, convert to store time, keep 28 days, drop cancelled and test orders. S = units / 28 x days from today to the day before launch, rounded up. If no SKU in the read matches the store, or no orders remain, set S to 0, say pre-launch sales couldn't be counted and call "Covered" optimistic. One SKU with no sales is normal.
5. I = plan units arriving by the day before launch. L = A - S + I. First group that fits:
   1. Short at launch: L below planned units. Gap = planned - L.
   2. Sells out before launch: A - S below 0. Give the day (today + A / daily rate), or sold out now if A is 0 or less.
   3. Tight: covers planned units but not the buffer.
   4. Covered: covers both.
   5. Can't check, with the reason.

   Sort by soonest launch, then biggest gap. For short rows give options, not decisions: a late delivery and its days late, whether a reorder today arrives in time (by lead time), cutting planned units to L if above 0, or asking when undated incoming arrives. Never suggest moving shop stock.
6. Just before proposing a hold, re-read the sheet row and stock. Propose only if SKU and launch date are unchanged, the row is still short and the hold isn't there. Use the replenishment wording when a delivery is dated after launch, otherwise "short on plan". The action is `google-sheets.row.cells`; the record is the sheet row number (header is 1). Column reads skip blank rows, so count rows from the `values` field. A dropdown must list the wording. No formulas. For a pasted plan, only recommend. Purchase orders, transfers, launch dates and planned units stay with people. Never change Shopify stock.

## Output

Heading; short answer; table (launch, product, SKU, planned, A, S, I, L, group), headings in words, short first; fixes per short row; sells out before launch; can't check; changes; data notes.

If all are covered and nothing is in "Can't check", reply with one line: launches checked, the soonest, all covered.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
