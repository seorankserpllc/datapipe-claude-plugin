---
name: datapipe-ads-vs-store-orders
description: Compare Facebook Ads and Google Ads on the orders a Shopify store actually took, through Datapipe, and propose a budget test. Use for Meta vs Google, blended ROAS or budget splits.
---

# Facebook Ads vs Google Ads on real store orders

Both platforms claim the same sale. Judge each on cost per store order, and both on blended cost per order (all ad spend / every order), then propose a budget test.

## Settings

- Project, Google Ads account, Meta ad account, Shopify store: the only one, or ask.
- Store time zone: ask, never assume.
- UTM tags: Google source `google`, medium `cpc`; Meta source `facebook`, `fb`, `instagram` or `ig`, medium `paid`, `cpc` or `paid_social`. First run: show the top pairs in the orders and confirm.
- Period: last calendar month.
- Plan sheet: none. One Google Sheets row per platform plus Blended.
- Budget move: none. Without an amount, give only a direction.
- Scheduled changes: append the month's figures to the plan sheet only.

First run: confirm these and end with the settings line. Scheduled run: never ask; if project or time zone is missing, reply with one line naming it and this format. Suggest monthly, on the 2nd.

Run the Datapipe ads vs store orders check. Settings: project <name>; Google Ads <account>; Meta Ads <account>; Shopify <store>; store time zone <IANA zone>; Google tags <source/medium>; Meta tags <source/medium list>; plan sheet <tab or none>; budget move <amount or none>.

## Steps

1. Google Ads, Meta Ads and Shopify are required; GA4 and Google Sheets are optional. One ad platform missing: report the other and say the comparison needs both. Shopify missing: stop.
2. Read `google-ads` / `campaigns` (IDs start `campaigns.`): `campaign`, `channel` (type code; write in words), `currency`, `cost` (currency units), `conversions`, `conversion_value`. Ask (or note, on a scheduled run) whether every conversion is a purchase, above all for types that aren't usually sales campaigns.
3. Read `meta-ads` or `facebook-ads` / `campaign`: `date`, `campaign_name`, `account_currency`, `spend`, `website_purchases`, `website_purchase_value`, `attribution_setting`. Drop days outside the period. Give attribution in words. Ad days use each account's time zone. If currencies differ, stop; never convert.
4. Read `shopify` / `orders_graphql` (IDs start `orders_graphql.`): `name`, `createdAt`, `cancelledAt`, `totalPriceSet.shopMoney.amount`, and under `customerJourneySummary.`: `lastVisit.source`, `lastVisit.utmParameters.source`, `lastVisit.utmParameters.medium`, `customerOrderIndex`. Times are UTC: read one extra day each side, convert to store time, keep the local period. Drop cancelled orders and say how many. Lowercase and trim UTMs. If cut off, split by week; if that fails, use aggregates `orders` and `newCustomerOrders` by UTM and say so.
5. Count orders, revenue and new-customer orders (index 1) for Google, Meta, other sources (list the top few) and no visit data. Never share out the last group.
6. Check the accounts belong to the store. Warning signs: spend but no tagged orders or visits from that source; campaign names for another business; both claims together over twice the store's orders. If seen, name the account, show its figures without cost per store order and propose no move.
7. With GA4, read `ga4` / `property`: `sessionSourceMedium`, `sessions`, `ecommercePurchases`, `purchaseRevenue`. Flag a platform's tags when GA4 and Shopify differ by more than 10%. If only a medium comes back, skip. GA4 is never the order count.
8. Per platform: cost per claimed purchase, store order and new-customer order; claimed and store return on ad spend; claim ratio (claimed / store orders). Blended: all spend / every order, and store revenue / all spend. Say last-visit counting under-credits ads seen earlier (Meta most), Google often includes returning brand searchers, and blended is a trend, not a platform score. Compare with last month if the sheet has it.
9. Propose a move toward the lower cost per new-customer order, unless step 6 or 7 failed for a platform; then fix that first. It's a one-month test judged on total store orders and blended cost, never a verdict on a platform. In chat, propose plan sheet budget, decision and note per platform, plus orders and cost on Blended. Budgets, bids, campaigns and attribution are changed by people in each ad platform.

## Output

Heading with month and currency; short answer; platform table with Blended row (spend, claimed purchases, store orders, new-customer orders, both costs, claim ratio); store orders by source, with no visit data and cancelled; tag check; last-visit gaps; proposal; changes; data notes.

If both costs per store order are within 10% of last month, tags are fine and nothing failed, reply with one line: both costs and the blended cost.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
