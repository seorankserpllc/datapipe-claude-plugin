---
name: datapipe-stripe-cash-coverage
description: Build a four-week cash forecast from Stripe invoices and payouts against your Google Sheets cash plan, through Datapipe. Use to check that collections cover payroll, rent and the buffer.
---

# Stripe collections vs planned spending

Forecasts four weeks of cash from money on its way, and names the week closest to the buffer.

## Settings
- Stripe account, spreadsheet: the only one of each, or ask.
- Cash plan tab: ask. Plan currency: the one on the balance row; never convert.
- Payout lag, days from payment to bank: from the plan, or ask. Never assume.
- Forecast log tab: none.
- Scheduled changes: log row only.

Scheduled runs never ask. If project, plan tab or lag is missing (or "from plan" with no lag row), stop and say so in one line.

Run the Datapipe cash coverage check. Settings: project; Stripe; Google Sheets; cash plan tab (header mapping if different); plan currency; payout lag days or from plan; forecast log tab; scheduled changes (log row, at-risk marks, none).

## Steps
1. Stripe and Google Sheets are both required. If one is missing, stop with the add link, propose nothing. Never use other revenue data.
2. Read the plan tab (`google-sheets`, dataset `sheet:<sheetId>`, columns `sheet:<sheetId>:<index>`). Columns: `line_type` (`opening_balance, minimum_buffer, payout_lag_days, outgoing`), `date, label, amount, currency, can_move`. Several balances: use the latest, say so. Flag rows with no date or amount, another currency, or a date before the balance. State the format if day and month could swap; a number is days since 1899-12-30. Blank rows are dropped, so count rows in `values` (dataset `account`; headers are row 1). If the balance is over 7 days old, lead with that.
3. Forecast 28 days from the day after the balance date, in four 7-day weeks.
4. Read `stripe` by creation date in UTC, at most 120 days and 20,000 rows per read. Times are Unix seconds. Divide amounts by 100, but not zero-decimal currencies (such as JPY); three-decimal ones (such as KWD) by 1,000.
   - `invoice`, last 120 days: `id, number, customer_name, created, status, currency, amount_remaining, due_date, collection_method, attempt_count, next_payment_attempt, metadata`. If an open one is in the oldest 14 days, read the 120 days before too.
   - `payout`, from 7 days before the balance date to today, at least 14 days: `id, amount, currency, status, created, arrival_date`.
5. Payouts, in order: `failed` or `canceled`: list, not counted. `paid`, arrived by the balance date: already in the balance. `paid` later, `pending, in_transit`: cash in on arrival date.
6. Invoices, first rule that applies:
   1. Draft, void, uncollectible, paid, nothing remaining: left out; list drafts.
   2. Other currency: left out, listed.
   3. `charge_automatically`, `attempt_count` above 0: at risk, show next retry.
   4. `charge_automatically`, no attempt, next one set: expected that date plus lag.
   5. `send_invoice` past due: at risk, show days.
   6. `send_invoice` not yet due: expected on due date plus lag.
   7. Anything else: at risk, "no payment date".
   Money after day 28 gets its own line. At-risk money is never in totals.
7. Per week: cash in, planned out, ending balance, headroom (ending minus buffer).
   - Mark weeks ending below the buffer.
   - Tight week: least headroom. Name each expected invoice in it larger than the headroom, and the ending if the largest is 7 days late.
   - Payment day: balance on its largest payment day, counting only cash landed by then.
   - What can help: `can_move` yes payments in or before that week, and at-risk invoices. Show what each adds, never assume it.
   A positive four-week total never makes a week safe.
8. With a log tab, compare its last row's week-one cash in with payouts paid then; name invoices that didn't arrive.
9. Changes:
   - `google-sheets.row.append` (record `new`): log row (run date, balance date, four endings, tightest week, at-risk total), or a planned payment named in chat.
   - `google-sheets.row.cells` (row number): a plan date someone in chat moves. Reread it, show old and new.
   - `stripe.metadata.update` (invoice ID): `metadata_key` `cash_forecast`, `metadata_change` `set`, `metadata_value` `at_risk`; `remove` once paid. Chat, or if settings allow.

Reminders, retries, invoice changes and payments stay with finance. Say so.

## Output
Summary (lowest headroom, at-risk total); four-week table; Tight week; At risk, not counted; Left out; Since last run; Changes; Data notes (balance age, lag source, windows, flagged rows, failures).
If every week keeps headroom of 20%+ of the buffer, no payment day dips below it, nothing is at risk or failed: one line with the tightest week, ending and headroom. First run: end with the settings line; suggest Mondays, after a balance update.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
