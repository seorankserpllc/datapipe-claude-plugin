---
name: datapipe-ads-vs-store-orders
description: Compare Facebook Ads and Google Ads on the orders a Shopify store actually took, through Datapipe, and propose a budget test. Use for Meta vs Google, blended ROAS or budget splits.
---

# Facebook Ads vs Google Ads on real store orders

Each ad platform counts its own conversions and can't see the other, so both claim the same sale and the claims together often add up to most of the store's orders. This job puts each platform's claim next to the orders the store actually took, judges both on cost per store order and on blended cost per order (all ad spend divided by every order, which can't double count), and turns that into a budget proposal people can test for a month.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs and the date handling for this job are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Google Ads account, Meta ad account, Shopify store | the only connection of each, or ask | An agency project can hold several. |
| Store time zone | ask on the first run; never assume | Shopify returns UTC times. Orders are counted in the store's local days so they line up with the ad accounts' days. |
| UTM tags | Google: source `google`, medium `cpc`; Meta: source `facebook` (also `fb`, `instagram`, `ig`), medium `paid` (also `cpc`, `paid_social`) | Must match the tags on the ads. Confirm on the first run by showing the top source / medium pairs in the orders. |
| Period | last calendar month | Budgets are set monthly, on a full month of orders. |
| Plan sheet | none | A Google Sheets tab with one row per platform and a Blended row, if the team keeps one. |
| Budget move to propose | none | The amount the team is willing to test, such as $2,000. Without it, recommend a direction, not a figure. |
| Changes on a scheduled run | append the month's figures to the plan sheet only | Budget cells are proposed in chat runs. |

**First run with someone in the chat:** confirm the project and accounts, ask for the store time zone, show the top UTM pairs so they can confirm which ones mean each platform, and use defaults for the rest. End with the settings line (see "Output").

**Scheduled run:** never ask questions. If the project or store time zone is missing, stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources and dates

Call `list_sources`. Google Ads, Meta Ads (`meta-ads` or `facebook-ads`, whichever the project lists) and Shopify are required; GA4 and Google Sheets are optional. If Google Ads or Meta Ads is missing, still report the platform you have against store orders and say the comparison needs the other one. If Shopify is missing, stop: without store orders there's nothing to judge the claims against.

### 2. Read spend and claims for the same days

- Google Ads, dataset `campaigns`: campaign, campaign type, currency, cost, conversions, conversion value. Note any campaign type that isn't usually a sales campaign; ask in chat (or note on a scheduled run) whether every conversion action counted is a purchase, because a sign-up counted as a conversion inflates the claim.
- Meta Ads, dataset `campaign` by date: campaign, account currency, spend, website purchases, website purchase value, attribution setting. Drop days outside the period. Report the attribution setting in plain words (for example, "7 days after a click or 1 day after a view").

If the two accounts or the store use different currencies, stop the comparison and say so; never convert at a guessed rate.

### 3. Read the store's orders

Read Shopify orders for one extra UTC day on each side of the period, then convert `createdAt` to the store time zone and keep orders inside the local period (details in `references/fields.md`). Drop cancelled orders and say how many. Count orders and revenue by UTM source and medium:

- Google Ads orders: the confirmed Google tags.
- Meta Ads orders: the confirmed Meta tags.
- Other sources: everything else that has visit data, with the top few listed.
- No visit data: their own line. Never share them out between platforms.

Count new-customer orders (customer order index 1) per group.

If the order read is large or looks cut off, split it by week. If even that fails, use the `orders_graphql.orders` and `orders_graphql.newCustomerOrders` aggregates by UTM source and medium instead of order rows, and say so.

### 4. Check the accounts belong to this store

Before comparing, look for signs that an ad account sends no traffic to this store: a platform with spend but no tagged orders and no visits from its source at all, campaign names that describe a different business, or claims from both platforms adding up to more than twice the store's orders. When you see one, say so plainly, name the account, show that platform's figures without a cost per store order, and propose no budget move. A comparison between an account and a store that aren't linked would look precise and be meaningless.

### 5. Check the tags with GA4 (optional)

If GA4 is connected, read sessions, ecommerce purchases and purchase revenue by session source / medium for the same days. When GA4 and Shopify differ by more than 10% for a platform's tags, flag it: the tags may be wrong or missing on some ads, which would make that platform look worse than it is. Use GA4 only as this check, never as the order count.

### 6. Compare

For each platform: spend, claimed purchases, store orders, new-customer orders, claimed cost per purchase, cost per store order, cost per new-customer order, claimed and store return on ad spend, and the claim ratio (claimed purchases ÷ store orders). Then a blended line: all ad spend ÷ every store order, and store revenue ÷ all ad spend.

Explain the gaps honestly, both ways:

- Last-visit counting under-credits ads people saw before searching or typing the store's address. Meta usually loses most from this, especially with view-through attribution.
- Google Ads often includes returning customers searching the brand name. Compare new-customer orders before calling Google cheaper.
- Blended cost per order includes orders no ad touched, so it's a ceiling and a trend, not a platform score.

If the previous month's figures are in the plan sheet, compare with them in one sentence.

### 7. Propose the plan

Follow the change steps in `references/datapipe-tools.md` and check `list_change_actions` for the exact Google Sheets fields.

- A **budget move** goes toward the platform with the lower cost per new-customer order, unless the account check or the tag check failed for one platform (then recommend fixing that first and propose no move). Size it with the setting; without one, give the direction only. Frame it as a one-month test judged on total store orders and blended cost per order, never as a verdict on the platform.
- Plan sheet changes: in chat runs, the proposed budget, decision and note on each platform's row, and store orders and blended cost per order on the Blended row. On scheduled runs, only append the month's figures as a new row (if the settings allow it).

Budget, bid, campaign and attribution changes are made in Google Ads and Meta Ads Manager by whoever runs each account. Say so in the report.

## Output

```
**Ads vs store orders, <month>, <currency>** (<project>)
<One or two sentences: which platform costs less per store order and per new customer, the claim overlap, any tag problem.>

| Platform | Spend | Claimed purchases | Store orders | New-customer orders | Cost per store order | Cost per new customer | Claim ratio |
| Google Ads | … |
| Meta Ads | … |
| Blended (all spend, every order) | … |

**Store orders by source**: Google Ads, Meta Ads, other (top sources), no visit data, cancelled (dropped).

**Tag check** (GA4 vs Shopify, if GA4 is connected)

**What last-visit counting misses** (two or three short lines for this account)

**Proposal**: the budget test, how to judge it next month.

**Changes**: proposed, waiting for approval, done, or recommended.

**Data notes**: dates and time zones per source, Meta attribution setting, conversion actions, row counts, anything that failed.
```

If nothing changed meaningfully from last month (cost per store order within 10% for both platforms, no tag problem, nothing failed), reply with one line giving both costs per store order and the blended cost.

On a first run, finish with the settings line:

```
Run the Datapipe ads vs store orders check. Settings: project <name>; Google Ads <account>; Meta Ads <account>; Shopify <store>; store time zone <IANA zone>; Google tags <source/medium>; Meta tags <source/medium list>; plan sheet <tab or none>; budget move <amount or none>.
```

Suggest running it monthly on the 2nd, after the month's orders are complete.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
