# Fields for this job

Checked against Datapipe on 2026-12-03. LinkedIn Ads was read live on the Sample project. Salesforce and Google Sheets aren't in the Sample project; their datasets, inputs and change actions were checked in the production code only (`lib/salesforce-datasets.ts`, `lib/connect/salesforce-reports.ts`, `lib/write-actions.ts`). Call `list_fields` at the start of each run anyway and follow what it returns.

## LinkedIn Ads (`linkedin`), dataset `campaign_daily`

One row per campaign and UTC day with delivery; days without delivery are left out.

| Field ID | Meaning |
|---|---|
| `campaign_daily.date` | Day, UTC (`YYYY-MM-DD`) |
| `campaign_daily.campaign_id` | Numeric campaign ID, such as `284117903` |
| `campaign_daily.campaign_name` | Campaign name |
| `campaign_daily.campaign_group_name` | Campaign group |
| `campaign_daily.objective` | `LEAD_GENERATION`, `WEBSITE_CONVERSION`, `VIDEO_VIEWS`, `BRAND_AWARENESS`, `ENGAGEMENT`, `WEBSITE_VISIT`… |
| `campaign_daily.currency` | Account currency |
| `campaign_daily.spend` | Spend in account currency units (not cents) |
| `campaign_daily.spend_usd` | Spend converted to USD by LinkedIn; use only when Salesforce is in USD and the account isn't, and say so |
| `campaign_daily.clicks`, `campaign_daily.impressions` | Counts |
| `campaign_daily.leads` | Lead form leads (LinkedIn's own forms) |
| `campaign_daily.conversions` | Website conversions, with the attribution set in Campaign Manager |
| `campaign_daily.lead_form_opens`, `campaign_daily.video_views` | Context for the finding |

Leaving out `campaign_daily.date` returns one row per campaign and day anyway, so always add the days up yourself. `filters` are rejected for LinkedIn datasets ("These filters are supported on native analytics, commerce, CRM, email, WordPress and Search Console datasets."), so read every campaign and pick the ones you need afterwards. LinkedIn's docs say performance metrics are near real time, and that daily figures added up can differ slightly from a whole-period total; mention it only if a total looks off by a few units.

```json
{"project": "<project>", "source": "linkedin", "level": "campaign_daily",
 "dimensions": ["campaign_daily.date", "campaign_daily.campaign_id"],
 "metrics": ["campaign_daily.spend", "campaign_daily.clicks", "campaign_daily.leads", "campaign_daily.conversions"],
 "start": "2026-09-04", "end": "2026-10-03"}
```

90 days of daily rows for a few campaigns is a large answer (the Sample project's 4 campaigns gave 321 rows, about 130,000 characters with seven metrics). Take campaign names, objectives and currency from the `campaigns` dataset instead of repeating them on every daily row, request only the fields above, and split the window into three 30-day reads (as in the example, then Oct 4–Nov 2 and Nov 3–Dec 2).

What the Sample project returned for Sep 4–Dec 2, 2026 (Sample data, ad account "Northwind Outfitters", USD):

| Campaign ID | Campaign | Objective | Days with delivery | Spend | Lead form leads | Website conversions |
|---|---|---|---|---|---|---|
| 284117903 | Demo requests - Marketing directors | LEAD_GENERATION | 90 | $20,789.21 | 276 | 0 |
| 284117926 | Webinar sign-ups - Ops leaders | LEAD_GENERATION | 90 | $9,223.37 | 128 | 32 |
| 284117948 | Retarget site visitors | LEAD_GENERATION | 90 | $6,598.07 | 127 | 39 |
| 284117961 | Brand video - Outdoor retail buyers | VIDEO_VIEWS | 51 | $2,170.59 | 0 | 0 |

## LinkedIn Ads, dataset `campaigns`

Current campaigns, not filtered by dates (pass the window anyway): `campaigns.id`, `campaigns.name`, `campaigns.status` (`ACTIVE`, `PAUSED`…), `campaigns.objective`, `campaigns.campaign_group_name`, `campaigns.cost_type` (`CPM`, `CPC`, `CPV`). Pass `metrics: []`. In the Sample project the video campaign is `PAUSED`.

## Salesforce (`salesforce`), checked in code only

All Salesforce datasets return current records and ignore report dates (pass the window anyway). Record sharing and field permissions apply. Amounts are whole currency units in the record's or organization's currency and are never converted. `CreatedDate` keeps Salesforce's offset, which the API returns as UTC (`2026-09-03T15:20:00.000+0000`).

### `campaign_results` (Campaign)

`campaign_results.Id` (starts with `701`), `campaign_results.Name`, `campaign_results.Type`, `campaign_results.Status`, `campaign_results.IsActive`, `campaign_results.StartDate`, `campaign_results.EndDate`. It also has Salesforce's all-time roll-ups (`NumberOfLeads`, `NumberOfContacts`, `NumberOfOpportunities`, `AmountAllOpportunities`); they aren't limited to the window, so use them only as the fallback below. Reading campaigns needs the Marketing User setting or campaign read access in Salesforce.

### `object_records` for CampaignMember

Inputs `objectName` and `fieldNames`; include all six dimensions. Each row's `values` is a JSON string of the requested fields.

```json
{"project": "<project>", "source": "salesforce", "level": "object_records",
 "objectName": "CampaignMember", "fieldNames": "CampaignId,LeadId,ContactId,Status,HasResponded,CreatedDate",
 "dimensions": ["object_records.object_name", "object_records.field_names", "object_records.Id",
   "object_records.values", "object_records.field_types", "object_records.currency"],
 "start": "2026-09-03", "end": "2026-12-01"}
```

The read returns every member of every campaign (no date filter at Salesforce), 2,000 records a page, and fails rather than returning a partial list above 100 pages or about 32 MB. If it fails that way, use `campaign_results` NumberOfLeads + NumberOfContacts for campaigns that started inside the window, label those member counts "all-time, from Salesforce's campaign totals", and skip the 30-day lag count for them.

### `opportunity_details` (Opportunity)

| Field ID | Meaning |
|---|---|
| `opportunity_details.Id` | Opportunity ID (`006…`) |
| `opportunity_details.CreatedDate` | Created at, with offset |
| `opportunity_details.Name`, `opportunity_details.StageName` | Name, current stage |
| `opportunity_details.LeadSource` | Lead source |
| `opportunity_details.IsClosed`, `opportunity_details.IsWon` | Closed and Won flags; open = not closed, lost = closed and not won |
| `opportunity_details.Amount` | Amount in currency units; can be empty |
| `opportunity_details.currency` | Record or organization currency |
| `opportunity_details.CampaignId` | Primary campaign ID (Primary Campaign Source); empty when not set |

```json
{"project": "<project>", "source": "salesforce", "level": "opportunity_details",
 "dimensions": ["opportunity_details.Id", "opportunity_details.CreatedDate", "opportunity_details.Name",
   "opportunity_details.StageName", "opportunity_details.LeadSource", "opportunity_details.IsClosed",
   "opportunity_details.IsWon", "opportunity_details.currency", "opportunity_details.CampaignId"],
 "metrics": ["opportunity_details.Amount"],
 "start": "2026-09-03", "end": "2026-12-01"}
```

### `tasks_activity` (Task), for open tasks from earlier runs

`tasks_activity.Subject`, `tasks_activity.WhatId` (the opportunity), `tasks_activity.IsClosed`, `tasks_activity.ActivityDate`.

### Change actions (from `lib/write-actions.ts`)

- `salesforce.record.task`: fields `Subject` (up to 255 characters), `Description`, `ActivityDate` (due date). The record must be a contact (`003`), lead (`00Q`), account (`001`), opportunity (`006`) or case (`500`). The task is owned by the connected Salesforce user; Datapipe sends no email.
- `salesforce.record.owner`: field `OwnerId` (a `005…` user with a full Salesforce license). The record can be a contact, account, opportunity, lead, case or task. Assignment rules don't run, and the new owner may get Salesforce notifications.

## LinkedIn Ads changes

`list_change_actions` on the Sample project lists LinkedIn Ads as "Read-only: Datapipe has no change actions for this data source." Budgets, targeting and pausing are changed in Campaign Manager.

## Google Sheets (`google-sheets`), optional

The log tab. Use `list_fields` for its columns and `list_change_actions` for `google-sheets.row.append`. Never write formulas.

## Errors you may see

- A source that isn't in the project: "This source has no usable live connection in this project." Check `list_sources` to tell "not added" (give `https://trydatapipe.com/app/connections?source=salesforce`) from "needs reconnecting".
