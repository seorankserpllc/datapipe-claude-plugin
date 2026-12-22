---
name: datapipe-pages-traffic-no-leads
description: Match Search Console clicks and GA4 organic visits to lead events by page through Datapipe, find pages with traffic but too few leads, and propose one WordPress edit each. Run monthly.
---

# Pages with traffic but no leads

Find pages whose organic visits don't become leads and propose one edit each.

## Settings
- Search Console, GA4, WordPress: the only connection, or ask. Same site.
- Site host: the Search Console property's host.
- Lead event: ask, never assume. Never use all key events.
- Lead pages (form and thank-you pages, left out of the ranking): ask on the first run, else none.
- Minimum visits: 300 organic sessions in the current window.
- Period: 28 days ending three days ago, against the 28 before.
- Edit log: none.
- Changes on a scheduled run: none; log rows if settings allow.

First chat run: show last month's ten biggest GA4 events, ask which is the lead, end with the settings line. Scheduled run: never ask; if project, lead event or host is unclear, stop and name it.

Run the Datapipe pages with traffic but no leads check. Settings: project NAME; Search Console PROPERTY; GA4 PROPERTY; WordPress SITE; site host HOST; lead event EVENT; lead pages PATHS or none; minimum visits NUMBER; edit log TAB or none.

## Steps
1. Search Console and GA4 are required. Without WordPress, still rank; say page review needs it and give the add link. Google Sheets: optional.
2. For each window read:
   - `search-console` / `web` by `page`: `clicks`, `impressions`, `position`. Pacific time, top rows only.
   - `ga4` / `property` by `landingPage`, `hostName`, `sessionDefaultChannelGroup`: `sessions`, `engagedSessions`, filtered to Organic Search.
   - Separately (or sessions split), the same plus `eventName`: `eventCount`, filtered to the lead event.
   GA4 returns at most 1,000 rows, by the first metric. Keep only Organic Search, the site host and the lead event yourself.
3. Reduce URLs to the path: no query string or fragment, decoded, lowercase, no trailing slash except `/`. Add rows on the same path. Leave out `(not set)` and lead pages. List pages in one source only; never copy numbers across. If fewer than 5 of the 20 Search Console pages with most clicks have a GA4 organic row, stop and name both properties.
4. Site lead rate = organic lead events / organic sessions, per window. If one holds, report it and rank nothing:
   - No lead events in both windows: show the ten biggest events; the setting needs checking.
   - Lead tracking broke: lead events down 50%+, sessions down under 15%.
   - Visits tracking broke: sessions down 40%+, search clicks down under 15%.
5. First group that fits, for pages with the minimum visits not edited in the last 28 days:
   1. Leads fell: 10+ lead events before, and lead rate down 30%+ (relative).
   2. Below the site rate: a lead event in either window, and current rate under half the site's.
   3. No lead path: no lead events in both windows. Not a verdict; many just inform.
   4. Fine.
   Rank 1 and 2 together by missed leads = current sessions x (reference rate - page rate now). Reference: the page's previous rate in 1, the site's current rate in 2. Round to whole leads. Say once: events are not people.
6. For the top three, read `wordpress` / `pages`, then `posts`, by `postSlug`: `pages.id`, `title`, `content`, `status`, `link` (must match), `modified_gmt`. Read the page's top ten queries (`searchFilters` needs `request.dimensionFilters` in dimensions). Observed: title, first heading, links and buttons to lead pages with wording, any form, how far down. Separately, one possible reason tied to the queries. No lead link and no form is itself the finding. If mostly shortcodes, check in a browser.
7. Read WordPress changes from the last 120 days and the edit log. For edits 28+ days old, compare the 28 days after with the 28 before. Keep: lead rate up 20%+, sessions not down over 20%. Revert or rethink: lead rate down 20%+. Else no clear change. Show the site rate for the same days.
8. In chat runs, propose one edit per page, at most three. Published pages change at once. Use `wordpress.page.replace` or `wordpress.post.replace` (`find` as stored, `replace`, `match` `one`); `wordpress.page.update` or `wordpress.post.update` for the title only. Log edits made with `google-sheets.row.append` (record `new`): date, page, change, reason, lead rate before. No formulas.

Never remove a form, change prices or the slug, or unpublish; the page owner decides.

## Output
Summary with both site lead rates; groups 1 and 2, up to 15 rows (clicks, sessions, leads, rate, change, missed leads); page review; no lead path; earlier edits; only in one source; changes; data notes. If step 4 stops the ranking, report that. Groups 1 and 2 empty, no verdict or failure: one line with both site rates and pages checked. Suggest monthly on the 4th.

## Working rules

- **Project:** use the one in the settings, or the only one. If there are several, ask; if nobody is in the chat, stop and name the missing setting. Never guess.
- **Sources:** call `list_sources` once. If one is missing, say so and get the add link from `add_data_source`. If one needs reconnecting, try the read once, then skip what depends on it.
- **Fields:** call `list_fields` before the first read of a source. If an ID differs from this skill, use the one it returns and say so.
- **Reads:** use complete days. Never invent a row or fill a gap from another source. If a result looks cut off, split the dates. State the dates, filters and row counts.
- **Changes:** propose only what `list_change_actions` allows, and skip anything already in `list_change_requests`. Show the record, the current value and the new value, then wait for a yes. On a scheduled run, propose only what the settings allow. `succeeded` is live, `pending` waits for approval; never retry either.
- **Money:** never refund, invoice, pay or move money.
- **Sample data:** label it as Sample data and propose no changes there.
