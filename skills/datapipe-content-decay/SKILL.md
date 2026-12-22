---
name: datapipe-content-decay
description: Find pages losing Google search clicks through Datapipe, separate decay from season, demand and indexing, check WordPress and GA4, and propose one fix per page. Use for monthly decay reviews.
---

# Content decay

Find pages that lost search clicks and give each one cause and one change. Not all need a refresh.

## Settings
- Search Console, GA4, WordPress: the only connection, or ask. Same site.
- Thresholds: 100+ clicks in the earlier window, loss of 15%+.
- Windows: 28 days ending three days ago, the 28 before, and both 364 days earlier.
- Pages to leave out: none.
- Refresh log: "Content refresh log" tab, if Google Sheets is connected.
- Changes on a scheduled run: log rows only, unless settings allow `SEO titles`.

First chat run: ask for pages to leave out and a log; end with this line. Scheduled run: never ask; if the project or account is unclear, stop and name it.

Run the Datapipe content decay check. Settings: project NAME; Search Console PROPERTY; GA4 PROPERTY or none; WordPress SITE or none; pages to leave out PATHS or none; refresh log TAB or none; changes on a scheduled run LOG ROWS ONLY or LOG ROWS AND SEO TITLES.

## Steps
1. Search Console is required. GA4, WordPress and Google Sheets are optional: if missing, skip what needs it and give the add link.
2. Read `search-console` / `web` by `page` (`clicks`, `impressions`, `ctr` 0-1, `position`), current and earlier windows, and by `date` for site totals. Pacific time, top rows only, rare queries hidden. Match URLs ignoring host case, query string, fragment and trailing slash; GA4 has paths. WordPress hosts must match and GA4 must have one of the top ten pages, else stop that comparison and name both. Sort candidates by clicks lost. A page absent now is "missing now", not zero. If site clicks fell 15%+ too, say it is site-wide and suggest the traffic drop check.
3. Check the log, done changes and modified dates. Changed in the last 31 days: "changed recently, wait", no proposal. Logged change with 28 complete days since: compare them with the logged earlier clicks. 90%+: recovered. Under 90% but better than the 28 days before the change: partly recovered. Else no recovery. Show the site's change too; not proof.
4. For the top five not waiting, read:
   - `page` with `query`, unfiltered, both windows. Filter only if rows are missing (`searchFilters` needs `request.dimensionFilters` in dimensions). If query clicks exceed the page's, don't use them.
   - Last year's windows.
   - `ga4` / `property`, both windows: `landingPage`, `sessionDefaultChannelGroup`, `sessions`, `engagedSessions`, `keyEvents`. Keep Organic Search only.
   - `wordpress` / `posts`, then `pages`, by `postSlug`: `posts.id`, `title`, `link` (must match), `modified_gmt`, `content`.
5. First cause that fits:
   1. Season: last year fell 15%+ between the same windows, within 10 points of this year. Keep and monitor.
   2. Leaving the index: impressions down 80%+, or missing now. Read `inspection`: up to 100 URLs, one per line, in one exact filter on `inspection.inspectionUrl`; `verdict`, `coverageState`, `indexingState`, `pageFetchState`, `googleCanonical`, `userCanonical` under `inspection.indexStatusResult.`. Keep requested URLs only; 2,000 a day. Technical.
   3. Another page took it: on the top lost query, another site URL gained half or more of the clicks lost. Suggest the redirect owner looks at consolidation.
   4. Outranked: position worse by 1.0+ if in the top 10, 3.0+ if not. Refresh.
   5. Less demand: impressions down 15%+, position steady. Monitor; if no key events and still falling, a person can review removal.
   6. Fewer clicks per view: impressions and position steady, click rate down 15%+. New SEO title and meta description.
   7. Unclear: investigate; list what the data can't answer.
6. Propose one change per page:
   - Cause 6: `wordpress.post.seo` or `wordpress.page.seo`, `seo_title` (max 200 characters), `meta_description` (max 400). Needs Yoast or Rank Math and the Datapipe SEO fields plugin.
   - Refresh: `wordpress.post.update` or `wordpress.page.update`, showing exact text. The team confirms facts first. Published posts change at once. Outside WordPress: recommend only.
   - Log each decided page with `google-sheets.row.append`: date, URL, post ID, cause, decision, earlier and current clicks, change and status, check-after date (change + 31 days). No formulas.

Never call a page obsolete from clicks alone. Never propose merging, redirecting, unpublishing or deleting; the team decides.

## Output
Summary; candidates (clicks, impressions, position, cause); top five with evidence and change; earlier verdicts; waiting; missing now; left out; changes; data notes. No candidate, verdict or failure: one line with pages checked and site clicks in both windows. Suggest monthly, first Wednesday.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
