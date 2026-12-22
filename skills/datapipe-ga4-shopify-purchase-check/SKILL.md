---
name: datapipe-ga4-shopify-purchase-check
description: Match GA4 purchases to Shopify orders by transaction ID through Datapipe, find the day tracking broke and brief the tag owner. Use when GA4 purchases don't match Shopify.
---

# GA4 purchase tracking vs Shopify orders

When GA4 purchases fall, the team starts questioning campaigns or the checkout. If the store's own orders didn't fall, the cause is probably tracking, and changing budgets would treat the wrong problem. Daily totals can't tell the two apart, because test purchases, duplicates and missed orders can cancel out. Matching each order number to a GA4 transaction ID can: it shows exactly which orders GA4 missed, from which day, and that's what the tag owner needs to test a fix.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes. Field IDs and the date handling are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| GA4 property, Shopify store | the only connection of each, or ask | |
| GA4 property time zone | ask on the first run; never assume | GA4 days follow it; Shopify returns UTC, so orders are converted to the same local days. |
| Transaction ID format | detected on the first run (see step 3) | Which Shopify identifier the purchase event sends: order name without `#`, with `#`, or the numeric order ID. |
| Alert level | a day below 90% found, or 10 points below the baseline | Most stores never reach 100% (consent choices, blockers, orders made outside the online checkout). A sudden change matters more than the level. |
| Period | the 7 complete days ending two days ago, plus the 7 days before as the baseline | GA4 keeps processing for 24–48 hours. |
| Log sheet | none | A Google Sheets tab to append one row per week, if the team keeps one. |

**First run with someone in the chat:** confirm the project and accounts, ask for the GA4 property time zone, detect the ID format and show the evidence, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project, time zone or ID format is missing, stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources and dates

Call `list_sources`. GA4 and Shopify are required; Tag Manager (`google-tag-manager`) and Google Sheets are optional. Work out the 14 days: the check week (7 days ending two days ago) and the baseline week before it. Shopify normally returns about the last 60 days of orders, so keep the period inside that.

### 2. Read both sources

- GA4, dataset `property`: `date`, `transactionId`, `ecommercePurchases` for the 14 days. If the row count looks cut off, split by week.
- Shopify `orders_graphql`: order name, numeric ID, created at, cancelled at, financial status, for one extra UTC day on each side. Convert `createdAt` to the GA4 property time zone and keep orders inside the 14 local days.

Keep cancelled orders in the count: their checkout still happened, so the purchase event should have fired. Don't compare revenue; currency, tax and shipping definitions differ, and the match answers the question without it.

### 3. Detect or apply the ID format

On the first run, try each candidate on the baseline week: the order name without `#` (`4815`), with `#` (`#4815`), and the numeric order ID. Pick the one that matches the most orders, only if it's clearly ahead (at least twice the next best and over half the orders). Show five matched pairs as evidence and ask the person to confirm. If none is clearly ahead, show five GA4 IDs beside five same-day order names and IDs and ask; on a scheduled run, stop and say the format needs confirming.

Two patterns mean no format will match, so say so instead of asking which one to use: the same few transaction IDs repeat every day (the event sends a fixed or placeholder value), or GA4 counts several times more purchases than the store has orders (the event fires more than once per order, or the property and store belong to different sites). Report the pattern as the finding for the tracking owner.

After that, use the confirmed format only. Normalize both sides (trim; remove a leading `#` only if the format says so) and match each order to at most one transaction ID.

### 4. Match and find the break

Per day: Shopify orders, orders found in GA4, share found. Then the baseline share (all baseline days together) and the check week's share.

Keep these lists apart, because each has a different owner and fix:

- **Orders with no GA4 purchase**: order numbers by day.
- **GA4 IDs with no order**: often test purchases (`TEST-`, `test`) or another store's IDs.
- **`(not set)` or empty IDs**: the event fired without an ID, a tag problem in itself.
- **Duplicates**: IDs with `ecommercePurchases` above 1, which inflate GA4 revenue.

A day breaks the pattern when it's below the alert level. When several days in a row break, name the first one: that's the date the tag owner should look at. A single low day with few orders (under 10) is noise; say so instead of raising an alarm.

Never call a missing GA4 row a failed sale. Orders created in Shopify admin, at a point of sale or by a subscription app never pass through the online checkout, so the store team should confirm unmatched orders of those kinds. List the questions for them.

### 5. Read Tag Manager when something broke

Only when the check week breaks the pattern, and only if Tag Manager is connected:

- `container`: live version, paused tags, unpublished changes.
- `tags`: name, type, paused, firing triggers, consent settings, schedule. Pick the tags that look like they send the purchase event (GA4 event tags named or triggered like purchase or checkout).
- `workspace_changes`: unpublished changes to those tags or their triggers.

Say what you see: live, paused, scheduled to stop, or changed in a workspace. Tag Manager doesn't return when a version was published or what a trigger's conditions are, so list what the tag owner must check in Tag Manager (Preview mode, the trigger conditions, the version history dates). If consent settings could explain part of the gap, say so; never suggest removing them. If Tag Manager isn't connected, say the purchase event might not run through it at all (Shopify apps and custom pixels also send it) and hand the evidence to whoever manages tracking.

### 6. Changes

This job reads only. Tag Manager is read-only in Datapipe and orders are never edited. If a log sheet is set and `list_change_actions` allows it, append one row for the week: week, orders, found, share, baseline share, first broken day, status. Follow the change steps in `references/datapipe-tools.md`.

## Output

```
**GA4 purchase check, <check week>** (<project>)
<One sentence: tracking OK, or which day it broke and how many orders GA4 missed.>

| Day | Shopify orders | Found in GA4 | Share |
(one row per check-week day, then the baseline week as one row)

**Missing from GA4**: order numbers by day (up to 20, then a count)
**In GA4 with no order**, **No ID**, **Duplicates** (only the lists that have rows)
**Tag Manager** (only when something broke): purchase tags and their state, unpublished changes, what the tag owner must check
**Questions for the store team**: admin, point-of-sale, subscription or test orders to confirm
**Brief for the tag owner** (only when something broke): first broken day, the missing orders, the tag details, a checkout test plan (place a test order, check GA4 DebugView and Tag Manager Preview, confirm the transaction ID), and a reminder to annotate the affected days: GA4 doesn't add missed purchases back.

**Data notes**: dates and time zones, ID format, row counts, cancelled orders kept, anything that failed.
```

Keep observations and guesses apart in the brief: "the purchase tag is paused in the live version" is an observation; "the tag broke when version 38 was published" is a hypothesis to check.

If every day is within the alert level and the lists are empty, reply with one line: the share found this week and the baseline.

On a first run, finish with the settings line:

```
Run the Datapipe GA4 purchase check. Settings: project <name>; GA4 <property>; Shopify <store>; GA4 time zone <IANA zone>; transaction ID format <order name without # | order name with # | numeric order ID>; log sheet <tab or none>.
```

Suggest running it every Monday: a broken purchase tag skews every campaign decision until someone notices.

## Example

`references/example-report.md` shows a report where tracking broke. Use it for tone and layout, never for numbers.
