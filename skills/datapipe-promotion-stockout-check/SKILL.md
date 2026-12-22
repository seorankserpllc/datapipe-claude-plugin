---
name: datapipe-promotion-stockout-check
description: Check Shopify stock against a Google Sheets promotion plan through Datapipe, count pre-launch sales and dated deliveries, flag SKUs short at launch and propose holds. Use before a promotion.
---

# Promotion stock check

A promotion that sells out on day one wastes the ad spend and the email list, and a weekly stock check misses what sells between checks. The plan already says how many units each promoted product needs; the question is whether the store will have them on launch day. That depends on three numbers this job puts side by side: what the fulfillment location has available now, what will sell normally before launch, and which deliveries arrive in time. The promotion demand itself comes from the plan, never from a guess.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes. Field IDs and quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Shopify store | the only connection, or ask | |
| Plan sheet | ask; a Google Sheets tab | Holds the promotions. In a chat run the person can paste the rows instead. |
| Plan columns | matched by header on the first run and confirmed | SKU, launch date and planned units are required; incoming units, incoming date, lead time and status are used when present. |
| Store time zone | ask on the first run; never assume | Launch dates and daily sales are counted in the store's days; Shopify returns UTC. |
| Fulfillment locations | the active locations that fulfill online orders; ask if there are several | Product totals include shops and closed locations that don't ship promotion orders. |
| Look-ahead | launches from tomorrow to 21 days ahead | Far enough to reorder, near enough that the plan is firm. |
| Sales window | last 28 complete store days | Normal sales keep using stock until launch. |
| Buffer | 10% of planned units, rounded up | Counts and normal sales are off by a few units; launching with zero spare is a stockout. |
| Hold wording | `Hold, replenishment after launch`; `Hold, short on plan` | Exact text written to the status cell, so filters on the sheet keep working. |
| Changes on a scheduled run | propose the hold status on short rows | Everything else is a recommendation. |

**First run with someone in the chat:** confirm the project, store and locations, ask for the time zone and the plan sheet (or pasted rows), show how you read the columns and three parsed rows, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project, plan sheet or store time zone is missing, stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources and the plan

Call `list_sources`. Shopify is required, and Google Sheets is required on a scheduled run. If the sheet isn't in the project, stop and give the add link; never estimate planned units from stock or sales. Read the plan and keep rows whose launch date falls in the look-ahead. Rows with no SKU, no launch date, a date you can't read, or planned units that aren't a whole number above 0 go to "Can't check" with the reason. If the same SKU has several launches, check them in date order and carry the stock used by the earlier one into the later one.

### 2. Match SKUs to variants

Read Shopify `variants_graphql`, `inventory_items` and `products_graphql`. Match the plan's SKU to the variant SKU after trimming, exactly. These go to "Can't check" instead of a match: a SKU found only when case is ignored, a SKU on two variants, a variant whose inventory isn't tracked (Shopify doesn't count its stock), and a variant on a draft or archived product (say which; it may not be on sale at launch).

### 3. Read stock at the fulfillment locations

Read `stock_by_location` for each fulfillment location and check each row's `location.id` is the one asked for. Available now (A) is the sum of `available` across those locations; it already has committed orders taken out and can be negative when the store oversold. Show on hand, committed and incoming beside it. The incoming quantity comes without an arrival date in this read, so it never counts toward launch unless the plan gives a date for it.

### 4. Count normal sales before launch

Read Shopify order line items for the sales window plus one UTC day on each side, convert `created_at` to the store time zone, and keep the 28 local days. Drop cancelled and test orders. Units sold per SKU ÷ 28 is the daily rate. Pre-launch sales (S) = daily rate × days from today to the day before launch, rounded up.

Check the SKUs on every line the read returned, before dropping rows by date or status. If none of them match any variant in the store, or no order at all is left in the 28 days, the order data and the catalog don't line up: set S to 0 for every row, say in the summary and the data notes that pre-launch sales couldn't be counted, and treat "Covered" results as optimistic. A single SKU with no sales in 28 days is normal; its S is 0.

### 5. Work out stock at launch and sort

For each row: incoming before launch (I) = the plan's incoming units with an incoming date on or before the day before launch. Stock at launch L = A − S + I. This is the cautious reading: it assumes orders keep arriving while the shelf is empty, as they do when a product keeps selling when out of stock. Need = planned units + buffer. Put each row in one group, in this order:

1. **Short at launch:** L is below planned units. Gap = planned units − L.
2. **Sells out before launch:** not short, but A − S is below 0, so normal sales empty the shelf before the delivery arrives. Give the day it runs out (today + A ÷ daily rate), or say it's sold out now when A is 0 or below.
3. **Tight:** L covers planned units but not the buffer.
4. **Covered:** L covers planned units plus buffer.
5. **Can't check:** from steps 1–2, with the reason.

Within groups, soonest launch first, then the biggest gap. For short rows, add what would fix them, as options, not decisions: a delivery dated after launch ("arrives Dec 15, 5 days late"); with a lead time in the plan, whether a reorder placed today arrives by the day before launch; cutting planned units to L when L is above 0; or, when Shopify shows undated incoming units, asking whether they arrive by the day before launch. Never suggest moving stock from a shop location; that's for the team to decide.

### 6. Re-read, then propose the hold

Follow the change steps in `references/datapipe-tools.md` and check `list_change_actions` for the Google Sheets column fields. For each short row: re-read that sheet row and the stock at its locations just before proposing. Propose only if the row still shows the same SKU and launch date, its status doesn't already hold the hold wording, and it is still short. The status is `Hold, replenishment after launch` when the plan has a delivery dated after launch, otherwise `Hold, short on plan`. Check `list_change_requests` so the same hold isn't proposed every day.

The record for a sheet change is the row number in the tab (the header is row 1). Column reads leave out blank rows, so take the row number from the `values` read in `references/fields.md`, and confirm the current values Datapipe shows for that row before proposing.

In chat runs, propose holds after the person agrees. When the plan was pasted there is no sheet row to change: give each hold wording as a recommendation. Purchase orders, stock transfers, moving the launch and changing planned units stay with the team. This job never changes Shopify stock.

## Output

```
**Promotion stock check, <date>** (<project>)
<One or two sentences: launches checked, how many short, the soonest problem.>

| Launch | Product · SKU | Planned | Available now | Pre-launch sales | Arriving in time | Stock at launch | Group |
(one row per checked plan row, short first)

**What would fix each short row** (options from step 5)
**Sells out before launch**, **Can't check** (only the lists that have rows)
**Changes**: proposed, waiting for approval, done, or recommended.
**Data notes**: read time, store time zone, locations used, sales window, orders and line items read, incoming without dates, anything that failed.
```

If every row is covered and nothing is in "Can't check", reply with one line: launches checked, the soonest one, all covered.

On a first run, finish with the settings line:

```
Run the Datapipe promotion stock check. Settings: project <name>; Shopify <store>; plan sheet <spreadsheet and tab>; columns SKU <col>, launch <col>, planned <col>, incoming units <col or none>, incoming date <col or none>, lead time <col or none>, status <col>; store time zone <IANA zone>; locations <names and IDs>.
```

If the plan was pasted, leave the plan sheet as the placeholder with the Google Sheets add link (a scheduled run needs the sheet), and take the column letters from the pasted order for the person to confirm.

Suggest running it daily in the morning while a launch is within 21 days: stock can sell through between weekly checks.

## Example

`references/example-report.md` shows a report on example data. Use it for tone and layout, never for numbers.
