---
name: datapipe-woocommerce-stripe-refunds
description: Match WooCommerce refunds to Stripe refunds by order number through Datapipe; list store-only, Stripe-only and failed refunds. Use when refunds may not have reached customers.
---

# WooCommerce refunds vs Stripe refunds

Pairs refunds by order, to find customers still waiting for money and unrecorded refunds.

## Settings
- WooCommerce store, Stripe (the account the store's plugin uses): the only one of each, or ask.
- Stripe payment methods: values starting with `stripe`. First run: list values with order counts and ask.
- Order key: `order_id` in charge metadata. Confirm from five charges.
- Window: last 14 complete days, store time.
- Exceptions sheet: none.
- Scheduled changes: none, or sheet rows if a sheet is set.

Scheduled runs never ask. If project is missing, say so in one line and stop.

Run the Datapipe WooCommerce vs Stripe refund check. Settings: project; WooCommerce; Stripe; Stripe payment methods; order key; exceptions sheet; scheduled changes.

## Steps
1. Both are required. If Stripe is missing: give the add link and only the store's refund count and total (first run: payment methods too). No tables, refund details or exceptions; never judge from one system.
2. Read `woocommerce`, 120 days per read at most:
   - `refund_events` for the window: `id, parent_id` (order ID), `amount` (positive, currency units), `currency, reason, refunded_by` (0 = no user), `refunded_payment` (gateway flag, text "true"/"false"), `date_created` (store time), `date_created_gmt`. The two times give the store offset per row.
   - `account` (orders), last 120 days: `id, number, status, payment_method, total, currency, date_created`. If missing, read the 120 days before.
   Keep Stripe-paid orders; count the rest. No payment methods: match all, say so.
3. Read `stripe` by creation time, UTC, one dataset per read, 20,000 row cap. Amounts are in cents (JPY is whole units); times are Unix seconds.
   - `refund`, one day either side of the window: `id, charge, payment_intent, amount, currency, status, reason, failure_reason, created`.
   - `charge`, last 120 days, further back if needed: `id, payment_intent, amount, amount_refunded, currency, created, description, metadata`.
   - `payment_intent` (`id, metadata`), only for charges without the order key.
   Compare in cents: store amount x 100, rounded.
4. Find each Stripe refund's order: key in charge metadata, then payment metadata, then an order number in the description ("matched by description"). Check it against both order `id` and `number`. Never match by amount or date alone. None: outside the store. Not in WooCommerce: order not found.
5. Within an order, pair same amount and currency, closest time first. Unpaired refunds with equal totals per side: "split differently", paired. Before calling one one-sided, look past the window. Store refund: compare the charge's `amount_refunded` with refunds read. Stripe refund: read `order_refunds` with `orderId`; use rows only if `parent_id` matches.
6. List exceptions in this order:
   1. Store says sent, none in Stripe: flag true, nothing refunded on the charge. The customer may be owed money.
   2. Recorded in WooCommerce only: flag false, no Stripe refund. May be store credit or cash; ask the manager.
   3. Stripe refund `failed` or `canceled`: say why in plain words. The store has the money back; the customer hasn't got it.
   4. Refunded in Stripe only: succeeded, no store refund. Store sales still count it. Several on the same days suggest the webhook; name the days.
   5. Stuck: `pending` or `requires_action` over 3 days.
   6. Outside the store; order not found; amounts or currencies differ.
   Unpaired refunds under 24 hours old: "too recent". A false flag that pairs is matched.
   If a sheet is set, read it first: mark known ones "seen before" with first date; keep open rows until a pairing or note closes them.
7. Changes:
   - `google-sheets.row.append` (record `new`), per new exception: order, amount, list, first seen, Stripe refund ID, status "open".
   - `woocommerce.order.comment` (order ID): `note`, `visibility` `private`. Chat only, after the store team says what happened. Never `customer`: that emails them at once.

Never refund, though actions exist. Refunds, recording them, contacting customers and fixing the webhook stay with the store team.

## Output
Summary; count and amount per list and Paired; a table per list (order, amount, store date, refunded by, reason, flag, Stripe refund ID or failure, seen before); Who does what; Changes; Data notes (windows, offset, Stripe methods, non-Stripe count, matched by description, failures).
If all paired with succeeded refunds and no list has rows: one line with refunds paired, total and window. First run: end with the settings line; suggest Mondays.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
