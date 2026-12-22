# Fields for this job

None of this job's data sources (Stripe, PostHog, Zendesk, HubSpot, Google Sheets, Asana) is in the Sample project, so every field below was checked only from the production code on 2026-12-03: `catalogs/fields/stripe.json` and `lib/connect/live.ts` (Stripe), `lib/posthog-datasets.ts` (PostHog), `lib/zendesk-datasets.ts` and `lib/support-datasets.ts` (Zendesk), `lib/hubspot-datasets.ts` (HubSpot), and the write modules for HubSpot, Asana and Google Sheets. Call `list_fields` at the start of each run and follow what it returns; if an ID below differs, use the new one and mention it in the data notes.

## Stripe (`stripe`), dataset `invoice`

Invoices created in the date range (Stripe's `created`, UTC).

| Field ID | Meaning |
|---|---|
| `invoice.id`, `invoice.number` | Invoice ID and number |
| `invoice.customer`, `invoice.customer_name` | Customer ID (`cus_…`) and name |
| `invoice.customer_email` | Billing email, frozen when the invoice is finalized. Take the domain from the latest invoice. |
| `invoice.created` | Unix seconds |
| `invoice.status` | `draft`, `open`, `paid`, `uncollectible`, `void` |
| `invoice.billing_reason` | `subscription_cycle`, `subscription_create`, `manual`… |
| `invoice.collection_method` | `charge_automatically` or `send_invoice` |
| `invoice.due_date` | Unix seconds; empty for invoices charged automatically |
| `invoice.currency` | Lowercase, such as `usd` |
| `invoice.amount_due`, `invoice.amount_remaining` | Smallest currency unit (cents for USD) |
| `invoice.attempt_count` | Attempts under the retry schedule: the first attempt plus automatic retries |
| `invoice.next_payment_attempt` | Unix seconds; empty for invoices sent to pay by email |

```json
{"project": "<project>", "source": "stripe", "level": "invoice",
 "dimensions": ["invoice.id", "invoice.number", "invoice.customer", "invoice.customer_name", "invoice.customer_email", "invoice.created", "invoice.status", "invoice.billing_reason", "invoice.collection_method", "invoice.due_date", "invoice.currency", "invoice.next_payment_attempt"],
 "metrics": ["invoice.amount_due", "invoice.amount_remaining", "invoice.attempt_count"],
 "start": "2026-08-07", "end": "2026-12-04"}
```

Stripe doesn't attempt an invoice until about an hour after it's created, so an invoice created today that's open with 0 attempts isn't a failed payment. An account billed yearly before the 120-day window isn't on the list; say so in the data notes when the team mentions annual plans.

## PostHog (`posthog`)

### `insights` (Saved insight inventory)

`insights.id`, `insights.name`, `insights.last_refresh`, `insights.deleted`. Use it on the first run to list saved insights and find the weekly trend.

### `trend_buckets` (Saved trend buckets), needs `insightId`

The insight's last saved result; Datapipe doesn't recalculate it, so check `last_refresh`. Saved dates apply, not `start` and `end` (still pass them).

| Field ID | Meaning |
|---|---|
| `trend_buckets.insight_id` | Include it with the `insightId` input |
| `trend_buckets.name` | Insight name |
| `trend_buckets.last_refresh` | Cached result refreshed at |
| `trend_buckets.project_timezone` | The PostHog project's time zone; weeks follow it |
| `trend_buckets.series_label`, `trend_buckets.math` | Series and count calculation; expect one series with a total count |
| `trend_buckets.bucket` | Start of the week |
| `trend_buckets.breakdown_value` | JSON text, such as `"acme.com"` or `["acme.com"]`; parse it |
| `trend_buckets.value` | Count for that week and domain |

```json
{"project": "<project>", "source": "posthog", "level": "trend_buckets", "insightId": "482913",
 "dimensions": ["trend_buckets.insight_id", "trend_buckets.name", "trend_buckets.last_refresh", "trend_buckets.project_timezone", "trend_buckets.series_label", "trend_buckets.math", "trend_buckets.bucket", "trend_buckets.breakdown_value"],
 "metrics": ["trend_buckets.value"],
 "start": "2026-10-05", "end": "2026-12-04"}
```

Only count-based trends are supported; formulas, cumulative or comparison views aren't. PostHog loads the first 25 breakdown values of an insight. Any property holding the account's domain works as the breakdown; group analytics isn't required.

## Zendesk (`zendesk`)

Both datasets are current records; report dates don't filter them. Archived tickets aren't included.

- `users`: `users.id`, `users.email`, `users.role` (`end-user`, `agent`, `admin`).
- `tickets_expanded`: `tickets_expanded.id`, `tickets_expanded.subject`, `tickets_expanded.status` (`new`, `open`, `pending`, `hold`, `solved`, `closed`), `tickets_expanded.priority` (`urgent`, `high`, `normal`, `low` or empty), `tickets_expanded.requester_id` (joins to `users.id`), `tickets_expanded.created_at`.

A customer who writes from a personal address isn't counted for the company; mention it if a known account shows no tickets at all.

## HubSpot (`hubspot`), dataset `companies`

Current companies: `companies.id` (record ID for changes), `companies.name`, `companies.domain` (may hold a full URL; normalize it), `companies.hubspot_owner_id`, `companies.hubspot_owner_name`.

## Google Sheets (`google-sheets`), the history sheet

Each tab is a dataset `sheet:<sheet ID>` with columns `sheet:<sheet ID>:<position>` named by the row 1 header. Numbers come back as numbers, dates as the text the sheet shows. Expected columns: week ending, domain, account, score, band, billing, usage, support, rules version. Storing the three levels (`ok`, `watch`, `risk`) lets a later run rescore a week if only the weights change.

## Changes (checked in the production code)

- `hubspot.company.fields`: sets company properties the owner picked on the Changes page; record is the company ID. `list_change_actions` names the allowed properties (for example `health_status`, `health_reason`). A dropdown accepts only its options.
- `asana.task.create`: record `new`; fields include `name`, `notes`, `due_on` and `assignee` (a numeric Asana user ID, or empty).
- `google-sheets.row.append`: one history row; column A needs a text header. Never write formulas.

## Errors you may see

- "This source has no usable live connection in this project": check `list_sources` and give the add link, such as `https://trydatapipe.com/app/connections?source=stripe` (or `posthog`, `zendesk`, `hubspot`).
- PostHog legacy reports: "PostHog no longer supports /query for third-party connectors" means the setting points at an old report; choose the saved insight instead.
