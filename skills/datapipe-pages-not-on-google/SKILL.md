---
name: datapipe-pages-not-on-google
description: Find why WordPress posts don't show on Google through Datapipe. URL Inspection, a site audit and Search Console give each post one cause and a fix. Use for weekly indexing checks.
---

# Why posts aren't showing up on Google

A post can be missing from Google for very different reasons: Google never indexed it, a noindex or canonical sends Google elsewhere, it's thin or out of date, it shows for a different search than the one it was written for, or it's indexed and simply outranked. Each cause has a different fix, and the usual mistake is the wrong one: rewriting a post that only needs links, or retitling a post that carries a noindex. URL Inspection says what Google did with a post, the site audit says what's on and around it, WordPress says when it was last touched, and Search Console says which searches it shows for. Checked in a fixed order, they give each post exactly one cause.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes. Field IDs, URL matching and the Sample data quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Search Console property, WordPress site, PageOptimized project | the only connection of each, or ask | PageOptimized can cover several projects; pass the one for this site. |
| Target queries | a Google Sheets tab with post URL and query, if the team keeps one; otherwise inferred (step 4) and marked inferred | "Shows for a different search" means nothing unless the run knows the search each post was written for. |
| Content | published posts | Pages can be added; drafts and scheduled posts can't be on Google yet. |
| Limits | thin under 600 words; out of date when not modified in 12 months; outranked past position 40 | Fixed so a post doesn't change cause from week to week because the rule moved. |
| Log sheet | none | A Google Sheets tab with one row per post whose cause changed, so the next run can say what moved. |
| Changes on a scheduled run | none, report only | Can allow `SEO titles` and `link fixes`. Content rewrites always wait for a person in the chat. |

**First run with someone in the chat:** confirm the project and accounts, ask whether they keep target queries anywhere, show the inferred queries for the ten posts with the most impressions so they can correct them, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project is missing (or a source has several accounts and the settings don't name one), stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources and dates

Call `list_sources`. Search Console is required. WordPress gives the post list and edit dates; without it, judge only the pages Search Console or the audit knows, skip the out-of-date check, and give the add link. PageOptimized (`pageoptimized`), Google Sheets and Bing Webmaster are optional. Work out two windows: the current one is the 28 days ending three days ago (Search Console needs two days to settle), the earlier one is the 28 days before.

### 2. Read the posts, the audit and the search data

- WordPress `posts`: ID, title, slug, URL, status, publication and modified dates. Keep `publish`.
- PageOptimized: `audits` to find the latest completed audit and its date (say so if it's older than 30 days), then `audit_pages` and `audit_issues` for it.
- Search Console `web` by `page` for both windows, and by `page` and `query` for both windows (step 6 compares them). If every post shares a path such as `/blog/`, filter these reads to it so the posts aren't pushed out of Google's top rows, and keep only rows that match the filter (`references/fields.md`).

Without WordPress, the posts are the Search Console (or audit) pages under the blog path when the site has one, otherwise every page; say which in the data notes. Search Console lists only pages Google has shown, so without WordPress or the audit the only missing posts it can reveal are those with impressions in the earlier window and none now; say the rest can't be listed.

Then run the same-site check and the URL matching in `references/fields.md`. When the person names particular posts, check those only, and first check their host against the property: Search Console reports and inspects only URLs inside it, so a post on another domain is a question about which property to add, not a post Google ignores. List posts missing from the audit or from Search Console instead of dropping them: a post the crawler never reached is evidence too.

### 3. Inspect the posts Google isn't showing

Run URL Inspection on every post with no impressions in the current window, up to 100 per read: first those that had impressions in the earlier window (they just disappeared), then the newest. Google allows 2,000 inspections per property a day, and Datapipe reuses a result for 12 hours. Use only rows whose inspected URL is one you asked for. Inspection shows Google's indexed version, not a live test, and it isn't an indexing request.

### 4. Know the search each post was written for

Use the target-query sheet when there is one. Otherwise infer it the same way every run: the slug's words without stop words (a, an, the, and, or, of, to, for, in, on, with, how, what, why, is, your), without generic words (guide, tips, ideas, ultimate, complete) and without any word containing a digit (years, list counts, model numbers). A query matches when it contains every one of those words in any order, comparing word forms without a trailing "s", "es" or "ing" (so "waterproofing" matches "waterproof"). The matching query with the most impressions is the post's own query. A URL with no slug words left, such as the home page, has no inferred query: leave it out of causes 5 and 6. Mark every inferred query as inferred in the report.

### 5. Give each post one cause, in this order

An earlier cause hides the later ones, so stop at the first that applies:

1. **Technical problem:** Indexing allowed is `BLOCKED_BY_META_TAG`, `BLOCKED_BY_HTTP_HEADER` or `BLOCKED_BY_ROBOTS_TXT`; Robots.txt state is `DISALLOWED`; Page fetch state isn't `SUCCESSFUL`; the declared or Google canonical is another URL; or the audit says not indexable, a 4xx/5xx status or a canonical pointing elsewhere.
2. **Not indexed:** verdict isn't `PASS` and the coverage state says crawled or discovered but not indexed, or unknown to Google. A post published in the last 14 days gets "too new: inspect again next week" and no fix.
3. **Technical problem (links):** the audit lists broken internal links on the post.
4. **Thin or out of date:** under 600 words (audit word count), or not modified in 12 months.
5. **Shows for a different search:** impressions, but none for its own query.
6. **Outranked:** its own query sits past position 40. A rewrite rarely moves an indexed, current, matched post; links do.
7. **Found for its search:** everything else.

Never call a missing Search Console row zero demand: Google leaves out rare queries. Average position is weighted by impressions, not a fixed rank.

### 6. Find what moved

With a log sheet, compare each post's cause with its latest row there. Without one, compare what Search Console can show: posts that had impressions for their own query in the top 40 in the earlier window and don't now. List posts that moved into a problem cause first; they're the week's news.

### 7. Choose the fixes

Rank the posts with a problem cause by current impressions, then earlier impressions, then newest. For the top five, choose one fix by cause: technical → the SEO plugin setting (noindex, canonical) for a person, or the exact broken link and its replacement from the WordPress post list; not indexed → expand or fold thin posts, and a link from two posts that are found for their search to each post Google hasn't crawled; thin or out of date → a refresh once the team confirms current facts; different search → a new SEO title and meta description built on its own query, or keep the search it already wins; outranked → internal links and a link outreach work item, never a rewrite.

### 8. Changes

Follow the change steps in `references/datapipe-tools.md`; `list_change_actions` gives the exact fields. Actions this job uses: `wordpress.post.seo`, `wordpress.post.replace` (exact text, one match), `wordpress.post.update`, `pageoptimized.work_item.create`, `search-console.sitemap.submit`, `bing-webmaster.url.batch`, and `google-sheets.row.append` for the log. Show every change with the text it removes and adds. A scheduled run proposes only what "Changes on a scheduled run" allows, plus log rows when a log sheet is set.

Noindex and canonical settings live in the SEO plugin, and requesting indexing happens in Search Console's own screen; both stay with the team, as do redirects, new legal or price figures, and outreach to other sites.

## Output

```
**Not on Google, <current window>** (<project>)
<One or two sentences: posts checked, how many have a problem cause, what moved this week.>

| Cause | Posts | What fixes it |
(one row per cause, then Found for its search and a total)

**Moved into a problem cause**: post, from → to, the evidence
**Top five fixes**
| Post | Cause | Impressions | Own query (position) | Evidence | Fix |
**Too new**, **Missing from the audit or Search Console**, **Inferred queries to confirm** (only the lists that have rows)
**Changes**: proposed, waiting for approval, done, recommended, and what stays with the team.
**Data notes**: windows and time zones, audit date, posts inspected, row counts, anything that failed.
```

Keep observations and guesses apart: "noindex in the indexed version" is an observation; "the SEO plugin update added it" is a guess to check.

If nothing moved into a problem cause, the top five already have changes waiting or done, and nothing failed, reply with one line: posts checked, posts found for their search, posts in problem causes.

On a first run, finish with the settings line:

```
Run the Datapipe not-on-Google check. Settings: project <name>; Search Console <property>; WordPress <site>; PageOptimized <project or none>; target queries <sheet tab or inferred>; content <posts | posts and pages>; log sheet <tab or none>; changes on a scheduled run <none | SEO titles | SEO titles and link fixes>.
```

Suggest running it every Wednesday: Search Console settles after two days, and indexing changes take days to show.

## Example

`references/example-report.md` shows a complete weekly report on example data. Use it for tone and layout, never for numbers.
