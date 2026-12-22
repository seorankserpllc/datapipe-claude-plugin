# Fields for this job

Checked with `list_fields` and `query_data` on the Sample project on 2026-12-03. Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## GA4 (`ga4`), dataset `property`

Days follow the property time zone, which Datapipe doesn't return; say "the property's time zone". Up to 9 dimensions and 10 metrics per read, and `filters` run inside Google Analytics.

| Field ID | Meaning |
|---|---|
| `date` | Day; seen as `YYYY-MM-DD`, handle `YYYYMMDD` too |
| `sessionDefaultChannelGroup` | The session's channel: Organic Search, Paid Search, Direct, Email, Referral, Organic Social, Paid Social, Display, Cross-network, Unassigned |
| `sessionSource` | Session source, to name a referral site |
| `sessions` | Sessions |
| `engagedSessions` | Engaged sessions |
| `keyEvents` | Key events (conversions) |

Rows come back sorted by the first metric, not by date: sort them yourself.

```json
{"project": "<project>", "source": "ga4", "level": "property",
 "dimensions": ["date"], "metrics": ["sessions"],
 "start": "2026-10-27", "end": "2026-11-30"}
```

```json
{"project": "<project>", "source": "ga4", "level": "property",
 "dimensions": ["sessionDefaultChannelGroup"], "metrics": ["sessions", "engagedSessions", "keyEvents"],
 "start": "2026-11-24", "end": "2026-11-30"}
```

For referral sources, add `sessionSource` and a filter `{"field": "sessionDefaultChannelGroup", "operator": "eq", "value": "Referral"}`. Keep only rows whose channel is the one you filtered, in case the filter wasn't applied.

## Search Console (`search-console`), dataset `web`

Dates are Pacific time. Google returns top rows and hides rare queries.

| Field ID | Meaning |
|---|---|
| `date`, `page`, `query` | Dimensions |
| `clicks`, `impressions` | Counts |
| `ctr` | Click rate as a 0–1 ratio (multiply by 100) |
| `position` | Average position, weighted by impressions |

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["date"], "metrics": ["clicks", "impressions", "ctr", "position"],
 "start": "2026-10-27", "end": "2026-11-30"}
```

### Brand and non-brand clicks

Read each week twice with a query filter, once including and once excluding the brand terms, as a case-insensitive RE2 expression. Any `searchFilters` read needs `request.dimensionFilters` in `dimensions`. Include `query` too, and keep only rows whose query really does (or doesn't) contain a brand term after lowercasing and trimming.

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["query", "request.dimensionFilters"], "metrics": ["clicks", "impressions", "position"],
 "searchFilters": [{"dimension": "query", "operator": "includingRegex", "expression": "(?i)northwind|north wind|northwindoutfitters"}],
 "start": "2026-11-24", "end": "2026-11-30"}
```

Use `excludingRegex` with the same expression for non-brand. Brand plus non-brand won't add up to the date total: Google leaves anonymized queries out of any query-filtered read. Compare brand with brand and non-brand with non-brand, never with the total.

## Google Ads (`google-ads`)

Days are in the account's time zone, which Datapipe doesn't return.

| Dataset | Field IDs |
|---|---|
| `daily` | `daily.date`, `daily.currency`, `daily.clicks`, `daily.cost`, `daily.impressions` (no campaign dimension) |
| `campaigns` | `campaigns.campaign`, `campaigns.campaign_status`, `campaigns.channel` (a code such as `SEARCH`, `PERFORMANCE_MAX`; write it in words), `campaigns.currency`, `campaigns.clicks`, `campaigns.cost`, `campaigns.impressions`, `campaigns.search_impression_share`, `campaigns.search_budget_lost_impression_share`, `campaigns.search_rank_lost_impression_share` |

Cost is in currency units, not micros. Impression shares are 0–1 ratios; a change of 10 points is 0.10. `campaigns` has no date dimension: read it once per week.

```json
{"project": "<project>", "source": "google-ads", "level": "campaigns",
 "dimensions": ["campaigns.campaign", "campaigns.campaign_status", "campaigns.channel", "campaigns.currency"],
 "metrics": ["campaigns.clicks", "campaigns.cost", "campaigns.impressions", "campaigns.search_impression_share",
  "campaigns.search_budget_lost_impression_share", "campaigns.search_rank_lost_impression_share"],
 "start": "2026-11-24", "end": "2026-11-30"}
```

To find the day a campaign stopped, look for the day account-level cost in `daily` stepped down by about that campaign's daily cost; the campaign itself can't be read by day here, so call the day "around".

## Do the sources describe the same site?

Check before diagnosing, using last week:

- GA4 Organic Search sessions against Search Console clicks: between 0.4 and 2.5 times is normal (GA4 also counts Bing and others, Search Console counts clicks, not sessions).
- GA4 paid channel sessions against Google Ads clicks: between 0.4 and 2.5 times is normal (Microsoft Ads also lands in Paid Search).

Outside those ranges, say plainly that the account or property may not belong to this site (or that another platform shares the channel), show its figures, and don't use it to name the cause. Several accounts in one currency each are fine; never add different currencies.
