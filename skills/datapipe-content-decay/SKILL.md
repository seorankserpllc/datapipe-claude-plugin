---
name: datapipe-content-decay
description: Find pages losing Google search clicks through Datapipe, separate decay from season, demand and indexing, check WordPress and GA4, and propose one fix per page. Use for monthly decay reviews.
---

# Content decay

Pages lose search clicks for different reasons: the season turned, fewer people search the topic, Google dropped the page from the index, another page on the same site took its searches, competitors outranked it, or a weaker title stopped earning the click. Only some of those call for a refresh, and refreshing or pruning before knowing which one wastes the work or removes a page that still earns its keep. This job finds the pages that lost meaningful clicks, gives each one cause in a fixed order with the evidence, proposes one change per page for approval, and keeps a log so the next run can judge whether last month's refreshes worked.

Before the first tool call, read `references/datapipe-tools.md`. It covers choosing the project, reading safely and proposing changes. Field IDs, URL matching and the Sample data quirks are in `references/fields.md`.

## Settings

| Setting | Default | Why it matters |
|---|---|---|
| Project | the only project, or ask | Keeps one client's data apart from another's. |
| Search Console property, GA4 property, WordPress site | the only connection of each, or ask | They must describe the same site. |
| Thresholds | at least 100 clicks in the earlier window and a loss of 15% or more | Small pages swing by chance; a tiny page shouldn't top the list on percentage alone. |
| Windows | the 28 days ending three days ago against the 28 before, plus the same days 364 days earlier | Equal, complete windows with the same weekdays; last year's windows separate decay from season. |
| Pages to leave out | none | Seasonal landing pages, retired products or campaign pages the team already knows about. |
| Refresh log | a "Content refresh log" tab, if Google Sheets is connected | The run's memory: what was changed, when, and the clicks before. |
| Changes on a scheduled run | log rows only | Page changes are proposed in chat runs, or when the settings allow `SEO titles`. |

**First run with someone in the chat:** confirm the project and accounts, ask for pages to leave out and whether to keep a refresh log, and use defaults for the rest. End with the settings line.

**Scheduled run:** never ask questions. If the project is missing (or a source has several accounts and the settings don't name one), stop and reply with one line naming the missing settings and the settings-line format.

## Steps

### 1. Check sources and dates

Call `list_sources`. Search Console is required. GA4 shows whether a page still brings leads; WordPress gives titles, edit dates and the record to change; Google Sheets holds the log. Each is optional: without one, skip what needs it and say so with the add link. Work out the current window (28 days ending three days ago, since Search Console needs two days to settle), the earlier window (the 28 days before), and the same two windows 364 days earlier. Search Console keeps 16 months, so last year's windows are always there unless the property is newer.

### 2. Find the candidates

Read Search Console `web` by `page` (clicks, impressions, click rate, position) for the current and earlier windows, and by `date` for the site totals. Match pages on the normalized URL. A candidate had at least 100 clicks in the earlier window and lost 15% or more. Sort by clicks lost, not by percentage. A page missing from the current read is "missing now", not zero: it may have fallen below Google's row cut-off or out of the index.

If the whole site's clicks fell 15% or more as well, say first that the decline is site-wide and suggest the traffic drop check: page fixes won't repair a site-wide cause.

### 3. Read the log before judging

From the refresh log, the done changes in `list_change_requests`, and WordPress modified dates, find pages changed recently:

- **Changed in the last 31 days:** "changed recently, wait". No new proposal; the current window doesn't yet show the change.
- **Logged change with 28 complete days since:** compare those 28 days with the earlier-window clicks in the log row. 90% or more is **recovered**; better than the 28 days before the change but under 90% is **partly recovered**; otherwise **no recovery**. Give the site's change over the same days beside it. A before and after alone doesn't prove the change caused it; say so once.

### 4. Look closely at the top five

For the five candidates with the most clicks lost (after leaving out pages that wait), read:

- Search Console by `page` and `query`, both windows, in one read each (filter to a page only when it has no rows): the queries that lost the most clicks, and whether another page gained them.
- The page in last year's windows.
- GA4 organic landing-page sessions, engaged sessions and key events for both windows.
- The WordPress post or page by slug: ID, title, modified date and word count.

### 5. Give each page one cause, in this order

Stop at the first that fits:

1. **Season:** last year the page fell 15% or more between the same windows, within 10 points of this year's change. Keep and monitor.
2. **Leaving the index:** impressions fell 80% or more, or the page is missing now. Run URL Inspection on these pages (up to 100 per read) and report what Google says; this is technical, not content.
3. **Another page took it:** on the page's top lost query, another URL on the site gained at least half the clicks this page lost. Investigate consolidation with whoever owns redirects and canonicals.
4. **Outranked:** average position worse by 1.0 or more (if it was in the top 10) or by 3.0 or more (if it wasn't). Refresh.
5. **Less demand:** impressions down 15% or more with position steady. Keep and monitor; if it brings no key events and keeps falling, a person can review it for removal.
6. **Fewer clicks per view:** impressions and position steady, click rate down 15% or more. New SEO title and meta description.
7. **Unclear:** none fits. Investigate, listing the checks the data can't answer.

Never conclude a page is obsolete from search clicks alone: it may sell, support customers or carry links. Never call a missing row zero demand. Average position is weighted by impressions, not a fixed rank.

### 6. Propose one change per page

Follow the change steps in `references/datapipe-tools.md`; `list_change_actions` gives the exact fields. Use `wordpress.post.seo` or `wordpress.page.seo` for fewer clicks per view, and `wordpress.post.update` or `wordpress.page.update` for a refresh, showing the new title and the exact sections added or replaced. Ask the team to confirm any figures or facts before a refresh goes in. Pages outside WordPress get a recommendation only. With a refresh log, append one row per decided page with `google-sheets.row.append`: date, URL, post ID, cause, decision, earlier and current clicks, change and status, check-after date (change date plus 31 days). Never write formulas.

Merging, redirecting, unpublishing and deleting pages stay with the team; this job never proposes them.

## Output

```
**Content decay, <current window> vs <earlier window>** (<project>)
<One or two sentences: candidates found, clicks lost, the main causes, any refresh that recovered.>

**Candidates** (sorted by clicks lost)
| Page | Clicks before → now | Change | Impressions before → now | Position before → now | Cause |

**Top five**: for each page, the cause and its evidence (top lost queries, last year, key events, title and edit date), then the one proposed change.
**Earlier changes**: page, change date, clicks before → after, verdict
**Changed recently, wait**, **Missing now**, **Left out** (only the lists that have rows)
**Changes**: proposed, waiting for approval, done, recommended, and what stays with the team.
**Data notes**: windows and time zones, thresholds, row counts, sources missing or failed.
```

If no page meets the thresholds, no logged change is due for a verdict and nothing failed, reply with one line: pages checked, site clicks in both windows, and that none lost 15% or more. On a first run, add the optional sources that aren't in the project, with their add links.

On a first run, finish with the settings line:

```
Run the Datapipe content decay check. Settings: project <name>; Search Console <property>; GA4 <property or none>; WordPress <site or none>; pages to leave out <paths or none>; refresh log <tab or none>; changes on a scheduled run <log rows only | log rows and SEO titles>.
```

Suggest running it monthly, on the first Wednesday: decline shows over weeks, not days, and refreshes need a month of data to judge.

## Example

`references/example-report.md` shows a complete report on example data, including a logged refresh's verdict. Use it for tone and layout, never for numbers.
