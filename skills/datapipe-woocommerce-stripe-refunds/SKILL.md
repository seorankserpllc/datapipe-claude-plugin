---
name: datapipe-woocommerce-stripe-refunds
description: Match WooCommerce refunds to Stripe refunds by order number through Datapipe; list store-only, Stripe-only and failed refunds. Use when refunds may not have reached customers.
---

# WooCommerce refunds vs Stripe refunds

A WooCommerce refund and a Stripe refund are separate records. Staff can record a refund in the store without sending money, someone can refund in the Stripe dashboard while the store never hears about it, and a refund can fail at the customer's bank after the store shows it as done. Each system looks fine on its own. A customer still waiting for money becomes a chargeback, and a refund the store doesn't know about overstates sales. This job pairs every refund across the two systems by order number and lists what doesn't pair, with who should act.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs and the date handling are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one store's records apart from another's. |
| WooCommerce store, Stripe account | the only connection of each, or ask | The Stripe account must be the one the store's Stripe plugin uses. |
| Stripe payment methods | WooCommerce payment method values starting with `stripe` | Only orders paid through Stripe can have a Stripe refund. Confirm on the first run from the values the orders show. |
| Order key | `order_id` in the charge metadata | Where the Stripe plugin writes the store order. Matched against both the order ID and the order number. |
| Review window | the last 14 complete days, store time | Weekly runs overlap by a week, so a refund copied late still gets checked. |
| Exceptions sheet | none | A Google Sheets tab that keeps open exceptions between runs, so an unfixed one stays on the list after it leaves the window. |
| Changes on a scheduled run | none, or exceptions sheet rows if a sheet is set | Order notes are proposed in chat runs only. |

**First run with someone in the chat:** confirm the project and accounts, list every payment method value in the orders with its order count and ask which are Stripe, show five charges' metadata so the order key is confirmed, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project is missing, stop and reply with one line naming it and the settings-line format. Everything else has a default.

## Steps

### 1. Check sources and dates

Call `list_sources`. WooCommerce and Stripe are both required. If Stripe is missing, report how many WooCommerce refunds the window holds and their total, give the add link, and stop the matching there: a store refund can only be called "never reached Stripe" after Stripe has been read. Never list refunds as exceptions from one system alone, and leave out per-refund details such as the gateway flag, which would read as a verdict. On a first run with someone in the chat, also read the orders (step 2) to list the payment method values for the settings, and end with the settings line, Stripe left as the placeholder.

### 2. Read WooCommerce

- Refund events by date for the window: refund ID, order ID, amount, currency, reason, refunded by, gateway flag, created (store time) and created (UTC). Refunds are selected by their own date, so they include refunds on older orders. The two timestamps give the store's offset from UTC per row; use them instead of guessing a time zone.
- Orders created in the last 120 days: order ID, number, status, payment method, total, currency. If a refund's order isn't there, read the 120 days before; if it still isn't found, list it under "order not found".

Keep refunds whose order uses a Stripe payment method. Count the rest (PayPal, cash on delivery) in the data notes only. If payment methods come back empty, say the Stripe orders can't be told apart and match every refund, labeling the report so.

### 3. Read Stripe

- Refunds created from one UTC day before the window to one day after: refund ID, charge, payment intent, amount, currency, status, reason, failure reason, created.
- Charges created in the last 120 days: charge ID, payment intent, amount, amount refunded, currency, created, description, metadata. Read further back for any refund whose charge isn't found.
- Payments (`payment_intent`) only for charges with no order key in their metadata: Stripe copies payment metadata to the charge once, when it's created, so a key added later lives only on the payment.

Stripe amounts are in cents; WooCommerce amounts are in currency units. Compare in cents (WooCommerce amount × 100, rounded).

### 4. Match

For each Stripe refund, find its order: the order key in the charge metadata, then in the payment's metadata, then an order number in the charge description (for example "Order 4127"), labeled "matched by description". Never match an order by amount or date alone.

- No order found that way: **outside the store** (payment links, invoices, in-person sales).
- Order found but not in WooCommerce: **order not found**.

Within an order, pair WooCommerce and Stripe refunds with the same amount and currency; with several equal amounts, pair the closest creation times. If unpaired refunds on one order add up to the same total on both sides, pair them as **split differently** and list the split.

Before calling a refund one-sided, check the other side outside the window: for a WooCommerce refund with no Stripe refund, compare the charge's amount refunded with the Stripe refunds you read; for a Stripe refund with no store refund, read that order's refunds (dataset `order_refunds`) and use the rows only if they carry the order ID you asked for.

### 5. Sort the exceptions

In this order of priority:

1. **Store says sent through Stripe, none in Stripe:** gateway flag true, no Stripe refund, charge shows nothing refunded. The plugin call likely failed; the customer may be owed money.
2. **Recorded in WooCommerce only:** gateway flag false, no Stripe refund. Store credit or cash can be correct and just needs a note; ask the store manager how each customer was paid.
3. **Stripe refund failed or canceled:** with the failure reason in plain words (`lost_or_stolen_card`: the card was reported lost or stolen). Stripe returned the money to the store's balance, so the customer hasn't got it.
4. **Refunded in Stripe only:** succeeded in Stripe, no store refund. Sales reports in WooCommerce still count it. Several on the same days point to the plugin's webhook; name the days.
5. **Stuck:** Stripe status `pending` or `requires_action` for more than 3 days.
6. **Outside the store**, **order not found**, **amounts or currencies differ**: their own short lists.

Refunds created in the 24 hours before the read go under "too recent" unless already paired: the plugin and webhooks can take minutes to hours, and next week's run checks them again. A store refund made through the Stripe dashboard shows a false gateway flag but pairs normally; count it as matched.

If an exceptions sheet is set, read it first: mark exceptions already on it as "seen before" with the first date, and keep its open rows on the list even after they leave the window, until a pairing or a note in the sheet closes them.

### 6. Changes

Follow the change steps in `references/datapipe-tools.md`; check `list_change_actions` for the exact fields.

- **Exceptions sheet rows** (`google-sheets.row.append`): one per new exception: order, amount, list, first seen, Stripe refund ID, status "open". Allowed on scheduled runs when a sheet is set.
- **Private order note** (`woocommerce.order.comment`, visibility `private`): only in a chat run, only after the store team says what happened, for example the Stripe refund ID or "store credit issued". Never choose `customer`: WooCommerce emails that note to the customer straight away.

Refunding a customer, recording a refund in WooCommerce, contacting customers and fixing the plugin's webhook stay with the store team. Never refund, even though the actions exist.

## Output

```
**Refund check, <window>, <currency>** (<project>)
<One or two sentences: refunds paired, what needs action first and the total at stake.>

| List | Refunds | Amount |
(one row per list that has rows, then "Paired" with count and total)

<one table per list with rows: order number, amount, refund date (store time), refunded by user ID, reason, gateway flag, Stripe refund ID or failure reason, seen before>

**Who does what**: the store manager, support or bookkeeper action per list.
**Changes**: proposed, waiting for approval, done, or recommended.
**Data notes**: window and store offset, Stripe windows (UTC), row counts, payment methods counted as Stripe, refunds left out as non-Stripe, how many matched by description, anything that failed.
```

If every refund on a Stripe-paid order paired with a Stripe refund that succeeded and no list has rows, reply with one line: refunds paired, their total and the window.

If Stripe is missing, keep the heading, then: Stripe isn't added with the add link, the store's refund count and total for the window, the payment methods seen (first run), and **Data notes**. No tables.

On a first run, finish with the settings line:

```
Run the Datapipe WooCommerce vs Stripe refund check. Settings: project <name>; WooCommerce <store>; Stripe <account>; Stripe payment methods <values>; order key <metadata key>; exceptions sheet <tab or none>; scheduled changes <none | exceptions sheet rows>.
```

Suggest running it every Monday: a refund promised but never sent should reach someone within a week.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
