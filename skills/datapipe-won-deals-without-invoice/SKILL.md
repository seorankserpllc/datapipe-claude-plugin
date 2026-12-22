---
name: datapipe-won-deals-without-invoice
description: Match Pipedrive won deals to Stripe invoices through Datapipe by deal ID, then email; flag won deals with no payable invoice and propose owner tasks. Use to catch revenue leakage.
---

# Won deals without an invoice

Compares recently won Pipedrive deals with Stripe invoices and lists those with no invoice the customer can pay.

## Settings
- Pipedrive, Stripe (the account finance bills from): the only one of each, or ask.
- Deal ID key (invoice metadata key holding the deal ID): detected on the first run, or none.
- Billing window: 5 calendar days after Won at.
- Lookback: won in the 30 days ending yesterday, UTC; or the last calendar month if asked.
- Amount basis: total before tax, 0.5% tolerance.
- Scheduled changes: tasks and notes (or none).

Scheduled runs never ask. If project or deal ID key (a name or none) is missing, stop and say so in one line.

Run the Datapipe won deals vs invoices check. Settings: project; Pipedrive; Stripe; deal ID key or none; billing window days; lookback 30 days or last calendar month; amount basis before tax or with tax; scheduled changes.

## Steps
1. Pipedrive and Stripe are both required. If one is missing, stop with the add link, propose nothing. Never call a deal uninvoiced without reading Stripe.
2. Read `pipedrive`. Current records: no date filter; reads fail above 20,000.
   - `deals_v2` and `archived_deals`, status `won`: `id, title, owner_id, person_id, org_name, value` (currency units), `currency, won_time` (UTC), `is_deleted`. Count each ID once, drop deleted, keep `won_time` in the lookback.
   - `persons`: `id, name, emails` (JSON list; use every address), `is_deleted`.
   - `activities`: `deal_id, subject, done, due_date, is_deleted`.
   Empty can mean the user can't see the records; say so.
3. Read `stripe` / `invoice` created from 30 days before the lookback to today, UTC: `id, number, customer, customer_email, created, status, currency, total, total_excluding_tax` (if empty use `total` and say so), `amount_remaining, due_date, billing_reason, metadata`. Amounts are in cents (JPY and similar are whole units); times are Unix seconds; currency codes are lowercase.
4. First run: find metadata keys whose value equals a won deal ID, compared as text. Take the one matching most deals, if at least 2; show three pairs and ask. Otherwise none.
5. Match each deal:
   1. Deal ID in the metadata key: certain.
   2. Otherwise customer email equals any of the person's addresses, trimmed and lowercased. Skip invoices created over 14 days before Won at and `subscription_cycle` renewals. Label "email only".
   Never match by company name. One invoice fitting several deals, or several not adding up to the value: Questions, not counted.
6. Group by matched invoices, ignoring voided ones and adding up instalments, in order:
   1. Currency differs. Never convert.
   2. Paid, within tolerance.
   3. Open, same amount.
   4. Amount differs, paid or open. Show the gap; never guess why.
   5. Draft only.
   6. Voided or uncollectible, no replacement.
   7. No invoice found. Without a person or email only the deal ID can match; say so.
   Groups 5-7 won within the billing window: "inside the billing window", no task. Value 0: listed apart, not flagged.
   An undone activity starting "Billing:" means no new task; show its due date. If done and still in 5-7: "task done, still not invoiced", no second task, raise it with the owner.
7. Propose:
   - `pipedrive.deal.activity` (deal ID), groups 5-7 outside the window: `type` `task`, `subject` "Billing: <what's missing> for <title>", `due_date` two working days after the run, `note` with Won at, value, owner ID and finding. It goes to the connected user, so name the owner.
   - `pipedrive.deal.note` (deal ID), groups 1 and 4: `content` with both amounts, difference and due date, asking the owner to check signed terms.
   - `stripe.metadata.update` (invoice ID), chat only, email-only matches finance confirms: `metadata_key` = deal ID key, `metadata_change` `set`, `metadata_value` = deal ID.

Creating, finalizing, voiding or sending invoices, discounts and deal values stay with finance and the owner. Say so.

## Output
Summary; group table with values, currencies never mixed; Needs an invoice (deal, owner ID, Won at, value, what's missing, days since); Amount or currency differs; Matched by email only (with the address); Inside the billing window, Task done, still not invoiced, Questions (if any); Changes; Data notes (windows, key, deals without person or email, failures).
If every won deal outside the window has a paid or open invoice within tolerance and nothing failed: one line with deals checked, all invoiced, and how many are inside it. First run: end with the settings line; suggest Mondays.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
