# Fields for this job

Checked on 2026-12-03. The dataset and field IDs below come from `list_fields` on Datapipe. Neither Pipedrive nor Google Sheets is in the Sample project, so no rows could be read there: the read behavior (time zones, units, limits), the tab and column IDs and the change actions were checked in Datapipe's production code and are marked "from code". Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## Google Sheets (`google-sheets`), the quota tab

On a connected spreadsheet, `list_fields` lists each tab as a dataset `sheet:<sheetId>` and each column as a field `sheet:<sheetId>:<column index>`, named after its row-1 header (from code). Read one tab per call. Row 1 is the header and isn't returned as data. Numbers come back unformatted (`90000`, not `$90,000`; a cell formatted as 300% comes back as `3`), and a date cell comes back as text in the cell's own date format, such as `10/1/2026` or `2026-10-01` (from code: reads ask Google for unformatted numbers but formatted dates, `dateTimeRenderOption=FORMATTED_STRING`). Read dates as written and say which format you assumed if day and month could be swapped. A date column formatted as a plain number comes back as a Google Sheets serial day (days since 1899-12-30, so `46296` is 2026-10-01): convert it. `list_fields` may show the quarter columns as metrics; where a field sits in the call doesn't change the read. A quota typed as text, such as "$90,000", comes back as that text: strip the currency sign and thousands separators, and report the row if what's left isn't a number.

Expected columns (the example tab on the use case page uses these headers; map yours on the first run):

| Column | Meaning |
|---|---|
| `owner_id` | The rep's Pipedrive user ID, the match key |
| `rep_name` | Display name only; never used for matching |
| `quarter_start`, `quarter_end` | The quarter, as dates |
| `quota` | Quota for the quarter, in the row's currency |
| `currency` | Three-letter code, such as `USD` |
| `coverage_target` | Target ratio, such as `3`; also accept `3x` or `300%` |

```json
{"project": "<project>", "source": "google-sheets", "level": "sheet:<sheetId>",
 "dimensions": ["sheet:<sheetId>:0", "sheet:<sheetId>:1", "sheet:<sheetId>:2", "sheet:<sheetId>:3",
                "sheet:<sheetId>:4", "sheet:<sheetId>:5", "sheet:<sheetId>:6"],
 "metrics": [],
 "start": "2026-11-30", "end": "2026-11-30"}
```

The dates don't filter a sheet; pass today. If the project has several Google Sheets connections (one per spreadsheet), pass the `connectionId` of the one with the quota tab.

## Pipedrive (`pipedrive`)

Current CRM records, not filtered by the dates (pass today anyway). The connected user's visibility settings and permissions apply, so a rep's deals that user can't see are missing from the read; mention it if a rep's numbers look far too low. Datapipe reads up to 20,000 rows per dataset and returns an error rather than a partial list above that (from code). Amounts keep each deal's currency.

### Datasets `deals_v2` and `archived_deals`

Same fields in both, with the dataset's prefix. `deals_v2` holds non-archived deals; `archived_deals` holds archived ones only. Count each deal ID once.

| Field ID | Meaning |
|---|---|
| `deals_v2.id` | Deal ID; the record for every deal change |
| `deals_v2.title` | Deal title |
| `deals_v2.owner_id` | Owner ID, matched to `owner_id` in the tab |
| `deals_v2.pipeline_id`, `deals_v2.stage_id` | Pipeline and stage |
| `deals_v2.value` | Deal value, in the deal's currency |
| `deals_v2.currency` | Currency |
| `deals_v2.status` | `open`, `won` or `lost` |
| `deals_v2.probability` | The deal's own win probability in percentage points (0–100); empty when not set |
| `deals_v2.expected_close_date` | Expected close date, a plain `YYYY-MM-DD` date |
| `deals_v2.won_time` | Won at, a UTC timestamp; its UTC date decides the quarter |

```json
{"project": "<project>", "source": "pipedrive", "level": "deals_v2",
 "dimensions": ["deals_v2.id", "deals_v2.title", "deals_v2.owner_id", "deals_v2.pipeline_id", "deals_v2.stage_id",
                "deals_v2.currency", "deals_v2.status", "deals_v2.expected_close_date", "deals_v2.won_time"],
 "metrics": ["deals_v2.value", "deals_v2.probability"],
 "start": "2026-11-30", "end": "2026-11-30"}
```

Run the same call with `level` `archived_deals` and the `archived_deals.` prefix. Every field in one call must come from the same dataset, or the read fails with "Choose fields from one Pipedrive dataset." Read all deals and sort them yourself; `filters` only narrow the rows after Datapipe has read them, so they don't make a large account faster.

### Datasets `stages` and `pipelines`

| Field ID | Meaning |
|---|---|
| `stages.id`, `stages.name`, `stages.pipeline_id` | Stage |
| `stages.deal_probability` | Stage probability in percentage points |
| `pipelines.id`, `pipelines.name` | Pipeline |
| `pipelines.is_deal_probability_enabled` | `true` or `false` as text; when `false`, leave that pipeline out of the weighted forecast |

Pipedrive's help center: a deal's own probability overrides its stage's probability, and weighted value is the value × probability ÷ 100; with neither set, the weighted value is the deal value.

Pipedrive goals and user names aren't read here, so names come from the tab's `rep_name`, and owner IDs on deals that aren't in the tab are shown as "Owner <ID>".

## Change actions (from code; confirm with `list_change_actions`)

| Action | Record | What it sets |
|---|---|---|
| `pipedrive.deal.note` | Deal ID | `content`: a note written as the connected Pipedrive user. The deal itself doesn't change. |
| `pipedrive.deal.fields` | Deal ID | The deal fields the owner allowed, such as `expected_close_date`. Datapipe reads the deal again just before the change, so a rep's edit in the meantime isn't overwritten. |
| `pipedrive.deal.status` | Deal ID | `status` (`won`, `lost` or `open`) and `lost_reason` when marking lost. Changes win rates and revenue figures in Pipedrive; stage, value and owner stay. |
| `google-sheets.row.append` | `new` | One row after the table that starts in row 1, with the columns the owner allowed. Formulas are never written. |

## Errors you may see

- "This source has no usable live connection in this project": the source isn't added or needs reconnecting. Use `list_sources` to tell "not added" (give `https://trydatapipe.com/app/connections?source=pipedrive` or `…?source=google-sheets`) from `needs_reconnect`.
- "This spreadsheet tab no longer exists. Refresh its column list.": the tab was deleted or renamed in a way that changed its ID; call `list_fields` again.
- "Choose columns from one spreadsheet tab per report.": the read mixed columns from two tabs.
