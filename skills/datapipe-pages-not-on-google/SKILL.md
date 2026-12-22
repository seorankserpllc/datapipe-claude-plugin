---
name: datapipe-pages-not-on-google
description: Find why WordPress posts don't show on Google through Datapipe. URL Inspection, a site audit and Search Console give each post one cause and a fix. Use for weekly indexing checks.
---

# Why posts aren't showing up on Google

Give each post one cause and the right fix.

## Settings
- Search Console, WordPress, PageOptimized: the only one, or ask.
- Target queries: a Google Sheets tab of post URL and query, else inferred.
- Content: published posts.
- Limits: thin under 600 words; out of date if not modified in 12 months; outranked past position 40.
- Log sheet: none.
- Changes on a scheduled run: none but log rows; can allow `SEO titles` and `link fixes`. Rewrites always need a person in chat.

First chat run: ask for target queries, show the inferred ones for the ten most seen posts, end with this line. Scheduled run: never ask; if the project or account is unclear, stop and name it.

Run the Datapipe not-on-Google check. Settings: project NAME; Search Console PROPERTY; WordPress SITE; PageOptimized PROJECT or none; target queries TAB or inferred; content POSTS or POSTS AND PAGES; log sheet TAB or none; changes on a scheduled run NONE, SEO TITLES or SEO TITLES AND LINK FIXES.

## Steps
1. Search Console is required. Without WordPress, judge pages Search Console or the audit knows, skip the out-of-date check, give the add link. Others: optional. Windows: 28 days ending three days ago, and the 28 before.
2. Read:
   - `wordpress` / `posts`: `posts.id`, `title`, `slug`, `link`, `status` (keep `publish`), `date_gmt`, `modified_gmt`.
   - `pageoptimized` (`pageOptimizedProject` if several): `audits` (latest completed; flag if >30 days old), `audit_pages` (`url`, `status_code`, `canonical_url`, `word_count`, `is_indexable`), `audit_issues`.
   - `search-console` / `web` by `page`, and by `page` + `query`, both windows: `clicks`, `impressions`, `position`. Pacific time, top rows only, rare queries hidden. If posts share a path, filter to it (`searchFilters` needs `request.dimensionFilters` in dimensions).
   Match URLs ignoring host case, query string, fragment and trailing slash. If hosts don't match and no post is in Search Console, stop and name both. List posts missing from a source.
3. Inspect posts with no current impressions: those that had some earlier first, then newest. `inspection`: up to 100 URLs, one per line, in one exact filter on `inspection.inspectionUrl`; `verdict`, `coverageState`, `indexingState`, `robotsTxtState`, `pageFetchState`, `googleCanonical`, `userCanonical` under `inspection.indexStatusResult.`. Keep requested URLs only. Quota 2,000 a day; don't retry past it. Not a live test.
4. Infer missing target queries from the slug without a, an, the, and, or, of, to, for, in, on, with, how, what, why, is, your, guide, tips, ideas, ultimate, complete, or words with digits. A query matches if it has all the words left, any order, ignoring final s, es, ing. Use the one with most impressions, marked inferred. No words left: skip causes 5 and 6.
5. First cause that applies:
   1. Technical: any `BLOCKED_BY_` indexing state; robots `DISALLOWED`; fetch not `SUCCESSFUL`; declared or Google canonical is another URL; or the audit says not indexable, 4xx/5xx or canonical elsewhere.
   2. Not indexed: verdict not `PASS`, and crawled or discovered but not indexed, or unknown. Published in the last 14 days: "too new: inspect again next week", no fix.
   3. Technical (links): broken internal links in the audit.
   4. Thin or out of date.
   5. Shows for a different search: impressions, none for its own query.
   6. Outranked: own query past position 40.
   7. Found for its search: the rest.
6. What moved: compare with the log; without one, list posts in the top 40 for their own query earlier but not now.
7. Rank problem posts by current impressions, earlier impressions, newest. Fix the top five. Technical: SEO plugin setting (a person) or exact broken link. Not indexed: expand or fold thin posts; link from two found posts. Thin or old: refresh once the team confirms facts. Different search: new SEO title and description, or keep the search it wins. Outranked: internal links and an outreach work item, never a rewrite.
8. Actions: `wordpress.post.seo`, `wordpress.post.replace` (exact text, one match), `wordpress.post.update`, `pageoptimized.work_item.create`, `search-console.sitemap.submit`, `bing-webmaster.url.batch`, `google-sheets.row.append` (log).

Noindex, canonicals, indexing requests, redirects, legal or price figures and outreach stay with people. A missing row is not zero demand. Label guesses.

## Output
Summary; causes; moved into a problem; top five fixes; too new; missing from a source; inferred queries; changes; data notes. Nothing moved or failed, top five in hand: one line with posts checked, found, with problems. Suggest every Wednesday.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
