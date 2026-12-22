# Fields for this job

Search Console and GA4 were checked with `list_fields` and `query_data` on the Sample project on 2026-12-03. WordPress and Google Sheets aren't in the Sample project: their fields and actions were checked only in Datapipe's production code (`catalogs/fields/wordpress.json`, `lib/write-actions.ts`). Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## Search Console (`search-console`), dataset `web`

Dates are Pacific time. Google returns top rows, not a full export, and hides rare queries.

| Field ID | Meaning |
|---|---|
| `page` | Full URL as Google stores it (the Sample data has no trailing slash) |
| `query`, `date` | Dimensions |
| `clicks`, `impressions` | Counts |
| `ctr` | Click rate as a 0–1 ratio (multiply by 100) |
| `position` | Average position, weighted by impressions |

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["page"], "metrics": ["clicks", "impressions", "ctr", "position"],
 "start": "2026-11-03", "end": "2026-11-30"}
```

Run the same read for the earlier window (`2026-10-06` to `2026-11-02` on a Dec 3 run) and for both windows 364 days earlier (`2025-11-04` to `2025-12-01`, `2025-10-07` to `2025-11-03`). Read `date` alone for the site totals.

For the queries behind each page, read `page` and `query` together, unfiltered, once per window, and pick each page's rows yourself; it also shows which other page gained a lost query. Filter to one page only when it has no rows there; any `searchFilters` read needs `request.dimensionFilters` in `dimensions`:

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["query", "request.dimensionFilters"], "metrics": ["clicks", "impressions", "position"],
 "searchFilters": [{"dimension": "page", "operator": "equals", "expression": "https://www.example.com/collections/hiking-boots"}],
 "start": "2026-11-03", "end": "2026-11-30"}
```

If a lost query has too few rows in the unfiltered read, filter by `query` `equals` that query and read `page`, both windows.

If the queries' clicks add up to more than the page's clicks, the filter wasn't applied: treat that page's queries as unavailable.

URL Inspection (dataset `inspection`) for pages leaving the index: put up to 100 URLs, one per line, in one exact filter on `inspection.inspectionUrl`, and read `inspection.indexStatusResult.verdict`, `coverageState`, `indexingState`, `pageFetchState`, `googleCanonical` and `userCanonical` (all under `inspection.indexStatusResult.`). Keep only rows for URLs you asked for. Google allows 2,000 inspections per property a day.

## GA4 (`ga4`), dataset `property`

Days follow the property time zone, which Datapipe doesn't return. Filters run inside Google Analytics.

| Field ID | Meaning |
|---|---|
| `landingPage` | Landing page path, without host or query string, such as `/blog/winter-layering-guide` |
| `sessionDefaultChannelGroup` | Channel; filter to `Organic Search` |
| `sessions`, `engagedSessions`, `keyEvents` | Organic sessions, engaged sessions, key events |

```json
{"project": "<project>", "source": "ga4", "level": "property",
 "dimensions": ["landingPage", "sessionDefaultChannelGroup"], "metrics": ["sessions", "engagedSessions", "keyEvents"],
 "filters": [{"field": "sessionDefaultChannelGroup", "operator": "eq", "value": "Organic Search"}],
 "start": "2026-11-03", "end": "2026-11-30"}
```

Keep only rows whose channel is Organic Search, in case the filter wasn't applied.

## WordPress (`wordpress`), datasets `posts` and `pages` (checked in code only)

A current inventory; report dates don't filter it, but `start` and `end` are still required. Read one item with `postSlug` (the last part of the URL path) on `posts`, then on `pages` if nothing comes back; if several match, keep the one whose `link` matches the URL.

| Field ID | Meaning |
|---|---|
| `posts.id` | ID, the record for changes |
| `posts.title` | Title as written |
| `posts.link` | Full URL |
| `posts.status` | `publish` and others |
| `posts.modified_gmt` | Last edited, UTC |
| `posts.content` | Full text with block markup, for word count and exact replacements |

Pages use `pages.` with the same names.

## Changes (checked in code only)

| Action | Fields |
|---|---|
| `wordpress.post.seo`, `wordpress.page.seo` | `seo_title` (up to 200 characters), `meta_description` (up to 400). Needs Yoast SEO or Rank Math and the free Datapipe SEO fields plugin. |
| `wordpress.post.update`, `wordpress.page.update` | The fields the owner allows, such as title and content. A published post changes as soon as it's applied. |
| `google-sheets.row.append` | The log tab's columns, from `list_fields` and `list_change_actions`. |

## Matching URLs

Normalize before matching: lowercase the host, drop the query string and fragment, and compare with and without the trailing slash. GA4 landing pages are paths: compare them with the path of the Search Console URL. Before going further, check that the sources describe one site: the WordPress links' host should match the Search Console pages, and GA4 should have a landing page for at least one of the top ten Search Console pages. If not, stop that comparison and name both sources.

## Sample data quirks (seen on 2026-12-03)

- Search Console by page works normally: 26 pages of a fictional outdoor shop. Nov 3–30 against Oct 6–Nov 2, every page with 100+ clicks gained clicks, so a Sample run finds no candidates.
- `page` with `query`, unfiltered, works normally (34 rows for Nov 3–30). A query read filtered to one page returns the site-wide query list (clicks larger than the page's own), so the rule above treats those queries as unavailable.
- URL Inspection returns eight fixed placeholder rows whatever URLs you ask for; keeping only requested URLs leaves nothing to use.
- GA4 ignores filters and returns eight fixed landing page rows with a different channel on each; keeping only Organic Search rows leaves the home page.
- WordPress and Google Sheets aren't in the Sample project.

## Errors you may see

- "This source has no usable live connection in this project": check `list_sources` to tell "not added" (give the add link) from "needs reconnecting".
- A refresh log the settings name while Google Sheets isn't in the project: run without the log, say the earlier-change verdicts couldn't be read, and use WordPress modified dates and `list_change_requests` for "changed recently".
