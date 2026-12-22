---
name: datapipe-customer-health-score
description: Weekly customer health score for paying accounts from Stripe billing, PostHog usage and Zendesk tickets through Datapipe; keeps a score history and flags churn-risk band drops in HubSpot and Asana.
---

# Customer health score

Scores paying accounts weekly with fixed rules and shows the week one drops. Not a forecast.

## Settings
- Stripe, PostHog, Zendesk, HubSpot: the only one of each, or ask.
- Usage insight: ask, from `insights` (`id, name`). A saved weekly trend of one key event by company domain.
- Rules v1: billing 30, usage 40, support 30; Healthy 80+, Watch 50-79, At risk under 50. Any change starts a new version.
- Domain exceptions (billing to usage or support domain): none. Owner-confirmed, never inferred.
- History sheet: ask. HubSpot properties: ask for Health status and Health reason.
- Asana project and assignee per HubSpot owner: none.
- Scheduled changes: history rows, band changes, newly At risk tasks.

Scheduled runs never ask. If project or insight is missing, stop and say so in one line. No history sheet: no band moves, HubSpot or Asana changes. No HubSpot properties: no company updates.

Run the Datapipe customer health score. Settings: project; Stripe; PostHog insight ID; Zendesk; HubSpot; rules v1 (30/40/30; bands 80/50); domain exceptions; history sheet; HubSpot properties; Asana project.

## Steps
1. Stripe, PostHog and Zendesk are required. If one is missing or fails, score nobody: report the others, give the add link, propose nothing. Never substitute a source. Others are optional.
2. Read `stripe` / `invoice` for the last 120 UTC days: `customer, customer_name, customer_email, created, status, collection_method, due_date, currency, amount_due, amount_remaining, attempt_count`. Drop draft, void, nothing due. Account = lowercased email domain on the customer's latest invoice, exceptions applied; a shared domain is one account. Free mailboxes (gmail, googlemail, outlook, hotmail, yahoo, icloud, proton.me): Not scored. Amounts are in cents; never add currencies. Note that older yearly bills are absent.
3. Read `posthog` / `trend_buckets` with `insightId`: `insight_id, last_refresh, bucket, breakdown_value, value`. If `last_refresh` is over 8 days old, stop scoring and ask for a refresh in PostHog. Parse the breakdown JSON, lowercase, strip the www prefix. Drop the unfinished week; use the last 8 complete weeks. Exactly 25 values: probably cut off; say so, suggest one insight per segment. No usage row: Not scored, never zero.
4. Read `zendesk` / `users` (`id, email, role`) and `tickets_expanded` (`requester_id, status, priority, created_at`). Join requester to user; count `end-user` tickets only, by email domain.
5. Score with evidence: fine = full points, watch = half, risk = 0.
   - Billing: risk if any invoice is `uncollectible`, or open with 2+ attempts. Watch if any other open invoice has money remaining, except `send_invoice` not yet due. Created today with 0 attempts isn't a failed payment.
   - Usage, last 4 weeks against the 4 before: risk if down 50%+, last 2 weeks both zero, or both periods zero. Watch if down 25-50%. None before and some now is fine.
   - Support: risk if 5+ tickets created in 30 days or any open urgent. Watch if 3-4, or any unsolved (new, open, pending, hold) over 7 days.
6. Compare with the account's latest history row 6-8 days old, same rules version: Dropped a band; Newly At risk (new accounts too); Falling (same band, 15+ points lower); Recovered (up a band). Only weights changed: rescore last week from stored levels, say so. Thresholds changed: don't compare. No row: new, no move.
7. Read `hubspot` / `companies`: `id, domain, hubspot_owner_id`. Match domain exactly (strip protocol, www, path; lowercase). Similar domains are never one company. List accounts without one.
8. Propose:
   - `google-sheets.row.append`: week ending, domain, account, score, band, three levels (ok, watch, risk), rules version; include Not scored accounts.
   - `hubspot.company.fields` (company ID): status if the band changed or no history row; reason (score, date, evidence) on Watch and At risk.
   - `asana.task.create` (record `new`): `name`, `notes` with evidence, `due_on` in 3 working days, `assignee` (Asana user ID); newly At risk only.

Payments, subscriptions, refunds, credits stay with finance; calls, offers, replies, new companies with the team. A failed payment with steady usage is a billing task, not churn.

## Output
Summary (call first); band table with last invoice total per currency; Needs attention (scores, move, evidence); Not scored (why); No HubSpot company; Changes; Data notes (dates, insight refresh, rules version, failures).
If nothing dropped, is newly At risk, falling or failed: one line, count per band. First run: end with the settings line; suggest Mondays.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
