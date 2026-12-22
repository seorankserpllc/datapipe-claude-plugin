# Fields for this job

Checked against Datapipe on 2026-12-03 (Google Ads and GA4 live on the Sample project; Asana from the production code only). Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## Google Ads (`google-ads`), dataset `campaigns`

One row per campaign for the whole date range (no date dimension). Days are in the account's time zone, which Datapipe doesn't return; say "the account's time zone".

| Field ID | Meaning |
|---|---|
| `campaigns.account_name`, `campaigns.currency` | Account and its currency |
| `campaigns.campaign`, `campaigns.campaign_status` | Campaign and status (`ENABLED`, `PAUSED`) |
| `campaigns.channel` | Campaign type as a code (`SEARCH`, `PERFORMANCE_MAX`, `DISPLAY`, `VIDEO`, `SHOPPING`). Write it in words. |
| `campaigns.impressions`, `campaigns.clicks` | Counts |
| `campaigns.cost` | Cost in currency units (not micros) |
| `campaigns.conversions`, `campaigns.conversion_value` | Conversions (can be fractional) and their value |
| `campaigns.search_impression_share` | 0–1 ratio. Multiply by 100 for a percentage; "points" means percentage points. |
| `campaigns.search_top_impression_share`, `campaigns.search_absolute_top_impression_share` | 0–1 ratios |
| `campaigns.search_rank_lost_impression_share`, `campaigns.search_budget_lost_impression_share` | 0–1 ratios: lost to Ad Rank, lost to budget |
| `campaigns.absolute_top_impression_rate` | Share of the campaign's own impressions shown first, 0–1 |
| `campaigns.avg_cpc`, `campaigns.ctr`, `campaigns.avg_cpm` | Rounded by the provider; recalculate from totals instead |

Impression share fields are Search-only and come back empty for other campaign types; Google estimates them and says they can take 24–48 hours to update, which is why the period ends two days ago. Quality Score isn't among the fields `list_fields` returns for this source.

```json
{"project": "<project>", "source": "google-ads", "level": "campaigns",
 "dimensions": ["campaigns.campaign", "campaigns.channel", "campaigns.campaign_status", "campaigns.currency"],
 "metrics": ["campaigns.impressions", "campaigns.clicks", "campaigns.cost", "campaigns.conversions",
   "campaigns.conversion_value", "campaigns.search_impression_share", "campaigns.search_top_impression_share",
   "campaigns.search_absolute_top_impression_share", "campaigns.search_rank_lost_impression_share",
   "campaigns.search_budget_lost_impression_share", "campaigns.absolute_top_impression_rate"],
 "start": "2026-11-25", "end": "2026-12-01"}
```

What the Sample project returned (Sample data, a dental practice "Harbor Lane Dental", USD, four Search campaigns): for Nov 25–Dec 1 against Nov 18–24, every campaign's CPC moved by less than 5% (Emergency dentist $5.76 → $5.74, Brand $0.97 → $0.98, Implants $8.39 → $8.41, Invisalign $3.63 → $3.79), so no campaign reaches the flag level. A run on it should give the quiet one-line reply after the GA4 match check.

## Google Ads, datasets `keywords` and `search_terms`

`keywords`: `keywords.campaign`, `keywords.ad_group`, `keywords.keyword`, `keywords.match_type` (`EXACT`, `PHRASE`, `BROAD`), with `keywords.impressions`, `keywords.clicks`, `keywords.cost`, `keywords.search_impression_share`, `keywords.search_rank_lost_impression_share`, `keywords.absolute_top_impression_rate`. Filter to one campaign:

```json
{"project": "<project>", "source": "google-ads", "level": "keywords",
 "dimensions": ["keywords.campaign", "keywords.ad_group", "keywords.keyword", "keywords.match_type"],
 "metrics": ["keywords.impressions", "keywords.clicks", "keywords.cost", "keywords.absolute_top_impression_rate"],
 "filters": [{"field": "keywords.campaign", "operator": "eq", "value": "Search - Implants"}],
 "start": "2026-11-25", "end": "2026-12-01"}
```

Treat the same keyword text with a different match type as a different keyword. `search_terms` (`search_terms.search_term`, `search_terms.campaign`, impressions, clicks, cost) has no impression share fields; use it only to list new terms in step 3.

`devices` and `daily` have no campaign dimension, so they describe the whole account; use them only for a sentence in the data notes if a device or day stands out.

## GA4 (`ga4`), dataset `property`

| Field ID | Meaning |
|---|---|
| `sessionGoogleAdsCampaignName` | Google Ads campaign of the session (needs Google Ads linked to GA4 with auto-tagging) |
| `sessionCampaignName` | Campaign from UTM tags; the fallback match |
| `sessions`, `engagedSessions` | Sessions and engaged sessions; engagement rate = engaged ÷ sessions |
| `keyEvents` | Key events (GA4's name for conversions marked as key) |
| `landingPage` | Optional, to name the page a campaign lands on |

```json
{"project": "<project>", "source": "ga4", "level": "property",
 "dimensions": ["sessionGoogleAdsCampaignName"],
 "metrics": ["sessions", "engagedSessions", "keyEvents"],
 "start": "2026-11-25", "end": "2026-12-01"}
```

Days follow the GA4 property time zone, which Datapipe doesn't return; mention it as "the property's time zone".

In the Sample project, GA4 returns online-store campaigns ("Brand – Search – US", "Spring sale – Prospecting", …) that match none of the Google Ads campaign names, under both `sessionGoogleAdsCampaignName` and `sessionCampaignName`. That's the case step 4 covers: say the GA4 property may belong to another site and skip engagement. Also, `sessionSourceMedium` there returns only a medium (`cpc`, `organic`), so don't rely on it to identify Google traffic.

## Asana (`asana`), optional (checked in code only)

Not in the Sample project. Confirmed in the production code:

- Read dataset `tasks`: `tasks.gid`, `tasks.name`, `tasks.notes`, `tasks.due_on`, `tasks.completed`, `tasks.modified_at`. Current tasks of the connected project; report dates are ignored but `start` and `end` are still required.
- Change `asana.task.create`: fields `name`, `notes` (plain text), `due_on`, `assignee` (Asana user ID); record `new`. The task lands in the project's first section, and an assignee is notified.
- Change `asana.task.comment` (field `body`) and `asana.task.progress` (`completed`, `due_on`, `assignee`) for follow-ups on an open task.

Use `list_change_actions` for the exact fields in the customer's project; changes may be switched off there.

## Changes in Google Ads

`list_change_actions` on the Sample project lists Google Ads as "Read-only: Datapipe has no change actions for this data source." Bids, budgets, keywords and negatives are changed in Google Ads by the account owner.

## Errors you may see

- A source that isn't in the project: "This source has no usable live connection in this project." Check `list_sources` to tell "not added" (give `https://trydatapipe.com/app/connections?source=<id>`) from "needs reconnecting".
