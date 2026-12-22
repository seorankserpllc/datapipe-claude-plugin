---
name: datapipe-won-deals-without-invoice
description: Match Pipedrive won deals to Stripe invoices through Datapipe by deal ID, then email; flag won deals with no payable invoice and propose owner tasks. Use to catch revenue leakage.
---

# Won deals without an invoice

Pipedrive marks a deal won the moment a rep moves it. Stripe only knows about the customer once someone creates and sends an invoice. When that handoff slips, the deal looks finished in the CRM and finance sees nothing to collect. This job compares every recently won deal with its Stripe invoices and sorts it into one group: paid, open, a draft nobody sent, voided with no replacement, no invoice at all, or an amount that doesn't match. Deals still inside the team's billing window are left alone, so the list only holds deals someone should act on this week.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes, and every step below depends on it. Field IDs and the date handling are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one company's deals apart from another's. |
| Pipedrive company, Stripe account | the only connection of each, or ask | The Stripe account must be the one finance bills from. |
| Deal ID key | detected on the first run (see step 3), or `none` | The invoice metadata key that holds the Pipedrive deal ID. The strongest match there is; without it every match is by email. |
| Billing window | 5 calendar days after Won at | Deals won more recently aren't late yet, so they get no task. |
| Lookback | deals won in the last 30 days, UTC; or the last calendar month when someone asks for "last month" | Long enough to catch a slipped handoff while the customer still remembers the deal. |
| Amount basis | invoice total before tax, 0.5% tolerance | Deal values are usually entered before tax; the tolerance absorbs rounding. |
| Changes on a scheduled run | tasks and notes on deals that need them | The deal ID on an invoice is set in chat runs, after finance confirms the match. |

**First run with someone in the chat:** confirm the project and accounts, detect the deal ID key and show the evidence, say how amounts will be compared, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project or the deal ID key (a key name, or `none`) is missing, stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources and dates

Call `list_sources`. Pipedrive and Stripe are both required. If either is missing, stop and give the add link: a deal can only be called "never invoiced" after Stripe has been read, and there's nothing to check without the deals. A stopped run proposes no tasks or notes. On a first run, still end with the settings line, filled in with what the person already told you.

Work out the dates in UTC: the lookback (30 days ending yesterday, or the last calendar month if that's the setting) and the invoice window, from 30 days before the lookback's first day to today (about 60 days, within one 120-day read). Invoices are sometimes created before the deal is marked won.

### 2. Read both sources

- Pipedrive deals inventory and archived deals (teams often archive deals after closing; count each deal ID once), filtered to status `won`: deal ID, title, owner ID, person ID, organization name, value, currency, Won at, deleted. Keep deals whose Won at falls in the lookback; drop deleted ones.
- Pipedrive people: person ID, name, email addresses. Every address on the person counts, not just the primary one.
- Pipedrive activities: deal ID, subject, done, due date. Used in step 5 so the same task isn't added twice.
- Stripe invoices created in the invoice window: ID, number, customer, customer email, created, status, currency, total, total before tax, amount remaining, due date, billing reason, metadata.

Stripe amounts are in the smallest currency unit (divide by 100, except zero-decimal currencies). Pipedrive values are in currency units. An empty result from Pipedrive can mean the connected user can't see those records; say so instead of calling deals missing.

### 3. Detect or apply the deal ID key

On the first run, look through the invoices' metadata for keys whose value equals a won deal's ID. Pick the key that matches the most deals only if it matches at least 2; show three matched pairs and ask the person to confirm. If no key matches, say so and use `none`: every match will be by email and labeled for confirmation.

### 4. Match each deal to its invoices

1. **Deal ID:** invoices whose metadata key equals the deal ID. These need no confirmation.
2. **Email:** otherwise, invoices whose customer email equals any of the person's addresses, after trimming spaces and lowering case. Leave out invoices created more than 14 days before Won at, and renewals (`billing_reason` `subscription_cycle`), because an existing customer's old invoices aren't this deal's. Label every match "email only".

Never match by company name: it's written differently in each tool. When one invoice could belong to several deals, or a deal matches several invoices that don't add up to its value, put them under "Questions" and don't count them.

### 5. Sort each deal into one group

Use the deal's matched invoices other than voided ones; add them up if there are several (instalments). In this order:

1. **Currency differs:** invoice currency isn't the deal's. Never convert.
2. **Paid:** paid, total within tolerance of the deal value.
3. **Open, same amount.**
4. **Amount differs:** paid or open, outside tolerance. Show the difference; never guess the reason (a discount, a missing line, a value that covers later billing).
5. **Draft only:** the customer hasn't received it.
6. **Voided or uncollectible, no replacement.**
7. **No invoice found.** Deals with no person or no email can only be matched by deal ID; say so next to them.

Deals in groups 5–7 won less than the billing window ago go to **inside the billing window** instead: no task. Deals with a value of 0 are listed separately, not flagged.

A deal that already has an undone activity whose subject starts with "Billing:" gets no new task; note its due date. If such a task is done and the deal is still in group 5–7, list it as **task done, still not invoiced** and don't add a second task: that's the one to raise with the owner directly.

### 6. Propose the follow-up

Follow the change steps in `references/datapipe-tools.md`; check `list_change_actions` for the exact fields.

- **Task** (`pipedrive.deal.activity`) on each deal in groups 5–7 outside the window: type `task`, subject "Billing: <what's missing> for <title>", due two working days after the run, and a note with Won at, value, owner ID and what the run found. Datapipe assigns it to the connected Pipedrive user, not the deal owner, so name the owner in the note.
- **Note** (`pipedrive.deal.note`) on each deal in groups 1 and 4: both amounts, the difference and the due date, asking the owner to compare it with the signed terms.
- **Deal ID on an invoice** (`stripe.metadata.update`): for email-only matches finance confirms, set the deal ID key to the deal ID. Chat runs only.

Creating, finalizing, voiding or sending invoices, agreeing discounts and correcting deal values stay with finance and the deal owner, even though some of those actions exist. Say so in the report.

## Output

```
**Won deals vs invoices, deals won <lookback>** (<project>)
<One or two sentences: how many won deals have no invoice the customer can pay, their value per currency, any amount gaps.>

| Group | Deals | Deal value |
(one row per group with deals; totals per currency, never mixed)

**Needs an invoice**: deal, owner ID, Won at, value, what's missing (no invoice / draft / voided), days since won
**Amount or currency differs**: deal, invoice number, both amounts, difference, due date
**Matched by email only**: deal, invoice, the address that matched
**Inside the billing window**, **Task done, still not invoiced**, **Questions** (only the lists that have rows)
**Changes**: proposed, waiting for approval, done, or recommended.
**Data notes**: lookback and invoice window (UTC), deal ID key, row counts, deals without a person or email, anything that failed.
```

If every won deal outside the billing window has a paid or open invoice within tolerance and nothing failed, reply with one line: deals checked, all invoiced, and how many are still inside the window.

On a first run, finish with the settings line:

```
Run the Datapipe won deals vs invoices check. Settings: project <name>; Pipedrive <company>; Stripe <account>; deal ID key <key or none>; billing window <days>; lookback <30 days | last calendar month>; amount basis <before tax | with tax>; scheduled changes <tasks and notes | none>.
```

Suggest running it every Monday: a deal won and never billed should reach finance within a week.

## Example

`references/example-report.md` shows a complete report on example data. Use it for tone and layout, never for numbers.
