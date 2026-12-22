# Fields for this job

Search Console checked against Datapipe on 2026-12-03 (Sample project). WordPress and Google Sheets checked only from the production code and field catalogs, because the Sample project has neither data source. The Bing Webmaster Tools change was confirmed with `list_change_actions` on the Sample project (listed, switched off there). Call `list_fields` at the start of each run anyway and follow what it returns.

## Google Sheets (`google-sheets`), the facts tab (checked from code)

One Google Sheets data source is one spreadsheet. `list_fields` lists its tabs and columns; read the facts tab's columns, or read `values` with `sheets.properties.title` and keep the facts tab (the first row names the columns). Rows come back without the header, so the first data row is sheet row 2: count rows from there, and use that number as the record for `google-sheets.row.cells`.

Expected columns (names may differ; match by meaning and say which column you used):

| Column | Meaning |
|---|---|
| `fact` | What the fact is, such as "Starter plan price" |
| `current_wording` | The wording that is true now, used as the replacement |
| `old_wording`, `also_old`, … | Each wording that may still be in a post |
| `last_audited` | Date of the last search for this row |
| `owner` | Who decides what is true |

## WordPress (`wordpress`), datasets `posts` and `pages` (checked from code)

Current content, not filtered by report dates; `start` and `end` are still required (any day works).

| Field ID (`posts.` or `pages.`) | Meaning |
|---|---|
| `id` | Post or page ID, the record for a change |
| `title` | Title as written |
| `status` | `publish`, `future` (scheduled), `draft`, `pending`, `private` |
| `link` | Full URL |
| `modified_gmt` | Last edited, UTC; compare with the audit log date |
| `content` | Content (raw): stored text with block markup and HTML |

Find the items that contain a wording. `postSearch` asks WordPress to search first, then checks each match against the stored content, so the row count is the number of items that really contain it. Keep it to IDs and URLs:

```json
{"project": "<project>", "source": "wordpress", "level": "posts",
 "dimensions": ["posts.id", "posts.title", "posts.status", "posts.link", "posts.modified_gmt"],
 "postSearch": "$9 per user per month", "start": "2026-11-30", "end": "2026-11-30"}
```

Then one item's content:

```json
{"project": "<project>", "source": "wordpress", "level": "posts",
 "dimensions": ["posts.id", "posts.content"], "postId": "2104",
 "start": "2026-11-30", "end": "2026-11-30"}
```

`postSearch` takes up to 1,000 characters. Links are searched as stored, so `/plans-2025/` finds every item that still links to the old page. Stored text can hold HTML entities or non-breaking spaces (`$9&nbsp;per user`); if a wording you expect finds nothing, say so in the data notes rather than calling the site clean.

## Search Console (`search-console`), dataset `web`

Dates are in Pacific time; end three days ago. A range can be at most 120 days, so 90 days fits in one read.

```json
{"project": "<project>", "source": "search-console", "level": "web",
 "dimensions": ["page"], "metrics": ["clicks", "impressions", "position"],
 "start": "2026-09-02", "end": "2026-11-30"}
```

`page` is a full URL (`https://www.example.com/blog/winter-layering-guide`). Google returns the top rows, not every page; if the result looks cut off, read again filtered to the matched URLs with `searchFilters` (`page`, `includingRegex`, the matched paths joined with `|`, up to 4,096 characters) and `request.dimensionFilters` in the dimensions.

**Sample project quirk** (2026-12-03): with `searchFilters`, the Sample data ignores the filter and returns paths instead of full URLs. Normalize both to the path before matching.

## Replacement rules

| Case | `find` | `replace` |
|---|---|---|
| Wording appears once | `$9 per user per month` | `$12 per user per month` |
| Wording appears twice | `costs $9 per user per month` and `at $9 per user per month, billed` | the same with `$12` |
| Sentence start | `Over 150 templates are` | `More than 300 templates are` |
| Old link | `href="https://www.example.com/plans-2025/"` | `href="https://www.example.com/pricing/"` |
| Grammar breaks | the whole sentence | the rewritten sentence, marked edited sentence |

Copy `find` from `Content (raw)` character for character. A replacement whose `find` doesn't appear exactly once is refused, which is the protection you want: never switch `match` to every match.

## Changes (checked from code; Bing also on the Sample project)

| Action | Fields | Notes |
|---|---|---|
| `wordpress.post.replace`, `wordpress.page.replace` | `find`, `replace`, `match` (`one`) | Leaves the rest of the content as it is. A published item updates at once. |
| `bing-webmaster.url.batch` | `urls`, one per line, up to 100 | Bing confirms receipt, not a crawl; each URL uses daily quota. |
| `google-sheets.row.cells` | the columns the owner allows | Record is the sheet row number (2 or higher). Formulas are never written. |
| `google-sheets.row.append` | the columns the owner allows | Record `new`; adds after the last row of the table. |

## Errors you may see

- "This source has no usable live connection in this project": check `list_sources` to tell "not added" (give the add link) from "needs reconnecting".
- "Give postSearch as text or a link of up to 1,000 characters."
- "Use a range of at most 120 inclusive days."
