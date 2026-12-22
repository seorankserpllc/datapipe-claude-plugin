# Fields for this job

Search Console was checked with `list_fields` and `query_data` on the Sample project on 2026-12-03. WordPress and PageOptimized aren't in the Sample project: their fields were checked only in Datapipe's production code (`catalogs/fields/wordpress.json`, `lib/pageoptimized-datasets.ts`). Call `list_fields` at the start of each run anyway and follow what it returns; if an ID below has changed, use the new one and mention it in the data notes.

## Search Console (`search-console`)

### Dataset `web` (performance)

Dates are Pacific time. Google returns top rows, not a full export, and hides rare queries.

| Field ID | Meaning |
|---|---|
| `page` | Full URL, as Google stores it (the Sample data has no trailing slash) |
| `query` | The search |
| `clicks`, `impressions` | Counts |
| `ctr` | Click rate as a 0–1 ratio (multiply by 100) |
| `position` | Average position, weighted by impressions |

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["page"], "metrics": ["clicks", "impressions", "position"],
 "start": "2026-11-03", "end": "2026-11-30"}
```

To keep the read to the posts, filter by path. Any `searchFilters` read needs `request.dimensionFilters` in `dimensions`:

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["page", "query", "request.dimensionFilters"],
 "metrics": ["clicks", "impressions", "position"],
 "searchFilters": [{"dimension": "page", "operator": "contains", "expression": "/blog/"}],
 "start": "2026-11-03", "end": "2026-11-30"}
```

### Dataset `inspection` (URL Inspection)

One row per URL. Put the URLs, one per line (1 to 100), in a single exact filter on `inspection.inspectionUrl`. Report dates don't change the result, but `start` and `end` are still required.

| Field ID | Values (from Google's API reference) |
|---|---|
| `inspection.inspectionUrl` | The URL inspected |
| `inspection.indexStatusResult.verdict` | `PASS`, `PARTIAL`, `FAIL`, `NEUTRAL` |
| `inspection.indexStatusResult.coverageState` | Free text, such as "Submitted and indexed", "Crawled - currently not indexed", "Discovered - currently not indexed", "URL is unknown to Google" |
| `inspection.indexStatusResult.indexingState` | `INDEXING_ALLOWED`, `BLOCKED_BY_META_TAG`, `BLOCKED_BY_HTTP_HEADER`, `BLOCKED_BY_ROBOTS_TXT` |
| `inspection.indexStatusResult.robotsTxtState` | `ALLOWED`, `DISALLOWED` |
| `inspection.indexStatusResult.pageFetchState` | `SUCCESSFUL`, `SOFT_404`, `NOT_FOUND`, `SERVER_ERROR`, `REDIRECT_ERROR`, `ACCESS_DENIED`, `BLOCKED_ROBOTS_TXT` and others |
| `inspection.indexStatusResult.lastCrawlTime` | UTC timestamp |
| `inspection.indexStatusResult.googleCanonical` | URL Google chose; absent if not indexed |
| `inspection.indexStatusResult.userCanonical` | URL the page declares; absent if none |
| `inspection.inspectionResultLink` | Link to the result in Search Console, for the report |

```json
{"project": "<project>", "source": "search-console", "level": "inspection",
 "dimensions": ["inspection.inspectionUrl", "inspection.indexStatusResult.verdict",
  "inspection.indexStatusResult.coverageState", "inspection.indexStatusResult.indexingState",
  "inspection.indexStatusResult.robotsTxtState", "inspection.indexStatusResult.pageFetchState",
  "inspection.indexStatusResult.lastCrawlTime", "inspection.indexStatusResult.googleCanonical",
  "inspection.indexStatusResult.userCanonical"],
 "metrics": [],
 "filters": [{"field": "inspection.inspectionUrl", "operator": "eq", "value": "https://www.example.com/blog/a/\nhttps://www.example.com/blog/b/"}],
 "start": "2026-11-30", "end": "2026-11-30"}
```

Google allows 2,000 inspections per property per day. If the quota is reached, Datapipe says so and keeps the URLs already checked for the next read; report the rest as not inspected. Only URLs inside the property can be inspected.

Other datasets you may need: `sitemaps` (`sitemap.path`, `sitemap.lastDownloaded`, `sitemap.errors`) to name the sitemap before proposing a resubmission, and `sites` (`site.siteUrl`) for the same-site check.

## WordPress (`wordpress`), datasets `posts` and `pages` (checked in code only)

A current inventory; report dates don't filter it, but `start` and `end` are still required.

| Field ID | Meaning |
|---|---|
| `posts.id` | Post ID, the record for changes |
| `posts.title` | Title as written |
| `posts.slug` | Slug, used for the inferred query |
| `posts.link` | Full URL |
| `posts.status` | `publish`, `future`, `draft`, `pending`, `private` |
| `posts.date_gmt`, `posts.modified_gmt` | Published and last edited, UTC |
| `posts.content` | Full text with block markup; read it only for one post at a time (`postId` input), when you need words or the exact text for a replacement |

Pages use the same names with `pages.`. Inputs: `postId` or `postSlug` read one item; `postSearch` finds every post whose content contains a text or link, which is how to find posts that already link to a URL.

## PageOptimized (`pageoptimized`), checked in code only

Reads return what the last stored audit holds; Datapipe never starts a crawl by reading. If the data source covers several projects, pass `pageOptimizedProject` (name, domain or ID).

| Dataset | Field IDs |
|---|---|
| `audits` | `audits.audit_id`, `audits.status`, `audits.completed_at`, `audits.pages_crawled` |
| `audit_pages` | `audit_pages.url`, `audit_pages.status_code`, `audit_pages.canonical_url`, `audit_pages.word_count`, `audit_pages.internal_links`, `audit_pages.is_indexable`, `audit_pages.in_sitemap`, `audit_pages.crawl_depth`, `audit_pages.h1_count` |
| `audit_issues` | `audit_issues.page_url`, `audit_issues.issue_type`, `audit_issues.severity`, `audit_issues.details` (JSON) |

`audit_pages` and `audit_issues` read the latest completed audit unless you pass `auditId`. Over 20,000 rows fails with a message; nothing partial is returned.

## Matching URLs

Normalize every URL the same way before matching: lowercase the host, drop the query string and fragment, and compare with and without the trailing slash. Treat `http` and `https` as the same post but mention it if both appear.

## Same-site check

Before diagnosing, check that WordPress and Search Console describe the same site: the WordPress post URLs' host should match the property (or the `sc-domain:` domain), and at least one post should appear among the Search Console pages. If neither holds, stop and say the WordPress site and the Search Console property may be different sites, naming both. Diagnosing unrelated sources would put every post in "Not indexed".

## Sample data quirks (seen on 2026-12-03)

- Search Console `web` works normally: 26 pages of a fictional outdoor shop (`https://www.example.com/...`), clicks and impressions by page and query.
- URL Inspection returns eight fixed placeholder rows whatever URLs you ask for: other URLs than requested, verdicts like `PASS` in every field and people's names as canonicals. That's why step 3 keeps only rows for URLs you asked for. On Sample data, say the inspection evidence isn't available and leave those posts as "no impressions, not inspected".
- A `searchFilters` read filtered to `/blog/` returned eight placeholder rows: bare paths instead of full URLs, and pages outside `/blog/`. Keep only rows whose page matches the filter; if rows outside it come back, the filter wasn't applied: read unfiltered and filter the rows yourself.
- `page` with `query`, unfiltered, works normally (34 rows for Nov 3–30), and every Sample page has impressions, so nothing reaches URL Inspection. A query read filtered to one page returns the same generic query list as the whole site; if the queries' clicks add up to more than the page's clicks, the filter wasn't applied: treat the page's queries as unavailable.
- WordPress and PageOptimized aren't in the Sample project.

## Errors you may see

- "This source has no usable live connection in this project": check `list_sources` to tell "not added" (give the add link) from "needs reconnecting".
- "Google's URL Inspection quota was reached": report the posts not inspected; don't retry in the same run.
