# Fields for this job

Checked on 2026-12-03. Call `list_fields` at the start of each run anyway and follow what it returns.

The "Sample project" has neither Pipedrive nor Stripe, so no live read was possible. Field IDs below come from `list_fields` (Datapipe lists both without a connection); how they're read (paging, limits, date filters, units) was checked in the production read code, and Stripe's invoice fields against Stripe's API reference.

## Limits that apply to every read

- One `query_data` call covers at most 120 days (`start` to `end` inclusive). This job's 60-day invoice window fits in one call.
- Pipedrive deals, people and activities are **current inventories: dates don't filter them**. A read returns up to 20,000 records and fails with nothing returned above that. `filters` (for example status `won`) are applied after the read, so they shorten the answer but don't lift that limit.
- One Stripe read returns at most 20,000 records and one resource per call.

## Pipedrive (`pipedrive`)

`start` and `end` are still required; pass the lookback.

### Dataset `deals_v2` (non-archived deals) and `archived_deals`

Same fields with the `archived_deals.` prefix. Deleted deals aren't in the archived list.

| Field ID | Meaning |
|---|---|
| `deals_v2.id` | Deal ID, the number at the end of the deal's web address |
| `deals_v2.title` | Deal title |
| `deals_v2.owner_id` | Owner's Pipedrive user ID (a number, not a name) |
| `deals_v2.person_id` | Linked person; empty if none |
| `deals_v2.org_name` | Organization name |
| `deals_v2.value` | Deal value, in currency units |
| `deals_v2.currency` | Deal currency, three letters |
| `deals_v2.status` | `open`, `won`, `lost` |
| `deals_v2.won_time` | Won at, UTC timestamp; empty unless won |
| `deals_v2.is_deleted` | `true` for deleted deals |

```json
{"project": "<project>", "source": "pipedrive", "level": "deals_v2",
 "dimensions": ["deals_v2.id", "deals_v2.title", "deals_v2.owner_id", "deals_v2.person_id", "deals_v2.org_name", "deals_v2.currency", "deals_v2.status", "deals_v2.won_time", "deals_v2.is_deleted"],
 "metrics": ["deals_v2.value"],
 "filters": [{"field": "deals_v2.status", "operator": "eq", "value": "won"}],
 "start": "2026-11-02", "end": "2026-12-01"}
```

Keep deals whose `won_time` date (UTC) falls in the lookback.

### Dataset `persons`

| Field ID | Meaning |
|---|---|
| `persons.id` | Person ID |
| `persons.name` | Name |
| `persons.emails` | JSON text: a list such as `[{"value":"ops@kestreltours.example","primary":true,"label":"work"},{"value":"billing@kestreltours.example","primary":false,"label":"work"}]` |
| `persons.is_deleted` | `true` for deleted people |

```json
{"project": "<project>", "source": "pipedrive", "level": "persons",
 "dimensions": ["persons.id", "persons.name", "persons.emails", "persons.is_deleted"],
 "metrics": [], "start": "2026-11-02", "end": "2026-12-01"}
```

### Dataset `activities`

| Field ID | Meaning |
|---|---|
| `activities.deal_id` | Linked deal |
| `activities.subject` | Subject; this job's tasks start with "Billing:" |
| `activities.done` | Completed |
| `activities.due_date` | Due date |
| `activities.is_deleted` | Deleted |

## Stripe (`stripe`), dataset `invoice`

The read filters by **creation time in UTC days**, `start` 00:00:00 to `end` 23:59:59. Timestamps are Unix seconds. Amounts are integers in the smallest currency unit: divide by 100 (zero-decimal currencies such as JPY are whole units). Currency codes are lowercase; compare them with Pipedrive's in the same case. Drafts are included.

| Field ID | Meaning |
|---|---|
| `invoice.id` | `in_…`, the ID a metadata change needs |
| `invoice.number` | Invoice number; empty for drafts |
| `invoice.customer` | Customer ID |
| `invoice.customer_email` | Customer email; frozen once the invoice is finalized, so a later change to the customer isn't reflected |
| `invoice.created` | Created (Unix seconds) |
| `invoice.status` | `draft`, `open`, `paid`, `uncollectible`, `void` |
| `invoice.currency` | Currency |
| `invoice.total` | Total with tax |
| `invoice.total_excluding_tax` | Total before tax; empty on some older invoices, then use `invoice.total` and say so |
| `invoice.amount_remaining` | Still owed |
| `invoice.due_date` | Due date (Unix seconds); empty when charged automatically |
| `invoice.billing_reason` | `manual`, `subscription_create`, `subscription_cycle`, `quote_accept`… |
| `invoice.metadata` | JSON text, such as `{"pipedrive_deal_id":"9101"}` |

```json
{"project": "<project>", "source": "stripe", "level": "invoice",
 "dimensions": ["invoice.id", "invoice.number", "invoice.customer", "invoice.customer_email", "invoice.created", "invoice.status", "invoice.currency", "invoice.due_date", "invoice.billing_reason", "invoice.metadata"],
 "metrics": ["invoice.total", "invoice.total_excluding_tax", "invoice.amount_remaining"],
 "start": "2026-10-03", "end": "2026-12-01"}
```

Metadata values are text: compare `"9101"` with the deal ID as text, trimmed.

## Change actions (from the production code)

- `pipedrive.deal.activity`: record is the deal ID; fields `subject`, `type` (activity type key such as `task` or `call`), `due_date`, `note`. Assigned to the connected Pipedrive user; no attendees, so nobody gets an invitation.
- `pipedrive.deal.note`: record is the deal ID; field `content`. Written as the connected user; followers may see it.
- `stripe.metadata.update`: record `in_…`; fields `metadata_key`, `metadata_change` (`set` or `remove`), `metadata_value`. Other keys, the amount and the status stay as they are.

## Errors you may see

- A source that isn't in the project returns "This source has no usable live connection in this project." Check `list_sources`: not listed means not added (give `https://trydatapipe.com/app/connections?source=pipedrive` or `?source=stripe`), listed with `needs_reconnect` means reconnect.
- "Reconnect Pipedrive to grant …": the sign-in lacks a permission that dataset needs; say which dataset and skip only the steps that need it.
- "Pipedrive's request budget was reached": stop the Pipedrive reads, report it, and finish with what was read.
