---
name: datapipe-stripe-cash-coverage
description: Build a four-week cash forecast from Stripe invoices and payouts against your Google Sheets cash plan, through Datapipe. Use to check that collections cover payroll, rent and the buffer.
---

# Stripe collections vs planned spending

Stripe knows what customers owe and when payouts reach the bank, but nothing about payroll, rent or contractors. The cash plan in Google Sheets lists those payments, but it can't see that an invoice is overdue or a card charge failed. This job builds the next four weeks from money that is actually on its way, keeps overdue and failing payments out of the totals, and names the week that gets closest to the buffer and the invoices it depends on. A tight week needs a decision before it arrives, not on the day payroll runs.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs, the Sheet layout and the date handling are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one company's money apart from another's. |
| Stripe account, spreadsheet | the only connection of each, or ask | The spreadsheet is chosen on the Google Sheets data source. |
| Cash plan tab | ask on the first run | The tab with the bank balance, buffer, payout lag and planned payments (layout in `references/fields.md`). |
| Plan currency | the currency on the bank balance row | Only invoices and payouts in this currency are counted. Never convert at a guessed rate. |
| Payout lag | the `payout_lag_days` row in the plan; otherwise ask | Days from a customer paying to the money reaching the bank. It depends on the account's payout schedule, so never assume one. |
| Forecast log tab | none | A tab that gets one row per run, so the next run can compare what was expected with what arrived. |
| Changes on a scheduled run | append the log row only | Plan dates and Stripe metadata are changed in chat runs, after someone decides. |

**First run with someone in the chat:** confirm the project and accounts, show the tabs and ask which holds the cash plan, show its headers and the balance, buffer and lag you found, and ask for anything missing in one message. End with the settings line.

**Scheduled run:** never ask questions. If the project, cash plan tab or payout lag (a number of days, or `from plan`) is missing, stop and reply with one line naming the missing settings and the settings-line format. If the lag says `from plan` and the plan has no lag row, stop the same way.

## Steps

### 1. Check sources and the plan

Call `list_sources`. Stripe and Google Sheets are both required: without Stripe there is no cash in, and without the plan there is no balance, buffer or cash out. If either is missing, stop and give the add link; never use another data source's revenue (Shopify, WooCommerce, an analytics tool) as a stand-in for collections. A stopped run proposes nothing, not even the log row. On a first run, still end with the settings line, filled in with what the person already told you.

Read the cash plan tab. Find the bank balance and its date, the buffer, the lag and every planned payment, each with the row number Google Sheets shows (headers are row 1). Flag rows with no date, no amount, a currency other than the plan's, or a date before the balance date. If the balance date is more than 7 days before today, lead the report with it: every figure rests on that balance.

The forecast runs 28 days from the day after the balance date, as four 7-day weeks labeled by their dates.

### 2. Read Stripe

- Invoices created in the last 120 days (one read covers at most 120 days): ID, number, customer name, created, status, currency, amount remaining, due date, collection method, attempt count, next payment attempt. If an open invoice was created in the oldest 14 days of that window, read the 120 days before it too, because older unpaid invoices may exist.
- Payouts created from 7 days before the balance date to today (at least 14 days): ID, amount, currency, status, created, arrival date.

Stripe filters by creation date in UTC and returns amounts in the smallest currency unit. Divide by 100, except zero-decimal currencies such as JPY (list in `references/fields.md`).

### 3. Sort every payout and invoice

Payouts, in this order:
1. `failed` or `canceled`: not counted; list it, because the money went back to the Stripe balance.
2. `paid` with an arrival date on or before the balance date: already in the balance.
3. `paid` with an arrival date after the balance date: cash in on its arrival date (the balance predates it).
4. `pending` or `in_transit`: cash in on its arrival date.

Invoices, first rule that applies:
1. `draft`, `void`, `uncollectible` or `paid`, or nothing remaining: left out (drafts are listed: the customer hasn't received them).
2. Currency other than the plan's: left out, listed in its own currency.
3. Charged automatically with at least one failed attempt (`attempt_count` above 0): at risk, with the next retry date.
4. Charged automatically, no attempt yet, a next payment attempt set: expected on that date plus the lag.
5. Sent invoice past its due date: at risk, with days past due.
6. Sent invoice not yet due: expected on its due date plus the lag.
7. Anything else (no due date, no scheduled attempt): at risk, "no payment date".

Expected money landing after the 28 days goes on an "after the forecast" line. At-risk money is never in the weekly totals; it's what the team can chase.

### 4. Build the weeks and find the tight one

Per week: cash in (payouts plus expected invoices), planned out, ending balance, and headroom (ending balance minus buffer). Then:

- **Below the buffer:** any week ending under it.
- **Tight week:** the week with the least headroom. Name every expected invoice landing in that week whose amount is larger than its headroom: if one slips, the week drops below the buffer. Show the ending balance if the largest of them arrives 7 days late.
- **Payment day:** inside the tight week, check the balance on the day of its largest planned payment, counting only cash that lands by that day. A week can end above the buffer and still dip below it on payroll day.
- **What can help:** payments the plan marks `can_move` yes, dated in or before the tight week, and the at-risk invoices. Show what each would add; never assume any of them happens.

If the log tab is set, read the last row and compare its week-one cash in with payouts actually paid in those days. Say which expected invoices didn't arrive.

Never call a week safe because the total for four weeks is positive: payroll falls on one day.

### 5. Changes

Follow the change steps in `references/datapipe-tools.md`; check `list_change_actions` for the exact fields.

- **Plan date** (`google-sheets.row.cells`): only for a payment someone in the chat decides to move. Read the row again first, show its current values and the new date.
- **New planned payment** (`google-sheets.row.append`): only one the person names.
- **Log row** (`google-sheets.row.append`): run date, balance date, four ending balances, tightest week, at-risk total. Allowed on scheduled runs by default.
- **At-risk mark** (`stripe.metadata.update` on the invoice ID): `cash_forecast` = `at_risk`, and removing it once an invoice is paid. Chat runs, or when the settings allow.

Reminders, payment retries, finalizing, sending or voiding invoices, exchange rates and paying anything stay with the finance team. Say so in the report.

## Output

```
**Cash coverage, <week 1 start>–<week 4 end>, <currency>** (<project>)
<One or two sentences: lowest headroom and in which week, what it depends on, at-risk total.>

| Week | Cash in | Planned out | Ending cash | vs buffer |
(four rows; mark weeks below the buffer)

**Tight week**: the invoices it depends on, the balance on its largest payment day, the ending if the largest invoice slips 7 days, what can help.
**At risk, not counted**: invoice, customer, amount, days past due or failed attempts and next retry.
**Left out**: drafts, other currencies, failed payouts, money after the forecast.
**Since last run** (if a log tab is set): expected vs arrived in week one.
**Changes**: proposed, waiting for approval, done, or recommended.
**Data notes**: balance date and age, lag and where it came from, Stripe windows (UTC), row counts, plan rows flagged, anything that failed.
```

If no week ends below the buffer, every week keeps at least 20% of the buffer as headroom, no payment day dips below it, the at-risk list is empty and nothing failed, reply with one line: the tightest week, its ending cash and headroom.

On a first run, finish with the settings line:

```
Run the Datapipe cash coverage check. Settings: project <name>; Stripe <account>; Google Sheets <spreadsheet>; cash plan tab <tab>; plan currency <code>; payout lag <days | from plan>; forecast log tab <tab or none>; scheduled changes <log row | log row and at-risk marks | none>.
```

Suggest running it every Monday morning, after the bank balance in the plan is updated.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
