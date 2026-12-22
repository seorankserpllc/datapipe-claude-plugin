---
name: datapipe-ga4-shopify-purchase-check
description: Match GA4 purchases to Shopify orders by transaction ID through Datapipe, find the day tracking broke and brief the tag owner. Use when GA4 purchases don't match Shopify.
---

# GA4 purchase tracking vs Shopify orders

Matching each Shopify order to a GA4 transaction ID shows which orders GA4 missed and since when, so a tracking fault isn't taken for lost sales.

## Settings

- Project, GA4 property, Shopify store: the only one, or ask.
- GA4 property time zone: ask, never assume.
- Transaction ID format: detected on the first run (step 3).
- Alert level: a day below 90% found, or 10 points below the baseline.
- Period: 7 complete days ending two days ago (check week); the 7 days before are the baseline. GA4 needs 24-48 hours.
- Log sheet: none. One Google Sheets row per week.

First run: confirm these and end with the settings line. Scheduled run: never ask; if project, time zone or ID format is missing, reply with one line naming it and this format. Suggest every Monday.

Run the Datapipe GA4 purchase check. Settings: project <name>; GA4 <property>; Shopify <store>; GA4 time zone <IANA zone>; transaction ID format <order name without # | order name with # | numeric order ID>; log sheet <tab or none>.

## Steps

1. GA4 and Shopify are required (if missing, give the add link). Tag Manager and Google Sheets are optional. Shopify returns about the last 60 days of orders.
2. Read `ga4` / `property` for the 14 days: `date`, `transactionId`, `ecommercePurchases`. Split by week if cut off. Read `shopify` / `orders_graphql` (IDs start `orders_graphql.`): `name`, `legacyResourceId`, `createdAt`, `cancelledAt`, `displayFinancialStatus`. Times are UTC: read one extra day each side, convert to the GA4 time zone, keep the 14 local days. Keep cancelled orders. Don't compare revenue; definitions differ.
3. First run: on the baseline week, try order name without `#`, with `#`, and the numeric ID. Pick the format that matches over half the orders and at least twice the next best; show five pairs and ask to confirm. If none is clear, show five GA4 IDs beside five same-day orders and ask; on a scheduled run, stop and say the format needs confirming. No format will match, so report it as the finding, when the same few IDs repeat daily (a fixed value) or GA4 has several times more purchases than orders (repeat firing, or a property and store from different sites).
4. Trim both sides and match each order to at most one ID, using only the confirmed format. Give orders, found and share per day, then for the whole baseline and check week. List separately: orders with no GA4 purchase; GA4 IDs with no order (often tests); `(not set)` or empty IDs (the event fired without an ID); duplicates (`ecommercePurchases` above 1, which inflate revenue).
5. Name the first of several broken days in a row. One low day with under 10 orders is noise. Never call a missing GA4 row a failed sale: admin, point-of-sale and subscription orders skip the online checkout, so list them as questions for the store team.
6. Only when the week breaks and Tag Manager is connected, read `google-tag-manager` (IDs start with the dataset name; pass the check week as dates):
   - `container`: `live_version_id`, `live_version_name`, `paused_tags`, `unpublished_changes`.
   - `tags`: `name`, `type`, `paused`, `firing_triggers`, `blocking_triggers`, `consent_status`, `consent_types`, `schedule_start`, `schedule_end`.
   - `workspace_changes`: `workspace_name`, `change`, `entity_type`, `entity_name`.

   Look at GA4 purchase or checkout tags: live, paused, scheduled to stop or changed. Publish dates and trigger conditions aren't returned; the tag owner checks those. If consent may explain the gap, say so, but never suggest removing it. Without Tag Manager, say an app or custom pixel may send the event and give the evidence to whoever manages tracking.
7. The only change is one row appended to the log sheet, if set: week, orders, found, share, baseline share, first broken day, status. Never write formulas. Tags are read-only and orders are never edited.

## Output

Heading with the check week; one sentence: tracking OK, or the day it broke and orders missed; table of day, Shopify orders, found in GA4, share, with the baseline as one row; missing orders by day (up to 20, then a count); orphan IDs, no ID and duplicates, if any; Tag Manager; store team questions; data notes.

When something broke, add a brief for the tag owner: first broken day, missing orders, tag details, a test plan (place a test order, check GA4 DebugView and Tag Manager Preview, confirm the ID) and a reminder to annotate the days, as GA4 doesn't add missed purchases back. Keep observations apart from guesses.

If every day is within the alert level and the lists are empty, reply with one line: this week's share and the baseline.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
