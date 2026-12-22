# Fields for this job

Checked on 2026-12-03. Call `list_fields` at the start of each run anyway and follow what it returns.

The "Sample project" has neither Stripe nor Google Sheets, so no live read was possible. Stripe field IDs below come from `list_fields` (Datapipe lists them without a connection); how they're read (date filter, units, limits) was checked in the production read code. The Google Sheets layout was checked from the production code only.

## Limits that apply to every read

- One `query_data` call covers at most 120 days (`start` to `end` inclusive). For older invoices, make a second call for the 120 days before.
- One Stripe read returns at most 20,000 records. Past that it fails with "Narrow the report dates" and returns nothing, so split the window.
- One Stripe resource per read: invoice fields and payout fields need separate calls.

## Stripe (`stripe`)

Each read filters by the object's **creation time in UTC days**, `start` 00:00:00 to `end` 23:59:59. Timestamps come back as Unix seconds; convert them to UTC dates. Amounts are integers in the smallest currency unit: divide by 100, except zero-decimal currencies (`bif`, `clp`, `djf`, `gnf`, `jpy`, `kmf`, `krw`, `mga`, `pyg`, `rwf`, `ugx`, `vnd`, `vuv`, `xaf`, `xof`, `xpf`: use as is) and three-decimal ones (`bhd`, `jod`, `kwd`, `omr`, `tnd`: divide by 1,000). Currency codes are lowercase.

### Dataset `invoice`

| Field ID | Meaning |
|---|---|
| `invoice.id` | `in_…`, the ID a metadata change needs |
| `invoice.number` | Invoice number; empty for drafts |
| `invoice.customer_name` | Customer name, frozen when the invoice was finalized |
| `invoice.created` | Created (Unix seconds) |
| `invoice.status` | `draft`, `open`, `paid`, `uncollectible`, `void` |
| `invoice.currency` | Currency |
| `invoice.amount_remaining` | Still owed (smallest unit) |
| `invoice.due_date` | Due date (Unix seconds); empty for invoices charged automatically |
| `invoice.collection_method` | `send_invoice` or `charge_automatically` |
| `invoice.attempt_count` | Payment attempts; above 0 on an open invoice means at least one failed |
| `invoice.next_payment_attempt` | Next automatic attempt (Unix seconds); empty for sent invoices |
| `invoice.metadata` | JSON text, to see an existing `cash_forecast` value |

```json
{"project": "<project>", "source": "stripe", "level": "invoice",
 "dimensions": ["invoice.id", "invoice.number", "invoice.customer_name", "invoice.created", "invoice.status", "invoice.currency", "invoice.due_date", "invoice.collection_method", "invoice.next_payment_attempt", "invoice.metadata"],
 "metrics": ["invoice.amount_remaining", "invoice.attempt_count"],
 "start": "2026-08-06", "end": "2026-12-03"}
```

### Dataset `payout`

Payouts are selected by **creation** date, not arrival date, so start the window early enough to catch payouts created before the balance date that arrive after it.

| Field ID | Meaning |
|---|---|
| `payout.id` | `po_…` |
| `payout.amount` | Amount (smallest unit) |
| `payout.currency` | Currency |
| `payout.status` | `pending`, `in_transit`, `paid`, `failed`, `canceled` |
| `payout.created` | Created (Unix seconds) |
| `payout.arrival_date` | Expected arrival in the bank (Unix seconds, midnight UTC of that day) |

```json
{"project": "<project>", "source": "stripe", "level": "payout",
 "dimensions": ["payout.id", "payout.currency", "payout.status", "payout.created", "payout.arrival_date"],
 "metrics": ["payout.amount"],
 "start": "2026-11-19", "end": "2026-12-03"}
```

Stripe's docs note that some payouts that fail first show as `paid` and change to `failed` within a few business days. A payout that flips between runs is worth one line in the report.

## Google Sheets (`google-sheets`)

`list_fields` shows each tab as a dataset `sheet:<sheetId>` and each column as `sheet:<sheetId>:<column index>`, named after its header with the column letter, for example `amount (D)`. Read the plan tab with all its columns:

```json
{"project": "<project>", "source": "google-sheets", "level": "sheet:0",
 "dimensions": ["sheet:0:0", "sheet:0:1", "sheet:0:2", "sheet:0:4", "sheet:0:5"],
 "metrics": ["sheet:0:3"],
 "start": "2026-12-03", "end": "2026-12-03"}
```

Quirks from the read code:

- Column reads drop blank rows, so a row's position in the result is not its Sheet row number when the tab has blank rows. Before proposing a cell change, read the spreadsheet once with the `values` field (dataset `account`, one result per tab, every row including blank ones) and count from row 1, then match the row by its date, label and amount.
- Column reads (`sheet:<sheetId>:<column>`) return numbers unformatted and dates as text in the cell's own date format (from code: `valueRenderOption=UNFORMATTED_VALUE&dateTimeRenderOption=FORMATTED_STRING`). Read dates as written (`2026-12-01`, `12/1/2026`) and say which format you assumed if day and month could be swapped. A date column formatted as a plain number comes back as a Google Sheets serial day (days since 1899-12-30, so `46357` is 2026-12-01): convert it. `list_fields` may show a date column as a metric. The `values` field (dataset `account`) returns every cell as the text the Sheet shows, dates included.
- Dates don't filter Sheets reads, but `start` and `end` are required: pass today.

### Expected plan layout

One row per line, headers in row 1. This is the layout the use case page describes; map other headers on the first run and write the mapping after the tab name in the settings line, for example `cash plan tab Cash plan (type=Kind, amount=USD)`.

| line_type | date | label | amount | currency | can_move |
|---|---|---|---|---|---|
| `opening_balance` | balance date | Bank balance | balance | plan currency | |
| `minimum_buffer` | | Minimum cash buffer | buffer | plan currency | |
| `payout_lag_days` | | Days from customer payment to bank | days | | |
| `outgoing` | payment date | what it is | amount | currency | `yes` or `no` |

A plan with several `opening_balance` rows: use the one with the latest date and say so.

## Change actions (from the production code)

- `google-sheets.row.cells`: record is the row number Google Sheets shows (2 or higher). Changes only the columns the owner allows; refuses cells holding formulas, protected or merged cells. Datapipe reads the row again just before the change.
- `google-sheets.row.append`: record `new`; adds a row after the last row of the table starting in row 1. Formulas are never written.
- `stripe.metadata.update`: record `in_…`; fields `metadata_key`, `metadata_change` (`set` or `remove`), `metadata_value`. Other keys, amounts and statuses stay as they are. Apps that read metadata may react.

## Errors you may see

- A source that isn't in the project returns "This source has no usable live connection in this project." Check `list_sources` to tell "not added" (not listed: give `https://trydatapipe.com/app/connections?source=stripe` or `?source=google-sheets`) from "needs reconnecting".
- "Choose fields from one Stripe resource per report": split invoice and payout fields into separate calls.
