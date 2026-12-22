# Fields for this job

Google Ads, Meta Ads, LinkedIn Ads and GA4 checked against Datapipe on 2026-12-03 (Sample project). HubSpot and Google Sheets checked only from the production code and field catalogs, because the Sample project has neither data source. Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed or a field below is missing, use what `list_fields` shows and mention it in the data notes.

## Google Ads (`google-ads`), dataset `campaigns`

One row per campaign for the whole period, in the account's time zone (Datapipe doesn't return it).

| Field ID | Meaning |
|---|---|
| `campaigns.campaign` | Campaign |
| `campaigns.currency` | Account currency |
| `campaigns.cost` | Cost, in currency units |
| `campaigns.conversions` | Conversions the account counts; can be fractional |

```json
{"project": "<project>", "source": "google-ads", "level": "campaigns",
 "dimensions": ["campaigns.campaign", "campaigns.currency"],
 "metrics": ["campaigns.cost", "campaigns.conversions"],
 "start": "2026-10-01", "end": "2026-10-31"}
```

## Meta Ads (`meta-ads` or `facebook-ads`), dataset `campaign`

| Field ID | Meaning |
|---|---|
| `date` | Day, in the ad account's time zone |
| `campaign_name` | Campaign |
| `account_currency` | Currency |
| `spend` | Spend |
| `leads` | Leads Meta attributes (lead form and website) |

```json
{"project": "<project>", "source": "meta-ads", "level": "campaign",
 "dimensions": ["date", "campaign_name", "account_currency"], "metrics": ["spend", "leads"],
 "start": "2026-10-01", "end": "2026-10-31"}
```

One row per campaign per day; add them up.

## LinkedIn Ads (`linkedin`), dataset `campaign_daily`

| Field ID | Meaning |
|---|---|
| `campaign_daily.date` | Day, UTC |
| `campaign_daily.campaign_name` | Campaign |
| `campaign_daily.currency` | Account currency |
| `campaign_daily.spend` | Spend in the account currency (`campaign_daily.spend_usd` is USD) |
| `campaign_daily.leads` | Lead form leads |
| `campaign_daily.conversions` | Website conversions |

```json
{"project": "<project>", "source": "linkedin", "level": "campaign_daily",
 "dimensions": ["campaign_daily.date", "campaign_daily.campaign_name", "campaign_daily.currency"],
 "metrics": ["campaign_daily.spend", "campaign_daily.leads", "campaign_daily.conversions"],
 "start": "2026-10-01", "end": "2026-10-31"}
```

Days with no spend have no row.

## Microsoft Ads (`microsoft-ads`), dataset `campaign` (optional)

Only needed when the project lists Microsoft Ads, because HubSpot's Paid search then covers both search platforms. `list_fields` lists `CampaignName`, `Spend`, `Conversions`, `TimePeriod` and `AccountName`.

```json
{"project": "<project>", "source": "microsoft-ads", "level": "campaign",
 "dimensions": ["CampaignName"], "metrics": ["Spend", "Conversions"],
 "start": "2026-10-01", "end": "2026-10-31"}
```

On the Sample project on 2026-12-03 this read failed with "Choose a supported dataset from list_fields." (with and without `level`), so Microsoft Ads spend couldn't be read there; follow the fallback in SKILL.md step 2.

## GA4 (`ga4`), dataset `property`

Days follow the property time zone (a setting Datapipe doesn't return). Up to 1,000 rows per read.

```json
{"project": "<project>", "source": "ga4", "level": "property",
 "dimensions": ["sessionSourceMedium", "eventName"], "metrics": ["eventCount"],
 "filters": [{"field": "eventName", "operator": "eq", "value": "generate_lead"}],
 "start": "2026-10-01", "end": "2026-10-31"}
```

Keep only rows whose `eventName` is the lead event, even when filtered. Lowercase and trim source and medium before mapping. `eventCount` counts events, not people.

## HubSpot (`hubspot`), dataset `contacts` (checked from code)

Datapipe reads every current contact (100 per page, up to 20,000; above that the read fails with "too many records" rather than returning part). Report dates don't filter it, but `start` and `end` are still required and may span at most 120 days: pass the cohort month. Values come back as HubSpot stores them, so expect internal codes.

| Field ID | Meaning | Values |
|---|---|---|
| `contacts.email` | Email | |
| `contacts.createdate` | Created, ISO time in UTC | `2026-10-14T09:31:02.118Z` |
| `contacts.hs_analytics_source` | Original source | `PAID_SEARCH`, `PAID_SOCIAL`, `ORGANIC_SEARCH`, `EMAIL_MARKETING`, `SOCIAL_MEDIA`, `REFERRALS`, `AI_REFERRALS`, `OTHER_CAMPAIGNS`, `DIRECT_TRAFFIC`, `OFFLINE` (or the labels "Paid search", "Paid social"…) |
| `contacts.lifecyclestage` | Lifecycle stage | `subscriber`, `lead`, `marketingqualifiedlead`, `salesqualifiedlead`, `opportunity`, `customer`, `evangelist`, `other` (the standard codes Datapipe's HubSpot code maps); custom stages show a number |
| `contacts.hs_lead_status` | Lead status | Codes such as `OPEN_DEAL` and `UNQUALIFIED` for HubSpot's default labels (New, Open, In progress, Open deal, Unqualified, Attempted to contact, Connected, Bad timing), or empty. Match by code or label, ignoring case, spaces and underscores; accounts can rename or add options |

```json
{"project": "<project>", "source": "hubspot", "level": "contacts",
 "dimensions": ["contacts.email", "contacts.createdate", "contacts.hs_analytics_source", "contacts.lifecyclestage", "contacts.hs_lead_status"],
 "start": "2026-10-01", "end": "2026-10-31"}
```

As of 2026-12-03 the production field list for contacts has no record ID and no Original Traffic Source Drill-Down 1 (`hs_analytics_source_data_1`). HubSpot stores the social network in drill-down 1 for Paid social (HubSpot's traffic source guide), so without it the HubSpot counts for Facebook and LinkedIn stay together. If `list_fields` now lists a drill-down or ID field for contacts, use it; otherwise follow the fallbacks in SKILL.md (Paid social as one line; emails for sales instead of list adds).

Original source can be changed by hand on a contact, which clears its drill-downs.

## Sample data quirks (Sample project only)

Seen on 2026-12-03; they don't happen with connected accounts:

- The Sample project has no HubSpot data source, so a run there stops at step 1 after reporting spend and platform leads.
- GA4 ignores `filters` and dates, returns the same eight rows, and `sessionSourceMedium` holds only a medium (`cpc`, `paid_social`), so the GA4 check is skipped.
- The three ad accounts describe different businesses (a dental practice's Google Ads, an outdoor shop's Meta Ads, a B2B LinkedIn account). Read as the steps say (Meta by date), all report USD: October 2026 gave Google Ads $15,496.59, Meta Ads $31,421.56 (3 campaigns, 271 leads) and LinkedIn Ads $12,984.83.
- Meta `campaign` read without `date` returns a different set: 8 campaigns in USD, CAD, GBP and EUR with other totals. Keep `date` in the Meta read.

## Google Sheets (`google-sheets`), optional (checked from code)

One data source is one spreadsheet. Use `list_fields` for the tab's columns. Data rows start at sheet row 2.

## Changes (checked from code)

| Action | Fields | Notes |
|---|---|---|
| `hubspot.record.list_add` | `list_id`; record = the contact's HubSpot ID | Static lists only; active lists are refused. Workflows and audiences using the list may react. |
| `google-sheets.row.append` | the columns the owner allows | Record `new`. Formulas are never written. |
| `google-sheets.row.cells` | the columns the owner allows | Record = sheet row number, 2 or higher. |

Google Ads, Meta Ads and LinkedIn Ads are read-only in Datapipe (`list_change_actions` on the Sample project lists no change actions for them).

## Errors you may see

- "This source has no usable live connection in this project": check `list_sources` to tell "not added" (give the add link) from "needs reconnecting".
- "More than one account is connected. Choose a connectionId from list_fields."
- "Choose one HubSpot object per report."
