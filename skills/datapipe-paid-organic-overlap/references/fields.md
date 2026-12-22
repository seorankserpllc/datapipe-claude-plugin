# Fields for this job

Checked against Datapipe on 2026-12-03. Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## Google Ads (`google-ads`), dataset `search_terms`

One row per search term, campaign and ad group for the whole period (there's no date dimension in this dataset).

| Field ID | Meaning |
|---|---|
| `search_terms.search_term` | The search someone typed |
| `search_terms.campaign` | Campaign |
| `search_terms.ad_group` | Ad group |
| `search_terms.currency` | Account currency |
| `search_terms.cost` | Cost, in currency units (not micros) |
| `search_terms.clicks` | Paid clicks |
| `search_terms.impressions` | Impressions |
| `search_terms.conversions` | Conversions; can be fractional, round to one decimal in the report |
| `search_terms.account_name` | Account name, to confirm the right account |

Google Ads doesn't return the account time zone through Datapipe. Say "the account's time zone" in the data notes rather than naming one.

Example call:

```json
{"project": "<project>", "source": "google-ads", "level": "search_terms",
 "dimensions": ["search_terms.search_term", "search_terms.campaign", "search_terms.ad_group", "search_terms.currency"],
 "metrics": ["search_terms.cost", "search_terms.clicks", "search_terms.impressions", "search_terms.conversions"],
 "start": "2026-11-01", "end": "2026-11-30"}
```

## Search Console (`search-console`), dataset `web`

Dates are in Pacific time. Google returns the top rows, not a full export, and hides rare queries.

| Field ID | Meaning |
|---|---|
| `query` | The search |
| `page` | The page that ranked |
| `country` | Three-letter lowercase country code |
| `clicks` | Organic clicks |
| `impressions` | Impressions |
| `ctr` | Click-through rate as a 0–1 ratio (multiply by 100 for a percentage) |
| `position` | Average position |

To filter by country, pass `searchFilters` **and** include `request.dimensionFilters` in `dimensions`; without it the read fails with "include request.dimensionFilters". For several countries use `equalsAny` with comma-separated codes.

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["query", "request.dimensionFilters"],
 "metrics": ["clicks", "impressions", "position"],
 "searchFilters": [{"dimension": "country", "operator": "equalsAny", "expression": "usa,can"}],
 "start": "2026-11-01", "end": "2026-11-30"}
```

For the ranking page, read `query` and `page` with the same filter, then keep only the matched terms. When a query has several pages, name the one with the most clicks and note that others share it (a sign of two pages competing).

## Do these accounts belong to the same site?

Before sorting, check that the two sources describe the same business: at least one brand term should appear among the Search Console queries, and a good share of the top Google Ads terms should have an exact or near match. If fewer than 2 of the top 20 terms match anything, stop the sorting and say the Google Ads account and the Search Console property may belong to different sites, naming both. Sorting unrelated accounts would put every term in "Paid carries it" and suggest content work that isn't needed.

## Optional sources

- **Google Sheets** (`google-sheets`): the test sheet. Use `list_fields` to find the tab and its columns, and `list_change_actions` for the append action's fields.
- **Asana** (`asana`): tasks. Use `list_change_actions` for the create action's fields.

## Errors you may see

- A source that isn't in the project returns "This source has no usable live connection in this project." Check `list_sources` to tell "not added" (not listed: give the add link) from "needs reconnecting" (listed with `needs_reconnect`).
