# Fields for this job

Search Console and GA4 checked against Datapipe on 2026-12-03 (Sample project). WordPress checked only from the production code and field catalog, because the Sample project has no WordPress data source. Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## Search Console (`search-console`), dataset `web`

Dates are in Pacific time. Google returns the top rows, not a full export, and hides rare queries. A range can be at most 120 days.

| Field ID | Meaning |
|---|---|
| `page` | The full URL that ranked, such as `https://www.example.com/pricing/` |
| `query` | The search (for the top ten queries of a reviewed page) |
| `clicks` | Organic search clicks |
| `impressions` | Impressions |
| `position` | Average position, weighted by impressions |

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["page"], "metrics": ["clicks", "impressions", "position"],
 "start": "2026-11-03", "end": "2026-11-30"}
```

Queries for one page: add `request.dimensionFilters` to the dimensions and pass `searchFilters` (without that dimension the read fails):

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["query", "request.dimensionFilters"], "metrics": ["clicks", "impressions", "position"],
 "searchFilters": [{"dimension": "page", "operator": "equals", "expression": "https://www.example.com/pricing/"}],
 "start": "2026-11-03", "end": "2026-11-30"}
```

## GA4 (`ga4`), dataset `property`

Days follow the property time zone, which Datapipe doesn't return; say "the property's time zone". A read returns at most 1,000 rows, keeping the largest by the first metric, so put sessions or event count first.

| Field ID | Meaning |
|---|---|
| `landingPage` | Path of the first page in the session, without the query string, such as `/pricing`; `(not set)` when the session had no page view |
| `hostName` | Host of that page, such as `www.example.com` |
| `sessionDefaultChannelGroup` | Channel group; organic search is `Organic Search` |
| `eventName` | Event name |
| `sessions`, `engagedSessions` | Sessions, engaged sessions |
| `eventCount` | Times the event fired; not unique people |
| `keyEvents` | All key events together; don't use it as the lead count |

Sessions:

```json
{"project": "<project>", "source": "ga4", "level": "property",
 "dimensions": ["landingPage", "hostName", "sessionDefaultChannelGroup"],
 "metrics": ["sessions", "engagedSessions"],
 "filters": [{"field": "sessionDefaultChannelGroup", "operator": "eq", "value": "Organic Search"}],
 "start": "2026-11-03", "end": "2026-11-30"}
```

Lead events:

```json
{"project": "<project>", "source": "ga4", "level": "property",
 "dimensions": ["landingPage", "hostName", "sessionDefaultChannelGroup", "eventName"],
 "metrics": ["eventCount"],
 "filters": [{"field": "eventName", "operator": "eq", "value": "generate_lead"}],
 "start": "2026-11-03", "end": "2026-11-30"}
```

To list events on the first run: dimension `eventName`, metric `eventCount`, last calendar month.

GA4 allows one filter list per read; filter on the event name (the bigger cut) and drop other channels and hosts yourself.

## Matching paths

| Source | Raw | Normalized |
|---|---|---|
| Search Console | `https://www.example.com/Pricing/?ref=nav` | `/pricing` |
| GA4 | `/pricing` | `/pricing` |
| Search Console | `https://www.example.com/` | `/` |

Before matching, keep only Search Console URLs on the site host. If fewer than 5 of the 20 Search Console pages with the most clicks have a GA4 organic row after normalizing, stop and say the two properties may belong to different sites (or GA4 tracks another host), naming both.

## Sample data quirks (Sample project only)

Seen on 2026-12-03; they don't happen with connected accounts, but a run on the Sample project must handle them:

- GA4 returns the same eight rows for any dates and ignores `filters`, and the dimensions in one row don't belong together (a `page_view` row on an organic landing page, `generate_lead` on a paid social one). After dropping non-organic rows and other events, the Sample project has no organic lead events, so step 4 stops at "No lead events at all". Report that; don't invent a ranking.
- Search Console ignores `searchFilters`: with a filter it returns paths instead of full URLs and repeats the path in the `request.dimensionFilters` column. Normalize paths the same way.
- Search Console Sample pages (outdoor gear shop) and GA4 Sample pages overlap only on a few paths: only `/` has a GA4 organic row, so the same-site check above fails. On the Sample project, note that in the data notes as a Sample data quirk and go on to step 4 instead of stopping.

## WordPress (`wordpress`), datasets `pages` and `posts` (checked from code)

Current content, not filtered by report dates; `start` and `end` are still required. Read one item with `postSlug` (the last part of the path, such as `pricing` for `/pricing/`) or `postId`.

| Field ID (`pages.` or `posts.`) | Meaning |
|---|---|
| `id` | Post or page ID, used as the record for a change |
| `title` | Title as written |
| `content` | Content (raw): the stored text with block markup and HTML |
| `status` | `publish`, `future`, `draft`, `pending` or `private` |
| `slug`, `link` | Slug and full URL |
| `modified_gmt` | Last edited, UTC |

```json
{"project": "<project>", "source": "wordpress", "level": "pages",
 "dimensions": ["pages.id", "pages.title", "pages.status", "pages.link", "pages.modified_gmt", "pages.content"],
 "postSlug": "pricing", "start": "2026-11-30", "end": "2026-11-30"}
```

Check that `link` matches the Search Console URL before reviewing; two items can share a slug under different parents.

## Changes (checked from code)

| Action | Use | Notes |
|---|---|---|
| `wordpress.page.replace`, `wordpress.post.replace` | Replace exact text | `find` exactly as stored (HTML included), `replace`, `match` `one`. Refused if the text appears more than once. A published item updates at once. |
| `wordpress.page.update`, `wordpress.post.update` | Title | Only the fields the owner allows. |
| `google-sheets.row.append` | Edit log row | Record `new`; formulas are never written. |

## Errors you may see

- "This source has no usable live connection in this project": check `list_sources` to tell "not added" (give the add link) from "needs reconnecting".
- "Google Analytics needs 1–10 metrics and at most 9 dimensions per query."
